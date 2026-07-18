# Scale From Zero To Millions Of Users

## The Problem

You've been handed a green-field product. Right now it runs on one machine, has a few hundred users, and every request feels instant because the database fits in RAM. The real engineering question is what changes between here and ten million users, and in what order. It isn't a trick question about a memorized diagram — it's a question about judgment: which bottleneck hits first, what's the cheapest fix that buys the most runway, and when does that cheap fix become the thing that wakes you up at 3 a.m.

This is genuinely hard because scaling isn't one problem, it's a sequence of problems that each appear right after you think you've solved the last one. Fix a CPU bottleneck with a bigger box and you hit a connection-limit wall. Fix that with a load balancer and stateless servers and your database becomes the single point of contention. Fix that with replicas and caching and you discover invalidation, replica lag, and thundering herds. Every layer added to solve one problem adds a failure mode that didn't exist before. The skill being tested is whether you can reason about a system that changes shape as its load changes, and know which change to make first given the actual numbers.

This lesson uses one running example: **Trailmark**, a hiking-trail check-in app. Users log a hike, attach photos, rate the trail, and follow other hikers to see a feed of nearby check-ins. It's deliberately unglamorous — no chat, no video — because the scaling story is general-purpose, applying equally to a check-in app, a job board, or a URL shortener.

## Requirements and Scope

**Functional requirements**

- Create an account, log in, manage a profile.
- Create a "check-in": trail reference, timestamp, optional rating (1-5), optional note, 0-6 photos.
- Follow other users and see a reverse-chronological feed of their check-ins.
- Search for a trail by name or nearby location.
- Check-ins and photos, once posted, remain retrievable indefinitely.

**Nonfunctional requirements** — with concrete targets, not vague adjectives:

- Availability: 99.9% (~43 minutes monthly downtime budget) for reads; writes can tolerate brief, visible degradation ("check-in queued") before that counts as an outage.
- Read-heavy: roughly 20 reads per write, since browsing a feed vastly outnumbers logging a hike.
- p99 latency: under 300 ms for feed reads, under 800 ms for check-in creation (photo upload finishes asynchronously).
- Durability: photos must survive a single data-center failure — pushing toward object storage with cross-zone replication, not local disk.
- Consistency: account creation and auth need strong consistency (no duplicate emails); the feed can be eventually consistent — a two-second delay before a friend's check-in appears is invisible but saves enormous coordination cost.

**Scoping questions worth asking out loud before you design anything:**

1. Single-region at launch, or multi-region from day one? This changes the replication topology entirely.
2. Does the read:write ratio hold at peak, or does peak skew write-heavy (everyone checking in Saturday morning)?
3. How long must photos be retained, and can old ones move to cold storage?
4. Does the feed need to be real-time, or is "eventually, within seconds" acceptable?
5. What's the peak-to-average traffic ratio? Hiking has strong weekend seasonality a B2B tool wouldn't.

## Back-of-the-Envelope

Assume 10 million registered users and 2 million daily active users (DAU) — a typical 20% DAU/MAU ratio.

**Worked example 1: request QPS**

Each DAU performs roughly 8 reads per day (feed, trail pages, profiles) and creates roughly 0.4 check-ins per day (not everyone hikes daily).

Reads/day: 2,000,000 × 8 = 16,000,000. Average read QPS: 16,000,000 / 86,400 ≈ **185 QPS**. Assume peak (Saturday morning) runs 6× average given how bursty hiking traffic is: peak read QPS ≈ 185 × 6 ≈ **1,110 QPS**.

Writes/day: 2,000,000 × 0.4 = 800,000. Average write QPS: 800,000 / 86,400 ≈ **9.3 QPS**; peak ≈ 9.3 × 6 ≈ **56 QPS**.

Read:write ratio ≈ 20:1, matching the nonfunctional target — a useful sanity check that the assumptions are internally consistent.

**Worked example 2: photo storage over 3 years**

Each check-in carries an average of 2.5 photos, each averaging 2 MB after standard mobile-upload compression.

Photos/day: 800,000 × 2.5 = 2,000,000. Raw ingest/day: 2,000,000 × 2 MB ≈ **4 TB/day**. Over 3 years (≈1,095 days): 4 TB × 1,095 ≈ **4.38 PB** of originals. Adding three thumbnail sizes at ~15% overhead each (45% total): 4.38 PB × 1.45 ≈ **6.35 PB** in object storage after three years.

That number alone tells you photos cannot live on the same disks as your relational database — they belong in an object store with lifecycle rules, not a blob column.

Metadata is a different story: each check-in row (IDs, timestamp, rating, note, photo refs) is roughly 500 bytes. 800,000/day × 500 bytes ≈ 400 MB/day, or **≈438 GB after 3 years** — comfortably within a single well-indexed relational database, though indexes need attention as row counts climb into the billions.

**Worked example 3: cache sizing and bandwidth**

Trail pages follow a power-law pattern: 50,000 popular trails cover roughly 80% of reads, each rendered payload ~20 KB. Hot-set cache size: 50,000 × 20 KB = **1 GB**; at 3× replication for redundancy, still only 3 GB — a modest Redis cluster with headroom for 10-20× catalog growth.

Bandwidth: 40% of reads load images, averaging 1.5 images at 300 KB (post-CDN). Image reads/day: 16,000,000 × 0.4 = 6,400,000; daily egress ≈ 2.88 TB. At peak: 1,110 × 0.4 × 1.5 × 300 KB ≈ **1.6 Gbps** — the figure you'd hand a CDN team when provisioning peak capacity.

## High-Level Architecture

The diagram below is the shape Trailmark converges toward once it's past the single-server stage — not where it starts. The rest of this lesson walks through *how* you get here step by step.

```mermaid
flowchart LR
    U["Mobile / web client"] --> DNS["Geo-DNS"]
    DNS --> CDN["CDN edge cache"]
    CDN --> LB["Load balancer"]
    LB --> W1["App server 1"]
    LB --> W2["App server 2"]
    LB --> W3["App server N"]
    W1 --> CACHE["Cache cluster"]
    W2 --> CACHE
    W3 --> CACHE
    CACHE --> DBP["Primary DB"]
    W1 --> DBP
    DBP --> DBR1["Read replica"]
    DBP --> DBR2["Read replica"]
    W1 --> Q["Message queue"]
    Q --> WORKER["Async workers"]
    WORKER --> OBJ["Object storage: photos"]
    WORKER --> SEARCH["Search index"]
    W1 --> OBJ
```

**Data flow narrative:** a client resolves the nearest region through geo-DNS, and static assets plus cached thumbnails are served straight from the CDN edge without reaching your data center at all. Dynamic requests hit a load balancer, which spreads them across stateless app servers. Each server checks the cache first for hot reads; on a miss it falls through to a read replica for reads or the primary for writes. Writes with side effects — thumbnails, notifications, search-index updates — are dropped onto a message queue instead of done inline, so the check-in request returns quickly. Photos go directly to object storage, never through the relational database.

## Deep Dives

### From One Box to Two: Tiers, Vertical vs. Horizontal Scaling, and Load Balancers

Trailmark's first production deployment is one machine: app process, database, and uploaded photos all on the same box — the right starting point, since building for millions on day one just burns months on infrastructure nobody needed yet. The box survives longer than people expect; the first bottleneck usually isn't CPU but I/O contention, as the database's disk writes and the app's request handling fight over the same disk and memory, degrading p99 latency while average load still looks fine.

The first real move is **separating the web tier from the data tier** — app process on one machine, database on another. Each can now be tuned for its actual workload, and a crash in one no longer takes down the other.

From there, each tier faces a vertical-vs-horizontal choice. **Vertical scaling** (a bigger box) is the fastest fix — no code changes, no new failure modes — but it has a ceiling, a steep cost curve near the top, and stays a single point of failure regardless of size. **Horizontal scaling** (more boxes) has no hard ceiling and adds redundancy, but only works once requests can be spread across servers — what a **load balancer** does, distributing traffic by round robin, least-connections, or health-weighted routing, and becoming your first real availability boundary: health checks stop it from routing to a dead server.

```mermaid
flowchart TD
    A["Single server: app + DB + files"] --> B["Split: app server | DB server"]
    B --> C{"Vertical or horizontal?"}
    C -->|"Vertical"| D["Bigger single app box"]
    C -->|"Horizontal"| E["Load balancer + app server pool"]
    D --> F["Ceiling reached eventually"]
    E --> G["Add/remove app servers as load changes"]
```

### Keeping the Web Tier Stateless While the Data Tier Specializes

Once there's a pool of app servers behind a load balancer, a subtle bug appears: if session data lives in whichever server first handled a request, routing the *next* request elsewhere makes that user look logged out. The naive fix, **sticky sessions**, reintroduces a per-user single point of failure and unbalances load.

The correct fix is a **stateless** web tier: no server holds anything that can't be reconstructed from a request plus an external store. Session data moves to a shared store — Redis, or a signed token the client carries — so any server can handle any request from any user, which is what actually makes horizontal scaling work.

With the web tier stateless, scaling pressure concentrates in the data tier, and the first lever is **read replication**. A **primary** database accepts writes and streams a change log to one or more **replicas**, which serve reads. Given Trailmark's roughly 20:1 read:write ratio, this is enormous leverage — reads scale by adding replicas while writes still funnel through one primary.

```mermaid
flowchart LR
    APP1["App server"] -->|"writes"| PRIMARY["Primary DB"]
    APP2["App server"] -->|"reads"| R1["Replica 1"]
    APP3["App server"] -->|"reads"| R2["Replica 2"]
    PRIMARY -->|"async replication"| R1
    PRIMARY -->|"async replication"| R2
```

The catch is **replication lag**: replicas are asynchronous by default and can trail the primary by milliseconds to seconds. If a user creates a check-in and immediately reads it back from a lagging replica, it can appear to have vanished — the "read-your-own-writes" problem. The fix is routing a user's own just-written data to the primary for a short window while everyone else's reads go to replicas.

### Caching and the CDN: Stop Doing Work You've Already Done

Read replicas reduce load per query but not the *number* of queries or the cost of recomputing the same response repeatedly. A **cache** sits between app server and database, storing the result of expensive or frequent work so it isn't redone.

The most common pattern is **cache-aside**: the app checks the cache first; on a miss it queries the database, then populates the cache before returning — simple, but every miss pays the full round-trip. **Write-through** caching writes to cache and database together on every write, keeping the cache warm at the cost of extra write latency. Either way you need an eviction policy (commonly LRU) and sane TTLs — Trailmark's trail-page cache might use 60 seconds, since a rating drifting stale briefly is invisible, while a user's own profile edits should invalidate immediately.

One failure mode deserves a name: **cache stampede**. A hot key expires, a thousand concurrent requests all miss at once, and all hit the database simultaneously — sometimes taking it down at exactly the moment the cache was supposed to protect it. Standard defenses: request coalescing, jittered TTLs, and serving stale data briefly during a background refresh.

A **CDN** pushes caching to the edge, close to users, for content needing no application logic: thumbnails, static JS/CSS, trail images. Once photos are CDN-served, the multi-gigabit bandwidth number from the earlier worked example mostly becomes the provider's problem. The trade-off is invalidation latency — purging an edge cache globally is slower than invalidating an in-process one, so CDNs suit content that's immutable or tolerant of brief staleness.

### Going Wide: Multi-Datacenter, Queues, and Sharding

At some point one data center isn't enough — for latency (distant users pay 200ms+ of transit) or disaster recovery (a region can go down). **Geo-DNS** routes users to the nearest healthy data center, with health checks removing an unhealthy region from rotation automatically.

```mermaid
sequenceDiagram
    participant U as User
    participant D as Geo DNS
    participant R1 as Region A
    participant R2 as Region B
    U->>D: Resolve trailmark.app
    D->>D: Check region health and user location
    D-->>U: Return IP for nearest healthy region
    U->>R1: Send request
    alt Region A unhealthy
        D-->>U: Return IP for Region B instead
        U->>R2: Send request
    end
```

Multi-region correctness is the hard part, not the routing. Dual-write regions need conflict resolution (last-write-wins, vector clocks, application-level merge); single-write regions are simpler but add cross-region latency for distant users. Most teams start active-passive — one region writes, others stand by — since active-active correctness beyond simple data types is research-grade.

Inside a single region, the next lever pulls slow, non-critical work off the request path with a **message queue**. Creating a check-in only needs to durably record it; thumbnails, notifications, and search updates happen after the response is sent. The app publishes a message, and **async workers** consume it independently, retrying without blocking the user — decoupling arrival rate from processing rate at the cost of eventual consistency, with a new failure mode: if workers fall behind, users notice missing thumbnails minutes later.

Eventually a single primary can't hold the write throughput or data volume even with caching and replicas absorbing reads — this is **sharding**: splitting the dataset across independent instances, each holding a subset (e.g., by hashing user ID). Sharding removes the single-writer bottleneck but introduces real pain: cross-shard transactions become expensive or impossible, a **hot shard** can overload one node if the shard key correlates with popularity, and resharding a live system is one of the riskiest migrations in distributed systems. Consistent hashing limits, but doesn't eliminate, how much data moves when nodes change.

```mermaid
flowchart TD
    APP["App server"] --> HASH["Shard router: hash(user_id)"]
    HASH --> S1["Shard 1: users 0-33%"]
    HASH --> S2["Shard 2: users 34-66%"]
    HASH --> S3["Shard 3: users 67-100%"]
```

### Operating It: Logging, Metrics, Automation, and a Checklist for Millions

None of the above survives production without observability. **Logging** needs to be centralized and structured enough to query — free-text logs across hundreds of servers are functionally unsearchable. **Metrics** (request rate, error rate, latency percentiles, cache hit ratio, replication lag, queue depth) feed dashboards and alerting, because by the time a human notices a problem, users noticed first. **Automation** — auto-scaling, automated failover, infrastructure-as-code — turns "someone has to do this at 3 a.m." into "the system already did this."

A closing checklist, roughly in the order you'd reach for each lever as load grows:

- Separate the web tier and data tier before either needs it independently.
- Prefer horizontal scaling with a load balancer past the first vertical ceiling — but don't skip to it if a bigger box is cheaper today.
- Make the web tier stateless before scaling it horizontally — retrofitting under load is much harder.
- Add read replicas once reads dominate writes; know which queries tolerate replica lag.
- Cache expensive, frequently-read, rarely-changing things first; defend against stampedes early.
- Push cacheable content to a CDN before origin bandwidth becomes the bottleneck.
- Move slow side effects off the request path with a queue before they inflate write latency.
- Shard only when replication and caching can't absorb write volume — it's the costliest lever to reverse.
- Instrument everything before you scale — you cannot diagnose a system you can't see.

## Trade-offs

| Lever | Latency | Complexity | Cost | Consistency | Ops burden |
|---|---|---|---|---|---|
| Vertical scaling | Improves immediately | Low, no code changes | Steep near top-tier | Unchanged | Low; single point of failure remains |
| Horizontal + LB | Slight extra hop | Medium; needs stateless tier | Roughly linear | Unchanged | Medium; more servers to run |
| Read replicas | Improves near replica | Medium; lag handling | Pay per replica | Read-after-write can go stale | Medium; monitor lag |
| Cache layer | Large win on hit | Medium; invalidation | Low vs. DB scaling | Stale-by-design (TTL) | Medium; stateful system to run |
| CDN | Large win for distant traffic | Low; mostly config | Usage-based, cheaper than egress | Edge cache can lag purges | Low; provider-managed |
| Sharding | Neutral per-shard | High; rebalancing | Higher; more instances | Cross-shard transactions hard | High; resharding is risky |
| Multi-region active-passive | Better for distant users | High; orchestration | Higher; duplicate infra | Cutover window loses writes | High; tested runbooks needed |

## Failure Modes and Pitfalls

**Thundering herd on cache expiry.** A popular key expires and every concurrent request misses at once, hammering the database. Adding a cache and stopping there misses this; the fix is request coalescing or jittered TTLs.

**Read-your-own-write surprises.** A user posts a check-in, is redirected to view it, and the read hits a lagging replica that doesn't have it yet — it looks like it failed though it succeeded. Rarely caught in interviews unless called out explicitly.

**Sticky sessions reintroducing a single point of failure.** Teams add a load balancer, keep session affinity "temporarily," and never remove it — one server's crash still logs out a slice of users, and sticky users cluster unpredictably.

**Hot shard / hot key.** Sharding by a natural key assumes uniform popularity. A viral trail can overload the single shard or cache node that owns it — more shards elsewhere doesn't help that one.

**Queue backlogs cascading into failure.** If async workers fall behind with no backpressure, the system can silently pile up hours of delayed work, or run out of memory holding it.

**DNS caching working against failover.** Some clients keep hitting a region even after it's marked unhealthy, until their resolver's TTL expires — failover isn't instantaneous.

**Retry storms.** When a downstream dependency slows down, naive retries multiply load on it, turning a slowdown into an outage. Backoff with jitter and circuit breakers prevent this.

**Over-engineering before the numbers justify it.** Reaching for sharding and multi-region for a system nowhere near the single-server ceiling signals the back-of-the-envelope math was skipped.

## Real-World Systems

Large-scale social platforms have historically split "fan-out on write" (precompute each follower's feed when content posts) from "fan-out on read" (assemble it at read time), often hybridizing — precomputing for most users but falling back to on-demand assembly for accounts with enormous follower counts, since fanning a single post out to millions of feeds on write would be prohibitively expensive.

Content delivery at scale routinely separates the "control plane" (routing, DNS, health checks) from the "data plane" (bytes served), letting the two evolve and fail independently — visible in virtually every large CDN and load-balancing architecture today.

Distributed caching in front of a graph-shaped social data model was influentially described in Facebook's TAO system, layering a purpose-built cache in front of sharded MySQL for social-graph reads at very high volume with tunable, mostly-eventual consistency.

Sharding at extreme scale converges on similar shapes across companies: a routing layer mapping shard keys to physical databases, background rebalancing that moves shard ranges without downtime, and strict avoidance of cross-shard transactions in the hot path, since that's where sharding pays its highest complexity tax.

Chaos engineering — deliberately injecting failures into production-like environments — emerged as a response to exactly these failure modes: the only reliable way to know failover and retry logic work is to make failures happen on purpose before they happen by accident.

## Interview Q&A

**Q: Your app is read-heavy and the database is the bottleneck. Cache or read replicas first?**
If the same queries repeat heavily, caching wins per dollar since it absorbs reads without touching the database. Replicas help when reads are diverse but still read-only; in practice you want both.

**Q: When do you shard instead of adding more read replicas?**
Replicas only help read throughput — writes still go through one primary. Shard when writes or storage exceed what a single primary can hold.

**Q: How do you invalidate a cache correctly when data changes?**
Either write-through the cache alongside the database write, or delete the affected keys and let the next read repopulate them. Blanket TTL-only invalidation is simplest but leaves values stale until expiry.

**Q: The load balancer now handles more traffic than one instance can manage. What now?**
Run load balancers in a redundant pool behind DNS or an anycast IP — the load balancer itself must not become the new single point of failure.

**Q: How do you keep sessions consistent across many app servers?**
Externalize session state to a shared store or a signed client-held token instead of server memory, so any server can serve any request.

**Q: What breaks first when you fail over to a second data center?**
Anything assuming single-region writes: dual-write regions need conflict resolution; single-write regions need a plan for in-flight writes during cutover.

**Q: What's the risk of introducing a message queue for async work?**
You trade synchronous failure for asynchronous failure — success is shown, but follow-up work can silently lag or fail — so queue depth and consumer lag need monitoring plus a dead-letter path.

**Q: Why might you tell an interviewer you're NOT sharding yet?**
Because the math shows write QPS and storage comfortably within a single instance's headroom — sharding would only add complexity without solving a problem you have.

## Glossary

| Term | Common misconception | Precise definition |
|---|---|---|
| Load balancer | "Just splits traffic evenly" | Distributes requests by policy (round robin, least connections, health weighting) and removes unhealthy servers from rotation |
| Read replica | "A backup copy of the database" | An instance receiving a continuous change stream from a primary, serving reads with some replication lag |
| CDN | "Just a cache for images" | A distributed edge network caching any cacheable content close to users, cutting latency and origin load |
| Sharding | "Same as replication, just for writes" | Splitting one dataset across independent instances by key, each shard holding a disjoint subset — not a copy |
| Cache stampede | "A cache just gets slower under load" | Many requests missing a just-expired key simultaneously, all recomputing at once and multiplying load on the store |
| Sticky session | "A performance optimization" | Pinning a client to one backend server for the session, usually to work around server-held state — undermines fault tolerance and even load distribution |
| Geo-DNS | "DNS that's just faster" | Resolution returning different IPs by client location or regional health, routing to the nearest healthy data center |
| Message queue | "A todo list for background jobs" | An intermediary durably holding messages until a separate consumer processes them, decoupling producer and consumer rates |
| CAP theorem | "Pick any 2 of 3, permanently" | A statement about behavior during a partition specifically: choose consistency or availability while partitioned; otherwise both are possible |
| Consistent hashing | "A fancy hash function" | Maps data and nodes onto a ring so adding/removing a node remaps only a small fraction of keys |
| Eventual consistency | "The data is wrong until it syncs" | Absent new writes, replicas converge within a bounded window — the data isn't wrong, it's provisionally stale |

## Further Reading

- [Amazon Builders' Library](https://aws.amazon.com/builders-library/) — first-party writeups on caching, avoiding fallback failures, and load-shedding at extreme scale.
- [Designing Data-Intensive Applications by Martin Kleppmann](https://dataintensive.net/) — the canonical deep-dive on replication, partitioning, and consistency trade-offs.
- [Google Site Reliability Engineering (free online)](https://sre.google/books/) — how large-scale teams think about monitoring, automation, and operational load.
- [Cloudflare Learning Center: What is a CDN?](https://www.cloudflare.com/learning/cdn/what-is-a-cdn/) — a clear, vendor-neutral explanation of CDN mechanics and edge caching.
- [Karger et al., "Consistent Hashing and Random Trees" (1997)](https://www.akamai.com/site/en/documents/technical-publication/consistent-hashing-and-random-trees-distributed-caching-protocols-for-relieving-hot-spots-on-the-world-wide-web.pdf) — the original paper behind the hashing scheme used in most sharding and cache routing today.
- [Bronson et al., "TAO: Facebook's Distributed Data Store for the Social Graph" (USENIX ATC 2013)](https://www.usenix.org/conference/atc13/technical-sessions/presentation/bronson) — a concrete example of caching built for graph-shaped social data.
- [NGINX Load Balancing documentation](https://docs.nginx.com/nginx/admin-guide/load-balancer/http-load-balancer/) — practical reference for load balancing algorithms and health checks.
