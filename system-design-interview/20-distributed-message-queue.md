# Distributed Message Queue

## The Problem

Somewhere in your architecture, two services need to exchange work without being tied to each other's uptime, deploy schedule, or throughput. A payment service finishes charging a card and needs to tell six other systems — inventory, email, fraud scoring, analytics, loyalty points, a partner webhook — that the charge succeeded. You could have it call all six over HTTP, but now its latency is bounded by the slowest of six downstream calls, one crashed downstream service can back up payments, and adding a seventh consumer means redeploying the payment service. That coupling is the real problem. A distributed message queue (or, for most modern designs, a distributed commit log) lets producers publish events once and lets any number of consumers read them independently, at their own pace, without the producer caring who is listening.

This is hard because "just write messages to a shared list" stops working once you need durability across machine failure, ordering that survives partition and retry, throughput past what one disk or CPU can push, or delivery guarantees strong enough that a crash mid-processing doesn't silently drop or duplicate a message. Every requirement pulls the design a different way: durability wants replication, which costs latency; ordering wants a single writer per partition, which caps parallelism; throughput wants large batches and sequential disk I/O, which conflicts with low-latency delivery; exactly-once wants idempotency baked into the consumer, which the broker cannot enforce alone. A good design is a series of explicit trade-offs among these axes, not a single correct answer.

This lesson treats the "log-based" design (the Kafka/Pulsar/Kinesis family) as the primary architecture, since it's what most large-scale systems converge on, and contrasts it with the simpler "in-memory broker with acked queues" style (RabbitMQ/ActiveMQ/SQS) where the differences actually matter.

## Requirements and Scope

**Functional requirements**

- Producers publish to a named topic without knowing which consumers exist.
- Consumers subscribe and receive messages either point-to-point (one consumer per message) or fan-out (every subscribed group gets every message).
- Within a single partition, consumers observe messages in exactly the sequence the broker appended them.
- At-least-once delivery by default, with a documented path to effectively-once via idempotent consumers.
- Operators can add topics, adjust partition counts, and change retention without downtime.

**Nonfunctional requirements — with concrete example numbers for a mid-size deployment**

- Sustain **800,000 messages/second** average ingest, with bursts to **2.5 million messages/second** during a marketing event.
- Average message size **1.2 KB**, p99 **18 KB** (a few producers send larger batched payloads).
- End-to-end publish-to-consume latency under **120 ms at p99** for hot-path consumers (fraud scoring); batch analytics consumers tolerate minutes of lag.
- Retain messages for **7 days** by default so a consumer down over a weekend can catch up; a few "compacted" topics (e.g., latest-account-balance) retained indefinitely.
- Tolerate the loss of one broker node and one availability zone without losing acknowledged messages, with no more than **30 seconds** of write unavailability.
- Support at least **5,000 concurrent topics** and **50,000 partitions** cluster-wide.

**Scoping questions worth asking before you draw anything**

- Is strict ordering required topic-wide, or is per-key ordering (per user ID) sufficient? This determines your partitioning strategy.
- Do we need exactly-once end-to-end, or is at-least-once with idempotent consumers acceptable?
- What's the acceptable staleness for a slow consumer — seconds, minutes, or "never fall more than N messages behind"?
- Are messages ever replayed intentionally, and how far back?
- Is there a multi-tenancy requirement where one noisy topic must not starve another's throughput?

## Back-of-the-Envelope

**Worked example: sizing ingest bandwidth and daily storage.**

Start from 800,000 msg/s average, 1.2 KB average message size.

```
Average ingest bandwidth = 800,000 msg/s * 1.2 KB
                          = 960,000 KB/s ≈ 960 MB/s (≈ 7.7 Gbps)
```

That's the pre-replication wire rate. With replication factor 3 (one leader, two followers):

```
Total write bandwidth ≈ 960 MB/s * 3 = 2,880 MB/s ≈ 2.9 GB/s
```

Daily raw volume before replication:

```
960 MB/s * 86,400 s/day ≈ 83 TB/day
```

With 7-day retention and 3x replication:

```
83 TB/day * 7 days * 3 ≈ 1,743 TB ≈ 1.7 PB of disk across the cluster
```

That's why nobody keeps 7 days of raw events uncompressed: a typical 3-4x compression ratio (`lz4` or `zstd`) brings it down to roughly **440-580 TB** — a materially different capacity conversation.

**Worked example: how many brokers, roughly.**

If a single broker with local NVMe sustains 250 MB/s (conservative, leaving headroom for spikes and re-replication after a node failure), then for the 2.9 GB/s total:

```
Brokers needed for throughput ≈ 2,900 MB/s / 250 MB/s per broker ≈ 12 brokers
```

Round up for headroom: **15-18 brokers** is a defensible starting size. The chain to reproduce live: message rate → bytes/sec → replication multiplier → per-node throughput → node count.

**Worked example: memory for the page cache.**

Log-based brokers rely heavily on the OS page cache to serve recent reads without touching disk, since caught-up consumers almost always read data written seconds ago. For the last 30 seconds of traffic to be servable from page cache cluster-wide:

```
30 s * 960 MB/s ≈ 28,800 MB ≈ 28 GB of hot data cluster-wide
```

Spread across 15 brokers that's under 2 GB per broker — trivially affordable on machines with 64-128 GB of RAM, and exactly why sequential-read-from-page-cache is the design center of these systems, not an incidental optimization.

## High-Level Architecture

Below is the shape of a log-based distributed queue: producers write to partitioned topics owned by broker nodes, a metadata/coordination layer tracks partition leadership and consumer group state, and consumer groups pull from partitions at their own pace.

```mermaid
flowchart TD
    P1["Producer service A"] --> LB["Broker cluster entrypoint"]
    P2["Producer service B"] --> LB
    LB --> B1["Broker 1 - partitions 0-2 leader"]
    LB --> B2["Broker 2 - partitions 3-5 leader"]
    LB --> B3["Broker 3 - partitions 6-8 leader"]
    B1 -- "replicate" --> B2
    B2 -- "replicate" --> B3
    B3 -- "replicate" --> B1
    MD["Metadata / coordination service"] --> B1
    MD --> B2
    MD --> B3
    B1 --> C1["Consumer group: fraud-scoring"]
    B2 --> C1
    B3 --> C1
    B1 --> C2["Consumer group: analytics-batch"]
    B2 --> C2
    B3 --> C2
```

Producers talk to whichever broker currently leads the partition their message hashes into, discovered from the metadata service. Each broker owns a set of partition leaders and stores each partition as an append-only log split into segment files. Followers pull new records continuously, acknowledging once persisted — that's what makes replication safe against a single node failure. The metadata/coordination service (historically ZooKeeper, increasingly an internal Raft quorum) tracks partition leadership, broker membership, and rebalancing. Consumer groups read independently — fraud-scoring and analytics-batch each keep their own offset per partition, so a slow batch job never affects the latency-sensitive group. Nothing here is exotic: "make appends cheap, make replication explicit, give every reader its own bookmark."

## Deep Dives

### Why queues exist: decoupling, buffering, fan-out

Three distinct benefits get bundled into "just use a queue," worth separating because they push the design differently. **Decoupling** means producer and consumer don't share uptime or a deployment schedule. **Buffering** means a burst of 2.5 million messages/second doesn't have to be absorbed instantaneously downstream; the queue holds the backlog and consumers drain it at their own rate. **Fan-out** means one event reaches N independent consumer groups without the producer enumerating them. A point-to-point queue (each message consumed once by whichever worker picks it up) suits distributing *work* — resize this image, send this email — where you don't want a job done twice. A pub/sub topic (every subscribed group sees every message) suits distributing *facts* — an order was placed — because different systems have legitimately different reasons to care about the same event.

### Log-based design: topics, partitions, segments, and why sequential I/O wins

A topic is a logical stream name; a partition is the unit of parallelism, ordering, and storage — an append-only, immutable log. Producers append to the end, consumers read forward from their offset, and nothing is rewritten in place except by a background retention or compaction process. Each partition is broken into segment files (capped at, say, 1 GB or a time window) so deleting old data means deleting whole files, and the active segment stays small enough to keep its index warm.

This beats a traditional queue-with-random-access-deletes model at scale because of disk mechanics. Random reads and writes pay a seek/queueing penalty per operation; sequential appends and reads let the OS and drive batch and read-ahead aggressively, getting close to raw sequential throughput even on commodity hardware. A queue that deletes arbitrary messages once acknowledged forces random I/O onto the hot path. Never deleting on ack, and instead advancing a per-consumer offset while a retention job drops whole old segments, turns your busiest operation — write, then read the next record — into the one operation disks are best at.

```mermaid
flowchart LR
    T["Topic: orders"] --> P0["Partition 0 (segments seg-000, seg-001, seg-002-active)"]
    T --> P1["Partition 1 (segments seg-000, seg-001-active)"]
    T --> P2["Partition 2 (segments seg-000-active)"]
    P0 --> IDX0["Offset index for partition 0"]
    P1 --> IDX1["Offset index for partition 1"]
```

### Producers: partition choice, batching, and acknowledgment levels

A producer decides which partition a message lands in, usually by hashing a partitioning key (customer ID, order ID) so every message about the same entity stays ordered relative to each other; keyless messages can round-robin for even load spreading. Choosing the key is a modeling decision, not an implementation detail — it's the single biggest lever on downstream ordering.

Batching matters more than most expect: flushing every message individually pays a network round trip per message, while accumulating messages for a few milliseconds amortizes that cost across hundreds of records. The trade is latency for throughput — a `linger` window of 5-10 ms costs almost nothing in perceived latency but can improve throughput several-fold, since the fixed cost of a round trip and fsync is spread over many records.

Acknowledgment level controls the durability/latency trade directly:

- **acks=0**: fire and forget. Lowest latency, no durability — a broker crash before the write lands loses it silently.
- **acks=1**: leader has written the record locally. Good latency, but if it dies before followers replicate, the record is lost during failover.
- **acks=all** (`-1`): every in-sync replica has the record. Highest durability and latency — the only setting safe with "no acknowledged message is ever lost."

### Consumers: groups, offsets, and rebalancing

A consumer group is a set of processes that cooperatively divide up a topic's partitions — each partition owned by exactly one consumer within a group at a time, giving ordered, single-reader processing without any distributed lock. Two different groups reading the same topic don't interact; each gets the full stream independently — the fan-out property made concrete.

The offset is just an integer position: "this group has processed through record 4,812,003 in partition 7." Offsets are committed back to the broker after processing, so a crashed consumer resumes from the last committed offset. Committing too eagerly risks losing work on crash; too late risks reprocessing more — the at-least-once vs. at-most-once knob below.

Rebalancing happens whenever group membership changes — a consumer joins, crashes, or is killed during a deploy — reassigning partitions across survivors. The classic failure mode is a "rebalance storm": a consumer's loop exceeds the session timeout, the coordinator assumes it's dead, kicks it out, and it rejoins, triggering another rebalance. No partition in that group is consumed during a rebalance, so a chatty one under load is a real, visible latency spike.

```mermaid
sequenceDiagram
    participant Cons as Consumer instance
    participant Coord as Group coordinator
    participant B as Broker
    Cons->>Coord: JoinGroup request
    Coord->>Coord: Assign partitions across live members
    Coord->>Cons: SyncGroup response with assignment
    Cons->>B: Fetch(partition, offset)
    B->>Cons: Records batch
    Cons->>Cons: Process records
    Cons->>B: CommitOffset(partition, offset+N)
```

### Replication: leader, followers, in-sync replicas, and the acks=all trade-off

Every partition has one leader broker handling all reads and writes, and a configurable number of followers replicating it. The set of followers caught up closely enough to be trusted for failover is the in-sync replica set (ISR) — a follower that falls too far behind gets dropped until it catches up. `acks=all` doesn't mean "every replica ever configured" — it means "every replica currently in the ISR": if the ISR shrinks to just the leader, `acks=all` silently degrades to `acks=1` durability unless you enforce a minimum ISR size.

**Worked example: partition count vs. throughput.** Suppose a single partition sustainably handles 40 MB/s (limited by leader disk speed and follower fan-out). To hit the 960 MB/s average ingest from earlier:

```
Partitions needed for throughput ≈ 960 MB/s / 40 MB/s per partition ≈ 24 partitions minimum
```

Partition count also has to cover consumer parallelism — if fraud-scoring needs 60 worker threads, you need at least 60 partitions, since a partition is read by one consumer per group at a time. The binding constraint is `max(throughput count, parallelism count)`, so you'd provision around 64-72 partitions rather than the bare 24.

### Ordering guarantees, delivery semantics, and idempotent consumers

Ordering is guaranteed **within a partition only** — no cluster-wide promise across partitions, exactly why the partition key matters: if you need "all events for order #58213 in the order they happened," they must all hash to the same partition, full stop. Cross-partition ordering isn't cheap; if you truly need it, accept a single-partition topic and its throughput ceiling.

Delivery semantics come in three flavors:

- **At-most-once**: commit the offset before processing. Fast, but any crash between commit and completed processing silently drops the message.
- **At-least-once**: process first, commit after. A crash before commit causes reprocessing on restart — safe against loss, but duplicates must be tolerated.
- **Exactly-once**: broker and consumer coordinate a transactional write, atomically. Achievable within a single system, but not free, and doesn't extend to arbitrary side effects — you cannot make sending an email exactly-once by broker configuration alone.

Since true exactly-once across arbitrary side effects is usually unaffordable, the standard pattern is **at-least-once plus an idempotent consumer**: design the write so processing the same message twice produces the same end state, via deduplication by message ID.

```sql
-- Idempotent consumer write, keyed on the message's unique id
INSERT INTO processed_events (event_id, account_id, amount, processed_at)
VALUES ($1, $2, $3, now())
ON CONFLICT (event_id) DO NOTHING;
```

### Retention, compaction, and backpressure

Time/size-based retention (drop segments older than 7 days, or once a partition exceeds a size cap) is what makes the storage estimate from earlier bounded. **Log compaction** is a different, complementary mechanism: for topics where only the *latest* value per key matters (current account balance, current user profile), a background process rewrites segments keeping only the most recent record per key — letting a topic serve as a durable "current state" source of truth, at the cost of losing intermediate values.

Backpressure here is mostly **pull-based by design**: consumers fetch at their own pace, so a slow one just falls behind (growing lag) instead of forcing unbounded broker buffering. The fix for unbounded lag is scaling consumers up to the partition count, not tuning the broker.

### Contrast: in-memory broker queues (RabbitMQ/SQS style)

The alternative architecture keeps no immutable log — a queue data structure delivers a message and removes it once acknowledged. This is simpler for pure task distribution (each job done exactly once, done means gone) and needs no consumer-side offset tracking. What it loses is the sequential-disk-throughput advantage and multi-group replay: once removed, a message is gone, so a second consumer group wanting the same event must be provisioned in advance. Pick log-based for high fan-out, replay, and very high throughput; pick a traditional broker for routing flexibility at lower throughput.

## Trade-offs

| Approach | Write latency | Fan-out to N groups | Ordering guarantee | Ops complexity | Cost at scale |
|---|---|---|---|---|---|
| Log-based (Kafka/Pulsar/Kinesis) | Low with batching; higher with `acks=all` | Cheap — independent offsets per group | Per-partition only | High — rebalancing, ISR tuning, disk management | Efficient at high throughput; storage-heavy |
| In-memory broker (RabbitMQ/ActiveMQ) | Very low | Explicit fan-out exchange setup per consumer | Per-queue, single consumer view | Moderate — simpler model, fewer moving parts | Cost climbs faster past broker capacity |
| Managed cloud queue (SQS-style) | Low | Not native — one queue per consumer | No ordering unless FIFO mode | Very low — fully managed | Pay-per-request; pricier at high sustained volume |
| Managed cloud stream (Kinesis/managed Kafka) | Low with batching | Native via multiple consumer apps | Per-shard/partition | Low-moderate — provider manages brokers | Priced per shard-hour plus throughput |

The honest summary: log-based systems win when you need replay, high fan-out, and sustained high throughput, and you're willing to own the operational complexity. Traditional brokers win when the workload is genuinely queue-shaped and you want the simplest mental model. Nobody should default to log-based just because it's what everyone talks about — a task queue processing 3,000 emails/minute doesn't need partition rebalancing.

## Failure Modes and Pitfalls

**Under-provisioned partitions become a permanent ceiling.** Increasing partition count on an existing topic doesn't retroactively fix key-based ordering — the hash space shifts for future messages, silently changing which partition a key lands in and breaking "same entity stays ordered" through the transition. Plan generously up front; over-provisioning is far cheaper than repartitioning later.

**`acks=all` with a shrunk ISR is a silent durability regression.** Without a minimum in-sync replica count that rejects writes below it, a cluster under partial network trouble can quietly serve `acks=all` writes with `acks=1` durability while every dashboard still says "we're safe."

**Rebalance storms during rolling deploys.** Deploying consumers one at a time without a graceful shutdown handshake triggers a full group rebalance on every restart, during which no partition in that group is consumed — across a large deployment, that's minutes of aggregate stall that looks exactly like an outage.

**Poison messages stall an entire partition.** If a consumer retries the same failing offset forever instead of routing to a dead-letter topic after N attempts, that partition stops advancing — every message behind the bad one queues up, even though they'd process fine alone.

**Unbounded consumer lag treated as "it'll catch up eventually."** Lag growth is often exponential once a group falls behind a bursty producer. Alert on lag trend, not just absolute lag, with a plan to add consumers before lag becomes unrecoverable within the retention window.

**Assuming exactly-once means duplicates are no longer your problem.** Broker-level transactional exactly-once only covers the broker's own state; any side effect outside that boundary can still be duplicated on retry. Idempotency at the consumer boundary is the guarantee actually doing the work.

## Real-World Systems

Apache Kafka, built at LinkedIn to handle activity-stream and metrics data at a scale traditional brokers of the era couldn't sustain, popularized the partitioned-commit-log model and remains the reference implementation most engineers mean by "log-based queue." LinkedIn's engineering blog has published extensively on how partition counts and broker sizing evolved as internal usage grew into the trillions of messages per day.

Amazon Kinesis Data Streams offers a managed version of the same shard-based model, trading configurability for AWS handling broker operations, scaling, and replication.

Amazon SQS represents the other family at enormous scale — a fully managed, at-least-once queue-per-workload service with no persistent replayable log, used where replay isn't required and simplicity outweighs fan-out flexibility.

Apache Pulsar separates the "broker" (serving) from the "bookie" (storage, via Apache BookKeeper), letting storage and serving scale independently, at the cost of another moving part.

Confluent and the broader managed-Kafka ecosystem exist largely because operating partition rebalancing, capacity planning, and upgrades at this scale is a genuine full-time burden — worth naming when recommending "just run Kafka" in an interview.

## Interview Q&A

**Q: Why can't you get global ordering across an entire topic instead of just per-partition?**
That would require every write to serialize through a single coordination point, defeating the reason you partitioned. If you truly need total order, use a single partition and accept its throughput ceiling.

**Q: A consumer group's lag is growing steadily during peak traffic — what do you check first?**
Whether the group already has as many active consumers as partitions; if so, adding instances won't help — you need more partitions. If not maxed out, scale consumers up to the partition count first.

**Q: How would you design exactly-once processing for a payment event that also calls an external, non-transactional email API?**
Accept at-least-once delivery and make the consumer's database write idempotent (dedupe by event ID), then have a separate outbox process send the email with its own idempotency key so a retry doesn't double-send.

**Q: Why do log-based queues use pull-based consumption instead of the broker pushing messages?**
Pull puts the consumer in control of its own pace, preventing it from forcing unbounded broker buffering; catching up shows as measurable lag rather than dropped messages.

**Q: What's the actual risk of setting acks=1 instead of acks=all?**
If the leader acknowledges a write but crashes before any follower replicates it, that message is unrecoverable once a follower is elected leader. Acceptable for loss-tolerant telemetry; unacceptable for financial data.

**Q: How do you decide the partition key for a topic?**
Pick the entity whose events must stay ordered relative to each other — user ID, order ID, account ID; anything without that requirement can round-robin. Get it wrong and you lose ordering, or create a hot partition from one busy key.

**Q: What actually breaks if you under-provision partitions early and add more later?**
The key-to-partition hash mapping shifts for some keys, which can reorder or split a previously-ordered stream across the transition — consumers relying on strict per-key ordering can observe records out of order.

## Glossary

| Term | Common misconception | Precise definition |
|---|---|---|
| Topic | A single physical queue | A logical stream name implemented as one or more partitions, each an independent ordered log |
| Partition | Just a sharding detail for storage | The unit of ordering, parallelism, and replication; ordering is guaranteed only within one |
| Offset | A message ID unique across the topic | A per-partition sequential position; the same number means different messages in different partitions |
| Consumer group | A pool that shares messages like a task queue | Each partition owned by exactly one member; different groups each get the full stream independently |
| In-sync replica (ISR) | Every replica configured for the partition | Only the subset caught up closely enough to be trusted for leader failover |
| acks=all | Guarantees the message is on every replica that exists | Guarantees it's on every replica currently in the ISR, which can shrink under trouble |
| Exactly-once delivery | The broker alone guarantees no duplicates ever reach your logic | Achievable within the broker's transactional boundary; outside side effects still need consumer-side idempotency |
| Log compaction | The same as retention/deletion by age | Keeps only the latest record per key indefinitely, distinct from time/size-based retention |
| Consumer lag | How many messages are "in the queue" | The gap between the latest produced offset and a group's committed offset per partition |
| Rebalancing | A rare event only triggered by broker failure | Triggered by any group membership change, including a routine rolling deploy |
| Backpressure | Something the broker enforces on producers | In pull-based systems, it emerges as consumer lag rather than an explicit broker mechanism |

## Further Reading

- [Kafka: a Distributed Messaging System for Log Processing](http://notes.stephenholiday.com/Kafka.pdf) — the original LinkedIn paper introducing the partitioned-log design.
- [Apache Kafka official documentation](https://kafka.apache.org/documentation/) — canonical reference for broker configuration, replication (ISR), and consumer groups.
- [I Heart Logs by Jay Kreps](https://engineering.linkedin.com/distributed-systems/log-what-every-software-engineer-should-know-about-real-time-datas-unifying) — why the append-only log became the unifying abstraction for messaging and storage.
- [Amazon SQS developer guide](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/welcome.html) — the clearest public reference on the traditional-broker delivery model this lesson contrasts against.
- [Apache Pulsar documentation](https://pulsar.apache.org/docs/) — an alternative to Kafka's coupled storage-and-serving broker design.
- [Confluent's engineering blog](https://www.confluent.io/blog/) — operational detail on partition sizing, replication tuning, and rebalancing from the team maintaining the reference implementation.
