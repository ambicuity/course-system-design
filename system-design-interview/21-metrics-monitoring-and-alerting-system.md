# Metrics Monitoring and Alerting System

## The Problem

Imagine you run infrastructure for a mid-sized company: a few hundred services, tens of thousands of hosts and containers, and an on-call rotation that needs to know within a minute or two when something is on fire. Every service wants to emit numbers — request counts, latencies, queue depths, error rates, JVM heap usage, disk free space — and every number needs to land somewhere queryable, get compared against thresholds, and, when something crosses a line, wake up a human (or trigger an automated remediation) fast enough that customers don't notice. That's the system you're being asked to design: a pipeline that collects metrics at enormous and constantly growing scale, stores them cheaply enough to keep years of history, serves dashboard queries in well under a second, and evaluates alerting rules continuously without ever silently dropping an evaluation.

The reason this is hard isn't any single piece — collecting a number and storing it isn't rocket science. The difficulty is that every requirement pulls against every other requirement. You want low collection overhead but also per-instance granularity, and multiplying "millions of instances" by "hundreds of metrics" by "dozens of labels" produces cardinality that can blow up a naive index by three orders of magnitude overnight — usually right when someone adds a `user_id` label without realizing it. You want alert evaluation to be strongly reliable, but the query engine underneath it often also serves best-effort dashboard traffic, and a slow exploratory query shouldn't ever delay a P1 page. You want long retention for capacity planning, but raw per-second data for years is an enormous, mostly wasted storage bill.

The other thing that makes this genuinely hard — and interesting as an interview topic — is that the monitoring system is often the *last* thing standing during an incident. If your metrics pipeline goes down alongside the service it's supposed to watch (shared network, shared datacenter, shared Kubernetes control plane), you've lost your eyes exactly when you need them most. A real design has to reason honestly about its own blast radius and its own degraded-mode behavior — not just about how fast it can write a row.

## Requirements and Scope

**Functional requirements**

- Accept metric data points from instrumented services and infrastructure (hosts, containers, load balancers, databases) via both a pull model (scraping) and a push model (for short-lived jobs).
- Support a structured metric model: a metric name, a set of key/value labels (dimensions), a timestamp, and a numeric value, plus a handful of metric *types* (counter, gauge, histogram/summary).
- Provide a query language capable of filtering by label, aggregating across label dimensions (sum, average, percentile, rate-of-change), and combining multiple time series into derived series.
- Let engineers define alerting rules as queries plus thresholds plus a duration ("fire if `error_rate > 2%` for 5 minutes"), evaluate those rules continuously, and route firing alerts to the right humans or systems (page, chat channel, ticket).
- Support silencing, deduplication, and grouping of alerts so a single root cause doesn't generate five hundred pages.
- Render dashboards: pre-built visualizations backed by the same query layer.

**Nonfunctional requirements — with concrete example numbers for this lesson**

- Scale: 10 million actively-reporting time series, each emitting one data point every 15 seconds — roughly 667,000 writes/second sustained.
- Query latency: p99 under 300 ms for a dashboard panel spanning a 6-hour window; alert-rule queries should complete within a few hundred milliseconds so a 1-minute evaluation cadence never falls behind.
- Retention: raw data for 15 days, 1-minute rollups for 13 months, 1-hour rollups for 5 years — tiered, not "keep everything forever at full resolution."
- Alerting reliability: an alert that should fire must fire — false negatives are far worse than an occasional duplicate page. No missed rule evaluation cycles, even during partial query-tier outages.
- Durability: acceptable to lose the last few seconds of raw samples in a hard crash (metrics aren't financial ledgers), unacceptable to silently drop a host's data for hours.
- Multi-tenancy: hundreds of teams sharing one platform; a runaway team should not degrade another team's write or query path.

**Scoping questions worth asking out loud in an interview**

- Is this "build a full Prometheus/Datadog clone," or specifically the alerting path, or specifically the storage engine? The right depth differs a lot.
- Do we need tracing and log aggregation too, or strictly numeric time-series metrics? (Scope to metrics — say so explicitly.)
- Is push or pull the expected default, and do we need to support both?
- What's the acceptable staleness for a dashboard — 15 seconds, or sub-second?
- Who are the "customers" of alerts — only humans via pager, or also automated systems needing stricter guarantees than a human page?

## Back-of-the-Envelope

**Worked example: write throughput and network bandwidth.**

Start from the scale numbers above: 10,000,000 active time series at a 15-second scrape interval.

```
writes/sec = 10,000,000 series / 15 seconds ≈ 667,000 data points/sec
```

Each raw sample, if sent as an uncompressed tuple of (series ID, timestamp, value), is roughly:
- series identifier reference: 8 bytes
- timestamp: 8 bytes (epoch millis)
- value: 8 bytes (float64)
- label metadata is NOT repeated per sample — it's attached once per series, not per point

So an uncompressed sample is ~24 bytes. At 667,000 samples/sec:

```
24 bytes × 667,000/sec ≈ 16 MB/sec of raw sample data ≈ 128 Mbps
```

That's comfortably within a single 10 Gbps link's budget, but it's before replication (typically 2-3x for durability), so budget 300-500 Mbps of *actual* wire traffic into the ingestion tier once replication is counted.

**Worked example: storage for 10 million active series over the full retention policy.**

Time-series-specific compression (covered in the Deep Dives) typically achieves 1.5–2 bytes per sample for timestamp+value combined, versus 16 bytes uncompressed. Assume **1.5 bytes/sample** as a realistic compressed figure.

Raw tier, 15-day retention:
```
samples/series in 15 days = 15 × 24 × 3600 / 15 sec-interval = 86,400 samples/series
total raw samples = 86,400 × 10,000,000 series = 864,000,000,000 samples
raw storage = 864B samples × 1.5 bytes ≈ 1.3 TB (before replication)
```

1-minute rollup tier, 13-month retention:
```
samples/series in 13 months ≈ 13 × 30 × 24 × 60 = 561,600 samples/series
total = 561,600 × 10,000,000 = 5.616 × 10^12 samples
storage ≈ 5.616 × 10^12 × 1.5 bytes ≈ 8.4 TB
```

1-hour rollup tier, 5-year retention:
```
samples/series in 5 years ≈ 5 × 365 × 24 = 43,800 samples/series
total = 43,800 × 10,000,000 = 4.38 × 10^11 samples
storage ≈ 4.38 × 10^11 × 1.5 bytes ≈ 0.66 TB
```

```
Total ≈ 1.3 TB + 8.4 TB + 0.66 TB ≈ 10.4 TB before replication
With 3x replication for durability: ≈ 31 TB total disk footprint
```

That's manageable for a modern disk fleet — the point isn't that metrics storage is scary, it's that *without* downsampling and compression the raw-tier-forever number would be closer to 900 TB–1 PB, which is the mistake naive designs make.

**Worked example: alert evaluation load.**

Say the platform hosts 50,000 distinct alerting rules, each evaluated once per minute, and each rule query touches on average 200 time series.

```
rule evaluations/minute = 50,000
series reads/minute = 50,000 × 200 = 10,000,000
series reads/sec ≈ 10,000,000 / 60 ≈ 167,000 reads/sec
```

That read load is comparable in order of magnitude to the write load, which is why alert evaluation usually gets its own dedicated read path or cache rather than competing with ad-hoc dashboard queries.

## High-Level Architecture

One line: instrumented targets expose or push metrics, a collection layer gathers and buffers them, a durable queue decouples collection from storage, a time-series database persists and downsamples, and a query/alerting layer sits on top serving both humans and the rule evaluator.

```mermaid
flowchart LR
    A["Instrumented services and hosts"] -->|"pull: scrape /metrics"| B["Collector / scraper fleet"]
    A2["Short-lived jobs"] -->|"push"| C["Push gateway"]
    C --> B
    B --> D["Ingestion queue (Kafka-like)"]
    D --> E["Stream processor: dedup, downsample"]
    E --> F["Time-series storage (hot + warm + cold tiers)"]
    F --> G["Query engine (PromQL-style)"]
    G --> H["Dashboards"]
    G --> I["Alert rule evaluator"]
    I --> J["Alertmanager: dedup, group, silence"]
    J --> K["Notification routing"]
    K --> L["Pager / chat / ticketing"]
```

Walking the data flow: each instrumented process exposes a metrics endpoint (or, for jobs too short-lived to be scraped, pushes to a gateway a scraper then pulls from). A fleet of collectors scrapes targets on a fixed interval, attaches service-discovery-derived labels (host, region, deployment), and forwards samples into a durable queue — a shock absorber so a slow storage tier never causes collectors to block or drop data. A stream-processing stage consumes off the queue to deduplicate (a target might get scraped by two redundant collectors), batch, and pre-aggregate before writing into the time-series storage engine, itself tiered into hot (recent, fast SSD), warm (downsampled, still interactive), and cold (long-retention rollups, optimized for cost). A shared query engine translates a PromQL-style expression into reads across whichever tiers the range spans, and two consumers sit on top: dashboards (human-driven, best-effort latency) and the alert rule evaluator (machine-driven, must-not-starve). Firing alerts flow into an alert manager that dedups, groups related alerts into one notification, and respects silences before final routing.

## Deep Dives

### Metric model: name, labels, timestamp, value

A single metric data point is a 4-tuple: a **name** (`http_requests_total`), a set of **labels** (`{method="POST", status="500", region="us-east-1"}`), a **timestamp**, and a numeric **value**. The combination of name + the full label set is called a **series**; each unique combination gets its own independent time-ordered stream of (timestamp, value) pairs.

Metric *type* matters for storage and query semantics:
- **Counter** — monotonically increasing (request counts, bytes sent); queries compute `rate()` rather than reading raw values, since counters reset on restart.
- **Gauge** — an instantaneous value that can go up or down (queue depth, memory used).
- **Histogram/summary** — a distribution bucketed into ranges (latency buckets), letting you compute approximate percentiles without storing every observation.

```
metric: http_request_duration_seconds
labels: {service="checkout", method="POST", status="200", region="us-east-1"}
timestamp: 1737100000
value: 0.084
```

### Cardinality explosion

**Cardinality** is the number of distinct label-value combinations a metric produces, and it's the single most common way these systems fall over in production — every combination is a *new, independent series* the storage engine must index.

**Worked example:** suppose `http_requests_total` has these labels: `service` (40 possible values), `endpoint` (25 possible values per service on average), `status_code` (6 common values), and `region` (4 regions).

```
series for this one metric = 40 × 25 × 6 × 4 = 24,000 series
```

That's fine — 24,000 series for one metric name is well within normal budget. Now suppose an engineer, trying to debug a specific customer issue, adds a `user_id` label to the same metric, and there are 2 million distinct users hitting the endpoint over a week:

```
series for this one metric (with user_id) ≈ 24,000 × 2,000,000 = 48,000,000,000 series
```

That single label addition turns one metric from 24,000 series into 48 billion — three orders of magnitude past the entire platform's target active-series budget. This is why production systems enforce **cardinality limits per metric** (reject or drop new series past a cap), require label values from a bounded, known set (never raw user IDs, request IDs, or full URLs with path parameters), and ship cardinality-analysis tooling that flags the worst metric+label offenders before they take down shared infrastructure.

### Pull vs. push collection

| Aspect | Pull (scrape) | Push (agent/gateway sends) |
|---|---|---|
| Who initiates | Central collector calls the target | Target calls the collection endpoint |
| Service discovery | Collector needs to know all targets | Targets just need an endpoint address |
| Firewall/NAT friendliness | Harder across network boundaries | Easier — outbound-only |
| Detecting a dead target | Trivial — scrape fails/times out | Requires separate liveness/heartbeat tracking |
| Short-lived jobs (batch/cron) | Awkward — job may finish before next scrape | Natural fit — job pushes on completion |
| Backpressure control | Collector controls its own pull rate | Sender can overwhelm receiver unless throttled |
| Debuggability | `curl` the metrics endpoint yourself | Harder to inspect what a client "would" send |

Neither model is strictly superior; production systems typically default to pull for long-running services (it makes "is this target even alive" a first-class, trivially observable signal) and add a push gateway for ephemeral batch jobs that won't live long enough to be scraped.

### Ingestion pipeline with a queue

A brief sequence view of one scrape cycle moving through the pipeline, including why the queue matters when storage briefly stalls.

```mermaid
sequenceDiagram
    participant T as Target
    participant S as Scraper
    participant Q as Queue
    participant W as Storage writer
    participant TS as TSDB

    S->>T: GET /metrics
    T-->>S: 2,400 samples
    S->>Q: publish batch
    Q-->>S: ack (durable)
    W->>Q: consume batch
    W->>TS: write compressed chunk
    TS-->>W: ack
    W->>Q: commit offset
```

The queue decouples scrape cadence from storage write cadence. If the TSDB write path gets slow — a compaction running, a disk hiccup — the queue absorbs the backlog instead of samples dropping on the floor. The consumer only commits its offset after a successful durable write, so a crash mid-write simply replays that batch. The tradeoff is added latency, which is why the queue is sized for seconds of buffer in steady state, not minutes.

### Time-series storage: compression, downsampling, and retention math

Time-series databases are **append-optimized**: writes are almost always to the "current" end of a series, rarely random updates to old data, so the engine is built around sequential append plus periodic compaction rather than a general-purpose B-tree.

Two compression tricks make the numbers from the Back-of-the-Envelope section possible. **Delta-of-delta timestamp encoding**: at a constant 15-second scrape interval, timestamps look like `T, T+15, T+30...`; storing the raw deltas already beats full 8-byte timestamps, but storing the *delta of the deltas* (near-zero when the interval is regular) collapses the common case to roughly one bit per sample — jitter just produces small non-zero values, still cheap under a variable-length scheme. **XOR value compression**: consecutive floating-point values are often close bit-for-bit, so XOR-ing the current value against the previous one yields mostly zero bits with a small meaningful middle chunk, storable in a handful of bits instead of 64; a flat counter XORs to all zeros. Together these are why real systems get 1-2 bytes per sample instead of 16 — the difference between the 10 TB total above and a 100+ TB fantasy number.

**Downsampling and retention tiers** exist because nobody needs 15-second resolution from fourteen months ago — "what did p99 latency look like last April" only needs 1-hour granularity. A background compaction job rolls raw data forward into progressively coarser tiers (max/min/avg/count per bucket) and deletes the raw tier once it ages out, matching the tiered math above: ≈1.3 TB raw, ≈8.4 TB at 1-minute, ≈0.66 TB at 1-hour.

```mermaid
flowchart TD
    A["Raw 15s samples, 15-day retention"] -->|"rollup job"| B["1-min aggregates, 13-month retention"]
    B -->|"rollup job"| C["1-hour aggregates, 5-year retention"]
    A -->|"age out"| D["deleted"]
    B -->|"age out"| E["deleted"]
```

### Query layer and aggregation

A PromQL-style query layer treats each expression as a graph of vector operations over time series. A typical query for "error rate by service over the last 5 minutes" looks like:

```
sum by (service) (
  rate(http_requests_total{status=~"5.."}[5m])
)
/
sum by (service) (
  rate(http_requests_total[5m])
)
```

Breaking that down: `rate()` converts a counter into a per-second rate over a sliding window (handling resets internally), `sum by (service)` collapses all other label dimensions into one value per service, and the division combines two aggregated vectors into a ratio. The engine should push the `status=~"5.."` filter down to the storage layer rather than pulling unrelated series across the network to discard them, and execute the numerator and denominator sub-queries in parallel.

### Alerting: evaluation, states, dedup, grouping, silences, routing

An alert rule is fundamentally a query plus a threshold plus a required duration: "`error_ratio > 0.02` for 5 minutes." The evaluator runs on a fixed cadence (say every 30-60 seconds) and tracks each rule's series through a small state machine:

```mermaid
flowchart LR
    A["Inactive"] -->|"condition becomes true"| B["Pending"]
    B -->|"condition holds for full duration"| C["Firing"]
    B -->|"condition clears before duration"| A
    C -->|"condition clears"| A
```

The **pending** state exists specifically to avoid paging on a single noisy sample — the condition has to be true continuously for the configured "for" duration before it transitions to **firing** and generates a notification. Once firing, several more stages sit between "condition is true" and "a human's phone buzzes":

- **Deduplication** — the same condition might be detected by multiple rule instances (e.g., a rule evaluated per-region firing in 4 regions from one shared root cause); dedup collapses near-identical alerts into one event.
- **Grouping** — related alerts (say, 30 separate "high latency" firings during one bad deploy) bundle into a single notification with a count and list, instead of 30 separate pages.
- **Silences** — a scoped, time-bounded suppression ("silence `service=checkout` for the next 2 hours during maintenance") that prevents notification without disabling the underlying rule.
- **Notification routing** — a tree of matchers that decides, from labels like `team`, `severity`, and `service`, which on-call schedule, chat channel, or ticketing system an alert lands on.

### Dashboards

Dashboards are, architecturally, a saved collection of query-layer expressions plus a rendering layer, refreshed on an interval (commonly 15-60 seconds). They're read-heavy, bursty (everyone opens the same incident dashboard during an outage), and latency-tolerant compared to alerting, so they're a natural fit for aggressive result caching — and they should never share a query concurrency budget with the alert evaluator, or fifty people refreshing a dashboard mid-incident can starve the evaluations meant to explain it.

### HA of the monitoring system itself

The system watching your fleet cannot itself be a single point of failure, so every stage needs an honest answer to "what happens when this dies." Collectors run in redundant pairs per shard, with the stream processor deduplicating overlapping scrapes. Queue and storage tiers replicate across at least 2-3 nodes or zones so one node failure doesn't lose data mid-flight. The alert evaluator often runs as multiple replicas evaluating the same rules, deduplicated at the alertmanager layer — better to occasionally double-page than have the one evaluator die silently. Many organizations run the monitoring stack in a separate failure domain (cluster, region, sometimes provider) so a regional outage doesn't take down the system meant to report it.

## Trade-offs

| Approach | Write latency | Query latency | Storage cost | Consistency model | Operational burden |
|---|---|---|---|---|---|
| Pull-based scraping (Prometheus-style) | Low, bounded by scrape interval | Fast for recent data; single-node limits at scale | Moderate, local disk per-shard | Eventually consistent across shards | Simple single instance; federation adds complexity |
| Push-based agent pipeline (Datadog-style) | Very low, near-real-time | Fast, dedicated cluster | Higher, vendor multi-tenant cluster | Centrally consistent | Low for the user; high for the vendor |
| Self-hosted distributed TSDB (Cortex/Thanos/M3DB-style) | Low-moderate, extra hop to remote storage | Slower for long ranges over object storage | Lowest per-GB at scale | Tunable, typically eventual for long ranges | High — you own sharding and isolation |
| Managed cloud metrics service (CloudWatch-style) | Moderate, often minute-granularity | Moderate, quota-throttled | Pay-per-metric, expensive at high cardinality | Provider-managed, opaque | Lowest infra burden, least control |

The honest takeaway: self-hosting buys cost control and full visibility into cardinality behavior at the price of owning your own HA story; managed services buy operational simplicity at the price of cost predictability and reduced ability to debug the system mid-incident.

## Failure Modes and Pitfalls

- **Cardinality bombs.** One careless label addition can turn 24,000 series into 48 billion, as shown above. The spike isn't gradual — ingestion memory and index size jump suddenly, taking a shared multi-tenant platform down with it. Enforce hard per-metric and per-tenant series caps, not just dashboards about cardinality.
- **The monitoring system as a co-victim.** If the pipeline shares a network, control plane, or region with the services it watches, a large enough outage takes both down together — right when you need alerting most.
- **Alert fatigue from missing dedup/grouping.** A bad deploy affecting 200 instances, without grouping, pages the on-call 200 times in a minute. The fix is architectural, not "write better rules."
- **Silent gaps mistaken for "all clear."** "No data" and "zero errors" look identical to a rule that only checks a threshold — a target gone dark can hide an outage instead of surfacing one. Rules need explicit staleness/absent-data checks.
- **Clock skew and out-of-order samples.** Collectors with drifted clocks can submit samples that appear to arrive "in the past" relative to already-compacted data; a TSDB intolerant of out-of-order ingestion either drops data or blocks compaction.
- **Query cost run wild.** A badly written aggregation (grouping by a high-cardinality label across a year of raw data) can consume the query engine's resources and starve the alert evaluator — hence the separate concurrency budget mentioned above.
- **Rollup math that silently lies.** Averaging pre-averaged rollups ("average of averages" across uneven bucket sizes) produces subtly wrong numbers for percentile-sensitive metrics like latency.

## Real-World Systems

Prometheus popularized the pull-based, label-oriented metric model that's close to a lingua franca in this space — its data model and query language are why "PromQL-style" gets used generically outside the project itself, and its single-node TSDB is built around append-only chunks and periodic compaction.

For scale beyond one Prometheus node, the ecosystem grew remote-storage extensions — Thanos and Cortex (now largely Mimir) keep Prometheus's collection and query semantics while offloading long-term storage to cheap object storage and adding global query federation across shards, mirroring the tiered retention math above.

Facebook's publicly described Gorilla system (a 2015 engineering paper) originated the delta-of-delta timestamp and XOR value compression covered in this lesson's deep dive, built to keep recent monitoring data resident in memory at a couple of bytes per sample instead of 16.

Commercial platforms like Datadog generally lean push-based, with a locally-running agent aggregating and forwarding metrics, and invest heavily in the alerting layer — dedup, routing, escalation — as a first-class product surface rather than an afterthought.

Uber has published on M3 and M3DB, a horizontally-scalable time-series database handling very high active-series counts with its own sharding and ingest-time aggregation, a public example of the "own your entire stack" end of the trade-off table above.

## Interview Q&A

**Q: Why not just store every metric sample in a general-purpose relational database?**
A relational engine optimizes for random reads/updates and transactional guarantees time-series workloads don't need, and can't get near 1-2 bytes/sample without custom delta encoding — you'd blow the storage budget by 5-10x.

**Q: How would you prevent one noisy team from taking down the shared metrics platform?**
Enforce hard per-tenant limits on active series, ingestion rate, and query concurrency, with fair-share scheduling so one tenant's expensive query can't starve others. Cardinality limits should reject new series past the cap rather than silently keep growing.

**Q: What happens to your alerting rules if the query engine is temporarily overloaded?**
Alert evaluation needs an isolated resource budget separate from dashboard queries so it never gets starved; if a cycle still can't complete in time, the evaluator should surface a meta-alert rather than silently skip it.

**Q: How do you handle a metric whose value briefly goes missing because the target crashed?**
A pure threshold rule can't distinguish "quiet and healthy" from "dead and reporting nothing," so rules need an explicit absent/staleness check, and ingestion should mark a series stale after a missed scrape.

**Q: Walk me through why timestamp compression works so well for regularly-scraped metrics.**
Scrape intervals are a fixed cadence, so the delta between consecutive timestamps is nearly constant; the delta-of-that-delta collapses to zero for most samples, letting encoding spend close to one bit per timestamp instead of 8 bytes.

**Q: How would you scale write throughput past what a single storage node can absorb?**
Shard series across nodes by a hash of the series identifier, so a given series always lands on the same shard for writes and reads; aggregation queries fan out to all relevant shards and merge at the query layer.

**Q: What's the tradeoff between pull and push collection for a fleet of ephemeral serverless functions?**
Pull assumes a target lives long enough to be scraped on schedule; a function that runs 200ms and exits never gets scraped, so push (or a briefly-buffering push gateway) is the only model that captures it at all.

**Q: How do you keep a single bad deploy from generating hundreds of duplicate pages?**
Group alerts at the notification layer by a shared label (`deployment_id`) so the alertmanager emits one notification with "37 instances affected" instead of 37 pages, and dedup so identical firings collapse into one.

## Glossary

| Term | Common misconception | Precise definition |
|---|---|---|
| Series (time series) | "A metric" | The unique combination of a metric name plus one specific label-value set; one metric name can expand into thousands of series. |
| Cardinality | Just "how many metrics we have" | The number of distinct label-value combinations a metric produces; high cardinality stresses indexing and memory, not just disk. |
| Counter | Any number that measures "how many" | A monotonically non-decreasing value (resets only on restart) — you almost always query its `rate()`, not its raw value. |
| Gauge | Same as a counter | An instantaneous value that can freely increase or decrease between samples (queue depth, memory usage). |
| Downsampling | "Just deleting old data" | Replacing high-resolution samples with lower-resolution aggregates (e.g., 15s → 1h) that summarize rather than discard history. |
| Pending / Firing | An alert either "is happening" or "isn't" | Lifecycle states: pending means the condition just became true and is waiting out a required duration; firing means that duration elapsed and notification is warranted. |
| Silence | Same as disabling a rule | A scoped, time-bounded suppression of *notifications* for matching alerts — the rule keeps evaluating and firing, it just doesn't notify during the window. |
| Push gateway | A general metrics ingestion API | An intermediary letting short-lived jobs push a final value so a subsequent scrape can still retrieve it, bridging push data into a pull-based model. |
| XOR compression | A generic "zip" of the data file | XOR-ing each sample's value against the previous sample's bit pattern; consecutive values are usually close, so the result has long zero runs that compress trivially. |
| Delta-of-delta encoding | Storing "the difference" between timestamps | Storing the difference *between successive timestamp deltas*, which collapses to near-zero for a fixed scrape interval and compresses far better than first-order deltas. |

## Further Reading

- [Prometheus documentation — metric types and data model](https://prometheus.io/docs/concepts/metric_types/) — the canonical reference for the counter/gauge/histogram model this lesson builds on.
- ["Gorilla: A Fast, Scalable, In-Memory Time Series Database" (Facebook, VLDB 2015)](https://www.vldb.org/pvldb/vol8/p1816-teller.pdf) — the original paper describing delta-of-delta timestamp and XOR value compression for time-series data.
- [Prometheus — Storage internals](https://prometheus.io/docs/prometheus/latest/storage/) — how Prometheus's local TSDB organizes append-only blocks and compaction.
- [Thanos documentation](https://thanos.io/tip/thanos/quick-tutorial.md/) — an open-source example of extending a Prometheus-style system with object-storage-backed long-term retention and global query federation.
- [Grafana Mimir documentation](https://grafana.com/docs/mimir/latest/) — a horizontally scalable, multi-tenant long-term storage backend built around Prometheus's data model and query language.
- [Uber Engineering — "M3: Uber's Open Source, Large-scale Metrics Platform"](https://www.uber.com/blog/m3/) — a public account of building a high-cardinality, horizontally sharded time-series storage system at large scale.
- [Google SRE Book — "Monitoring Distributed Systems"](https://sre.google/sre-book/monitoring-distributed-systems/) — foundational guidance on the four golden signals and designing alerting that avoids fatigue.
