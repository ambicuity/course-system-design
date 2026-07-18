# Ad Click Event Aggregation

## The Problem

An advertiser pays you every time someone clicks their ad. That single sentence is the entire business model, and it is also why this system is harder than it looks. You're asked to build a pipeline that ingests a click event the instant a user taps an ad, counts it against the right ad, campaign, and time window, and makes that count available to three different consumers: a real-time dashboard an advertiser refreshes every few seconds, a ranking service that needs "top ads by clicks in the last hour," and a billing system that reconciles at day's end and cuts an invoice. Get the count wrong in either direction and you overcharge a customer (refunds, trust, legal exposure) or undercharge (lost revenue that compounds across millions of ads).

The naive version — "increment a counter in a database when a click comes in" — falls apart almost immediately. At real ad-network volumes, a shared counter becomes a hot lock. Clicks arrive out of order because mobile clients buffer and retry over flaky networks. The same click gets sent twice because a retry fires after a response was lost, not after the write actually failed. A single viral ad can spike 100x in a five-minute window while every other ad stays flat, and your aggregation logic has to absorb that skew without falling behind on everything else. None of this is exotic — it's the default behavior of a distributed system under real network conditions — but it means "sum the clicks" is never a stateless, single-machine operation at this scale.

The genuinely hard part is that this is simultaneously a real-time problem and a correctness problem, pulling in opposite directions. Real-time wants you to close a one-minute window and emit a result the second the minute ends. Correctness wants you to wait for every straggler, including the phone that just came back online after four minutes in a subway tunnel. You cannot fully satisfy both, so the design is about choosing where to draw that line, making the trade-off explicit, and building a second path — reconciliation — that fixes the cases where the real-time answer was wrong.

## Requirements and Scope

**Functional requirements**

- Ingest a click event with at minimum: `ad_id`, `campaign_id`, `timestamp`, `user_id`/device id, and dimensions like `country`, `device_type`, `placement`.
- Produce a click count per `ad_id` for one-minute tumbling windows, rolled up to hourly and daily.
- Support "top N ads by clicks" over a sliding trailing window (last hour, last 24 hours) across at least 10,000 concurrently active ads.
- Support filtering by campaign, country, and device type — an advertiser wants clicks from mobile users in Germany, not a global total.
- Preserve raw click events for at least 90 days so disputed billing periods can be recomputed from source data.

**Nonfunctional requirements (with concrete targets)**

- **Correctness over latency for billing.** The end-of-day reconciled count is invoicing's source of truth and must match the raw event log exactly — zero tolerance for double-counting or silent drops.
- **Near-real-time for dashboards.** A click reflects in the live dashboard within 1–2 minutes; occasional 5-minute staleness during incident recovery is acceptable, silent loss is not.
- **Throughput**: sustain 15,000 events/sec average, 120,000 at peak, with graceful backpressure rather than drops under overload.
- **Durability**: events are never acked to the client until durably persisted.
- **Availability**: ingestion tolerates loss of any single node or AZ without losing events.

**Scoping questions worth asking**

- Is a 1–2 minute reporting lag acceptable, or does the dashboard need sub-second updates (a much more expensive architecture)?
- Who consumes the aggregate — internal billing only, or a self-serve advertiser API with its own SLA?
- What counts as a "valid" click for billing — does fraud filtering happen before or after the number shown to the advertiser?
- How far back do corrections need to reach? If fraud flags a click from three days ago, do you retroactively adjust an already-sent invoice?
- What's the cardinality of `ad_id` — thousands or tens of millions? That decides whether in-memory windowed state fits on a handful of nodes or needs serious sharding.

## Back-of-the-Envelope

**Worked example: throughput.**
Assume the platform observes 1.2 billion ad clicks per day globally.

```
Average QPS = 1,200,000,000 / 86,400 seconds ≈ 13,900 clicks/sec
```

Ad traffic isn't flat — it follows a diurnal curve with evening/lunchtime spikes plus campaign-launch surges. Using a peak-to-average factor of 8x (typical for consumer ad traffic):

```
Peak QPS ≈ 13,900 × 8 ≈ 111,000 clicks/sec
```

Design the ingestion tier for a ceiling of 150,000 events/sec so one unexpected campaign spike doesn't force an emergency scale-out.

**Worked example: raw event storage.**
A raw click record — ad id, campaign id, user/device id, timestamp, country, device type, placement id, hashed IP, and a dedup id — serializes to roughly 300 bytes (protobuf/Avro).

```
Daily raw volume = 1.2e9 events × 300 bytes ≈ 360 GB/day
90-day retention  = 360 GB × 90 ≈ 32.4 TB (single copy)
With 3x replication for durability ≈ 97 TB
```

That's a job for a distributed object store or log-structured storage (an S3/GCS-backed data lake, or a Kafka topic with tiered storage), not a single relational database.

**Worked example: aggregate storage.**
Not every ad clicks every minute. Assume roughly 2 million distinct ads are actively serving at peak, but only a fraction receive a click in any given 60-second window — call it 4 million (ad, minute) combinations with at least one click across a full day.

```
Aggregate rows/day ≈ 4,000,000
Row size (ad_id, minute bucket, count, dimensions) ≈ 120 bytes
Daily aggregate storage ≈ 4,000,000 × 120 bytes ≈ 480 MB/day
Two years of minute-level aggregates ≈ 480 MB × 730 ≈ 350 GB
```

That comfortably fits a columnar OLAP store, especially once old minute-level data rolls up into hourly/daily grains and the finest granularity is dropped after, say, 30 days.

**Worked example: ingestion bandwidth and aggregator memory.**

```
Peak bandwidth = 111,000 events/sec × 300 bytes ≈ 33.3 MB/sec ≈ 266 Mbps
Live keys ≈ 2,000,000 ads × 2 open windows = 4,000,000 keyed counters
Aggregator memory ≈ 4,000,000 × 60 bytes/key ≈ 240 MB
```

Bandwidth is trivial for a modern load balancer fleet, and the in-flight window state is well under a gigabyte — the real bottleneck and scaling lever is partitioning by `ad_id` hash across enough parallel tasks that no single task owns a disproportionate share of the hot keys.

## High-Level Architecture

A one-line summary before the diagram: click events flow from ad servers through a durable queue into a stream aggregator that produces windowed counts, while the same raw events also land in a data lake for batch reconciliation.

```mermaid
flowchart LR
    A["Ad-serving edge nodes"] --> B["Click ingestion API"]
    B --> C["Durable event log (Kafka)"]
    C --> D["Fraud / bot filter"]
    D --> E["Stream aggregator (tumbling windows)"]
    E --> F["Aggregate store (OLAP)"]
    C --> G["Raw event data lake"]
    G --> H["Batch reconciliation job"]
    H --> F
    F --> I["Dashboard / reporting API"]
    F --> J["Billing service"]
```

**Ingestion API**: a thin, stateless layer that validates the click payload, assigns a unique event id if missing, and writes to the durable log. It aggregates nothing — its only job is to ack once durably persisted, so a client retry after a dropped ack is safe to treat as "might be a duplicate," never "definitely lost."

**Durable event log**: a partitioned, replicated commit log (Kafka or equivalent), the source of truth for what happened and in what order. Partitioning by `ad_id` keeps all events for one ad on one partition — critical for both fraud detection and stream aggregation.

**Fraud/bot filter**: flags clicks matching known bot fingerprints, click-farm patterns, or rate anomalies, tagging rather than silently dropping — you want an audit trail of what was excluded and why.

**Stream aggregator**: consumes filtered events, groups by `ad_id` and requested dimensions, and maintains tumbling one-minute windows, emitting a count when each closes (subject to the watermark policy below).

**Aggregate store**: an OLAP-style store optimized for time-range scans and group-by aggregation (Druid, ClickHouse, or a wide-column store like Cassandra/Bigtable) — what dashboards and the top-N query path read from.

**Data lake + batch reconciliation**: the same raw events, retained in full, get reprocessed nightly in bulk into a corrected aggregate accounting for late arrivals past the watermark, fraud model updates, and bugs found after the fact — this output is what billing trusts.

## Deep Dives

### Why correctness matters: clicks are billing data

A miscounted click is not cosmetic — it's either money taken from an advertiser that didn't happen, or money left uncollected that should have been billed. Overcounting erodes trust and triggers refund workflows; undercounting is revenue quietly evaporating that nobody notices until someone reconciles totals months later. This is why the system deliberately has two answers to "how many clicks did ad X get" — a fast, best-effort streaming answer for dashboards, and a slower, exhaustive batch answer that alone billing is allowed to touch. Letting the fast path silently become the billing path because "it's usually right" is the single most common mistake in this space.

### Scale math and the lambda vs. kappa framing

Needing both a fast approximate path and a slow exact path is essentially the **lambda architecture**: a speed layer (streaming) for low-latency approximate results and a batch layer that periodically recomputes exact truth from the raw log, merged at serving time. The alternative is **kappa architecture**: treat everything as a stream, including reprocessing — to fix history, replay the raw log through the same streaming logic instead of maintaining a separate batch codebase.

A pragmatic middle ground works well here: run kappa-style for the common case (one streaming codepath, tumbling windows, watermarks) and fall back to lambda-style batch recomputation only for reconciliation and disputes, via a simpler, independent job (a straightforward `GROUP BY ad_id, minute_bucket` over the data lake) rather than replaying the full streaming engine. This avoids two parallel implementations of the same windowing logic while still giving billing an independently-computed answer that catches streaming bugs a pure kappa replay of the same buggy code would reproduce.

### The streaming pipeline: tumbling windows and watermarks

The aggregator groups events into fixed, non-overlapping **tumbling windows** — every click is assigned to exactly one one-minute bucket by its event timestamp, not the time the aggregator happens to process it. The hard question: when is a window "done" and safe to emit?

Closing the window the instant wall-clock time crosses the minute boundary systematically undercounts, since some events are still in flight — buffered on a phone, delayed by a slow hop, retried after a timeout. The fix is a **watermark**: a heuristic claiming "I've seen all events with timestamp ≤ T," where T lags current processing time by a configured delay. The window closes and emits only once the watermark passes its end boundary.

**Worked example: choosing a watermark delay.**
Sample a day of event-timestamp-vs-arrival deltas: 95% of events arrive within 10 seconds, 99% within 45 seconds, and 99.9% within 4 minutes (offline mobile clients). Emitting at the 95% point leaves every window missing ~5% of its clicks. Waiting for the 99.9% point means every dashboard update lags four minutes, failing the near-real-time requirement.

The resolution most systems land on: set the watermark delay at the 99% point (round 45 seconds up to a clean 1-minute grace period), accept the *streaming* number is off by roughly 1% when a window first closes, and let the aggregator emit a **retraction and update** if later events arrive (Flink calls this "allowed lateness"). Batch reconciliation then fixes the long tail — the 0.1% arriving minutes or hours later — so the dashboard number converges to exact within a bounded time, and billing always uses the fully reconciled one.

```mermaid
sequenceDiagram
    participant Client as Mobile client
    participant Ing as Ingestion API
    participant Agg as Stream aggregator
    Client->>Ing: Click event, ts=12:00:58
    Ing->>Agg: Append to log
    Note over Agg: Window [12:00,12:01) still open
    Client->>Ing: Click event, ts=12:00:59 (delayed 90s)
    Ing->>Agg: Append to log
    Note over Agg: Watermark passed 12:01, window already closed
    Agg->>Agg: Route late event to allowed-lateness update
    Agg->>Agg: Emit corrected count for window
```

### Exactly-once concerns: dedup, idempotent sinks, and atomic commits

"Exactly-once" is a slippery phrase — the network and client will always give you at-least-once delivery at best (a client that doesn't get an ack will retry), so it has to be built on top of that reality, not assumed away. Three mechanisms combine to get you there:

1. **Deduplication by event id.** Every click carries a client-generated unique id (a UUID, or a hash of user+ad+timestamp+nonce). The pipeline keeps a bounded window of recently-seen ids (matching the retry window clients actually use) and drops exact repeats before they're counted.
2. **Idempotent sinks.** The aggregator writes "the count for `(ad_id, window)` is N" as an upsert keyed by that tuple, not "add N to whatever's there," so replaying a crashed computation produces the same stored value rather than double-adding.
3. **Atomic offset-and-output commits.** Committing "I've consumed offset X" and "I've written output Y" must be one atomic unit — otherwise a crash between the two steps either double-counts or silently drops input. Engines with exactly-once support (Flink's two-phase-commit sinks, Kafka Streams' transactional writes) fold the offset commit into the same transaction as the downstream write.

```mermaid
sequenceDiagram
    participant Log as Event log
    participant Agg as Aggregator task
    participant Store as Aggregate store
    Agg->>Log: Read events up to offset 500
    Agg->>Agg: Compute window counts
    Agg->>Store: Begin transaction
    Agg->>Store: Upsert count for window
    Agg->>Log: Commit offset 500
    Agg->>Store: Commit transaction
    Note over Agg,Store: Offset commit and write succeed or fail together
```

### Fraud filtering, reconciliation, and monitoring skew

A meaningful fraction of raw clicks aren't genuine user intent — click farms, scripted bots, and accidental double-taps inflate counts if unfiltered. The fraud stage should sit before aggregation and tag events (reason code + confidence score) rather than delete them, because filtering rules improve over time and you need to re-run an updated model against historical data without having destroyed evidence.

**End-of-day reconciliation** re-scans the day's raw events (post latest fraud rules), computes the exact count per `(ad_id, day)`, and compares it against the sum of streaming windows. Any delta becomes a **correction record** — an auditable line item ("streaming under-reported by 340 clicks for ad 88213 on 2026-07-16, late mobile events") rather than a silent overwrite.

**Monitoring skew** deserves its own instrumentation: track the gap between streaming and reconciled totals per hour, alert past a threshold (say, 2%), and track watermark lag as a leading indicator — a growing lag means late data is arriving later than the grace period assumed, and streaming numbers are drifting further from truth before reconciliation catches it.

## Trade-offs

| Approach | Latency | Complexity | Cost | Consistency | Ops burden |
|---|---|---|---|---|---|
| Pure batch (hourly/daily MapReduce-style jobs only) | High (hours) | Low | Low | Exact, eventually | Low |
| Pure streaming, no reconciliation | Very low (seconds–minutes) | Medium | Medium | Approximate, never fully corrected | Medium |
| Stream-first + batch reconciliation (recommended) | Low for dashboards, exact by next day for billing | High | Medium–high | Exact for billing, approximate short-term for dashboards | High |
| Lambda (fully separate batch + speed codebases) | Low for dashboards, exact for billing | Very high | High (duplicate logic + duplicate compute) | Exact for billing | Very high |
| Synchronous counter (DB row increment per click) | Lowest per-click, but collapses under load | Low conceptually, high in practice under load | Low at small scale, breaks at real scale | Fragile — races and retries double-count | Medium, spikes during incidents |

The synchronous counter looks appealing early on because it's the simplest thing that could work, and teams often start there before traffic exposes the row-level contention. Pure batch is defensible if nobody needs a live dashboard, but fails the moment product wants advertisers to see clicks accumulate in near real time. Full lambda is the most robust on paper but taxes every future change: a tweak to counting logic has to be implemented and tested twice, in two frameworks, forever in sync. Stream-first-plus-reconciliation is the pragmatic middle most production ad systems converge on, keeping one primary codepath (streaming) and using batch narrowly — only for the exact billing number and dispute resolution.

## Failure Modes and Pitfalls

- **Hot-key skew from a viral ad.** One `ad_id` getting 50x normal traffic under `ad_id`-hash partitioning saturates a single partition while siblings idle — aggregate metrics look healthy while that one ad's counts fall behind. Mitigate with local pre-aggregation before the shuffle.
- **Processing time instead of event time.** Windowing by server-receive time misattributes events near window boundaries whenever there's queueing delay, and makes counts non-reproducible on replay.
- **Watermark too aggressive.** A grace period too short for the latency target quietly drops or misclassifies late clicks — nobody notices until an advertiser disputes a total reconciliation later "fixes" upward, eroding trust in the live number.
- **Retries treated as new events.** A client retrying with a *new* event id makes downstream deduplication impossible — the dedup contract has to be enforced client-side as much as server-side.
- **Reconciliation silently overwriting instead of an audit trail.** Support can't explain to an advertiser why yesterday's dashboard and today's invoice disagree if the nightly job just overwrites in place.
- **Schema evolution breaking consumers mid-stream.** A required dimension added without a compatible rollout causes ingestion rejections or aggregator crashes — an incident that hits at 2 a.m. during a routine deploy.
- **Small-file problem in the data lake.** One tiny file per minute-window-per-partition, at scale, produces millions of small objects that slow batch scans — compact frequently.
- **Treating the interview version as the production version.** Waving away reconciliation as an afterthought signals correctness wasn't taken seriously — in production it's the actual source-of-truth system.

## Real-World Systems

Google's Dataflow model — the basis for Apache Beam — formalized the windowing, triggering, and watermark vocabulary ("event time vs. processing time," "allowed lateness," "triggers") essentially every modern streaming system uses, including Flink. It grew out of internal systems (MillWheel) built for exactly this class of problem: unbounded, out-of-order streams needing windowed aggregation with configurable correctness/latency trade-offs.

Twitter's real-time analytics stack evolved from Storm to Heron to handle high-throughput, low-latency event processing at a scale where per-tuple acknowledgment overhead in the original Storm design became the bottleneck — a case study in how throughput at scale forces architectural changes invisible at smaller scale.

LinkedIn built and open-sourced Kafka for exactly this class of problem, then built Samza around Kafka's log semantics — pairing a durable, replayable log with an incrementally-consuming processor is directly the pattern this architecture relies on for reconciliation and replay.

Uber's engineering blog has published on their shift to Apache Flink for real-time analytics, discussing watermarks and exactly-once sink semantics as first-class concerns rather than afterthoughts.

Ad platforms at companies like Google and Meta run fraud/invalid-traffic detection as a distinct pipeline stage from click counting, with transparency reports acknowledging it's an ongoing, model-driven process rather than a one-time rule set — reinforcing tag-don't-delete over a hard gate.

## Interview Q&A

**Q: How would you handle an ad that suddenly goes viral and gets 100x its normal click rate?**
Pre-aggregate locally within each stream task before the keyed shuffle, so the hot key arrives as partial sums rather than raw events. If one partition still can't keep up, split the hot `ad_id` across sub-keys with a final merge step.

**Q: Why not just use a database counter with `UPDATE clicks SET count = count + 1 WHERE ad_id = ?`?**
It becomes a lock-contention bottleneck under real traffic and gives no natural way to handle at-least-once delivery — a retried request just increments twice with no way to detect the duplicate, and no event-time semantics to place out-of-order clicks correctly.

**Q: How do you guarantee the billing number is never wrong, given the streaming path is approximate?**
Billing never reads the streaming path. It reads the batch reconciliation output, recomputed from the full raw event log on a schedule, and disputes are resolved by recomputing directly from retained raw events.

**Q: What happens if the fraud model changes after clicks have already been counted?**
Since fraud tagging doesn't delete events, you re-run the classifier against historical data and recompute affected days in the batch job, producing an explicit correction record rather than rewriting history.

**Q: How would you support a "top 100 ads by clicks in the last hour" query efficiently?**
Maintain a sliding aggregate by combining completed one-minute buckets in the trailing hour, and keep a bounded top-K heap updated incrementally as buckets roll in and out.

**Q: What's the difference between event time and processing time, and why does it matter here?**
Event time is when the click happened on the client; processing time is when your servers handled it. Windowing by processing time makes the same click land in different windows depending on unrelated infrastructure delays — non-reproducible and dangerous for anything tied to money.

**Q: How do you avoid double-counting when the aggregator crashes and restarts mid-window?**
The write must be an idempotent upsert keyed by `(ad_id, window)`, with the input offset commit atomic to that write — replaying input after a restart reproduces the same output instead of adding to it.

**Q: Would you choose lambda or kappa architecture for this system, and why?**
A hybrid: one streaming codepath for the common case, with a narrow, independent batch job used only for reconciliation and disputes — catching streaming bugs a pure kappa replay wouldn't, without paying the full lambda tax of duplicating every piece of logic.

## Glossary

| Term | Common misconception | Precise definition |
|---|---|---|
| Tumbling window | Same as a sliding window | A fixed-size, non-overlapping time bucket — every event belongs to exactly one window, by event timestamp |
| Watermark | A hard guarantee no later data will ever arrive | A heuristic estimate that "all events up to time T have likely been seen"; late data can still arrive after it passes |
| Event time | The time the server processed the record | The timestamp the event actually occurred at the source, independent of any processing delay |
| Exactly-once processing | Each event is physically delivered exactly once over the network | An end-to-end effect where duplicates/retries don't change the final result, via dedup and idempotent writes — not by preventing duplicate delivery |
| Lambda architecture | Any system with both real-time and batch components | Two independently implemented pipelines (speed layer, batch layer) computing the same logic separately, merged at serving time |
| Kappa architecture | Just "streaming only, no batch at all" | Historical reprocessing done by replaying the same stream-processing logic over stored raw events, not a separate batch codebase |
| Idempotent sink | A destination that simply never has duplicate rows | A write target where applying the same write repeatedly produces the same end state, typically via upsert-by-key rather than append/increment |
| Backpressure | The consumer silently dropping messages when overloaded | An explicit signal propagated upstream that a stage is overloaded, so producers slow down or buffer instead of data being silently lost |
| Watermark lag | Network latency | The gap between wall-clock time and the watermark's estimated "safe to close" time; a growing lag is an early warning of late data |
| Reconciliation | A one-time cleanup task run only after an incident | A routine, scheduled batch recomputation of exact aggregates from raw data, run continuously as a normal part of the pipeline |

## Further Reading

- [The Dataflow Model (VLDB 2015)](https://research.google/pubs/the-dataflow-model-a-practical-approach-to-balancing-correctness-latency-and-cost-in-massive-scale-unbounded-out-of-order-data-processing/) — the paper that formalized event time, watermarks, and windowing/triggering vocabulary used across the industry.
- [Apache Flink documentation: Event Time and Watermarks](https://nightlies.apache.org/flink/flink-docs-stable/docs/concepts/time/) — a concrete, implementation-level treatment of the watermark mechanics discussed in this lesson.
- [Apache Kafka documentation: Log Compaction and Exactly-Once Semantics](https://kafka.apache.org/documentation/#semantics) — the official reference on how Kafka's transactional producer/consumer APIs deliver exactly-once effect end to end.
- [Streaming 101: The World Beyond Batch (O'Reilly / former Google Cloud blog)](https://www.oreilly.com/radar/the-world-beyond-batch-streaming-101/) — an accessible companion to the Dataflow paper written for practitioners rather than a VLDB audience.
- [Uber Engineering: Real-time exactly-once ad event processing with Apache Flink](https://www.uber.com/blog/) — Uber's engineering blog has published multiple posts on their Flink-based real-time analytics stack and its handling of exactly-once semantics at scale (search their engineering blog for the specific Flink/streaming posts, as URLs change over time).
- [LinkedIn Engineering: Apache Samza](https://engineering.linkedin.com/samza/samza) — the original design rationale for pairing a durable log (Kafka) with an incremental stream processor, directly relevant to the ingestion-and-reconciliation split in this lesson.
