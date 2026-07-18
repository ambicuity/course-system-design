# A Framework For System Design Interviews

## The Problem

You're handed a one-line prompt — "design a ride-hailing dispatch service," "design a link shortener," "design a notification fan-out system" — and forty-five minutes on a clock. There's no spec, no product manager in the room, and no test suite waiting to turn red. The interviewer wants to watch you turn an underspecified business problem into a defensible architecture, out loud, while explaining every choice you make. That's a fundamentally different skill from writing code, and most candidates who are perfectly capable engineers still fail it.

The difficulty isn't technical depth — it's that the exercise is deliberately open-ended and deliberately too big to finish. A real notification system took a real team eighteen months and touched a dozen services; you have three-quarters of an hour and a whiteboard. The interviewer isn't grading whether you reproduce the real company's architecture. They're grading whether you can scope a problem you've never seen framed exactly this way, make quantitative estimates that constrain your design, propose something coherent, and then defend or revise it live when they push on a weak spot. Candidates who've memorized "the" answer for a popular prompt often do worse than candidates with less rehearsed knowledge, because memorized answers don't bend when the interviewer changes a constraint.

The other trap is that system design has no single correct answer, which makes it feel unassessable from the candidate's chair — and that uncertainty is exactly what causes people to freeze, ramble, or over-engineer. This lesson gives you a repeatable process for using the time well: how to scope, how to estimate, how to build a first architecture that earns trust quickly, and how to go deep in the one or two places that actually matter for the specific system in front of you.

## Requirements and Scope

Every design starts by pinning down what "correct" even means for this system, because the same prompt supports wildly different architectures depending on scale and guarantees.

**Functional requirements** — what the system must let users/clients do. For a concrete running example, suppose the prompt is "design a URL shortener." Reasonable functional requirements:

- A user can submit a long URL and receive a short alias (e.g., `sho.rt/8fK3xQ`).
- Visiting the short alias redirects (HTTP 301/302) to the original URL.
- A user can optionally set a custom alias and an expiration date.
- Basic analytics: click count per link, maybe referrer breakdown.

**Nonfunctional requirements** — the qualities that shape the architecture more than the features do:

- **Availability over strict consistency** for the redirect path — a stale-by-a-few-seconds redirect is fine; a redirect that's down is not.
- **Low read latency**: redirects should resolve in well under 100 ms server-side, since it sits in the critical path of a page load.
- **High read:write skew**: assume roughly 100:1 reads to writes — links are created once and clicked many times.
- **Durability**: once a short link is created, it must not silently disappear.
- **Uniqueness**: no two long URLs should collide on the same active short code (or if they can, define the policy).

Write your own numbers down before you touch a whiteboard diagram — they're what you'll defend during the deep dive, and "I assumed X because the prompt implied Y" is a stronger answer than a number with no reasoning behind it.

Scoping questions worth asking the interviewer in the first two minutes (not a checklist to recite — pick the two or three that actually change the design):

- What scale are we targeting — thousands, millions, or billions of daily active entities?
- Is this a green-field system or are we extending something that already exists?
- Which is more important if we have to trade one off: latency, consistency, or cost?
- Are we designing for a single region or globally distributed users?
- Is there an existing identity/auth system we can assume, or do we own that too?

Resist the urge to ask ten questions before drawing anything — two or three sharp ones, then start estimating. Interviewers read prolonged interrogation as stalling.

## Back-of-the-Envelope

Estimation isn't a ritual — it tells you whether you need one server or a sharded fleet, whether an in-memory cache is plausible, and whether your storage layer needs to be a KV store or can stay a single relational instance. Do it before architecture, not after.

**Worked example: traffic.** Assume the URL shortener above serves 50 million new short links created per month, with the 100:1 read:write ratio stated earlier.

- Writes per month: 50,000,000
- Writes per second (average): 50,000,000 / (30 × 24 × 3600) ≈ 50,000,000 / 2,592,000 ≈ **19 writes/sec**
- Reads per second (average): 19 × 100 ≈ **1,900 reads/sec**
- Peak traffic, assuming a 3x peak-to-average factor (typical for consumer traffic with daytime skew): peak writes ≈ 57/sec, peak reads ≈ 5,700/sec.

Nineteen writes a second is trivially small — a single database primary handles that without breaking a sweat, so your interesting design problem is the read path, not the write path.

**Worked example: storage.** Estimate a single short-link record: a 7-character code (7 bytes), an original URL (average 100 bytes), user id (8 bytes), timestamps and flags (~24 bytes), plus per-row overhead in most datastores (call it ~50 bytes for indexing structures). Round to **200 bytes/row**.

- Rows added per month: 50,000,000
- Storage added per month: 50,000,000 × 200 bytes = 10,000,000,000 bytes ≈ **10 GB/month**
- Over a 5-year retention window: 10 GB × 60 months = **600 GB**

That fits comfortably on a single modern SSD-backed instance, but it tells you the *index* (short code → URL lookup) matters more than raw volume — 600 GB of rows with a B-tree index on a 7-byte key is still a design that must keep that index resident in memory or in a fast KV store to hit your latency target.

**Worked example: cache sizing.** If click traffic follows a Zipfian distribution — a small number of links account for most clicks — a cache holding the hottest 20% of active links by request volume typically absorbs 80%+ of read traffic (a rough Pareto approximation, not a guarantee). Suppose we keep the most recently active 10 million links cached, at ~250 bytes each in a compact cache format (code + URL + metadata): 10,000,000 × 250 bytes = 2.5 GB. That's a single-node Redis-class cache, or comfortably shardable across three to five nodes with room to grow.

**Worked example: bandwidth.** At peak 5,700 redirects/sec, and assuming each redirect response (headers + tiny body) is roughly 500 bytes on the wire: 5,700 × 500 bytes ≈ 2.85 MB/sec ≈ **23 Mbps** at peak. Trivial for any modern load balancer or CDN edge — bandwidth is not your constraint here; lookup latency and cache hit rate are.

The purpose of all four calculations isn't precision — it's ruling things in and out. Nineteen writes/sec rules out needing a write-optimized distributed log. Five thousand reads/sec with a skewed access pattern rules in a cache. Storage in the hundreds of gigabytes rules out needing exotic cold-storage tiers this decade. State those conclusions out loud; that's the point of doing the math live.

## High-Level Architecture

The architecture should be the smallest design that satisfies the requirements and numbers above — not the most impressive one you can draw.

```mermaid
flowchart LR
    C["Client / browser"] --> LB["Load balancer"]
    LB --> API["Shortener API service"]
    API --> Cache["Read cache (code to URL)"]
    Cache -->|miss| DB["Primary datastore (code to URL, metadata)"]
    API --> IDGen["Code generation service"]
    API --> Queue["Async event queue"]
    Queue --> Analytics["Click analytics pipeline"]
    DB -->|replicate| Replica["Read replicas"]
```

Narrative of the data flow:

- **Write path (create a short link):** the client posts a long URL to the API. The API asks the code-generation component for a unique short code (either a base62-encoded counter, or a hash of the URL with collision handling), writes the `{code, url, metadata}` row to the primary datastore, and returns the short link. This path is low volume (≈19/sec average) so it can afford a synchronous write with a durability guarantee (fsync'd commit or quorum-acknowledged replication) before responding.
- **Read path (resolve a short link):** the client's browser hits `sho.rt/<code>`. The API checks the cache first; on a hit, it issues the redirect immediately. On a miss, it falls back to a read replica of the primary store, populates the cache, then redirects. Because reads dominate 100:1, this is the path worth optimizing — cache hit rate is the single number that determines your p99 latency.
- **Analytics path:** rather than incrementing a click counter synchronously (which would put a write on the hot read path), the API emits a lightweight "click" event onto a queue. A separate consumer aggregates these asynchronously and updates click counts in a separate store, decoupling analytics correctness from redirect latency.
- **Code generation:** kept as a distinct concern because it has its own failure modes (collision, exhaustion of the code space, coordinating uniqueness across multiple API instances) that shouldn't leak into the request-handling code.

This is deliberately a "one box per responsibility" diagram, not a name-drop of ten technologies. In the room, draw this first, narrate the two paths, and only then let the interviewer pull you into whichever box they think is interesting.

The read path is worth pinning down as a sequence, since it's the one under the tightest latency budget:

```mermaid
sequenceDiagram
    participant C as Client
    participant A as API
    participant Ca as Cache
    participant D as Replica DB
    C->>A: GET /8fK3xQ
    A->>Ca: lookup 8fK3xQ
    alt cache hit
        Ca-->>A: url
    else cache miss
        A->>D: SELECT url WHERE code = 8fK3xQ
        D-->>A: url
        A->>Ca: store 8fK3xQ, url
    end
    A-->>C: 302 redirect to url
```

## Deep Dives

### What the interviewer is actually scoring

Strip away the specific technology and the interviewer is evaluating four things: whether you can **scope** an ambiguous prompt into something tractable; whether you can **reason about trade-offs** rather than reciting a "best practice"; whether you **communicate** your thinking as you go instead of making them extract it; and whether you have **depth on demand** — can you go three levels deeper on any box you drew, or does the diagram fall apart under one follow-up question? A candidate who draws a modest, correct architecture and defends every line beats a candidate who draws an impressive architecture they can't explain.

### Common failure patterns

- **Jumping to buzzwords.** Saying "we'll use Kafka and Cassandra and a CDN" before establishing why the write volume needs a log, why the access pattern needs a wide-column store, or why the content is cacheable, signals pattern-matching rather than reasoning. Name the requirement, then the technology that satisfies it — never the reverse.
- **Silent whiteboarding.** Long stretches of drawing without narration force the interviewer to interrupt to find out what you're thinking, which reads as poor communication even when the diagram itself is fine. Narrate the "why" as you draw, not just the "what."
- **Over-engineering the first draft.** Sharding a database that would hold 600 GB on one disk, or introducing five microservices for a problem that fits in one, burns your limited time on complexity the requirements didn't ask for — and it's much harder to walk back an over-built v1 live than to extend a minimal one.
- **Under-engineering past a stated constraint.** The opposite failure: ignoring a nonfunctional requirement you yourself wrote down (e.g., proposing a single-region single-primary design right after stating "must survive a regional outage").
- **Treating the first design as final.** Some candidates get defensive when pushed on a weak spot instead of treating it as the expected next phase of the interview.

### A phased approach: Scope, Size, Sketch, Steer, Stress

Here is an original five-phase method — call it the **5S approach** — that maps cleanly onto a 45-minute session.

1. **Scope** — restate the problem in your own words, ask two or three scoping questions, and write down functional + nonfunctional requirements explicitly, including numbers where you can invent reasonable ones.
2. **Size** — do the back-of-the-envelope math: QPS, storage, cache footprint, bandwidth. Say the conclusions out loud ("that's low write volume, so the write path isn't the hard part").
3. **Sketch** — draw the smallest high-level architecture that satisfies the requirements. Narrate the write path and the read path. Explicitly invite the interviewer in: "I'd like to go deeper on [X] — is that the area you'd like to explore, or is there somewhere else?"
4. **Steer** — this is the deep-dive phase, and it's interviewer-led. Whatever they poke at — consistency model, cache invalidation, hot-key handling, failure recovery — that's where you spend the bulk of your remaining time. Resist the urge to deep-dive on the part *you* rehearsed if they're steering elsewhere.
5. **Stress** — in the last five minutes, proactively name the bottlenecks in what you built, and sketch how the design evolves under 10x or 100x scale, or under specific failure modes (node death, network partition, hot key). This shows judgment even in areas you didn't get time to draw.

```mermaid
flowchart TD
    A["Scope: requirements + questions"] --> B["Size: back-of-envelope math"]
    B --> C["Sketch: minimal architecture"]
    C --> D["Steer: interviewer-led deep dive"]
    D --> E["Stress: bottlenecks + evolution"]
```

### A 45-minute time budget

| Phase | Target time | What "done" looks like |
|---|---|---|
| Scope | 5-7 min | Written functional + nonfunctional requirements, 2-3 clarifying questions answered |
| Size | 5-6 min | QPS, storage, and cache numbers stated with the arithmetic shown |
| Sketch | 8-10 min | A labeled diagram covering write path, read path, and one supporting concern (auth, analytics, etc.) |
| Steer | 15-20 min | One or two components explored to the level of specific data structures, consistency guarantees, or failure handling |
| Stress | 5 min | Named bottlenecks, a scaling story, and at least one explicit trade-off you'd revisit with more time |

If you're at minute 20 and still sketching, that's a signal to converge, not to add more boxes.

### Communication tactics and a sample exchange

A few phrases do a lot of work in this format:

- "I'm going to assume X because the prompt doesn't specify — flag it if that's wrong." (Makes an assumption explicit instead of silently baking it in.)
- "There's a trade-off here between A and B; I'd lean toward A because [requirement], but B would be the right call if [different requirement]." (Shows you know it's a trade-off, not a fact.)
- "Let me size this before I commit to a component." (Signals estimation discipline.)
- "That's a good point — here's how I'd adjust." (Response to pushback that shows flexibility instead of defensiveness.)

> **Sample dialogue excerpt (original, illustrative):**
>
> **Interviewer:** Your cache holds the hot 10 million links. What happens when a single link gets shared on a huge platform and suddenly gets 50,000 requests per second, all against one cache key?
>
> **Candidate:** That's a hot-key problem — the cache node holding that key becomes a bottleneck even though total cluster capacity is fine. Two options: replicate that specific key across multiple cache nodes and pick one randomly on read, or put a small local in-process cache in front of the shared cache tier for the top few keys by request rate. I'd lean toward the local cache approach since it needs no coordination — each API instance independently notices a key is hot and starts serving it from process memory with a short TTL, say one second, which bounds staleness.
>
> **Interviewer:** How do you detect "hot" without extra infrastructure?
>
> **Candidate:** A simple approximate counter per instance — if a key's local request count crosses a threshold in a rolling window, promote it to the local cache. It doesn't need to be exact; false positives just mean we cache a slightly-less-hot key for a second, which is cheap.

### Dos and don'ts

- **Do** write requirements and numbers where the interviewer can see them — it anchors the rest of the conversation.
- **Do** say "I don't know, but here's how I'd find out" rather than guessing confidently on something you can't reason through.
- **Don't** silently redesign for ten minutes; think out loud even when the thought is "let me consider two options here."
- **Don't** treat every follow-up as an attack — most are genuine curiosity about whether your design holds up, not a trap.
- **Do** manage the clock yourself; ask "should I go deeper here or move to another part of the design?" rather than assuming.

## Trade-offs

Most system design deep dives resolve into a small number of recurring trade-offs. Here's one concrete comparison relevant to the URL-shortener example above — the choice of how to generate the short code itself.

| Approach | Latency | Complexity | Cost | Consistency / uniqueness guarantee | Operational burden |
|---|---|---|---|---|---|
| Auto-increment counter + base62 encode | Low (single counter read) | Low | Low | Strong — no collisions by construction | Counter becomes a single point of contention at very high write rates; needs range-partitioning to scale |
| Hash of URL (e.g., truncated SHA-256) + collision check | Medium (extra read to check collision) | Medium | Low | Probabilistic — must handle rare collisions explicitly | Simple to run, but collision-handling code path is easy to under-test |
| Pre-generated random code pool, handed out from a pool service | Low (pop from pre-shuffled pool) | Medium-high | Medium (extra service + storage for the pool) | Strong, and avoids predictable sequential codes | Extra service to keep alive; pool refill logic must not stall issuance |
| Distributed ID generator (e.g., Snowflake-style, encoding timestamp + worker id + sequence) | Low | High | Medium | Strong, globally unique without central coordination | Requires synchronized clocks/worker-id assignment; most operationally mature option at large scale |

None of these is universally "correct" — a counter is fine until you need multiple write regions without cross-region coordination, at which point a Snowflake-style generator earns its complexity. Naming the axis you're optimizing for ("I want no coordination between regions, so I'll accept slightly more complexity for a Snowflake-style id") is the actual skill being tested, more than picking the "right" row.

## Failure Modes and Pitfalls

**In production**, the failure modes that actually bite tend to be the boring ones: a hot key overwhelming a single cache shard (as in the dialogue above); a cache stampede where a popular key expires and thousands of concurrent requests all miss simultaneously and hammer the origin store at once (fixed with request coalescing or jittered TTLs); a monotonic counter becoming a write bottleneck once you shard writes across regions; and silent data loss from an async analytics pipeline that was never load-tested at the traffic level the redirect path actually produces. Retention policies are also a common blind spot — nobody designs the deletion/expiration path up front, and then storage grows unbounded for years.

**In interviews**, the parallel pitfalls are: presenting a design with an unstated single point of failure (one database primary, no replica, no failover story) and getting caught when asked "what happens when that box dies?"; proposing strong consistency everywhere without acknowledging the latency or availability cost; and — most commonly — running out of time because the sketch phase ballooned past its budget and the deep dive got rushed or skipped. A design that's 80% complete with a clearly reasoned "here's what I'd do with 10 more minutes" close beats a design that's 100% complete but arrived at with no time left to defend it.

## Real-World Systems

Public engineering write-ups are useful less as blueprints to copy and more as evidence for what trade-offs mature systems actually made under real constraints.

Bitly and similar link shorteners at scale have publicly described base62-encoded counters combined with sharded ID ranges handed out to different application hosts, precisely to avoid a single counter becoming a write bottleneck — the same trade-off named in the table above, resolved concretely.

Twitter's publicly documented Snowflake generator produces roughly time-sortable, globally unique 64-bit IDs across many machines without a central coordinator, because a single auto-increment sequence could not keep up once write throughput scaled past one primary's capacity — the "distributed ID generator" row above traces directly to this design.

CDNs like Cloudflare and Akamai operate at a scale where cache hit ratio, not origin capacity, is the dominant lever on latency and cost; their engineering blogs describe tiered caching — regional caches sitting in front of a smaller number of origin-shielding caches — explicitly to avoid the cache-stampede failure mode described above.

Netflix's publicly discussed resilience patterns — circuit breakers, bulkheads, and graceful degradation of non-critical features under load — are a real-world instance of the "stress" phase in the 5S method: naming what breaks first and designing a cheaper fallback rather than letting one overloaded dependency take the whole system down.

Redis and Memcached are frequently the concrete technology behind the generic "read cache" box in interview diagrams; operational war-stories from companies running them at scale consistently point back to hot keys and cache stampedes as the dominant headaches, not raw throughput.

## Interview Q&A

**Q: Why do a back-of-the-envelope calculation at all if the numbers are guesses?**
The order of magnitude, not the exact figure, is what matters. Nineteen writes/sec versus 1,900 reads/sec tells you to spend architectural effort on the read path — a conclusion that holds even if your traffic guess is off by 2x, and it gives the interviewer a defensible chain of reasoning to follow.

**Q: How do you decide what to deep-dive on if the interviewer doesn't steer you?**
Pick the component where a wrong choice would most damage a stated nonfunctional requirement — usually whichever piece carries the read-write skew, the consistency guarantee, or the single point of failure in your sketch. Say why you're picking it, then confirm it's where they want to go.

**Q: When should you introduce a message queue versus a direct synchronous call?**
When the producing path has a latency or availability requirement the consuming work doesn't share — a redirect must return in milliseconds, but an analytics counter can tolerate seconds of delay. A queue means a slow or temporarily-down consumer never adds risk to the critical path.

**Q: How do you handle a component that needs strong consistency inside a system built for availability?**
Isolate it — most systems don't need uniform consistency everywhere. Code *uniqueness* needs a strong guarantee, while the *redirect data* can be served from an eventually-consistent cache. Naming the one non-negotiable invariant and confining the expensive mechanism to just that invariant is usually the right move.

**Q: What's a credible answer for "how would this handle 10x the traffic"?**
Redo the arithmetic to find which resource hits its limit first, rather than answering qualitatively. If cache hit rate holds, the read path scales by adding cache/API replicas; if the write path was already borderline, that's where you'd shard or introduce a distributed ID scheme.

**Q: How do you avoid over-engineering the first architecture you draw?**
Only add a component if a specific requirement or number from Scope/Size demands it. If you can't say "this box exists because of requirement X," cut it and mention it as a future evolution instead.

**Q: What should you do if you realize mid-interview that an earlier assumption was wrong?**
Say so immediately and adjust — revising an earlier estimate out loud is a strong signal, not a weakness. Interviewers often introduce new constraints specifically to see whether you'll integrate them or defensively ignore them.

## Glossary

| Term | Common misconception | Precise definition |
|---|---|---|
| QPS | A single fixed number for a whole system | Queries per second, almost always meaning *per component and per traffic pattern* — a system has a read QPS and write QPS that can differ by orders of magnitude |
| Back-of-the-envelope estimation | An exercise in getting the exact right number | A quick, order-of-magnitude calculation used to rule design options in or out, not to forecast precisely |
| Hot key | Only a database problem | Any single addressable unit of work (a cache key, a database row, a partition) receiving disproportionate traffic relative to its peers, regardless of which layer holds it |
| Cache stampede | Just "cache eviction" | The specific failure where many concurrent requests miss the same expired cache entry simultaneously and all fall through to the origin at once |
| Sharding | The same thing as replication | Splitting a dataset across multiple nodes by key so each node holds a distinct subset of data, as opposed to replication, which copies the *same* data across nodes |
| Eventual consistency | Means "the data is often wrong" | A guarantee that all replicas will converge to the same value given no new writes, with no fixed bound on how long convergence takes unless one is separately specified |
| Idempotency | A property only relevant to payments | The property that performing the same operation more than once produces the same effect as performing it once — essential for safe retries anywhere a client can't tell if a request landed |
| Fan-out | Specific to notification systems | Any pattern where one write or event triggers processing across many downstream consumers, readers, or shards |
| Bottleneck | Whatever component "feels slow" | The single resource (CPU, a lock, a network link, a single-writer store) whose capacity limit is reached first as load increases, thereby capping the whole system's throughput regardless of headroom elsewhere |
| Back-pressure | Just "the system is slow" | An explicit mechanism by which a downstream component signals an upstream one to slow down or reject work, rather than silently queuing until memory or latency blows up |

## Further Reading

- [Designing Data-Intensive Applications, by Martin Kleppmann — companion resources](https://dataintensive.net/) — the canonical reference for the consistency, replication, and partitioning trade-offs referenced throughout this lesson.
- [Twitter Engineering: Announcing Snowflake](https://blog.twitter.com/engineering/en_us/a/2010/announcing-snowflake) — the original public writeup of a distributed, coordination-free unique ID generator, directly relevant to the code-generation trade-off table.
- [Google SRE Book: Addressing Cascading Failures](https://sre.google/sre-book/addressing-cascading-failures/) — the standard public reference on hot spots, retries, and load-shedding behavior under overload.
- [AWS Builders' Library: Timeouts, retries, and backoff with jitter](https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/) — a concrete, implementation-level treatment of the retry and back-pressure concepts in the glossary.
- [Cloudflare Blog: How we built a rate limiter at the edge](https://blog.cloudflare.com/counting-things-a-lot-of-different-things/) — a real production discussion of hot-key and high-cardinality counting problems similar to the click-analytics path in this lesson's architecture.
- [Amazon Dynamo paper (2007)](https://www.allthingsdistributed.com/files/amazon-dynamo-sosp2007.pdf) — the foundational public paper on eventually-consistent, partition-tolerant key-value storage design trade-offs.
- [Martin Fowler: CircuitBreaker](https://martinfowler.com/bliki/CircuitBreaker.html) — a concise explanation of the resilience pattern referenced in the Netflix example above.
