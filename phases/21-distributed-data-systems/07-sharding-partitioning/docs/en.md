# Sharding (Partitioning)

> Splitting data is easy. Splitting it *well* is the entire job.

**Type:** Learn
**Prerequisites:** Replication
**Time:** ~45 min

---

## Source

This lesson is an original explanation of the ideas covered in **Chapter 7** of *[Designing Data-Intensive Applications](https://dataintensive.net/) (2nd ed.)* by Martin Kleppmann (O'Reilly, 2020). No text from the book is reproduced here — the prose, examples, and diagrams below are an independent teaching adaptation written for this course. For the definitive, in-depth treatment, read the chapter itself.

---

## The Problem

You are about to outgrow one machine. Maybe it's disk — the dataset no longer fits on a single volume you can reasonably provision. Maybe it's write throughput — a single leader, even with fast disks and a tuned storage engine, can only accept so many writes per second before fsync latency and lock contention start queuing requests. Maybe it's just working-set size — indexes that used to live comfortably in RAM now spill to disk on every lookup, and every query gets slower at once. Replication (the lesson before this one) buys you more read capacity and survivability, but every replica still holds the *entire* dataset. It does nothing for write throughput, and it does nothing when the whole dataset itself is the bottleneck.

The fix is to stop putting the entire dataset on every node and instead split it into pieces — shards — each living on a different machine, so writes and storage scale roughly linearly with the number of machines. That sounds simple until you ask the follow-up questions: split by what rule? What happens when one piece is a hundred times busier than the rest because everyone wants the same rows? How does a query find the right piece — or worse, how does it search a filter clause that could match rows on every piece? And when you add the eleventh machine to a ten-machine cluster, how much data has to move, and can you keep serving traffic while it does?

Get any of these wrong and sharding makes things worse, not better. A badly chosen partition key turns "add more machines" into "make one machine do all the work while nine sit idle." A naive rebalancing scheme turns "add one node" into "reshuffle the entire cluster." This lesson is about making those choices deliberately instead of by accident.

---

## The Concept

### Why Shard

A single node — even a well-replicated one — has a ceiling. Storage is bounded by disk capacity. Write throughput is bounded by how fast one leader can append to its log and apply changes to its indexes. Read throughput scales somewhat with replicas, but only for data that fits in memory on each replica; once the working set exceeds RAM, every replica pays the same disk-seek tax. None of these ceilings move by adding replicas of the same data — replication makes copies, it doesn't divide the load.

Sharding — also called partitioning — solves a different problem: it divides the dataset itself, so each node is responsible for a fraction of the total keys, and holds only that fraction in its indexes and on its disks. A cluster of ten shards, ideally, gives you roughly ten times the write throughput, ten times the storage, and ten times the in-memory index capacity of one node. This is the shared-nothing architecture: no node depends on another node's disk or memory to serve a request for data it owns.

Sharding and replication are complementary, not competing, techniques. In practice you do both: each shard is itself replicated (leader plus followers, using the mechanisms from the previous lesson) so that losing a machine doesn't lose a fraction of your data. The **partition key** is the piece that decides, for every row, which shard it lives on — and that single decision is the highest-leverage choice you'll make in this whole exercise. Pick a partition key that spreads load evenly across shards and you get near-linear scaling. Pick one that clusters load onto a handful of shards and you've built an expensive single point of contention with extra steps.

### Key-Range Partitioning vs Hash-of-Key Partitioning

There are two dominant strategies for turning a partition key into a shard assignment, and they trade off in almost opposite directions.

**Range partitioning** assigns each shard a contiguous range of key values — shard 1 holds keys A through F, shard 2 holds G through M, and so on. Keys are stored in sorted order within and across shards, which means range scans (`WHERE key BETWEEN x AND y`) are cheap: the query touches only the shards whose ranges overlap the scan, and within a shard the rows are already contiguous on disk. This is why range partitioning shows up in systems built around ordered scans — time-series stores, log-structured databases, anything where "give me everything between these two timestamps" is a first-class query.

The failure mode is just as structural as the benefit. If your key is monotonically increasing — an auto-incrementing ID, or worse, a raw timestamp — then all *new* writes land in the range owned by whichever shard holds the highest current values. Every other shard sits idle while one shard absorbs 100% of the write traffic. This is the single most common way teams accidentally reintroduce a single-node bottleneck after "successfully" sharding.

**Hash partitioning** solves the monotonic-key problem directly: run the partition key through a hash function first, and assign shards by ranges (or buckets) of the *hash output*, not the raw key. A good hash function scrambles similar keys into unrelated positions, so consecutive IDs or timestamps land on effectively random shards. Writes spread evenly almost regardless of the input distribution.

The cost is that you give up range-scan locality entirely. Row `2024-01-01` and row `2024-01-02` might hash to shards on opposite sides of the cluster. A range query now has to ask every shard and merge the results — the scatter-gather pattern covered in the secondary-index section below — instead of touching one or two shards.

| | Range Partitioning | Hash Partitioning |
|---|---|---|
| Range scans | Cheap — touches few shards | Expensive — scatter-gather across all shards |
| Even write distribution | Fails on monotonic keys | Strong by default |
| Point lookups by key | Cheap, one shard | Cheap, one shard (hash tells you which) |
| Worst case | One hot shard absorbs all writes | Loses locality, no worst-case hot shard from key ordering |
| Typical use | Time-series, ordered logs, anything scanned by range | High-throughput OLTP, key-value stores, even spread is priority |

Most production key-value and document stores default to hash partitioning specifically because they can't assume their users will choose non-monotonic keys, and a single silently-hot shard is a worse failure mode than losing range-scan locality most callers weren't relying on anyway.

### Skew and Hot Spots

Hashing solves *storage* skew — it guarantees that, given a reasonably random key distribution, each shard ends up with roughly the same number of keys. It does nothing about *access* skew, where the number of keys per shard is even but the number of *requests* per key is wildly uneven.

This is the celebrity problem: imagine a social platform sharded by user ID. A hash function distributes a billion user IDs beautifully evenly across a thousand shards. Then one account with fifty million followers posts something, and every one of those followers' clients issues a read for that user's profile and that post, all landing on the exact same shard — because a hash function maps one key to exactly one location, and popularity doesn't change which location that is. No amount of re-hashing fixes this, because the problem isn't the distribution of keys, it's the distribution of *traffic to* one key. You have correctly built a system where storage is balanced and one shard is still on fire.

The standard mitigation is **key salting**: instead of storing and querying the hot entity under one key, split it into several keys by appending (or prepending) a random or round-robined suffix — `user:12345#0`, `user:12345#1`, ... `user:12345#7` — and distribute writes across the salted variants. Reads that need the full picture (a follower count, an aggregate feed) now have to query all salt buckets and merge the results, trading a hot single-shard write for a fan-out read. That's usually the right trade: writes to a celebrity's data are typically far less frequent than fan-out reads across their audience, so pushing the merge cost onto reads and evening out the writes reduces peak load on any one shard.

**Worked example: salting a hot key.**
Suppose a celebrity account receives 20,000 writes per second (likes, comments, view counters) at peak, and each shard can sustainably absorb 2,500 writes per second before latency degrades.

- Unsalted: all 20,000 writes/sec land on one shard → over 8x its safe capacity, guaranteed to queue and degrade.
- Salted into 8 buckets (`#0` through `#7`), writes round-robined evenly: 20,000 / 8 = 2,500 writes/sec per bucket → exactly at the safe threshold per shard, spread across 8 shards instead of concentrated on 1.
- To read an aggregate (say, total like count), the client now issues 8 parallel reads instead of 1, and sums them. If each read has a p99 latency of 15ms, the fan-out read's completion time is bounded by the *slowest* of the 8, not the average — plan for that in your latency budget.

Salting only helps when you know which keys are hot ahead of time, or detect them adaptively — it's a targeted fix for known or suspected skew, not a blanket default, because it adds real complexity (merge logic, bucket count tuning) to every hot key you apply it to.

### Sharding with Secondary Indexes

Partitioning by a primary key is the easy case: a request for key `X` hashes or range-looks-up straight to the one shard that owns `X`. Secondary indexes — "find all orders where `status = 'pending'`," "find all users where `city = 'Austin'`" — break that guarantee, because the value being searched isn't the partition key, and matching rows can live on any shard.

There are two ways to shard a secondary index, and they push the cost to opposite ends of the read/write path.

**Local (document-partitioned) indexes** keep each shard's secondary index scoped to only the rows that shard already owns. Writing a row only ever touches the index on the one shard that row lives on — cheap, local, no cross-shard coordination. The cost lands on reads: since matching rows for `city = 'Austin'` could be on any of the shards, the query has to be sent to *every* shard, each shard checks its own local index, and the results are merged at the end. This fan-out-and-merge pattern is called **scatter-gather**, and its latency is bounded by the slowest responding shard, not the average — the more shards you have, the more likely at least one of them has a slow moment.

**Global (term-partitioned) indexes** flip the trade-off: the index itself is partitioned separately from the underlying data, by the indexed *term* rather than by the primary key. All entries for `city = 'Austin'`, regardless of which shard the underlying row's primary key lands on, live together in one (or a few) index partitions. A read for `city = 'Austin'` now goes to one place, not every shard — fast, targeted reads. The cost moves to writes: inserting or updating a single row might need to update index entries that live on a *different* shard than the row itself, which means either a distributed transaction (expensive, and a preview of the consistency problems covered in later transaction lessons) or an asynchronous update that leaves the index briefly stale after a write.

| | Local (Document-Partitioned) Index | Global (Term-Partitioned) Index |
|---|---|---|
| Write path | Single shard, no coordination | May touch a different shard than the row |
| Read path | Scatter-gather across all shards | Targeted, one or few shards |
| Consistency | Index always matches local data | Index update often async — can lag |
| Best for | Write-heavy, index rarely the hot path | Read-heavy, selective secondary queries |

Neither option is free — you're choosing which side of the request path absorbs the coordination cost. Systems optimized for write throughput default to local indexes and accept scatter-gather reads; systems built around selective, high-QPS secondary lookups (search indexes being the extreme case) invest in global indexes and accept eventual consistency or transactional overhead on writes.

Here's what a document-partitioned scatter-gather query looks like end to end:

```mermaid
flowchart LR
    Q["Query: city = Austin"] --> R["Router"]
    R --> S1["Shard 1 local index"]
    R --> S2["Shard 2 local index"]
    R --> S3["Shard 3 local index"]
    R --> S4["Shard 4 local index"]
    S1 --> M["Merge results"]
    S2 --> M
    S3 --> M
    S4 --> M
    M --> C["Client response"]
```

Every shard does a small amount of local work, but the query can't complete until the last shard replies — a pattern worth remembering when you get to the tail-latency example later in this lesson.

### Rebalancing Strategies

Shard assignments can't be static forever — you add nodes for more capacity, remove nodes for maintenance or cost, and the assignment of keys to nodes has to change to match. **Rebalancing** is the process of moving data between nodes to reflect a new assignment, ideally without taking the cluster offline and without moving more data than necessary.

**Why `hash(key) mod N` fails.** The naive approach — hash the key, take it modulo the number of nodes `N`, and that's your shard — seems obviously correct until `N` changes. Change `N` from 4 to 5 and `hash(key) mod N` produces a *completely different* result for the overwhelming majority of keys, because the modulus itself changed. Adding one node forces almost the entire dataset to move, which is precisely the "zero downtime" property you were trying to preserve. This isn't a tuning problem; it's a structural flaw in tying key assignment directly to the current node count.

**Fixed number of partitions.** The common fix: decouple "how many partitions exist" from "how many nodes exist." Create far more partitions than you'll ever need nodes — say 1,024 — at cluster creation time, and assign a set of whole partitions to each node. Adding a node means moving some *whole partitions* from existing nodes to the new one; no partition is ever split or merged, so the unit of movement is simple and the hash-to-partition mapping never changes, only the partition-to-node mapping. The catch is choosing the partition count upfront: too few and you can't spread finely across a large future cluster; too many and per-partition overhead (metadata, index structures, background compaction) adds up.

**Dynamic partitioning.** For range-partitioned stores, a fixed partition count doesn't work well since data isn't evenly spread across the key range to begin with — one time range might be huge, another tiny. Dynamic partitioning splits a partition automatically once it exceeds a size threshold, and can merge two partitions that shrink below a threshold, much like a B-tree page splitting when it fills up. The partition count adapts to the actual data volume rather than being guessed in advance, at the cost of more moving parts in the rebalancing logic itself.

**Proportional-to-nodes.** A middle path used by some hash-partitioned systems: keep a partition count that scales with the number of nodes — for instance, always maintain a fixed number of partitions *per node*. When a new node joins, it splits off a proportional share of partitions from the existing nodes by taking half of a certain number of them, keeping partition size roughly constant regardless of how many times the cluster has grown.

**Consistent hashing.** Rather than treating "which node owns which partition" as a table to be recomputed on every membership change, place both nodes and keys onto a single hash ring — a circular hash space — and assign each key to the next node clockwise from its position. Adding a node means it takes ownership of a contiguous slice of the ring from its immediate neighbor, and only that neighbor's data needs to move; every other node is untouched. Removing a node hands its slice back to its neighbor, again with a bounded, local data movement. Real deployments assign each physical node many positions on the ring (virtual nodes) so that a single join or leave event spreads its data movement across many peers instead of dumping it all onto one unlucky neighbor, and so that ring coverage stays even even with a small number of physical nodes.

```mermaid
flowchart LR
    subgraph Ring["Hash ring"]
        N1["Node A"] --> N2["Node B"]
        N2 --> N3["Node C"]
        N3 --> N4["Node D"]
        N4 --> N1
    end
    K1["Key hashes here"] -.-> N2
    K2["New Node E joins here"] -.-> N3
    N3 -. "gives up this slice" .-> K2
```

| Strategy | Unit moved | Guess required upfront | Best fit |
|---|---|---|---|
| `hash mod N` | Nearly everything, on any membership change | N/A — this is the anti-pattern | Never in production |
| Fixed number of partitions | Whole partitions | Total partition count | Stable, predictable cluster growth |
| Dynamic partitioning | Split/merged partitions | None — adapts to data size | Range-partitioned, uneven key distributions |
| Proportional-to-nodes | Partitions per new node | Partitions-per-node ratio | Hash-partitioned, frequent scaling events |
| Consistent hashing | One neighbor's slice | None | Highly dynamic membership, peer-to-peer systems |

**Worked example: rebalancing from 4 shards to 8.** Say you're using the fixed-number-of-partitions strategy with 256 total partitions, currently spread 64 partitions per node across 4 nodes. Doubling to 8 nodes means the eventual steady state is 32 partitions per node. To get there, each of the original 4 nodes needs to hand off exactly 32 of its 64 partitions to the new nodes (4 new nodes × 32 partitions each = 128 partitions moved, out of 256 total) — exactly half the dataset moves, and it moves as 128 discrete, whole-partition transfers that can be scheduled, throttled, and verified independently, with the source node continuing to serve the partition until the transfer completes and routing updates. Compare that to `hash(key) mod N`: doubling from 4 to 8 nodes is actually the *best* case for mod-based assignment — a key stays on the same node whenever `hash(key) mod 8` falls in `{0,1,2,3}` (which is identical to `hash(key) mod 4`), so almost exactly half the keys stay put and half move; an empirical check over a million random hashes confirms churn right around 50%. Real rebalances are rarely such a clean doubling, though: go from 4 nodes to 5 and `hash(key) mod N` reshuffles roughly 80% of keys, since the two moduli barely overlap and only a thin band of hash values maps to the same node under both. Either way, mod-N ties key placement directly to the current node count, so almost any membership change forces a wave of data movement that whole-partition and consistent-hashing strategies are specifically designed to avoid.

### Request Routing and Parallel Query Execution

Once data is split across shards, something has to answer the question "which node do I send this request to?" — and that something has to stay correct as rebalancing moves partitions around underneath it. Three patterns cover most real systems.

**Routing tier.** A dedicated proxy or load-balancing layer sits in front of the shards, holds (or fetches) the current partition-to-node mapping, and forwards each incoming request to the right shard. Clients never need to know about partitioning at all — they just talk to the routing tier. The tradeoff is that the routing tier itself needs to learn about membership and partition changes promptly, or it forwards requests to a node that no longer owns the data.

**Coordination-service-backed routing.** A common way to keep that routing tier (or the nodes themselves) correct is to store the authoritative partition-to-node mapping in an external, strongly consistent coordination service — the canonical example being **ZooKeeper**-style systems, which offer linearizable reads/writes over small amounts of metadata plus a watch/notify mechanism. Nodes register their ownership there when a rebalance completes; routers and clients watch the mapping and get notified the moment it changes, instead of polling or relying on stale caches.

```mermaid
sequenceDiagram
    participant C as Client
    participant Z as Coordination service
    participant R as Router
    participant S as Shard node
    S->>Z: Register ownership of partition 42
    C->>R: Request for key in partition 42
    R->>Z: Look up owner of partition 42
    Z-->>R: Shard node address
    R->>S: Forward request
    S-->>R: Response
    R-->>C: Response
```

**Gossip-style routing.** Instead of a separate authoritative service, nodes exchange membership and ownership information directly with each other over a peer-to-peer gossip protocol, periodically syncing state with a few random peers until the whole cluster converges on the same view. Any node can receive a client request and either serve it directly (if it owns the relevant partition) or forward it internally to the node that does. This avoids a separate coordination-service dependency at the cost of a convergence delay — for a brief window after a membership change, different nodes may disagree about who owns what, and a request can be forwarded once or twice before it lands correctly.

Routing gets a request to the *right* shard for point lookups. But plenty of real queries — aggregations, full-index scans on a document-partitioned secondary index, analytical rollups — need to touch *every* shard and combine the results, the scatter-gather pattern from the secondary-index section generalized to parallel query execution. The query planner fans a request out to all relevant partitions in parallel, each partition computes a partial result (a partial sum, a partial match set, a partial sorted page), and a merge step combines them — comparable to the map and reduce phases of a distributed batch job, just running synchronously inside a single query's request/response cycle instead of as an offline pipeline.

The structural cost of parallel fan-out is tail-latency amplification: a query's total latency is bounded by its *slowest* participating shard, not its average one, and the more shards you fan out to, the higher the chance that at least one of them is having a slow moment.

**Worked example: tail latency amplification.** Suppose each individual shard answers a scatter-gather sub-query with p99 latency of 50ms — meaning a 1% chance any single shard's response takes longer than 50ms. If a query fans out to only 1 shard, your query-level p99 is roughly 50ms, matching the shard's. Fan out to 50 shards and gather all responses before answering the client, and the probability that *at least one* of the 50 responses exceeds 50ms is approximately `1 - (0.99)^50 ≈ 1 - 0.605 ≈ 0.395` — roughly a 39.5% chance that the overall query exceeds what used to be the 99th-percentile latency of a single shard. What was a rare, tail-only slowdown at the single-shard level becomes an everyday occurrence at the query level purely because of fan-out width. This is why systems that lean on wide scatter-gather typically also invest in hedged requests, per-shard timeouts, and "good enough" partial-result completion (answer once 48 of 50 shards report, rather than waiting on the last 2) — because waiting on every single shard, every single time, imports the worst latency in the cluster into every query.

Put together, the request-routing layer and the parallel-execution layer are what make sharding transparent to the application: a well-built client should never need to know how many shards exist, only that a query goes out and a single, correctly merged answer comes back — with the routing tier, the coordination mechanism, and the rebalancing strategy underneath doing the work of keeping that promise true while the cluster's shape keeps changing.

---

## Key Terms

| Term | What people say | What it actually means |
|------|----------------|----------------------|
| **Partition Key** | Which shard? | The column whose value determines a row's shard — pick wrong and you get hot shards forever. |
| **Hash Partitioning** | Even distribution | Apply a hash function to the partition key to spread writes evenly; sacrifices range-scan locality. |
| **Range Partitioning** | Locality by key | Partition by key ranges; great for range scans, terrible if one range (today's data) is hot. |
| **Rebalancing** | Move data, keep serving | Resharding data across new nodes without downtime; fixed vs dynamic partition strategies. |
| **Consistent Hashing** | Stable under churn | Hash both keys and nodes onto a ring so adding/removing a node moves only its neighbor's data, not everything. |

---

## Exercises

**Easy:** Choose a partition key for a social-media posts table expected to be queried by user and by time. Justify.

**Medium:** Sketch a rebalancing operation: from 4 shards to 8, with zero downtime. What is moved, in what order, and how does routing update?

**Hard:** Given a write-heavy time-series workload, show why hash partitioning fails and why a bucketed-time approach (e.g. one shard per day) is better.

---

## Further Reading

- [Designing Data-Intensive Applications (2nd ed.) — Martin Kleppmann, O'Reilly 2020](https://dataintensive.net/) — the source of this chapter. Read the entire book; it is the single best foundation for any data-systems work.
- The companion lessons in this phase cover the same ground from a systems-design perspective; work through them in order (Ch 1 → Ch 14) for the most coherent build-up.
- Phase 4 lessons (Databases & Storage) and Phase 6 (Scalability) put this theory into production-tooling context.
