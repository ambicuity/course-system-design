# A Philosophy of Streaming Systems

> Batch is a stream with a long window. Streams are batches with short ones.

**Type:** Learn
**Prerequisites:** Stream Processing
**Time:** ~40 min

---

## Source

This lesson is an original explanation of the ideas covered in **Chapter 13** of *[Designing Data-Intensive Applications](https://dataintensive.net/) (2nd ed.)* by Martin Kleppmann (O'Reilly, 2020). No text from the book is reproduced here — the prose, examples, and diagrams below are an independent teaching adaptation written for this course. For the definitive, in-depth treatment, read the chapter itself.

---

## The Problem

You are about to add a search index, a cache, a recommendation feature, and an analytics dashboard on top of your production database. Each one needs a slightly different view of the same underlying data — the search index wants a denormalized document per product, the cache wants hot keys pre-joined, the analytics job wants hourly rollups, the recommender wants a graph. Your first instinct is to query the primary database from each of these consumers, on a schedule or on demand. Within a quarter you have a dozen cron jobs and services all hitting the same tables, all slightly out of sync with each other, and nobody can tell you with confidence whether the number on the dashboard matches what is actually in the cart right now.

The naive fix is to wrap every cross-system update in a distributed transaction, so the database, the search index, and the cache all commit together or not at all. This sounds correct and is almost never what production systems do, because two-phase commit across heterogeneous storage engines is slow, fragile under partial failure, and often unavailable as an API in the first place — you cannot two-phase-commit into Elasticsearch or Redis. So you fall back to best-effort dual writes: write to the database, then write to the index, and hope nothing crashes in between. It will crash in between, at the worst possible moment, and now your index silently disagrees with your source of truth with no error raised anywhere.

This lesson is about the alternative architecture that has emerged across the industry for exactly this problem: treat every derived system not as an independent database you update by hand, but as a subscriber to an ordered log of what happened. Once you see systems this way, distributed transactions stop being the tool you reach for, backfills and schema changes stop being terrifying, and "is this dashboard right?" becomes a question with a precise, checkable answer instead of a shrug.

---

## The Concept

### Systems of record and derived data

Every durable piece of state in your architecture falls into one of two categories, and confusing the two is where most streaming architectures go wrong.

A **system of record** holds the authoritative version of a fact. If there is a disagreement between the system of record and anything else, the system of record wins by definition — it is not derived from anything, it is where the fact was born. An order-processing service's orders table, a ledger of account balances, a user's profile fields as entered by the user: these are systems of record. When you write to one, you are not computing anything, you are recording that something happened.

**Derived data** is anything that can be recomputed, in full, from a system of record (or from several of them) by applying a deterministic transformation. A search index built from product rows, a cache of a user's order count, a materialized "top ten trending items" list, a fraud score computed from recent transactions — all of these are derivations. If you deleted a derived dataset and reran the pipeline that built it, you would get the same data back (modulo ordering details you control). This reproducibility is the whole point: derived data can be thrown away and rebuilt without loss, because the loss-bearing information lives somewhere else.

The practical consequence is that you should never let a derived dataset drift into being treated as authoritative. The moment someone starts hand-editing the search index because "the database is wrong," you have created a second system of record with no clear reconciliation path, and the two will diverge forever. Keep a hard line: one system of record per fact, arbitrarily many derived views, and every derived view traceable back to a deterministic function of the record.

### Unbundling the database

A traditional relational database bundles several jobs into one process: it stores rows durably, maintains secondary indexes, materializes views, caches hot pages in memory, and answers queries by combining all of the above. That bundling is convenient when one engine can do everything, and it is exactly the coupling that breaks down once your search index needs a different data structure than your OLTP store, your cache needs a different eviction policy than your durability layer, and your analytics warehouse needs a columnar layout your row store cannot provide efficiently.

Unbundling the database means recognizing that "index maintenance" and "storage" are logically separate concerns that happen to live in the same binary in a conventional database, and building your architecture so that each concern can be handled by the tool best suited to it — while keeping them synchronized the way the database's internal index maintenance code keeps a B-tree index synchronized with the underlying table: automatically, deterministically, and continuously, in response to every write.

Internally, a database's own secondary-index maintainer is a tiny streaming system: every insert into the primary table triggers an update to the index, in the same order, without the application ever asking for it. Unbundling takes that same idea and exposes it at the architecture level: the source of truth publishes every change as an event, and every derived system — search index, cache, warehouse, recommender — consumes that event stream independently and updates itself. You get the specialization benefits of separate engines without giving up the synchronization guarantees that made the monolithic database trustworthy.

```mermaid
flowchart LR
    A["System of record"] --> B["Change event log"]
    B --> C["Search index"]
    B --> D["Cache"]
    B --> E["Analytics warehouse"]
    B --> F["Recommendation graph"]
```

### Dataflow through an organization

Zoom out from a single service and the same pattern repeats at the scale of an entire company. Different teams own different systems of record — billing owns invoices, catalog owns products, fulfillment owns shipments — and every other team needs a view derived from combinations of these. Without a shared convention, each consuming team ends up polling the owning team's database or API on its own schedule, invents its own retry and backfill logic, and silently falls behind or duplicates work when something changes upstream.

The organizational fix mirrors the single-service fix: each team that owns a system of record publishes a stream of the changes to that record, and any other team that needs a derived view subscribes to that stream and builds its own copy, in its own storage engine, at its own pace. The catalog team does not need to know that the recommendation team is consuming its product-change stream, and the recommendation team does not need write access to the catalog database — it only needs a deterministic function from "stream of product events" to "graph edges." This is the same separation of concerns you enforce inside one service, applied at the boundary between teams, and it is why streaming platforms tend to become the connective tissue of a company's entire data infrastructure rather than a feature of any one application.

### The log as a coordination backbone

The mechanism that makes all of this practical is the append-only log: an ordered, durable, replayable sequence of events, partitioned for throughput but totally ordered within each partition. A log gives you three properties ad hoc messaging does not: every consumer sees events in the same order the producer wrote them within a partition, a consumer can fall behind and catch up later by replaying from an offset, and a new consumer can join at any time and process the entire history from the beginning, not just events emitted after it subscribed.

That last property is what removes the need for distributed transactions between the system of record and its derived views. You are not trying to atomically update two different storage engines in lockstep; you are making one engine (the log) the single point of ordering truth, and letting every downstream engine consume from it independently, at its own pace, with its own retry semantics, converging to the same result because the input is the same ordered sequence. Consistency between the database and the search index is no longer a distributed-transaction problem — it is a "did the consumer process every event in order" problem, which is vastly easier to reason about and to monitor with a simple lag metric.

```mermaid
sequenceDiagram
    participant Producer as "Order service"
    participant Log as "Ordered event log"
    participant Search as "Search index consumer"
    participant Cache as "Cache consumer"

    Producer->>Log: "Append OrderPlaced offset 501"
    Log-->>Search: "Deliver offset 501"
    Log-->>Cache: "Deliver offset 501"
    Search->>Search: "Update index, commit offset 501"
    Cache->>Cache: "Update cache, commit offset 501"
    Note over Search,Cache: "Both converge on the same input, independently, no shared transaction"
```

### Deterministic reprocessing

None of this works unless the transformation from event stream to derived view is deterministic — the same sequence of input events must always produce the same output state, regardless of which machine runs it or how many times it is retried. Nondeterminism sneaks in through unguarded sources: reading the current wall-clock time inside a transformation, iterating over a hash map in an order that varies by process, calling out to a random-number generator without a fixed seed, or depending on which replica happens to answer a lookup first.

Once your transformations are deterministic, reprocessing becomes a safe, boring operation instead of a risky one. Find a bug in the code that builds your search index, and you do not need to reason about partial corrections — spin up a new consumer, point it at offset zero, let it rebuild the index from scratch in a new location, and cut traffic over once it catches up to the live tail. The old, buggy index gets deleted. This is only safe because replaying the identical event history through the corrected code is guaranteed to produce the identical, correct result every time.

**Worked example: reprocessing throughput and downtime-free backfill.**
Suppose your event log holds 2.4 billion historical events and a single consumer instance can process 40,000 events/sec end to end (deserialize, transform, write). A full serial replay takes:

```
2,400,000,000 events / 40,000 events/sec = 60,000 seconds ≈ 16.7 hours
```

That is too slow if you want same-day cutover. But the log is partitioned — say into 24 partitions — and consumption within a partition is ordered while partitions are independent of each other, so you can run 24 parallel consumer instances, one per partition, each handling roughly 100 million events:

```
100,000,000 events / 40,000 events/sec ≈ 2,500 seconds ≈ 42 minutes
```

You rebuild the entire derived view in under an hour instead of overnight, and — critically — the old view keeps serving live traffic the whole time because you built the new one alongside it rather than in place. This is the direct payoff of deterministic reprocessing plus a partitioned log: reprocessing time becomes a capacity-planning number, not a source of downtime risk.

### Lambda architecture

The **Lambda / Kappa Architecture** question is really a question about how to get both correctness over the full history and low latency on recent data, without writing your business logic twice by accident.

The Lambda approach keeps two parallel pipelines reading the same input: a batch layer that periodically recomputes derived views from scratch over the complete historical dataset (correct but slow, hours of lag), and a speed layer that processes only the most recent events with a stream processor to fill the gap the batch layer hasn't caught up to yet (fast but potentially approximate). Queries merge results from both layers: the batch view for anything older than its last run, the speed-layer view for the recent window. This works, and many production systems run exactly this way, but it has a structural cost: you implement, test, and maintain the same business logic twice, once per framework, and the two implementations drift — different edge-case handling, different bugs, different late-data semantics — because keeping two independent codebases behaviorally identical over years of changes is genuinely hard.

```mermaid
flowchart TD
    Src["Raw event log"] --> Batch["Batch layer: recompute from full history every few hours"]
    Src --> Speed["Speed layer: stream processor over recent events"]
    Batch --> Merge["Query-time merge"]
    Speed --> Merge
    Merge --> Out["Serving layer"]
```

### Kappa architecture

The Kappa approach removes the second codebase: there is one stream-processing pipeline, and "batch" is just what you call it when that same pipeline reads from the beginning of a sufficiently long-retained log instead of from the live tail. Reprocessing a Kappa pipeline means running a second instance of the identical stream-processing code against historical offsets, exactly as described above, and cutting over once it catches up — not writing and maintaining a separate batch job.

Kappa is simpler whenever your stream processor is expressive enough to handle both the historical-correction case and the low-latency case with the same code, and whenever log retention is long enough (or snapshotting cheap enough) to make full reprocessing tractable. It fits worse when the two workloads genuinely need different computational models — some algorithms are dramatically more efficient with random access to the full dataset than as an incremental streaming computation, and forcing them into streaming form costs more than it saves.

| Dimension | Lambda architecture | Kappa architecture |
|---|---|---|
| Codebases to maintain | Two (batch + stream) | One (stream only) |
| Correctness source | Batch layer, recomputed periodically | Single pipeline, reprocessed on demand |
| Low-latency source | Speed layer | Same pipeline, live tail |
| Risk of logic drift | High — two implementations to keep in sync | Low — one implementation |
| Best fit | Algorithms cheap in batch, expensive incremental | Algorithms that streamify well |
| Operational surface | Two schedulers, two failure domains | One runtime, one failure domain |

### Reprocessing as the path to schema evolution

The same replay mechanism that lets you fix bugs also answers a more common problem: how do you change what a derived view contains without a risky in-place migration? Instead of an ALTER-TABLE-style migration against a live derived store, you write a new version of the transformation code, run it as a brand-new consumer starting from offset zero, let it build a complete new copy of the derived view under the new schema, validate it against the old one, and flip a router to point reads at the new copy. The old copy stays around until you are confident, then gets deleted. Because the source log is immutable and complete, "changing the schema of a derived view" and "building a derived view for the first time" are the same operation — so you get to practice schema changes constantly instead of treating them as rare, high-stakes events.

### End-to-end correctness

Every mechanism above buys you consistency inside your own pipeline — but pipelines don't operate in a vacuum. A retried network call, a client that resubmits after a timeout, a consumer that reprocesses a partition after a crash: all of these can cause the same logical action to be applied more than once, and no amount of exactly-once machinery inside your message broker can fix a problem that is actually happening at the edges, outside the broker's view.

### Idempotence and deduplication identifiers

The workable fix is to make operations naturally safe to repeat, or to make repetition detectable. An operation is idempotent when applying it twice produces the same state as applying it once — "set balance to $500" is idempotent, "add $500 to balance" is not. Where the operation itself can't be made idempotent, attach a unique identifier to each logical attempt (a client-generated request ID, an event ID carried through the whole pipeline) and have the receiving system check "have I already committed this ID?" before applying the effect, atomically with applying it. This is deduplication by identifier, and it has to happen at the actual point where an irreversible side effect occurs — charging a card, sending an email, decrementing inventory — not one layer removed from it, because a duplicate that gets deduplicated everywhere except the one place that matters is not deduplicated at all.

**Worked example: a retried payment without and with a dedup identifier.**
A client submits `ChargeCard(amount=$50)`, the server processes it and charges the card, but the response is lost to a network blip before the client sees it. The client's retry logic, seeing no acknowledgment within its 3-second timeout, resubmits the identical request.

```
t=0.0s   Client -> Server: ChargeCard($50)
t=0.4s   Server charges card successfully
t=0.6s   Response lost in transit
t=3.0s   Client times out, retries: ChargeCard($50)
t=3.2s   Server charges card AGAIN — customer billed $100 for a $50 order
```

Now attach a client-generated idempotency key to the request, and have the server persist "key X → result" atomically with the charge:

```
t=0.0s   Client -> Server: ChargeCard($50, key="req-91a2")
t=0.4s   Server charges card, atomically stores (req-91a2 -> success)
t=0.6s   Response lost in transit
t=3.0s   Client retries: ChargeCard($50, key="req-91a2")
t=3.05s  Server finds key req-91a2 already committed, returns prior result, does NOT re-charge
```

The customer is billed $50 exactly once, and the client's blind retry logic did not need to become smarter — the safety moved to the one place where it can actually be enforced.

### The end-to-end argument

This is a specific case of a general principle: a guarantee is only real if it holds at the layer where the application actually cares about it. A network protocol can guarantee delivery to a socket; a message broker can guarantee delivery to a consumer process; neither can guarantee the consumer's business logic actually completed and durably committed its effect, because the consumer can crash after receiving the message but before finishing its work. If you need "this side effect happens exactly once" from the business's point of view, that guarantee has to be implemented at the business logic layer — using idempotence and dedup identifiers as above — regardless of how many "exactly-once" features the transport layers underneath advertise. Lower-layer guarantees still help, since they reduce how often you need to invoke the end-to-end mechanism, but they cannot substitute for it.

### Integrity vs timeliness

It helps to explicitly separate two different notions of "correct." Integrity means no data is lost or duplicated and derived views are an accurate function of everything that has happened so far — this is a property you should refuse to compromise on, because integrity violations are often silent and can corrupt data permanently by the time anyone notices. Timeliness means derived views reflect events promptly — this is a property you can and often should relax under load, because a stale-but-eventually-correct dashboard is a minor inconvenience while a corrupted one is a trust-destroying incident.

Concretely: if your stream consumer falls behind during a traffic spike, it is almost always the right call to let the derived view get temporarily stale (sacrifice timeliness) rather than to skip events, drop out-of-order data, or write partial batches to relieve the backlog (sacrifice integrity). You can always recover from lag by processing faster or reprocessing later; you often cannot recover from a silent integrity violation because you no longer know it happened.

### Loose constraints and compensating transactions

Traditional systems lean on strict constraints enforced at write time — foreign keys, uniqueness checks, balance-can't-go-negative — because a single database can check them atomically at the moment of the write. Once state is spread across independently-updating derived systems, enforcing every constraint atomically at write time becomes impractical: by the time your fraud-scoring service has flagged a transaction, the payment may already have gone through in another system.

The practical alternative is to accept that some constraint violations will briefly exist, detect them asynchronously via a downstream check, and correct them with a **compensating transaction** — a follow-up action that returns the system to a valid state, such as reversing a shipment, refunding an over-charged card, or flagging an over-committed inventory item for manual review. This trades a small window of temporary inconsistency for the ability to scale writes across independently-operating systems, and it mirrors how many real-world business processes already work outside of software — a bounced check, an overdraft fee, and a returned shipment are all compensating transactions society settled on long before computers existed.

**Worked example: an oversold inventory item, detected and compensated.**
An item has a **stateful stream processing** count of `2` units in stock, tracked by a stock-decrement consumer. Two orders arrive back to back:

```
Order A: reads stock=2, decrements to 1, ships 1 unit
Order B: reads stock=1, decrements to 0, ships 1 unit
Order C (arrives 40ms later, before Order B's decrement propagates to a slower replica):
         reads stock=1 (stale replica), decrements to 0, ships 1 unit
```

Order C oversold the item because a downstream replica lagged behind the authoritative stream. Rather than blocking every order behind a synchronous cross-region lock, the system lets this happen, detects it within seconds via a reconciliation consumer that recomputes true stock from the full event log, and issues a compensating transaction: Order C is flagged, the customer is proactively notified of a shipping delay and offered a substitute or refund. One order out of thousands needed manual handling; the other 2,999 were never slowed down waiting for a lock they didn't need.

### Observing derived state

The final piece of the philosophy is realizing that "querying a database" and "subscribing to a stream" are the same operation viewed at different timescales. A **materialized view** is nothing more than the frozen answer to a query, kept up to date by continuously consuming the event stream that could produce that answer — it is a cache with a maintenance pipeline attached, and the fact that it is stored in a queryable index rather than pushed to a client is an implementation detail, not a fundamental difference.

Once you see it that way, a "read" is just a request for the current value of a continuously-updating stream, and a "subscription" is just a read that keeps delivering new values as the underlying stream changes — a client polling an API every second and a client holding a WebSocket subscription are doing the same logical thing at different points on a latency spectrum. This reframing is what lets you build user-facing features like live dashboards, collaborative editors, or real-time notification feeds using the exact same log-and-consumer machinery you already built for internal derived views: the browser is just another consumer of the stream, subscribing instead of polling.

```mermaid
flowchart LR
    Log["Event log"] --> MV["Materialized view builder"]
    MV --> Store["Queryable index"]
    Store --> Poll["Client: periodic read"]
    Log --> Sub["Subscription consumer"]
    Sub --> Push["Client: pushed update"]
```

This is also where **Windowing** and **Watermarks** re-enter the picture, because a materialized view over an unbounded stream still has to decide when a window's answer is "final enough" to serve, and a watermark is the mechanism that tells the view builder no more events with an earlier **Event Time vs Processing Time** value are expected — closing a hopping or session window's aggregate at the right moment rather than either too early (wrong answer) or forever (a view that never returns anything).

Bringing the whole philosophy together: a system of record emits an ordered log, every derived system — including the "database" your users query directly — is a deterministic, replayable consumer of that log, correctness at the edges is enforced with idempotence and dedup identifiers rather than assumed from broker guarantees, integrity is protected strictly while timeliness is allowed to flex, and unavoidable races are handled with compensating transactions instead of universal locking. None of this eliminates complexity — it relocates the complexity to the one place (the log and its deterministic consumers) where it can actually be reasoned about, tested, and replayed.

---

## Key Terms

| Term | What people say | What it actually means |
|------|----------------|----------------------|
| **Event Time vs Processing Time** | Two clocks | Event time is when the event happened; processing time is when the system saw it. Skew between them is the heart of stream correctness. |
| **Windowing** | Time buckets | Tumbling, hopping, sliding, session — the four ways to slice an infinite stream into finite groups. |
| **Watermarks** | Progress signals | A watermark is a statement that no event with timestamp < T will arrive later — the engine uses it to close windows. |
| **Stateful Stream Processing** | Memory at the edge | Operators that keep per-key state (counts, joins, sessions) and checkpoint it to durable storage for recovery. |
| **Lambda / Kappa Architecture** | Two schools | Lambda: batch + speed layer. Kappa: one stream log, run batch jobs *as* stream consumers. Both work; Kappa is simpler when you can do it. |

---

## Exercises

**Easy:** Explain why a 1-hour tumbling window in processing time is not the same as a 1-hour tumbling window in event time. Use a delayed event.

**Medium:** Implement a sliding-window count of events per user over 10 min, with 30-sec slide. Where does the state live, and how is it checkpointed?

**Hard:** Argue for or against adopting a Kappa architecture for an analytics platform. What does it buy you, and what does it cost?

---

## Further Reading

- [Designing Data-Intensive Applications (2nd ed.) — Martin Kleppmann, O'Reilly 2020](https://dataintensive.net/) — the source of this chapter. Read the entire book; it is the single best foundation for any data-systems work.
- The companion lessons in this phase cover the same ground from a systems-design perspective; work through them in order (Ch 1 → Ch 14) for the most coherent build-up.
- Phase 4 lessons (Databases & Storage) and Phase 6 (Scalability) put this theory into production-tooling context.
