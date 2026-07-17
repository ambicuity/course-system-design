# Defining Nonfunctional Requirements

> You cannot design a system until you can say, in numbers, what 'good' means.

**Type:** Learn
**Prerequisites:** Trade-Offs in Data Systems Architecture
**Time:** ~35 min

---

## Source

This lesson is an original explanation of the ideas covered in **Chapter 2** of *[Designing Data-Intensive Applications](https://dataintensive.net/) (2nd ed.)* by Martin Kleppmann (O'Reilly, 2020). No text from the book is reproduced here — the prose, examples, and diagrams below are an independent teaching adaptation written for this course. For the definitive, in-depth treatment, read the chapter itself.

---

## The Problem

You are about to design a system, and a reviewer asks the only question that matters: "fast enough for what, reliable enough for whom, and how do you know?" If your answer is "it feels snappy" or "it works on my laptop," the conversation is already over — not because you're wrong, but because there is nothing in your answer that can be measured, tested, or violated. Every architecture decision you are about to make — how many replicas to run, whether to cache, whether to shard, whether to accept eventual consistency — is a trade against some quality attribute. If you never wrote the quality attribute down as a number, you have no way to tell whether the trade was worth it, and neither does anyone reviewing your design.

The cost of skipping this step shows up later, and it shows up expensive. A team ships a feed that is "fast" in staging with ten test users and falls over in production because nobody defined what "fast" meant under the load of a hundred thousand concurrent readers, or at the ninety-ninth percentile instead of the average. Another team promises "high availability" without ever writing down whether that means 99.9% or 99.999% — a difference of roughly *8 hours* versus *5 minutes* of allowed downtime per year — and discovers the gap during an incident review, which is the worst possible time to discover it. Vague adjectives don't just make conversations fuzzy; they make architecture decisions unfalsifiable, which means bad decisions survive design review because nobody could point at the number that proved them wrong.

This lesson gives you the vocabulary and the quantitative habits to turn "fast," "reliable," and "scalable" into numbers you can put in a design doc, defend in a review, and page someone about at 3 a.m. when they're violated. You'll walk through a single running example — the home timeline of a social network — to see how these numbers actually drive architecture, not just describe it after the fact.

---

## The Concept

### Case study: social-network home timelines

Start with a deceptively simple feature: when a user opens the app, show the posts of everyone they follow, newest first. This is the perfect vehicle for talking about nonfunctional requirements because the "obvious" implementation is a straightforward relational query, and that query is exactly the thing that stops working once you write down real numbers for scale.

The naive approach is to compute the timeline at read time: when a user asks for their feed, query the posts table for everyone they follow, merge by timestamp, and return the page. This is usually called **fan-out on read**, because the work of gathering all the relevant posts happens when the reader shows up, and it fans out across every followed account at that moment. It has an appealing property: writing a post is cheap — one row insert, done. But look at what happens to the read path. A user who follows 500 accounts triggers a query that has to touch up to 500 authors' recent posts, sort them, and paginate — on every single feed refresh, for every one of your active users, all day. Reads are usually far more frequent than writes on a timeline product (people check their feed dozens of times for every one post they publish), so you have just put your most expensive computation on your hottest path.

The alternative flips the work to write time: when someone publishes a post, immediately push a copy of it into the precomputed timeline of every one of their followers. This is **fan-out on write**. Reading a feed now means "fetch my precomputed timeline," a cheap key-value lookup — no fan-out, no joins, no per-request scatter-gather. The cost moved from read time to write time, and because writes are rarer than reads for this workload, the total system does less work overall. But the cost didn't disappear; it changed shape. Publishing one post from an account with ten million followers now means ten million writes to precomputed timelines, and it means every one of those writes has to happen before you can honestly say the post is "live" for its audience.

That is precisely where the naive fan-out-on-write design breaks: celebrity accounts. A post from a global celebrity might have to fan out to tens of millions of follower timelines; a burst of a few such posts within seconds can create a write storm that delays delivery for everyone, including followers of ordinary accounts sharing the same queue. The fix is a **hybrid** design: most accounts use fan-out on write, since their follower counts keep the write amplification cheap. Accounts above some follower-count threshold — the "celebrities" — are excluded from write-time fan-out; their posts are instead fetched at read time and merged into the follower's feed alongside the precomputed timeline. Every follower does a small amount of extra read-time work, but no single celebrity post ever triggers a catastrophic write storm.

```mermaid
flowchart TD
    A["New post published"] --> B{"Author follower count above threshold"}
    B -->|"No, ordinary account"| C["Fan out on write"]
    C --> D["Push post into every follower precomputed timeline"]
    B -->|"Yes, celebrity account"| E["Skip write fan-out"]
    E --> F["Mark post for read-time merge"]
    G["Follower opens their feed"] --> H["Load precomputed timeline"]
    H --> I["Merge in posts from followed celebrity accounts"]
    I --> J["Return merged, sorted feed"]
    D -.-> H
```

This single design decision cannot be made correctly without nonfunctional numbers in hand. "How many followers count as a celebrity?" is really the question "at what follower count does write-time fan-out cost exceed our latency and throughput budget for the fan-out workers?" You cannot answer that without having already fixed a **throughput** target for the fan-out pipeline and a **latency** target for "how long after publishing is a post allowed to take before it must appear in followers' feeds." The architecture is downstream of the numbers, not the other way around.

| Approach | Read cost | Write cost | Best for |
|---|---|---|---|
| Fan-out on read | High — scatter-gather across all followed accounts, every request | Low — one row insert | Small follower graphs, infrequent reads |
| Fan-out on write | Low — single lookup of precomputed timeline | High — proportional to follower count | Typical accounts, read-heavy workloads |
| Hybrid | Low for most accounts, slightly higher for celebrity-followers | Bounded — celebrities excluded from write fan-out | Real-world social graphs with power-law follower distributions |

### Describing performance: throughput, response time, and the percentiles that matter

"Performance" is not one number; it is at least three different measurements that trade against each other, and confusing them is one of the most common ways design reviews go wrong.

**Throughput** is the rate at which the system gets work done — requests per second, posts fanned out per second, megabytes written per second. It's the number you use to size capacity: if the fan-out pipeline must sustain 50,000 timeline writes per second at peak, that number tells you how many workers, how much queue capacity, and how much database write bandwidth you need.

Response time is what the client experiences end to end: the time from sending a request to receiving the full response, including network transit, queueing, and any retries. Latency, strictly, is the time a request spends *waiting* to be handled — sitting in a queue, blocked behind a lock, waiting on a network hop — before the actual work starts. In casual engineering conversation people use "latency" to mean "response time" almost universally, and this course will mostly follow that convention, but the distinction matters when you're debugging: a system with low service latency but a long queue has a completely different problem than one where the queue is empty but each request is inherently slow to process.

The single biggest mistake in describing performance is reporting only the average. Averages hide the shape of the distribution, and the shape is where the pain lives. Instead, performance should be reported as **percentiles**: the p50 (median — half of all requests are faster than this), the p95 (95% of requests are faster than this; 1 in 20 is slower), and **Tail Latency (p99 / p999)** — the 99th or 99.9th percentile, describing the slowest 1% or 0.1% of requests. Tail percentiles matter disproportionately because in any system that fans a single user action out to multiple backend calls — exactly like the celebrity-merge step in the timeline example — the user's *overall* experience is gated by the *slowest* of those parallel calls, not the average of them. This effect has a name: **tail latency amplification**. The more backend calls a single user request depends on, the more likely at least one of them lands in the slow tail, and the worse the user's *effective* p50 becomes even if every individual backend service has a perfectly reasonable p99.

**Worked example — tail latency amplification.** Suppose one backend shard has a p99 latency of 200ms, meaning 1% of calls to it are slower than that. A single home-timeline read that merges data from 50 independent shards (fanning out to check for celebrity posts across shard boundaries, say) will be "slow" if *any one* of those 50 calls is slow. Assuming independence, the probability that a given call is fast (under 200ms) is 0.99, so the probability that *all 50* calls are fast is 0.99⁵⁰ ≈ 0.605. That means roughly 39.5% of these merged, fanned-out requests will experience at least one slow shard — turning a "1-in-100" tail event at the shard level into something closer to a "2-in-5" event at the level the user actually feels. This is why systems with many internal fan-out hops report drastically worse end-to-end percentiles than any single component's percentile would suggest, and why reducing the number of dependencies per request is itself a performance optimization.

A related failure mode is **head-of-line blocking**: when requests are processed from a shared queue or connection in strict order, one slow request stalls every request queued behind it, even though those later requests would have been fast on their own. This is why a single overloaded shard, or a single slow database connection reused for many queries, can drag down response times for traffic that has nothing to do with the slow query — the queue doesn't know the difference, it just waits its turn.

```mermaid
sequenceDiagram
    participant C as "Client"
    participant G as "Gateway"
    participant S1 as "Shard 1 fast"
    participant S2 as "Shard 2 slow"
    participant S3 as "Shard 3 fast"
    C->>G: "Request home timeline"
    G->>S1: "Fetch partition 1"
    G->>S2: "Fetch partition 2"
    G->>S3: "Fetch partition 3"
    S1-->>G: "Response in 20ms"
    S3-->>G: "Response in 25ms"
    S2-->>G: "Response in 800ms, tail latency"
    G-->>C: "Merged response at 800ms"
    Note over G,C: "Overall latency is gated by the slowest shard, not the average"
```

Once you can measure percentiles, you need a way to turn them into an organizational commitment. An **SLO / SLA** pair is exactly that: a Service-Level Objective is the internal engineering target you design and alert against — for example, "p99 response time under 300ms, measured over a rolling 5-minute window" — while a Service-Level Agreement is the external, often contractual, promise made to customers, usually set looser than the internal SLO so you have margin to detect and fix problems before you breach the customer-facing promise. The gap between the two is your error budget: room to be wrong internally before you're wrong externally.

One discipline matters as much as the definitions themselves: measuring at the client. Server-side metrics measure how fast your service thought it was; they miss network latency, client-side queuing, DNS lookups, TLS handshakes, and retries — all of which the user actually experiences. A percentile computed purely from server logs will systematically look better than what real users feel, especially over mobile networks or long distances. If your SLO is defined against server-side timers only, you can hit 100% of your internal target while your users are furious — a well-known way for an SLO to become a lie the dashboard tells you.

**Worked example — a latency budget.** Say your product target is "checkout completes in under 400ms at p95, end to end, as measured from the client." Break that budget down across the hops a checkout request actually takes: 40ms round-trip network to the edge, 10ms TLS overhead on a cold connection, 60ms in the API gateway and auth check, 150ms in the payment service call (itself depending on a third party), 80ms writing the order record with a durability guarantee, and 60ms of margin for serialization and retries. Summed, that's 400ms exactly — zero slack. The moment any one component's p95 grows (say the payment provider's p95 creeps from 150ms to 200ms during their own peak load), your end-to-end p95 blows the budget, and you have to either renegotiate the budget, parallelize steps that were sequential, or set a tighter internal SLO on that one dependency to leave yourself margin. Writing the budget out as a table like this — rather than one aggregate number — is what lets you find where 50ms actually has to be found when a dependency regresses.

| Term | What it measures |
|---|---|
| **Throughput** | Work completed per unit time (usually at saturation, to size capacity) |
| Response time | Total client-observed time for a request, including queueing and network |
| Latency | Time a request spends waiting before being serviced |
| p50 | Median: half of requests are faster |
| p95 | 95% of requests are faster; 1 in 20 slower |
| **Tail Latency (p99 / p999)** | The slowest 1% or 0.1% of requests — what dominates fanned-out and multi-hop requests |

### Reliability: faults, failures, and engineering for both

Reliability requires a distinction that is easy to state and easy to forget under pressure: a **fault** is one component deviating from its expected behavior — a disk that returns a read error, a node that loses network connectivity for ten seconds, a process that leaks memory and restarts. A **failure** is the system, as a whole, no longer providing the service it promised to its users. The entire discipline of building reliable systems is the practice of designing so that faults — which are inevitable — do not cascade into failures. A single disk failing in a properly replicated storage cluster is a fault your on-call engineer might not even be paged for; the same disk failing in a system with no redundancy is an outage.

Faults come from three broad sources, and each demands a different defense:

**Hardware faults** are the most predictable category: disks fail at a roughly known annual rate, RAM develops errors, network switches drop packets, power supplies die. Because the failure rate of any individual piece of hardware is fairly well understood statistically, the standard defense is redundancy — RAID for disks, replicated data across independent machines, redundant power and network paths, and error-correcting memory. None of this eliminates faults; it makes any single fault survivable by ensuring no single piece of hardware is a single point of failure for the service as a whole.

**Software bugs** are qualitatively different: they are systematic, not random, so redundancy alone doesn't help — a bug in your application logic exists identically on every replica running that code. A bug that returns wrong results, corrupts data, leaks a resource, or crashes on a specific edge case will do so on every instance at once, the moment the trigger condition occurs — the opposite of the independent failure redundancy defends against. The defense looks different here: careful testing, gradual rollouts and canaries, fast anomaly detection, circuit breakers that isolate a misbehaving dependency, and the ability to roll back quickly.

**Human error** is, by a wide margin, the leading cause of major outages in practice — a misconfigured load balancer, a mistyped migration, a manual step run against production instead of staging. Since humans aren't going away, the defense is process and tooling that make the correct action the easy one: staged rollouts instead of global changes, sandboxes that mirror production closely, rehearsed rollback procedures, and telemetry that turns "something feels wrong" into "here is exactly what changed and when."

A discipline tying all three together is **chaos engineering**: deliberately injecting faults into a running system — killing an instance, adding artificial latency, cutting off a dependency — to verify your redundancy and failover actually work, rather than assuming they do because the design doc says so. If you've never watched your system survive a fault on purpose, you don't actually know it will survive one by accident.

```mermaid
flowchart LR
    A["Hardware fault: disk dies"] --> B["Redundancy absorbs it"]
    B --> C["No failure, service continues"]
    D["Software bug ships"] --> E["Canary and gradual rollout catch it"]
    E --> F["Rollback before full exposure"]
    F --> C
    G["Human makes a config mistake"] --> H["Staged process and rehearsed rollback catch it"]
    H --> C
    I["Chaos engineering injects faults deliberately"] --> B
    I --> E
    I --> H
```

### Scalability: load parameters, scale-up, scale-out, elasticity

Scalability is not a property a system either has or lacks; it's a question of whether the system can keep meeting its performance and reliability targets as a specific, named dimension of load grows. That named dimension is the **load parameter** — requests per second, number of concurrent connections, ratio of reads to writes, size of the social graph, or, in the timeline example, the distribution of follower counts across accounts. Choosing the right load parameter is itself an engineering judgment: for the timeline system, "total number of users" is a weak load parameter, because a million users each with 20 followers barely stresses the fan-out pipeline, while "maximum follower count of any single account" is a strong one, because that number alone can create a write storm regardless of how many total users exist.

Once you know your load parameter, you have two structurally different ways to grow capacity. **Scale-up** (vertical scaling) means buying a bigger machine — more cores, more RAM, faster disks — to handle more load on the same node. **Scale-out** (horizontal scaling) means adding more machines and spreading the load across them. Scale-up is operationally simple — no coordination, no partitioning, no cross-node consistency questions — but it has a hard ceiling and a single point of failure: one very expensive machine going down is a very expensive outage. Scale-out has no theoretical ceiling and improves fault isolation, since losing one of a thousand nodes barely dents capacity, but it introduces the full complexity budget of distributed systems: partitioning, replication, and coordination.

| Dimension | Scale-up | Scale-out |
|---|---|---|
| Operational complexity | Low — single machine, no coordination | Higher — partitioning, replication, coordination logic |
| Ceiling | Hard limit at largest available machine | No hard ceiling |
| Fault blast radius | One machine down is total outage | One node down is a small capacity dip |
| Cost curve | Rises steeply near the top of the hardware tier | Roughly linear, more predictable |
| Good fit for | Simpler systems, tight consistency needs | Systems needing to exceed single-machine limits |

**Elasticity** is the ability to add and remove capacity automatically in response to real-time load, without a human manually provisioning machines. It's valuable when load is bursty and unpredictable, like a flash sale or a viral post; it's far less valuable, and sometimes actively harmful, when load is steady, because the machinery of constant scale-in/scale-out adds operational risk for a benefit you weren't going to see anyway.

**Worked example — sizing the fan-out load parameter.** Take an account with 2 million followers publishing a post under the hybrid design's threshold check. If the fan-out worker pool sustains a **throughput** of 100,000 timeline writes per second in aggregate, fanning this single post out to all 2 million followers takes 2,000,000 / 100,000 = 20 seconds of dedicated throughput if it ran alone. Now suppose your product NFR is "a post must be visible to 95% of followers within 5 seconds." Twenty seconds of pure fan-out work blows that target by a factor of four — which is exactly the load-parameter signal that tells you this account needs to be handled by the celebrity read-time-merge path instead of write-time fan-out, and it tells you precisely at what follower count (in this pool, roughly 100,000 writes/sec × 5 seconds = 500,000 followers) the crossover should sit.

### Maintainability: operability, simplicity, and evolvability

Everything above concerns how a system behaves toward its users. Maintainability concerns how a system behaves toward the engineers who have to keep it alive — and it deserves equal weight, because most of a system's total lifetime cost is incurred after the first version ships, not during its initial build.

**Operability** is how easy the system is to run day to day: how quickly an on-call engineer can find out what's wrong, how much manual intervention routine operation demands, and how good the observability — logs, metrics, traces, alerts — is at turning a vague symptom into an actionable diagnosis. A system with excellent uptime but terrible operability still burns out its operators, because nobody can quickly answer "which of our forty services is actually misbehaving right now."

Simplicity, achieved through good abstraction, determines how quickly a new engineer can build a correct mental model of the system, and how many unintended interactions exist between parts that were supposed to be independent. This isn't the same as "few lines of code" — a system can be short and tangled, or long and clean, if the extra length comes from cleanly separating concerns a shorter version would have conflated. The fan-out-versus-hybrid design is itself a simplicity trade: the celebrity-threshold branch adds a little complexity on paper but removes a much larger one — unbounded write storms — from the common path.

**Evolvability** is how cheaply the system can absorb requirements nobody anticipated at design time — a new load parameter, a new consistency requirement, a read pattern the original schema didn't contemplate. Rigid, tightly coupled internals make every new requirement expensive regardless of its size, because the change threads through assumptions baked in everywhere; clean seams between components let most new requirements touch one seam and leave the rest of the system undisturbed.

The throughline across all four qualities — performance, reliability, scalability, maintainability — is that none of them is free, and none of them can be assessed by adjective. Every one of the case study's design decisions, from choosing fan-out on write to setting the celebrity threshold to picking which faults get redundancy versus rollback versus rehearsed process, was actually a decision about a number: a **Nonfunctional Requirement (NFR)** written down before the architecture, not inferred from it after an incident. The rest of this course assumes you can do this — state the NFR, defend the number, and let the architecture follow from it.

---

## Key Terms

| Term | What people say | What it actually means |
|------|----------------|----------------------|
| **Nonfunctional Requirement (NFR)** | Soft requirements | A quality attribute the system must satisfy — latency, availability, durability, throughput — as opposed to functional features. |
| **Tail Latency (p99 / p999)** | Average is enough | The latency experienced by the slowest 1% (or 0.1%) of requests; what most users actually feel and what headlines the worst-case experience. |
| **Throughput** | Bandwidth | The rate at which the system completes work — requests/sec, MB/sec, writes/sec — usually measured at saturation to size the design. |
| **SLO / SLA** | Marketing numbers | Service-Level Objective (internal target) and Service-Level Agreement (contract with consequences) — the formal way NFRs become promises. |
| **Backpressure** | Block requests | A flow-control pattern where a slow consumer signals producers to slow down, preventing cascading failure. |

---

## Exercises

**Easy:** For a URL shortener, write down latency, availability, and durability targets as a one-line NFR table. Justify each number with a one-sentence reasoning.

**Medium:** Take a design problem from Phase 15–19 (e.g. YouTube) and replace its single 'fast' NFR with a five-axis NFR (latency p50/p99, availability, durability, throughput, consistency). Note which design decisions change.

**Hard:** Your team is told the system must hit p99 < 50ms globally. Identify two design changes that push p99 in the right direction and two that *make it worse* (even if they help average latency).

---

## Further Reading

- [Designing Data-Intensive Applications (2nd ed.) — Martin Kleppmann, O'Reilly 2020](https://dataintensive.net/) — the source of this chapter. Read the entire book; it is the single best foundation for any data-systems work.
- The companion lessons in this phase cover the same ground from a systems-design perspective; work through them in order (Ch 1 → Ch 14) for the most coherent build-up.
- Phase 4 lessons (Databases & Storage) and Phase 6 (Scalability) put this theory into production-tooling context.
