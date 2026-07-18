# Design A Key-Value Store

## The Problem

You've been asked to design a distributed key-value store: a service that lets clients `put(key, value)` and `get(key)`, hides all the machines behind those two verbs, and keeps working when disks fail, network links flake out, and racks lose power in the middle of the night. No joins, no schemas, no secondary indexes — just a map, but one that has to survive contact with reality at a scale where "reality" means hundreds of servers across multiple data centers.

The reason this problem is a staple of system design interviews is that the interface is deceptively simple while the constraints underneath it are not. A single-machine hash map already solves `get`/`put` in microseconds. The moment you need more storage than one disk, more throughput than one NIC, and more availability than one machine's uptime, you're forced to spread data across a fleet — and every decision about *how* you spread it trades away something else. Split the keyspace and you've introduced the question of what happens when a node dies mid-write. Replicate for durability and you've introduced the question of what two replicas do when they disagree. Try to stay available during a network partition and you've walked straight into the CAP theorem, whether you meant to or not.

What makes this exercise valuable isn't memorizing that "system X uses vector clocks" or "system Y uses SSTables." It's building the intuition for *why* each mechanism exists — what specific failure it was invented to survive — so that when you're handed a variant (a store that must never lose an acknowledged write, or one that must serve reads under 5ms at p99) you can reason from first principles about which pieces to keep, swap, or drop.

## Requirements and Scope

### Functional requirements

- `put(key, value)` — write or overwrite a value for a key.
- `get(key)` — retrieve the current value(s) for a key.
- Optionally `delete(key)`, and a way to surface concurrent conflicting writes to the caller rather than silently picking a winner.
- Values are opaque blobs (JSON, protobuf, images); the store never interprets them.
- No range scans, no secondary indexes, no cross-key transactions. If asked for these in an interview, say explicitly that they belong to a different system (a wide-column or document store) and scope them out.

### Non-functional requirements

- **Scale:** roughly 500 million distinct keys, about 50 TB of raw value data before replication.
- **Latency:** p99 under 10 ms for both `get` and `put` within one data center; p50 under 2 ms.
- **Availability:** keep accepting reads and writes through a single-node failure and through a network partition, even if that means serving temporarily stale or conflicting data.
- **Durability:** an acknowledged write survives the loss of any single node.
- **Scalability:** capacity and throughput scale roughly linearly with added nodes; no single router or coordinator is a hard bottleneck.
- **Tunability:** callers can dial consistency vs. availability differently per operation (a session cache and a ledger have different needs).

### Scoping questions worth asking out loud

- Internal infrastructure (trusted clients) or public-facing?
- Does any client need read-your-writes consistency, or is eventual consistency acceptable everywhere?
- What's the value size distribution — mostly small (session tokens under 1 KB) or multi-megabyte blobs?
- Single data center, or multi-region from day one?
- Do keys expire (cache-like TTL) or is this permanent storage?

Nail these down before drawing anything — several "right" answers in the deep dive flip depending on whether this is a cache in front of a database or the system of record itself.

## Back-of-the-Envelope

Ground the design in one scenario: a session-and-preferences store for a mid-size consumer app.

**Worked example: sizing the workload**

Assume 80 million daily active users, 40 operations/user/day, read:write ratio 9:1.

1. Daily ops: 80,000,000 × 40 = 3.2 billion ops/day.
2. Average QPS: 3,200,000,000 / 86,400 ≈ 37,000 QPS.
3. Peak QPS (4× average for an evening-traffic app): 37,000 × 4 ≈ 148,000 QPS.
4. Split: reads ≈ 133,000 QPS, writes ≈ 15,000 QPS at peak.

**Worked example: storage footprint**

Assume 500 million live keys, 2 KB average value, replication factor N = 3.

1. Raw data: 500,000,000 × 2 KB ≈ 1 TB.
2. With N = 3: 1 TB × 3 = 3 TB stored across the cluster.
3. Add ~15% overhead for indexes, bloom filters, per-record metadata: 3 TB × 1.15 ≈ 3.45 TB.
4. At 2 TB usable disk per node, capacity alone needs only ~2 nodes — throughput will push the real number far higher, as shown next.

**Worked example: cluster sizing from throughput, not capacity**

Assume one node sustains ~8,000 reads/sec and ~2,000 writes/sec for 2 KB values.

1. Read capacity needed: 133,000 / 8,000 ≈ 17 nodes.
2. Write capacity needed: 15,000 / 2,000 ≈ 7.5, round to 8 nodes — well under the read floor. (These per-node throughput figures already reflect each node's share of replicated traffic, so the two counts are directly comparable without separately re-applying the replication factor to one side.)
3. Reads dominate the sizing decision: ~17 nodes minimum.
4. Round up for headroom and rack-failure tolerance (losing a third of nodes shouldn't drop you below the floor): plan for roughly 24–30 nodes.

**Worked example: bandwidth**

At 148,000 peak QPS with ~2.2 KB per request (payload plus protocol overhead):

1. Total bandwidth ≈ 148,000 × 2.2 KB ≈ 326 MB/sec across the cluster.
2. Spread over ~25 nodes: ~13 MB/sec per node each way — trivial for a 1 Gbps NIC, though cross-datacenter replication can triple this figure.

These numbers exist to build intuition, not to be memorized — in an interview, show the arithmetic on whatever inputs you're given rather than quoting a memorized cluster size.

## High-Level Architecture

A client's request flows through a routing layer, gets mapped to the nodes that own that key, and returns once enough replicas agree.

```mermaid
flowchart LR
    C["Client"] --> LB["Load balancer"]
    LB --> R["Coordinator node"]
    R --> H["Consistent hash ring lookup"]
    H --> N1["Storage node A (replica 1)"]
    H --> N2["Storage node B (replica 2)"]
    H --> N3["Storage node C (replica 3)"]
    N1 --> D1[("Log + memtable + SSTables")]
    N2 --> D2[("Log + memtable + SSTables")]
    N3 --> D3[("Log + memtable + SSTables")]
    R --> G["Gossip membership"]
    G -.-> N1
    G -.-> N2
    G -.-> N3
```

- **Load balancer** spreads client connections across stateless coordinator processes; in a peer-to-peer design, any node can coordinate any request, avoiding a single router bottleneck.
- **Coordinator** is whichever node receives the request. It computes which physical nodes own the key (via the hash ring), forwards to the relevant replicas, and waits for quorum before replying.
- **Consistent hash ring** is a logical structure every node maintains (or learns via gossip), so ownership is computable locally without a central lookup service.
- **Storage nodes** each own a shard plus replicated copies of neighboring shards, and run their own local storage engine.
- **Gossip membership** runs on every node in the background, propagating liveness and ring-topology so the cluster converges on a shared view without a central coordinator.

There's deliberately no central metadata server here — favoring availability and horizontal scalability over the operational simplicity a central registry would offer, a trade-off revisited below.

## Deep Dives

### From a single node to a distributed keyspace

Start with the baseline: one machine, an in-memory hash map backed by a log for durability. That works until you outgrow one box's RAM, disk, CPU, or acceptable downtime. Distributing it means answering two questions independently: **which node(s) own a key** (partitioning) and **how many copies exist and where** (replication).

The naive scheme, `hash(key) % N`, breaks the moment N changes — adding or removing one node remaps nearly every key. That single flaw motivates consistent hashing, next.

This is also where CAP shows up directly. A network partition will happen — a switch fails, a rack loses its uplink. Each side must then choose: keep serving both sides (favoring **availability**, an AP system, accepting the two sides may now disagree) or refuse one side until the partition heals (favoring **consistency**, a CP system). You can't have both once a partition actually occurs. A session store almost always chooses AP — a stale session is cheaper than an outage. A store backing account balances may choose CP for some operations, accepting reduced availability to never serve conflicting truths. Choosing AP doesn't mean abandoning consistency — it means consistency becomes tunable and eventual, which is exactly what quorums and vector clocks manage.

### Partitioning with consistent hashing, and replicating to N nodes

Consistent hashing hashes both keys and nodes onto one circular space (say, 0 to 2³²−1). A key belongs to the first node found walking clockwise from its hash position. Adding or removing one node now only affects the keys between it and its ring predecessor — roughly `1/N` of the keyspace, not all of it.

```mermaid
flowchart TD
    K1["key: user:8842"] -->|hashes to| P1["Ring position 0x1A"]
    P1 --> N1["Owner: Node C"]
    K2["key: cart:5591"] -->|hashes to| P2["Ring position 0x77"]
    P2 --> N2["Owner: Node A"]
    N1 -.clockwise.-> N2
    N2 -.clockwise.-> N3["Node B"]
    N3 -.clockwise.-> N1
```

With only a handful of nodes placed randomly, one node can end up owning a disproportionate arc of the ring. The fix is **virtual nodes**: each physical machine gets many ring points (commonly 100–256) instead of one, smoothing the distribution and spreading a removed node's load across many survivors instead of dumping it on one neighbor.

**Worked example: consistent hashing with virtual nodes**

8 physical nodes, 150 virtual nodes each → 1,200 ring points, 500 million keys hashed roughly uniformly.

1. Expected keys per virtual node ≈ 500,000,000 / 1,200 ≈ 416,667.
2. Expected keys per physical node ≈ 416,667 × 150 ≈ 62.5 million — matching the even 1/8th share almost exactly.
3. Adding a 9th node (also 150 points) takes ~1/9th of the ring (≈55.6 million keys), pulled in small increments from many existing nodes rather than one large transfer.

Replication piggybacks on the same ring: for replication factor N, a key's replicas are the first N *distinct physical nodes* found walking clockwise from its position — a deterministic, coordinator-free way for any node to compute who holds copies of a key.

### Tunable consistency: quorums, vector clocks, and conflict resolution

With N replicas per key, define: **N** total replicas, **W** replicas that must ack a write, **R** replicas that must respond to a read. The load-bearing rule: if **W + R > N**, every read overlaps the most recent successful write on at least one replica.

**Worked example: quorum configurations (N = 3)**

- **W=2, R=2** (>3): balanced default — tolerates one slow/down node on either path while keeping read/write overlap.
- **W=1, R=1** (≤3): fastest, but reads can miss the latest write — fine for a cache, wrong where the last write must always be visible.
- **W=3, R=1** (>3): writes touch every replica (any one down blocks writes), reads are fast and always current — suits read-heavy, durability-critical workloads.
- **W=1, R=3** (>3): fast writes, slow reads that check every replica — rarely useful since it makes the more frequent operation the expensive one.

For the session-store example (9:1 reads, availability-favoring), **N=3, W=2, R=2** is the right default: survives one node down on either path, stays fast, and keeps quorum overlap.

```mermaid
sequenceDiagram
    participant Client
    participant Coord as Coordinator
    participant A as Replica A
    participant B as Replica B
    participant C as Replica C
    Client->>Coord: put(key, value)
    Coord->>A: write
    Coord->>B: write
    Coord->>C: write
    A-->>Coord: ack
    B-->>Coord: ack
    Coord-->>Client: success (W=2 reached)
    C-->>Coord: ack (late, still recorded)
```

Quorums don't say what to do when two writes hit the same key concurrently on different replicas — say, two devices updating preferences while partitioned. Last-write-wins by timestamp is simple but silently drops one write. **Vector clocks** fix this: each value carries a `{replica_id: counter}` map recording causal history, not wall-clock time. When two versions' clocks are **concurrent** (neither dominates), the coordinator can't pick a winner — it surfaces both as siblings and lets the application merge them (e.g., union two carts) using semantics the storage layer lacks. Clocks grow with the number of replicas that have ever written a key, so production systems prune old entries, accepting a small risk of re-surfacing an already-resolved conflict.

### Failure handling: sloppy quorums, hinted handoff, and anti-entropy

Strict quorums (always contact the exact N natural replicas) are fragile: if one is down, every write to that key blocks despite healthy capacity elsewhere. **Sloppy quorums** relax this — if a natural replica is unreachable, the coordinator writes to the next healthy ring node instead, tagging it with a hint: "this belongs to node X, hand it back when X recovers." That's **hinted handoff**: it keeps writes succeeding through transient failures at the cost of a brief window where the "wrong" node holds data it doesn't normally own.

Hinted handoff covers short outages; longer ones leave replicas silently drifting out of sync. **Anti-entropy** finds and fixes that drift without comparing entire datasets byte-for-byte, using a **Merkle tree**: each node builds a tree of hashes over its key range — leaves hash key buckets, parents hash their children's concatenation. Two replicas compare trees top-down; matching roots mean identical ranges and comparison stops immediately, mismatches mean only the divergent subtrees get descended into.

**Worked example: Merkle tree comparison cost**

1 million keys, branching factor 16, only 50 keys actually diverged between replicas.

1. Tree depth ≈ log₁₆(1,000,000) ≈ 5 levels.
2. Comparison touches only the handful of subtrees containing those 50 keys — a few hundred hash comparisons.
3. Naive full comparison would hash and exchange all 1 million keys — three to four orders of magnitude more work for the same result.

### Membership and failure detection via gossip

None of this works if nodes can't agree on who's in the cluster and who owns what. A **gossip protocol** solves this without a central coordinator: periodically, every node picks a few random peers and exchanges its local view of liveness and ring ownership, converging cluster-wide in `O(log n)` rounds with no single component whose failure blinds the rest.

```mermaid
flowchart LR
    N1["Node 1"] <-->|gossip| N2["Node 2"]
    N2 <-->|gossip| N3["Node 3"]
    N3 <-->|gossip| N4["Node 4"]
    N4 <-->|gossip| N1
    N1 <-->|gossip| N3
```

Liveness is usually more nuanced than a binary flag — a **phi accrual failure detector** outputs a continuously varying suspicion level from recent heartbeat intervals, letting the cluster distinguish "definitely dead" from "a little slow right now" and tune reroute aggressiveness accordingly, avoiding both premature handoff storms and slow detection of genuinely dead nodes.

### Storage engine and the read/write path

Each node's local engine is optimized for write-heavy, random-key access — the standard design is a **log-structured merge tree (LSM tree)** with three layers:

1. **Commit log:** every write is appended here first, sequentially, before anything else. Sequential appends are cheap even on spinning disk; this is what makes writes durable across a crash a microsecond later.
2. **Memtable:** an in-memory sorted structure (often a skip list) holding recent writes; reads check here first. Past a size threshold it flushes to disk as an immutable **SSTable**, and a fresh memtable takes over.
3. **SSTables:** immutable, sorted, on-disk files — sorted and immutable means they compress well and support efficient lookups. Background **compaction** merges SSTables, dropping overwritten and tombstoned entries so the number of files a read might check stays bounded.

The catch: a `get` for a key absent from the memtable may need to check several SSTables, each a disk seek. **Bloom filters** — compact probabilistic sets kept in memory per SSTable — let a node skip that seek for the common case: "definitely not present" with certainty, or "possibly present" with a small, tunable false-positive rate (often ~1%). Since false positives only cost an unnecessary disk check, never a wrong answer, this trades a little memory for much less disk I/O on misses.

**Write path:** client sends `put` → coordinator computes the N replicas via the hash ring → forwards the write to all N (or fewer, invoking sloppy quorum/hinted handoff) → each replica appends to its commit log, updates its memtable, and acks → coordinator returns success once W acks arrive → memtables flush to SSTables and compaction runs in the background.

**Read path:** client sends `get` → coordinator computes the N replicas → requests the value from R of them → each replica checks memtable, then SSTables (bloom filter first to skip files that can't contain the key) → replicas return version(s) with vector clocks → coordinator reconciles: a single dominant version returns directly; concurrent versions return as siblings for the application to merge → coordinator optionally triggers **read repair**, pushing the resolved version back to any replica that answered stale, folding anti-entropy into ordinary read traffic.

```mermaid
sequenceDiagram
    participant Client
    participant Coord as Coordinator
    participant A as Replica A
    participant B as Replica B
    Client->>Coord: get(key)
    Coord->>A: read
    Coord->>B: read
    A-->>Coord: value v1, clock c1
    B-->>Coord: value v1, clock c1
    Coord-->>Client: v1 (quorum agreed)
```

## Trade-offs

| Approach | Latency | Consistency | Ops burden | When it fits |
|---|---|---|---|---|
| Single strongly-consistent leader per shard (Raft/Paxos-backed) | Higher write latency (majority ack per write) | Strong (linearizable) | Moderate — leader election, log replication tooling | Config stores, locks, anything where two clients must never see different "truths" |
| Leaderless, quorum-based (N/W/R, this lesson's design) | Low, tunable per op | Eventual by default, tunable toward quorum-strong | Higher — anti-entropy, conflict resolution, gossip tuning | Session stores, carts, high-availability caches where brief inconsistency is affordable |
| Single-node in-memory cache in front of a durable store | Lowest (sub-ms) | Whatever the backing store provides; the cache itself has none | Lowest for the cache; complexity pushed downstream | Hot-key acceleration in front of a real system of record, not itself the source of truth |
| Sharded relational store with synchronous replication | Higher (synchronous commit) | Strong within a shard | High — migrations, failover tooling, cross-shard transactions | When you actually need secondary indexes, transactions, or joins — a sign this isn't really a KV problem |

Every row buys latency and availability at the price of consistency, operational complexity, or both. There's no configuration that's simply "better," only better *for a stated workload* — which is why requirements-gathering isn't a formality.

## Failure Modes and Pitfalls

- **Hot keys:** a viral key can overwhelm the handful of nodes that own it even on a perfectly balanced ring, because ring balance assumes uniform key *count*, not popularity. Mitigate with client-side caching or splitting a hot key into sub-keys.
- **Clock skew breaking last-write-wins:** if timestamps ever substitute for causal ordering, unsynchronized clocks can make an older write look newer and silently overwrite good data — exactly what vector clocks exist to avoid, but a common shortcut candidates propose without noticing the risk.
- **Unbounded vector clock growth:** unpruned clocks bloat storage and slow every comparison on high-churn keys; mention a pruning strategy.
- **Compaction storms:** if compaction falls behind after a write burst, reads check more uncompacted SSTables — a slow, creeping p99 regression rather than a hard outage, and harder to diagnose.
- **Hinted handoff pile-up:** an extended outage lets hints accumulate elsewhere, consuming disk on nodes that don't normally own that data; real systems cap hint retention and fall back to full anti-entropy.
- **Split-brain during partition:** an AP system accepting writes on both sides of a partition *will* produce conflicting writes by design — say this out loud rather than letting it look like an unnoticed bug.
- **Reaching for relational features:** the most common interview pitfall is adding secondary indexes, joins, or multi-key transactions "just in case." State explicitly that these are out of scope or belong to a different system.

## Real-World Systems

Amazon's Dynamo paper (2007) is the foundational public description of this design family: consistent hashing, sloppy quorums with hinted handoff, vector clocks, and Merkle-tree anti-entropy — nearly every mechanism in this lesson traces back to it.

Apache Cassandra, built at Facebook and later open-sourced, paired Dynamo-style partitioning and replication with a Bigtable-style LSM storage engine, and popularized tunable per-query consistency levels (`ONE`, `QUORUM`, `ALL`) as a first-class client API.

Riak, built by Basho, is one of the most direct open-source implementations of the Dynamo paper, including explicit sibling resolution for vector-clock conflicts surfaced to the application — useful for seeing the "push conflict resolution to the app" philosophy expressed in a real client API.

DynamoDB, Amazon's managed successor, publicly departs from several original Dynamo choices — a simpler consistency model (eventually or strongly consistent reads, chosen per request) behind a fully managed control plane — showing how a production service can simplify the client-facing model once the underlying engineering matures.

Redis Cluster takes a different partitioning approach worth contrasting: a fixed set of 16,384 hash slots assigned to nodes, with resharding done by explicitly migrating slots — a simpler mental model that trades some of consistent hashing's smoothness for more predictable, explicitly-controlled rebalancing.

## Interview Q&A

**Q: Why not just use `hash(key) % N`?**
Changing N remaps nearly every key, forcing a massive shuffle for a routine capacity change. Consistent hashing bounds the remap to roughly `1/N` of the keyspace, and virtual nodes keep that redistribution balanced across many machines.

**Q: How do you decide W and R for a given N?**
Start from the requirement: if every read must reflect the latest write, pick W + R > N. If raw speed matters more than freshness, drop below that threshold. The read:write ratio should push you toward making the more frequent operation the cheaper one.

**Q: What happens if two clients write the same key concurrently during a partition?**
Both writes are accepted locally in an AP system, and their vector clocks end up concurrent. The next read that sees both versions surfaces them as siblings instead of silently discarding one, deferring resolution to the application.

**Q: Why do you need both hinted handoff and Merkle-tree anti-entropy?**
Hinted handoff handles short, common outages cheaply and immediately but degrades for long ones. Merkle trees handle the general case — arbitrary drift, any cause, any duration — at the cost of a heavier background process. You need the cheap fast path and the thorough slow path together.

**Q: How does a bloom filter make reads faster, and what if the false-positive rate is wrong?**
It lets a node skip disk reads for SSTables that provably lack a key, since bloom filters have no false negatives. Too high a false-positive rate (too little memory) means unnecessary disk seeks on misses almost as often as with no filter at all.

**Q: How would this change for strict linearizable consistency?**
Move from a leaderless quorum model to a single-leader-per-shard model using Raft or Paxos, accepting higher write latency (a write isn't acked until a majority persists it) for a guarantee that every read reflects every prior acknowledged write.

**Q: What failure is N > 1 actually guarding against?**
Disk and node failure. With N=1, losing the one node that owns a key loses that key permanently until a backup restores it. N=3 survives any single node failure and, with the right W, keeps serving writes to that key while one replica is down.

**Q: Where does this design break down?**
The moment you need cross-key transactions, secondary indexes, or range queries — at that point you're describing a relational, document, or wide-column database, and forcing those semantics onto a KV store means bolting on a second system anyway.

## Glossary

| Term | Common misconception | Precise definition |
|---|---|---|
| Consistent hashing | "Just a fancier modulo" | Maps keys and nodes onto a shared ring so adding/removing a node remaps only the keys between it and its ring neighbor, not the whole keyspace. |
| Virtual nodes | "Extra nodes for redundancy" | Multiple ring positions per physical node, used to smooth load distribution — they add no replicas or capacity by themselves. |
| Quorum (N/W/R) | "A quorum always means 51%" | Tunable counts — total replicas (N), required write acks (W), required read responses (R) — where W + R > N guarantees overlap; the numbers are a policy choice, not fixed at majority. |
| Vector clock | "Just a timestamp per replica" | A per-value `{replica: counter}` map recording causal history, used to detect whether one version supersedes another or the two are concurrent, without relying on synchronized clocks. |
| Sloppy quorum | "A quorum that's just less strict" | A quorum satisfied by any W/R healthy ring nodes, not necessarily the exact natural replicas, when those are unreachable. |
| Hinted handoff | "A retry queue" | A substitute node temporarily stores a write meant for an unreachable natural replica, tagged to forward once that replica recovers. |
| Anti-entropy | "Periodic backups" | A background repair process reconciling drift between out-of-sync replicas, typically via Merkle trees to localize differences efficiently. |
| Merkle tree | "A tree that stores the data" | A tree of hashes (not data) over key ranges, letting replicas find divergence by comparing hashes top-down instead of transferring every record. |
| Gossip protocol | "A fancy name for polling a central server" | A peer-to-peer protocol where nodes periodically exchange state with random peers, converging cluster-wide information without a central coordinator. |
| Bloom filter | "A cache of recently seen keys" | A fixed-size probabilistic set answering "definitely absent" or "possibly present" with no false negatives and a small tunable false-positive rate. |
| LSM tree | "Just a fancier B-tree" | Buffers writes in memory (memtable), flushes them as immutable sorted files (SSTables), favoring fast sequential writes over in-place updates. |
| Read repair | "A manual data-fix operation" | An automatic step where a quorum read detects a stale replica's response and pushes the correct version back to it, folding repair into normal read traffic. |

## Further Reading

- [Dynamo: Amazon's Highly Available Key-value Store (2007)](https://www.allthingsdistributed.com/files/amazon-dynamo-sosp2007.pdf) — the original paper tying consistent hashing, sloppy quorums, vector clocks, and Merkle-tree anti-entropy into one system.
- [Cassandra: A Decentralized Structured Storage System (2010)](https://www.cs.cornell.edu/projects/ladis2009/papers/lakshman-ladis2009.pdf) — how Dynamo-style replication was combined with a Bigtable-style LSM engine.
- [Bigtable: A Distributed Storage System for Structured Data (2006)](https://research.google/pubs/bigtable-a-distributed-storage-system-for-structured-data/) — the paper that popularized the SSTable/memtable storage model.
- [Apache Cassandra documentation — Consistency](https://cassandra.apache.org/doc/latest/cassandra/architecture/dynamo.html) — how a maintained system exposes tunable per-query consistency.
- [Riak KV documentation — Causal Context](https://docs.riak.com/riak/kv/latest/learn/concepts/causal-context/) — sibling values and vector clocks surfaced in a real client API.
- [The Phi Accrual Failure Detector (Hayashibara et al., 2004)](https://ieeexplore.ieee.org/document/1353004) — the continuously-valued suspicion approach behind the gossip/membership deep dive.
- [In Search of an Understandable Consensus Algorithm (Raft paper, 2014)](https://raft.github.io/raft.pdf) — contrast material for the "what if you need strict consistency" question.
