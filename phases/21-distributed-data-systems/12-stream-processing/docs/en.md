# Stream Processing

> A stream is a database whose writes haven't been batched yet.

**Type:** Learn
**Prerequisites:** Batch Processing
**Time:** ~50 min

---

## Source

This lesson is an original explanation of the ideas covered in **Chapter 12** of *[Designing Data-Intensive Applications](https://dataintensive.net/) (2nd ed.)* by Martin Kleppmann (O'Reilly, 2020). No text from the book is reproduced here — the prose, examples, and diagrams below are an independent teaching adaptation written for this course. For the definitive, in-depth treatment, read the chapter itself.

---

## The Problem

You are about to add a "recommended for you" feature to a product page. The obvious plan is a nightly batch job: dump the orders table, join it against the catalog, rank, write results back. It works, and then a product manager asks why a purchase made this morning doesn't affect what a customer sees this afternoon. You explain that the job runs at 2 a.m. They ask if it can run every five minutes instead. You try it, and now the job barely finishes before the next one starts, the warehouse is under constant load from repeated full scans, and half the "updates" are recomputing rows that never changed. Batch processing was never built for freshness measured in seconds — it was built for throughput measured in hours.

At the same moment, a different problem is brewing in your services layer. An order-service writes a row to Postgres and then calls the shipping-service, the invoicing-service, and the analytics pipeline, each over its own network call. One of those calls fails, or the process crashes between the database commit and the second call, and now your systems permanently disagree about how many orders exist. Nobody caused this on purpose — it is the direct, mechanical consequence of treating "update my own state" and "tell everyone else" as two separate operations with no shared failure boundary.

Both problems are really the same problem: you have data that changes continuously, and you are treating "continuously" as a scheduling inconvenience rather than as the actual shape of the data. This lesson teaches you a different frame — treat change itself as a durable, ordered, replayable sequence of events, and build both your integration layer and your analytics layer as processors that consume that sequence. Get this right and cache invalidation, cross-service consistency, real-time analytics, and audit trails stop being four separate hard problems and become four views onto the same underlying mechanism.

---

## The Concept

### Transmitting event streams

Every stream-processing system starts with the same question: how does an event produced by one part of your system get delivered to another? The naive answer — have the producer call the consumer directly, over HTTP or RPC — works for demos and fails in production. If the consumer is down, the event is gone. If the consumer is slow, the producer either blocks or drops messages. If you add a second consumer, the producer now needs to know about it and call it too. Direct messaging couples the liveness of the producer to the liveness of every consumer, which is exactly the kind of coupling distributed systems are supposed to eliminate.

The fix is to put a broker in the middle: a dedicated service whose only job is to accept events from producers and hand them to consumers, decoupled in time. Producers write and move on. Consumers read whenever they're ready. The broker absorbs the mismatch. But "put a broker in the middle" hides an important design fork, because there are two fundamentally different philosophies for what that broker does with a message after it's delivered.

The first philosophy comes from traditional message queues — AMQP brokers like RabbitMQ, and JMS-based systems common in enterprise Java stacks. In this model, a message is a task: it gets routed to one consumer (or one consumer per queue), that consumer acknowledges it, and then the broker deletes it. If you need ten different services to react to the same event, you either fan the message out to ten queues at publish time or you accept that once a message is consumed, it's gone. This model is excellent for work distribution — you don't want two workers processing the same payment — but it is a poor fit for anything that looks like "let many independent readers replay history," because history is exactly what gets thrown away.

The second philosophy is the log-based broker, the model popularized by Kafka and mirrored by systems like Amazon Kinesis and Pulsar. Here, a message isn't deleted on consumption — it's appended to a durable, ordered, append-only file (the log) and stays there until a retention policy removes it. Consumers don't "take" a message; they track their own position (an offset) in the log and read forward from it. This single change in ownership — the broker owns durability, the consumer owns position — is what makes a **Event Log** fundamentally different from a queue: many independent consumer groups can replay the same history at their own pace, a new consumer can be added at any time and start from offset zero, and a consumer that crashes just resumes from its last committed offset instead of losing state.

```mermaid
flowchart LR
    P["Producer"] --> B1["JMS or AMQP broker"]
    B1 --> C1["Consumer acks and message is deleted"]
    P --> B2["Log based broker"]
    B2 --> L["Append only partitioned log"]
    L --> C2["Consumer group A reads from its offset"]
    L --> C3["Consumer group B reads from its own offset"]
```

The practical consequence of choosing a log is that you get replayability almost for free. Deploy a bug in a downstream consumer, fix it, and just rewind its offset — the events are still sitting in the log, untouched by every other consumer. Try that with a classic queue and the messages are simply gone once acknowledged.

Logs don't scale as a single append-only file forever, though — one machine, one disk, one writer becomes the bottleneck. So log-based brokers **partition** the log: a topic is split into many independent, ordered partitions, each of which can live on a different broker node and be written and read in parallel. Ordering is guaranteed only within a partition, not across the whole topic, which is why the partitioning key matters enormously — if you need all events for a given user or order to be processed in the order they happened, they must land in the same partition, typically by hashing that key.

```mermaid
flowchart TD
    T["Topic order events"] --> P0["Partition 0 hash range A"]
    T --> P1["Partition 1 hash range B"]
    T --> P2["Partition 2 hash range C"]
    P0 --> CG1["Consumer 1 in group"]
    P1 --> CG2["Consumer 2 in group"]
    P2 --> CG3["Consumer 3 in group"]
    CG1 --> OFF["Committed offsets stored per partition"]
    CG2 --> OFF
    CG3 --> OFF
```

**Worked example: sizing a consumer group against partitions.** Say your `order-events` topic has 12 partitions, and each partition can sustain 4,000 events/sec of processing throughput on one consumer thread, for a topic-wide ceiling of 48,000 events/sec. Your order volume peaks at 30,000 events/sec, so 12 partitions is comfortable headroom — but only if your consumer group actually has enough members. A single-consumer group processing all 12 partitions serially caps out at 4,000 events/sec, nowhere near enough. You need at least `30,000 / 4,000 = 7.5`, so 8 consumers in the group, each assigned 1–2 partitions (12 partitions ÷ 8 consumers doesn't divide evenly, so the rebalance algorithm gives 4 consumers 2 partitions each and 4 consumers 1 partition each). Add a 9th consumer and it sits idle forever — a partitioned log can never have more *active* consumers in a single group than it has partitions, because a partition is the unit of assignment, not the individual message.

An unbounded log is a disk-space problem waiting to happen, so retention has to be a deliberate decision, not an afterthought. The default policy is time- or size-based deletion: keep the last 7 days, or the last 500 GB, whichever comes first. But there's a second retention policy that matters far more for the database-integration use cases in the next section: **log compaction**. Instead of deleting by age, a compacted topic retains just the *latest* write per key and discards that key's older values, forever, as a background process. This turns the log into something you can use as a durable, replayable snapshot of "current state per key" — replay a compacted topic from the start and you reconstruct the latest value of every key that ever appeared, without needing to keep every historical update indefinitely.

| Retention policy | Keeps | Good for |
|---|---|---|
| Time-based (e.g. 7 days) | Every event, until it ages out | Event history, replay after outages, audit windows |
| Size-based (e.g. 500 GB) | Every event, until space runs out | Same as above, bounded by disk |
| Log compaction | Latest event per key, forever | Rebuilding current-state tables, changelog topics, restoring caches |

One more mechanical detail worth internalizing: a log-based broker's durability model relies heavily on sequential disk writes and OS page-cache reads rather than random-access database indexes. Appending to the end of a file and reading sequentially from a known offset are both about as fast as a disk can go — this is why log-based brokers can sustain throughput an order of magnitude higher than a queue built on a general-purpose database table, and why "just persist it in a normal message table" rarely scales the way people hope.

### Databases and streams

Once you have a durable, ordered, replayable log, a second and arguably more important use case opens up: using it to keep every downstream copy of your data honest.

Go back to the order-service that writes to Postgres and then calls three other services. This is the **dual-write problem**: two systems (the database and the message/notification calls) are being updated as if they were one atomic operation, but there is no transaction spanning both. Crash after the commit but before the second call, and the database says the order exists while nothing downstream ever hears about it. Fail the second call and retry blindly, and you might double-notify. There is no way to make this reliable by adding more retries or more careful error handling in application code, because the fundamental issue is architectural: you're relying on two independent systems to agree about an event that only one of them durably recorded.

```mermaid
sequenceDiagram
    participant App as Order service
    participant DB as Primary database
    participant MQ as Notification call
    App->>DB: Commit order row
    DB-->>App: Commit acknowledged
    App--xMQ: Process crashes before this call
    Note over App,MQ: Database has the order. Shipping never finds out.
```

The fix is to stop treating the database write and the notification as two separate operations and instead make the database's own write-ahead log the single source of truth for "what changed." **Change Data Capture** (CDC) is the practice of tapping a database's internal replication log or transaction log and turning every row-level insert, update, and delete into an event on a stream. Instead of the application code being responsible for telling every downstream system about a change, downstream systems subscribe to the CDC stream and observe every committed change exactly once, in commit order, with no separate call to forget. The dual-write problem disappears because there is only one write — the database commit — and everything else is a consumer of the log that write already had to go through.

```mermaid
flowchart LR
    A["Order service writes to primary DB"] --> W["Database write ahead log"]
    W --> CDC["Change data capture connector"]
    CDC --> K["Partitioned changelog topic"]
    K --> S1["Search index updates"]
    K --> S2["Analytics warehouse"]
    K --> S3["Cache invalidation"]
```

CDC gives you a changelog of what a table *became*, derived after the fact from row mutations. **Event sourcing** takes a more radical version of the same idea and applies it at the application-design level: instead of storing current state and mutating it, you store the sequence of things that *happened* — the events — as the only source of truth, and derive current state by replaying them. This forces a useful discipline: a **command** is a request that might be rejected (`WithdrawFunds`, which fails on insufficient balance), while an **event** is a fact that already happened and can never be un-happened (`FundsWithdrawn`). Once a command is validated and accepted, it produces one or more events, and those events — never the command — are what gets persisted and replayed.

The deep insight tying CDC and event sourcing together is this: **state is nothing more than the integral of a stream of changes over time**, in the same sense that a bank balance is the running sum of every deposit and withdrawal that ever posted to the account. A materialized table, a cache, a search index — every one of them is a *view*, a fold over an event stream up to "now." That reframing is what makes replay so powerful: if the view is wrong, or a downstream schema changes, or a bug corrupted a derived table, you don't patch the symptom — you rebuild the view from the immutable log of events, the same way you'd re-run a batch job over raw input files.

That last property — the log's **immutability** — is also what makes this style of architecture valuable for compliance and **auditability**, not just for freshness. A row that has been updated in place tells you the current value and nothing else; an append-only sequence of events tells you the current value *and* the entire history of how it got there, who changed what, and when — which is precisely what regulators, incident responders, and "why does this number look different than yesterday" investigations actually need.

| Approach | What's stored | What you get |
|---|---|---|
| Mutable table + application-level calls | Current row only | Fast reads, but dual-write risk and no history |
| CDC on top of existing mutable table | Row-level change events, derived from the WAL | Reliable propagation without changing app code, partial history |
| Event sourcing | The events themselves, state is derived | Full history, replayable, but requires redesigning writes around commands/events |

### Processing streams

With a durable stream in hand, a **Stream Processor** is the piece of software that reads events continuously, does something with each one, and either emits derived events to another stream or writes results into a queryable store. Three broad categories of "does something" show up repeatedly in practice. **Complex event processing (CEP)** looks for patterns across many events — "three failed logins followed by a password reset within ten minutes" — and emits an alert when the pattern matches. **Stream analytics** computes rolling aggregates — request rate, p99 latency, error count — typically over a moving time window, for dashboards and alerting. **Materialized view maintenance** is the generalization of the CDC pipeline above: continuously fold an event stream into an up-to-date, query-optimized copy of derived state, whether that's a cache, a search index, or a denormalized reporting table.

All three categories run into the same foundational question the moment your data isn't perfectly ordered and instantaneous: *whose clock are you trusting?* **Event time** is when the thing actually happened — the timestamp a mobile client attached when the user tapped a button. **Processing time** is when your stream processor happens to observe that event. These two clocks are never the same in a real system: a mobile client can be offline for ten minutes and then flush a batch of buffered taps all at once, a network partition can delay a whole partition's worth of events by seconds, and clock skew between machines is a fact of life, not an edge case. An event that arrives well after the window it logically belongs to has already closed is a **straggler event**, and every windowed computation has to make an explicit decision about what to do with stragglers: wait longer before closing a window (at the cost of freshness), emit a corrected result when the straggler finally shows up (at the cost of "the number changed after we published it"), or drop it and accept a small, bounded amount of undercounting. There is no option that avoids this trade-off entirely — pretending event time and processing time are the same thing just means you've picked "drop stragglers silently" without deciding to.

**Worked example: choosing a watermark delay.** Suppose your mobile clients' events arrive with a P99 network-plus-buffering delay of 45 seconds relative to event time, but a P99.9 delay of 6 minutes (from clients that were briefly offline). If you set your watermark — the threshold after which a window is considered "closed" — at 45 seconds, roughly 1 in 100 events shows up after their window has already been finalized and either gets dropped or triggers a correction. If you set the watermark at 6 minutes instead, that late-arrival fraction drops to roughly 1 in 1,000, but every window's result is now delayed by up to 6 minutes before anyone can trust it as final — for a fraud-detection use case that might be fine, for a "live viewer count" dashboard it probably isn't. The right watermark is a business decision about acceptable staleness versus acceptable inaccuracy, not a constant you can look up.

Once you've picked how to handle time, you need to decide how to *group* events for aggregation, since "sum everything ever" isn't useful — you want the count in some bounded, meaningful slice of time. Four window shapes cover almost everything you'll build:

| Window type | Boundaries | Example use |
|---|---|---|
| Tumbling | Fixed size, non-overlapping, back-to-back (e.g. every 1 minute) | "Requests per minute" dashboard tile |
| Hopping | Fixed size, overlapping, advances by a step smaller than the size (e.g. 5-minute window, 1-minute hop) | Smoothed "trailing 5-minute error rate," updated every minute |
| Sliding | Continuously recomputed for every new event, not on a fixed clock tick | "Alert if more than 5 errors occurred in any 10-second span" |
| Session | Boundaries defined by a gap in activity, not by clock time | "Group a user's clicks into one browsing session, closed after 30 minutes idle" |

Aggregation within a single stream only gets you so far — most useful stream computations are joins, and stream joins come in three flavors that fail differently if you mix them up. A **Stream-Stream Join** correlates two live event streams within a bounded time window — think "match a `click` event to a `purchase` event from the same user within 10 minutes to compute conversion." Both sides are unbounded and arriving continuously, so the processor buffers recent events from both streams in local state for the length of the window; events arriving after their join partner's window has closed simply won't match — the straggler problem again, now with a business consequence (an undercounted conversion) instead of just an undercounted metric. A **Stream-Table Join** enriches a fast-moving stream against a slower-changing reference table — attaching a user's current tier or region to every page-view event as it flows past. That table is usually a local, continuously-updated cache fed by a CDC stream off the source-of-truth table, precisely so the join avoids a network call per event. A **table-table join** is the simplest case: both sides are derived, slowly-changing materialized views, and the join itself produces another materialized, continuously-maintained view rather than a stream of transient events.

```mermaid
flowchart TD
    CS["Click event stream"] --> J["Stream stream join within 10 minute window"]
    PS["Purchase event stream"] --> J
    J --> CV["Conversion event emitted"]
    PVS["Page view stream"] --> ST["Stream table join"]
    UT["User profile table fed by CDC"] --> ST
    ST --> ENR["Enriched page view event"]
```

**Worked example: sizing stream-stream join state.** Your click-to-purchase join uses a 10-minute window and your site does 2,000 clicks/sec at peak. Each buffered click record is roughly 200 bytes once you keep the join key, timestamp, and a small payload. State to retain at any instant is `2,000/sec × 600 sec × 200 bytes = 240,000,000 bytes ≈ 229 MB` just for the click side of the join — and you need this held in fast local state (in-memory or embedded key-value store) for every parallel instance of the join operator, not shared across a slow network round-trip, or the join can't keep up with the incoming rate. Double the window to 20 minutes and you've roughly doubled the memory footprint per operator instance — window length is a direct, linear cost, not a free knob.

The last piece is fault tolerance, because a stream processor that loses state or double-emits results on every restart isn't actually usable in production. There are two broad execution strategies. **Microbatching** — the strategy used by systems like Spark Streaming in its classic mode — carves the continuous stream into small, fixed-size batches (say, every 1–2 seconds) and processes each one as a self-contained batch job, reusing all of batch processing's fault-tolerance machinery (retry the whole batch on failure) at the cost of adding that batch interval as a floor on latency. True per-event stream processors instead rely on **checkpointing** — periodically recording a consistent snapshot of both the input offsets consumed so far and the operator's internal state, so that after a crash, the processor resumes from the last checkpoint rather than from the beginning of time.

Checkpointing alone still leaves a gap: replaying from the last checkpoint after a crash will re-process events that were already partially handled, which means every downstream write has to tolerate being applied more than once. This is why **idempotent writes** matter as much as checkpointing does — a write is idempotent if applying it twice has the same effect as applying it once, typically achieved by keying the write on a unique event ID and using an upsert or a conditional write instead of a blind append or increment. Put checkpointing (never lose your place) together with idempotent writes (never let a replay corrupt the result) and you get **Exactly-Once Semantics** for the pipeline as a whole — not because failures stop happening, but because the combination of "resume from a consistent checkpoint" and "re-applying the same event is a no-op" makes duplicate delivery invisible to anyone reading the output. It's worth being precise about what this actually guarantees: the underlying network and broker still operate with at-least-once delivery — messages can and will be redelivered — exactly-once is an *effect*, achieved at the processing and sink layer, not a claim that duplicates never occur on the wire.

**Worked example: exactly-once via idempotency keys.** A payment-processing consumer reads from a partition, crashes mid-batch after writing 40 of 100 pending charge records to its output table but before committing its checkpoint. On restart, it resumes from the last committed offset and re-processes all 100 events, including the 40 it already wrote. If the output write is `INSERT INTO charges (event_id, amount) VALUES (...)` with `event_id` as a unique key and an `ON CONFLICT DO NOTHING` clause, the 40 duplicate inserts are silently rejected by the constraint and the remaining 60 succeed — the end state is identical to a clean, single run. Without the unique constraint on `event_id`, those same 40 events would post as duplicate charges, and no amount of "just be careful with the checkpoint timing" fixes that, because the failure window between "checkpoint" and "process" can never be fully closed — only made safe to repeat.

---

## Key Terms

| Term | What people say | What it actually means |
|------|----------------|----------------------|
| **Event Log** | Immutable history | An append-only ordered sequence of events (Kafka, Kinesis); the source of truth for stream systems. |
| **Stream Processor** | Continuous compute | A system that reads events from a log, maintains state, and emits derived events or writes to sinks. |
| **Stream-Table Join** | Enrich on the fly | Join a stream of events against a slowly-changing table (users, products) to enrich each event with context. |
| **Stream-Stream Join** | Windowed correlation | Join two streams within a time window (e.g. click + buy within 10 min). Requires careful windowing and out-of-order handling. |
| **Exactly-Once Semantics** | The hard one | No duplicate, no loss — implemented with idempotent sinks and transactional output, not by simply saying 'don't fail'. |

---

## Exercises

**Easy:** Sketch a Kafka topic layout for an 'order' pipeline. How many topics, what partitioning key, what retention?

**Medium:** Design a stream-table join that enriches page-view events with the viewer's profile. How do you handle a profile update mid-session?

**Hard:** Implement a stream-stream join that detects 'login from new country within 5 minutes of password change'. What is the windowing, and what is the failure mode?

---

## Further Reading

- [Designing Data-Intensive Applications (2nd ed.) — Martin Kleppmann, O'Reilly 2020](https://dataintensive.net/) — the source of this chapter. Read the entire book; it is the single best foundation for any data-systems work.
- The companion lessons in this phase cover the same ground from a systems-design perspective; work through them in order (Ch 1 → Ch 14) for the most coherent build-up.
- Phase 4 lessons (Databases & Storage) and Phase 6 (Scalability) put this theory into production-tooling context.
