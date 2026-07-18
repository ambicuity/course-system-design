# Back-of-the-Envelope Estimation

## The Problem

Somewhere in the first ten minutes of a system design conversation, someone will ask how big the thing you're proposing actually needs to be — not "is it scalable" in the abstract, but how many requests per second hit the write path at 8pm on a Friday, how many terabytes accumulate in a year, how much bandwidth the load balancer needs during a launch spike. Without rough numbers on the spot, every architectural choice afterward is a guess dressed up as an opinion. A single-region Postgres instance and a globally sharded key-value store are both "correct" answers to a request with no numbers attached — the numbers are what make one of them wrong.

The reason this is hard is you're producing a defensible number from almost nothing: a one-line product description, maybe a rough user count, and your own judgment about human behavior. There's no dataset to query — you decide how often an average person checks a feed, how skewed traffic is between an idle Tuesday and a viral Saturday, all in your head, out loud, while someone watches you write on a whiteboard. Get the assumptions wrong by 10x and you size a cluster wrong by 10x; get the units wrong (bits vs. bytes) and you're off by another 8x on top.

What makes this transferable, not interview theater, is that the same arithmetic shows up before every capacity-planning meeting, every "one shard or four" decision, and every postmortem asking "did we know this was coming." Estimation isn't a warm-up before the real design work — it's the constraint that tells you which parts of that work matter.

## Requirements and Scope

Before any arithmetic, pin down what you're building and for whom. Our running example: **Concourse**, a fictional platform handling ticket gate check-in and seat-side food ordering for a chain of sports arenas.

**Functional requirements**

- A ticket holder scans a QR code at a gate turnstile and is checked in.
- A ticket holder browses a venue's concession menu from their seat and places an order.
- Kitchen staff see incoming orders on a queue display and mark them fulfilled.
- The ticket holder gets a push notification when the order is ready for pickup or delivery.

**Nonfunctional requirements (our own assumed numbers)**

- The network serves **40 arenas**, averaging **40,000** seats each.
- On a busy Saturday, all 40 arenas host events simultaneously — peak concurrency of **1.6 million** attendees.
- Gate check-in must respond in under **300ms at p99** (no backed-up turnstile lines).
- Order placement must respond in under **500ms at p99**.
- Target availability is **99.95%** — a brief Tuesday-matinee outage is a non-event, a sold-out Saturday outage is a real incident.
- Order and check-in data must be retained for **5 years** for reconciliation and fraud investigation.

**Scoping questions worth asking out loud**

- Is payment processing in scope, or does this hand off to an external processor and store a reference?
- Do gate scanners need to work offline when a venue's network blips?
- Is menu content (photos, prices) served here or by a separate CDN layer?
- Do we need real-time inventory sync with kitchen POS, or is inventory eventually consistent?
- Is this single-region, or do some venues need data residency guarantees?

Asking these first keeps your numbers honest — if payments are out of scope, you don't need to size a ledger service, and that changes the whole shape of the estimate.

## Back-of-the-Envelope

Let's turn the assumptions above into numbers you could defend on a whiteboard.

**Step 1 — Check-in QPS.**
Peak attendance across all 40 arenas: 1.6 million people, arriving over a roughly 90-minute gate window.

```
90 minutes = 5,400 seconds
average check-in QPS = 1,600,000 / 5,400 ≈ 296 QPS
```

The last 10 minutes before first pitch are the worst of it. Assuming a 3x burst factor over the average:

```
peak check-in QPS ≈ 296 × 3 ≈ 890 QPS
```

**Step 2 — Order QPS.**
Assume 35% of attendees place at least one order during a 2.5-hour event, averaging 1.4 orders per ordering user.

```
ordering users = 1,600,000 × 0.35 = 560,000
total orders   = 560,000 × 1.4  = 784,000 orders
```

Orders cluster around halftime. Say 40% land in a 20-minute halftime window across the network:

```
halftime orders = 784,000 × 0.40 = 313,600
halftime window = 20 min = 1,200 s
average halftime QPS = 313,600 / 1,200 ≈ 261 QPS
```

The first five minutes take the brunt of it — call it 50% of the halftime volume:

```
peak order QPS = (313,600 × 0.50) / 300 s ≈ 523 QPS
```

**Worked example: sizing the order-write path.**
The write side of Concourse needs roughly 523 QPS peak on ordering and 890 QPS peak on check-in — call it **~1,400 QPS combined peak**, with headroom to 2–3x that (≈3,000–4,000 QPS) so a worse-than-modeled Saturday doesn't page anyone.

**Step 3 — Storage.**
An order record (id, seat, items, timestamps, price, status) runs about 1KB with index overhead. A check-in record is more compact — call it 200 bytes.

```
orders per peak Saturday    = 784,000 × 1 KB   ≈ 784 MB
check-ins per peak Saturday = 1,600,000 × 200 B ≈ 320 MB
```

Across 40 arenas' overlapping seasons, assume ~150 peak-Saturday-sized event days per year:

```
orders/year    ≈ 784 MB × 150  ≈ 117.6 GB
check-ins/year ≈ 320 MB × 150  ≈ 48 GB
raw/year       ≈ 165.6 GB
```

Over 5 years' retention, that's ~**828 GB** of raw data. Add 3x replication and ~1.3x for indexes and backups:

```
828 GB × 3 × 1.3 ≈ 3.2 TB
```

That's trivially small for modern storage — the finding here isn't the size, it's that it's small, which tells you not to over-engineer this piece.

**Step 4 — Bandwidth.**
Order submissions are small JSON payloads — 2KB request, 2KB response.

```
peak inbound  = 523 QPS × 2 KB ≈ 1.05 MB/s ≈ 8.4 Mbps
peak outbound ≈ 8.4 Mbps
```

Menu images are excluded — served from a CDN, not the core ordering service — exactly the scoping decision that keeps a bandwidth estimate from ballooning.

**Step 5 — Memory / cache.**
Each of the 40 venues has a menu dataset (names, prices, availability — not images) of roughly 5MB.

```
total hot menu data = 40 × 5 MB = 200 MB
```

That fits comfortably in a small Redis cluster — the read side isn't the bottleneck here, the write bursts at check-in and halftime are.

## High-Level Architecture

A one-line summary before the diagram: mobile clients hit an API gateway that fans out to a check-in service and an ordering service, each backed by its own storage and cache, with an async queue decoupling order placement from kitchen fulfillment.

```mermaid
flowchart LR
    A["Mobile app"] --> B["API gateway"]
    B --> C["Check-in service"]
    B --> D["Ordering service"]
    B --> I["Menu cache (Redis)"]
    C --> E["Ticket DB (sharded Postgres)"]
    D --> F["Order queue (Kafka)"]
    D --> H["Order DB (Cassandra)"]
    F --> G["Kitchen display service"]
    G --> J["Push notification service"]
    J --> A
```

The check-in service is deliberately simple and synchronous: a scan either finds a valid, unused ticket in the sharded ticket store or it doesn't, and the turnstile needs an answer inside its 300ms budget. The ordering service, by contrast, accepts a write, publishes it to a queue, and returns immediately — the kitchen display service consumes at its own pace, which keeps a halftime burst from becoming an outage. The menu cache sits in front of both services because menu reads outnumber every other read by a wide margin. None of this was chosen first — it falls out of the numbers computed above, which is the whole point of the estimate.

A trace through the check-in path shows where that 300ms budget goes:

```mermaid
sequenceDiagram
    participant App as Mobile app
    participant GW as API gateway
    participant Svc as Check-in service
    participant Cache as Redis cache
    participant DB as Ticket DB
    App->>GW: Scan QR code
    GW->>Svc: Validate ticket
    Svc->>Cache: Lookup ticket status
    Cache-->>Svc: Cache miss
    Svc->>DB: Read ticket record
    DB-->>Svc: Ticket valid
    Svc->>Cache: Write-through cache
    Svc-->>GW: Check-in confirmed
    GW-->>App: Green checkmark
```

On a cache hit this finishes in low single-digit milliseconds; the cache-miss path shown here still comfortably clears 300ms — the memory-vs-disk gap covered in the deep dive below.

## Deep Dives

### Why estimation matters in design discussions

Estimation is a forcing function. Without it, a design conversation drifts into abstract trade-offs — "eventual vs. strong consistency," "SQL vs. NoSQL" — argued as matters of taste. With rough numbers on the table, most of those debates resolve themselves. A system doing 50 QPS with 10GB of data doesn't need a sharded, eventually-consistent store; a single well-tuned relational database with a read replica wins on every axis that matters, including "how many 2am pages does this generate." A system doing 500,000 writes/second with petabytes of data can't be served by that same database, no matter how well-tuned. The numbers don't settle every argument, but they eliminate the ones that were never real arguments — they were vibes. Estimation also forces assumptions into the open before they calcify: a cheap correction on a whiteboard beats an expensive one after storage is already provisioned.

### Powers of two, data-size intuition, and latency orders of magnitude

Two failure modes account for most estimation errors: sloppy unit conversion, and no felt sense for how slow "slow" actually is. A kibibyte (KiB) is 1,024 bytes; "kilobyte" (KB) is colloquially used for the same thing though the SI definition is 1,000 bytes, and the gap compounds as you go up. What matters isn't the pedantically correct definition — it's *labeling your units and staying consistent within one calculation* so a reviewer can follow without re-deriving it. Also keep bits and bytes straight: throughput is quoted in bits/sec, storage and payloads in bytes — forgetting the ÷8 is the single most common silent 8x error in a live estimate.

On latency, you want a felt sense for how these compare, because it tells you where your budget actually goes:

| Operation | Order of magnitude | Why it matters |
|---|---|---|
| L1/L2 cache reference | ~1 ns | Why in-process caches beat everything |
| Main memory (RAM) access | ~100 ns | "Free" for capacity-planning purposes |
| SSD random read | ~10–100 μs | ~100-1,000x slower than RAM |
| 1MB sequential SSD read | ~1 ms | Batching beats random access |
| Spinning disk seek | ~5–10 ms | 100x slower than SSD; still used for cold archival tiers |
| Round trip, same datacenter | ~0.5 ms | The "free" hop for cache/DB calls |
| Round trip, same continent | ~30–60 ms | Cost of a cross-region synchronous call |
| Round trip, cross-continent | ~150–250 ms | Why globally-replicated writes are hard |

The value here isn't the exact numbers, it's the *ratios*: a cross-region round trip costs about 300 sequential SSD reads. A synchronous cross-region call inside a 300ms budget spends most of it on one hop, before any real work happens.

### Availability nines and the downtime budget

"Four nines" (99.99%) sounds like a small step up from "three nines" (99.9%), but the downtime budgets are not close:

| Availability | Downtime per year | Downtime per month | Downtime per day |
|---|---|---|---|
| 99% (two nines) | ~3.65 days | ~7.3 hours | ~14.4 minutes |
| 99.9% (three nines) | ~8.76 hours | ~43.8 minutes | ~86.4 seconds |
| 99.95% | ~4.38 hours | ~21.9 minutes | ~43.2 seconds |
| 99.99% (four nines) | ~52.6 minutes | ~4.38 minutes | ~8.64 seconds |
| 99.999% (five nines) | ~5.26 minutes | ~26.3 seconds | ~0.86 seconds |

**Worked example: does Concourse's 99.95% target make sense?**
At 99.95%, the annual downtime budget is about 4.38 hours. Concourse's traffic is extremely spiky — most of the year is quiet weekday concession stands, with risk concentrated in ~150 peak event-days. A single 20-minute outage during a sold-out halftime rush burns 7.7% of the *entire annual* budget on one incident. That's what a blended annual percentage hides: peak-window availability matters far more than the year-round average, so the real SLA conversation should target a stricter number — say 99.99% — specifically for the 40-odd hours per year that count.

Each additional nine costs roughly an order of magnitude more effort — multi-AZ becomes multi-region, manual failover becomes automated quorum-based failover. Ask what a target costs to reach, not just what it sounds like on a slide.

### A repeatable method for QPS, storage, bandwidth, and memory

Estimation stops feeling like guessing once you run it through the same sequence every time:

```mermaid
flowchart TD
    A["Define scope & assumptions"] --> B["Estimate user base (MAU/DAU)"]
    B --> C["Derive average QPS"]
    C --> D["Apply a peak factor"]
    D --> E["Estimate storage per record"]
    E --> F["Project storage over the retention window"]
    F --> G["Estimate bandwidth: QPS x payload size"]
    G --> H["Estimate memory for the hot working set"]
    H --> I["Sanity-check against known reference systems"]
```

Notes on steps people habitually skip:

- **Peak factor isn't one number.** Diurnal swings might be 2-3x; a launch or halftime rush can be 5-10x on top.
- **Storage per record needs metadata, not just payload.** Timestamps, keys, and index overhead routinely double a row's "obvious" size.
- **Bandwidth is bidirectional and asymmetric.** Estimate upload and download separately — they're rarely equal.
- **Sanity-check is not optional.** If your math implies 50 petabytes of RAM, find the error before presenting the number.

The QPS derivation, formalized — the piece people most often get backwards:

```
average_qps = (daily_active_users * actions_per_user_per_day) / seconds_per_day
peak_qps    = average_qps * peak_factor
```

### Two fully worked estimates, plus rounding tactics and common mistakes

**Worked example: Fernweg, a photo-sharing app.**
Assume 80 million monthly active users, 35% active on a given day.

```
DAU = 80,000,000 × 0.35 = 28,000,000
uploads/day = 28,000,000 × 0.4 photos/DAU = 11,200,000
average upload QPS = 11,200,000 / 86,400 ≈ 130 QPS
peak upload QPS (4x evening peak) ≈ 519 QPS
```

Reads dominate uploads roughly 20:1 (people scroll far more than they post):

```
average read QPS ≈ 130 × 20 = 2,600 QPS
peak read QPS ≈ 2,600 × 4 ≈ 10,400 QPS
```

Each photo stores an original (~2MB) plus derived thumbnails (~0.5MB) ≈ 2.5MB total:

```
daily storage ≈ 11,200,000 × 2.5 MB ≈ 28 TB/day
annual (before replication) ≈ 28 TB × 365 ≈ 10.2 PB/year
with 1.5x erasure-coding overhead ≈ 15.3 PB/year of actual footprint
```

That number is the tell: Fernweg needs tiered hot/warm/cold storage from day one, not a single object-store bucket with no lifecycle policy.

**Worked example: Relay, a chat service.**
Assume 30 million DAU sending an average of 40 messages/day each.

```
messages/day = 30,000,000 × 40 = 1,200,000,000
average write QPS = 1,200,000,000 / 86,400 ≈ 13,889 QPS
peak write QPS (3x) ≈ 41,667 QPS
```

Messages fan out to an average of 3 recipients (other devices plus one or two people):

```
delivery events/day ≈ 3,600,000,000
peak delivery QPS ≈ 125,000 QPS
```

A text message plus metadata averages ~250 bytes (media is stored separately by pointer):

```
daily text storage ≈ 1,200,000,000 × 250 B = 300 GB/day
annual ≈ 109.5 TB/year; with 2-yr retention × 3x replication ≈ 657 TB
```

The load-bearing conclusion is the *shape*: peak delivery QPS (125,000) is nearly 10x average write QPS (13,889) — the fan-out path, not the write itself, is where this system fails first.

**Rounding tactics.** Round early and generously — 86,400 seconds/day becomes ~100,000 for faster mental math; 365 days becomes 400 as an upward safety margin. Say the rounding out loud so it reads as simplification, not error.

**Common mistakes:** average QPS where peak was the question; forgetting replication/index overhead; conflating bits and bytes; assuming uniform traffic that clearly isn't; chasing precision when the goal is a defensible order of magnitude.

## Trade-offs

Different ways of absorbing peak load imply different operational realities. None is universally "correct" — the estimate you just did tells you which row fits.

| Strategy | Latency under peak | Complexity | Cost | Consistency impact | Operational burden |
|---|---|---|---|---|---|
| Fixed over-provisioning for worst-case peak | Best | Low | High (idle most of the year) | None | Low — nothing to tune |
| Autoscaling on load metrics | Good, with ramp-up lag | Medium | Medium | None | Medium — needs tuned policies, warm pools |
| Queue-based load leveling | Higher (user sees "received," not "ready") | Medium | Low | Weaker — eventual, not immediate | Medium — queue depth monitoring, dead-letter handling |
| Multi-region active-active | Best globally, worst to run | High | High | Needs conflict resolution | High — replication, failover drills, split-brain handling |

For Concourse, ordering fits queue-based load leveling — nobody expects concession food instantly. Check-in, with its hard 300ms requirement, needs fixed over-provisioning or pre-warmed autoscaling timed to the known schedule instead.

## Failure Modes and Pitfalls

**Confusing average with peak.** The most common mistake in interviews and production alike: size a system to average QPS, then get knocked over when traffic — which was always going to peak several times higher — arrives.

**Thundering herd after a deploy or cache flush.** Capacity math assuming a warm cache falls apart the moment a deploy or eviction sends the same traffic straight to a database never sized for it. Estimate cold-cache behavior explicitly.

**Ignoring skew.** "Average orders per user" hides that a handful of venues (a sold-out playoff game) will vastly exceed the network-wide average. Sizing for the average and routing playoff traffic through Tuesday-sized infrastructure is a classic way to get paged.

**Silent unit errors.** Bits vs. bytes, KB vs. KiB — these compound. An estimate of "80 Mbps" meaning "80 MBps" undersizes network capacity by 8x and won't surface until the peak event.

**Treating retention as an afterthought.** Storage estimates covering only "current" data while ignoring a stated retention requirement routinely underestimate footprint by an order of magnitude once compliance needs surface.

**Autoscaling lag versus burst speed.** A burst spiking in under 60 seconds can be over before autoscaling detects and provisions — why scheduled, event-aware scaling beats reactive autoscaling for known-timing spikes.

**Chasing false precision.** If both a 50 QPS and 500 QPS estimate lead to "one database with a read replica is fine," stop refining and move on — the number stopped mattering once it stopped changing the decision.

## Real-World Systems

Google's Site Reliability Engineering practice, documented in the public SRE book, popularized treating availability as an explicit **error budget** — the inverse of an SLO — that teams spend on risk rather than treating every nine as a moral obligation. Knowing 99.9% buys roughly 43 minutes a month is this lesson's downtime math, applied to a real ship-or-wait decision.

Discord has written publicly about the evolution of their message storage — MongoDB to Cassandra to ScyllaDB as volume grew past the billions — driven by the same storage-growth math above, just at a larger scale and over years, not one estimate.

Instagram's early engineering writing on sharding and ID generation publicly documents a team hitting the limits of a single Postgres instance once photo volume outgrew a simple auto-increment key. Dropbox's writing on their "Magic Pocket" infrastructure describes a similar threshold at larger scale: building custom exabyte storage after outgrowing general-purpose cloud object storage — the gap between "fits on S3" and "needs a purpose-built layer" that a careful estimate is meant to surface early.

## Interview Q&A

**Q: Why does the interviewer care about numbers that are going to be wrong anyway?**
The point isn't precision — it's whether you reason from a stated assumption to an order-of-magnitude conclusion that shapes your architecture. They watch your method, not your third significant figure.

**Q: How do you pick a peak factor with no historical data?**
Anchor it to the pattern: diurnal-only B2B products see roughly 2-3x swings; consumer social 3-5x; event-driven or flash-sale traffic 10x or more. State the category you're assuming.

**Q: What's the difference between estimating for an interview and for a real launch?**
An interview wants a defensible, fast order of magnitude. A real launch wants historical analogs, load testing, and a plan for the estimate being wrong in either direction.

**Q: How do you estimate storage for wildly different record sizes (text vs. video)?**
Split by content type rather than averaging — a blended "average" gets dominated by whichever type is least representative, producing a misleading total.

**Q: How do the nines relate to the architecture you'd propose?**
99.9% is achievable single-region with multi-AZ and good hygiene. 99.99%+ typically needs multi-region active-active or active-passive, since routine maintenance alone can eat the whole budget.

**Q: What's a good way to sanity-check a storage estimate that seems too large?**
Compare it to a known public reference point — if it implies more storage than a known hyperscale service, revisit an assumption: retention window, record size, or a multiplier applied twice.

## Glossary

| Term | Common misconception | Precise definition |
|---|---|---|
| QPS | A single fixed number describing a system | Queries per second at a given moment; meaningless without stating average vs. peak and the window measured |
| Peak-to-average ratio | Always roughly 2x for any system | Ratio of busiest sustained interval to the mean; ~2x for steady B2B traffic, 10x+ for event-driven spikes |
| p99 latency | The "worst-case" latency | Latency below which 99% of requests complete; the worst 1% can be far higher, hence p99.9 is often tracked separately |
| Nines (availability) | A vague marketing term | A specific uptime percentage with a corresponding, calculable maximum downtime budget |
| Fan-out | Only relevant to messaging apps | One write triggering multiple downstream reads/deliveries — notifications, chat, feeds, and pub/sub alike |
| Sharding | The same thing as replication | Splitting data across nodes by key so each holds a subset, vs. replication, which copies the same data everywhere |
| Read replica | A backup copy that's rarely used | A live, continuously-updated copy serving reads and offloading the primary — not just for disaster recovery |
| Cache hit ratio | A number to always maximize toward 100% | Fraction of reads served from cache; near-100% can also mean the cache is stale or too permissive |
| IOPS | The same measurement as throughput (MB/s) | Discrete I/O operations per second — can bottleneck a system even when throughput looks fine |
| Erasure coding | The same as full replication | Redundancy from parity fragments, near 3x replication's durability at roughly 1.4-1.5x overhead |
| Replication factor | Always 3 by convention | Copies kept for durability and availability, chosen from durability, read-scaling, and cost needs — not a fixed default |

## Further Reading

- [Google SRE Book — Service Level Objectives](https://sre.google/sre-book/service-level-objectives/) — the canonical public treatment of error budgets and how availability targets translate into operational decisions.
- [Discord Engineering: How Discord Stores Billions of Messages](https://discord.com/blog/how-discord-stores-billions-of-messages) — a real, publicly documented case of a storage estimate being outgrown and re-architected as scale increased.
- [Instagram Engineering: Sharding & IDs at Instagram](https://instagram-engineering.com/sharding-ids-at-instagram-1cf5a71e5a5c) — a public account of hitting the limits of a single-database design at photo-sharing scale.
- [Dropbox Tech Blog: Inside the Magic Pocket](https://dropbox.tech/infrastructure/magic-pocket-infrastructure) — a case study in the gap between general-purpose object storage and purpose-built exabyte-scale infrastructure.
- [Interactive "Latency Numbers Every Programmer Should Know"](https://colin-scott.github.io/personal_website/research/interactive_latency.html) — a visualization of the memory/disk/network latency ratios referenced in this lesson's latency table.
- [AWS Well-Architected Framework — Performance Efficiency Pillar](https://docs.aws.amazon.com/wellarchitected/latest/performance-efficiency-pillar/welcome.html) — official guidance on translating estimated load into concrete infrastructure choices.
