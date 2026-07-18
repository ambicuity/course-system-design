# Design Consistent Hashing

## The Problem

Imagine you run the session-cache tier in front of a checkout API. Every shopper's cart, applied coupons, and inventory holds live in an in-memory store, sharded across a fleet of cache nodes so no single machine holds all of it. A request comes in with a session token, and something has to decide, in under a millisecond, which of your three hundred cache nodes owns that token. The naive answer — hash the token, take it modulo the node count, route there — works fine right up until you scale the fleet from 300 nodes to 301, or a rack fails and you drop to 297. At that moment the scheme detonates: the modulus changes, and nearly every key maps to a different node than it did a second ago. Your cache population effectively evaporates, every lookup becomes a miss, and the origin database takes the full weight of traffic it was never provisioned for.

This is the core tension in distributed data placement: you want an assignment function that is cheap to compute, spreads load evenly, and — the part that's easy to get wrong — is *stable* under membership changes. Stability means adding or removing one node out of N should move only a small, bounded fraction of keys, not nearly all of them. Get this wrong in a replicated store and a single node failure triggers a full data reshuffle across the cluster, saturating network links and blowing latency SLAs exactly when you can least afford it.

Consistent hashing is the standard answer, and it shows up constantly outside of caches too: sharding a distributed database, routing through a load balancer pool that autoscales, picking which CDN edge serves an object, assigning message-log partitions to consumers. The idea is elegant on a whiteboard — arrange servers and keys on a circle and walk clockwise — but the real engineering is in the details: how many virtual replicas per node, how you handle nodes of different capacity, and what actually happens, arithmetically, when membership changes. That's what this lesson works through.

## Requirements and Scope

**Functional requirements**

- Given a key (session ID, row ID, object path), deterministically map it to exactly one owning node (or N distinct owning nodes, with replication) without a centralized lookup table.
- Support adding/removing a node (planned decommission or unplanned failure) without disrupting the mapping for keys that don't need to move.
- Support heterogeneous node capacity — a node with twice the RAM/disk of another should receive roughly twice the share of keys.
- Provide replication: each key lands on N distinct physical nodes, not just one.

**Non-functional requirements, with concrete targets**

- **Balance:** no node should carry more than ~1.15x average load (250 nodes, ideal share 0.4% each; no node above ~0.46%).
- **Movement bound:** adding/removing 1 node out of N should move roughly `1/N` of the keyspace (derived below), not the ~100% naive modulo hashing produces.
- **Lookup latency:** the routing decision itself should resolve well under 100 microseconds — an in-memory binary search, not a network call.
- **Availability during rebalance:** keep serving reads/writes for keys that haven't moved while data copies to/from a changed node.
- **Scale target:** grow from ~50 to 1,000 nodes over the cluster's lifetime, holding 5-10 billion keys, without a redesign.

**Scoping questions worth asking**

- Is this for routing (stateless LB, CDN edge selection) or placement of durable, replicated data (a database shard map)? This changes how aggressively you can rebalance.
- What's the replication factor, and must replicas land on distinct racks/AZs, not just distinct nodes?
- Are nodes homogeneous, or do capacities vary 2x-10x across the fleet?
- Is membership churn frequent (autoscaling every few minutes) or rare (manual capacity additions monthly)?
- Do clients look up ownership themselves, or does a routing tier own the ring on their behalf?

## Back-of-the-Envelope

**Cluster and data size.** Assume 250 physical storage nodes, each with 2 TB of usable SSD, holding a combined dataset of 8 billion keys with an average key+value size of 250 bytes, replicated 3x for durability.

**Worked example — raw storage:**
```
raw data       = 8e9 keys × 250 bytes           = 2,000,000,000,000 bytes  ≈ 2.0 TB
replicated ×3  = 2.0 TB × 3                     ≈ 6.0 TB
per-node share = 6.0 TB / 250 nodes              ≈ 24 GB/node
```
That's comfortably inside a 2 TB SSD budget per node, with headroom for growth and mid-rebalance duplication.

**Traffic.** Assume 400,000 reads/sec and 60,000 writes/sec at peak, roughly uniform across keys (we'll revisit hotspots later).

```
per-node reads  = 400,000 / 250   = 1,600 reads/sec/node
per-node writes = 60,000 / 250    =   240 writes/sec/node
```
Both are trivial for a modern node with SSD and an in-memory hot set, so the bottleneck we're designing against is *balance*, not raw throughput.

**Ring metadata size.** Suppose each physical node is represented by 150 virtual nodes on the ring (we'll justify this number in the deep dive on virtual nodes).

```
virtual nodes total = 250 nodes × 150 vnodes/node = 37,500 points on the ring
bytes per entry      = 8 bytes (hash) + ~24 bytes (node reference/metadata) ≈ 32 bytes
total ring size       = 37,500 × 32 bytes ≈ 1.2 MB
```
A 1.2 MB sorted array fits trivially in L2/L3 cache, which is why every client can hold its own full ring copy and do lookups locally with zero network round-trips — this is what makes sub-100-microsecond routing achievable.

**Movement on a single node addition.** Going from 250 to 251 nodes, ideal movement is `1/251 ≈ 0.4%` of the keyspace — roughly 32 million keys out of 8 billion — versus close to 100% for naive modulo hashing on the same event (~250x difference; the deep dive below derives this).

## High-Level Architecture

A one-line summary before the diagram: clients or a thin routing tier hold an in-memory ring; a small control plane tracks membership and pushes ring updates; the data nodes just serve reads/writes for the keys they own.

```mermaid
flowchart LR
    C["Client / API service"] --> R["Router with in-memory ring"]
    R --> N1["Storage node A"]
    R --> N2["Storage node B"]
    R --> N3["Storage node C"]
    R --> N4["Storage node D"]
    CP["Membership control plane"] -- "ring updates" --> R
    N1 -- "heartbeat" --> CP
    N2 -- "heartbeat" --> CP
    N3 -- "heartbeat" --> CP
    N4 -- "heartbeat" --> CP
    CP -- "gossip / config store" --> GS["Shared ring config (etcd/ZK/S3)"]
```

**Components and data flow:**

- **Client / API service** — the caller with a key to read or write; doesn't know which physical node owns it.
- **Router** — a library embedded in the client (as in many Cassandra drivers) or a standalone proxy tier. Holds the ring as a sorted array of `(hash position → node)` pairs and does an O(log V) binary search per key, V being the virtual node count.
- **Storage nodes** — own a contiguous arc of the ring (union of their virtual node positions) and serve reads/writes, reporting health via heartbeat.
- **Membership control plane** — source of truth for which physical nodes exist and how many virtual replicas each gets; detects failures and publishes a new ring version on change.
- **Shared ring config** — a small, strongly-consistent store (etcd, ZooKeeper, a versioned object) all routers pull from, so every router converges on the same ring.

The critical property: routing decisions happen locally, in-process, with no network call on the hot path. The only chatter is the occasional ring update when membership actually changes.

## Deep Dives

### The rehashing problem with hash mod N

Start with the scheme everyone reaches for first: `node = hash(key) mod N`. It's fast, deterministic, and perfectly uniform if your hash function is good — right up until N changes.

**Worked example.** Suppose N = 4 servers (numbered 0-3) and you're placing 8 keys, using a simplified hash that just returns an integer:

| key | hash(key) | hash mod 4 (N=4) | hash mod 3 (N=3, server 3 removed) |
|---|---|---|---|
| k1 | 17 | 1 | 2 |
| k2 | 22 | 2 | 1 |
| k3 | 31 | 3 | 1 |
| k4 | 40 | 0 | 1 |
| k5 | 53 | 1 | 2 |
| k6 | 61 | 1 | 1 |
| k7 | 78 | 2 | 0 |
| k8 | 85 | 1 | 1 |

Removing just one server out of four changes the modulus from 4 to 3: k1, k2, k3, k4, k5, and k7 all land on a *different* server than before — only k6 and k8 keep the same owner, a coincidence of small numbers, not a guarantee. Six of eight keys (75%) moved for removing one of four nodes. At real scale, removing or adding any single node changes the modulus for essentially every key, because `hash(key) mod N` and `hash(key) mod (N±1)` agree only for a vanishing fraction of values. For a cache, that's a near-total flush — every read misses, and the origin absorbs traffic it wasn't sized for. For a replicated store, nearly the entire dataset must be copied to new owners simultaneously — both a correctness risk (stale reads mid-copy) and an operational one (network and disks saturated exactly when you can least afford it).

Consistent hashing's fix is to decouple "which bucket does this key fall in" from "how many buckets are there," so changing the bucket count only perturbs keys near the boundary of the change — not the whole keyspace.

### Building the ring: placement and clockwise lookup

Consistent hashing maps both nodes and keys into the same numeric space — the output range of a hash function like a 32-bit or 128-bit hash, visualized as points on a circle from 0 to `2^32 - 1` and back to 0. Ownership follows a simple rule: a key belongs to the first node whose position is greater than or equal to the key's hash position, walking clockwise; running off the top wraps back to zero.

```mermaid
flowchart TD
    subgraph Ring["Hash ring (0 to 2^32-1, wraps around)"]
        NA["Node A @ 15"]
        NB["Node B @ 40"]
        NC["Node C @ 70"]
        ND["Node D @ 95"]
    end
    K1["key hash = 22"] -- "clockwise scan" --> NB
    K2["key hash = 60"] -- "clockwise scan" --> NC
    K3["key hash = 98"] -- "wraps to" --> NA
```

Concretely: node A sits at position 15, B at 40, C at 70, D at 95 (mod 100, for readability). A key hashing to 22 belongs to B, the first node at or past 22 clockwise. A key hashing to 60 belongs to C. A key hashing to 98 has no node left before wrapping, so it lands on A, the first node past position 0.

The ring itself is just a sorted array of `(position, node_id)` pairs. Lookup is a binary search for the smallest position `>= hash(key)`, wrapping to index 0 if the search runs off the end:

```python
def find_owner(ring_positions, ring_nodes, key):
    h = hash_to_ring_space(key)
    idx = bisect_left(ring_positions, h)
    if idx == len(ring_positions):
        idx = 0
    return ring_nodes[idx]
```

That's the whole trick: nodes claim arcs of a circle, keys fall somewhere on the circle, and ownership is "whoever's arc you land in." Removing or adding a node only affects the arc immediately around it, not the whole ring — which is exactly what fixes the rehashing problem.

### Adding and removing nodes: how much data actually moves

When node C at position 70 is removed, only keys that used to belong to C — those hashing between B's position (40) and C's (70) — need to move, and they move to the *next* node clockwise, D at 95. Anything owned by A or B is completely unaffected, because their arcs didn't change.

**Worked example — movement math.** With N nodes evenly spaced (ignore virtual nodes for a moment), each owns roughly `1/N` of the keyspace. Removing one node hands its entire arc to exactly one neighbor:

```
before: 250 nodes, each owns ~1/250 = 0.40% of keyspace
remove 1 node: its 0.40% of keys move to its clockwise neighbor
everyone else: 0% movement
total keys moved / total keys = 1/250 ≈ 0.40%
```

Compare to modulo hashing's ~100% movement for the same event. Adding a node is the mirror image: it claims a ring position, splits an existing arc in two, and takes roughly `1/(N+1)` of the keyspace, carved out of one neighbor (or, with virtual nodes, small slices from several) — matching the ~32 million keys estimated earlier.

This is the property that justifies the added complexity over modulo hashing: **movement scales as `O(1/N)` per membership change, not `O(1)`.** For replicated systems it also bounds the "under-replication window" — data temporarily below its target replica count while copies catch up is proportional to the arc that moved, not the whole dataset.

### Virtual nodes: taming uneven partitions and hot keys

The naive ring (one point per physical node) has two problems that only show up once you actually build it.

**Problem 1: uneven partition sizes.** Randomly placing 250 points on a circle doesn't give equal arc lengths — some nodes get a noticeably bigger slice purely from randomness, like darts dropped randomly on a line landing in uneven gaps. With only 250 sample points, relative standard deviation of arc length is large — on the order of 100% for one point per node, meaning some nodes carry 2-3x average load while others get a fraction of it.

**Problem 2: hotspot keys and cascading failures.** Even with even average sizing, a failed node's *entire* arc dumps onto one neighbor, potentially doubling its load instantly and causing it to fail too — a cascading pattern that has taken down clusters during bad rolling restarts.

**The fix: virtual nodes (vnodes).** Instead of one position per physical node, place it at many — say 150-200 — scattered around the ring, each an independent hash of `node_id + replica_index`. Each physical node now owns 150-200 small, scattered arcs rather than one big contiguous one.

```mermaid
flowchart LR
    subgraph Physical["Physical nodes"]
        PA["Node A"]
        PB["Node B"]
    end
    subgraph Virtual["Virtual points on ring"]
        VA1["A#1"]
        VB1["B#1"]
        VA2["A#2"]
        VB2["B#2"]
        VA3["A#3"]
        VB3["B#3"]
    end
    PA --> VA1
    PA --> VA2
    PA --> VA3
    PB --> VB1
    PB --> VB2
    PB --> VB3
```

This solves both problems at once. **Balance:** with V virtual points per node, relative standard deviation of a node's share shrinks roughly as `1/sqrt(V)`. One vnode per node gives ~100% relative stddev (wildly uneven); 150 vnodes brings that to roughly `1/sqrt(150) ≈ 8%`, so nodes typically land within ±8-16% of the ideal average — comfortably inside our 1.15x balance target. **Failure blast radius:** a failed node's 150 small arcs are scattered across the ring, so its load is picked up by ~150 different neighbors instead of dumping entirely onto one — each absorbs roughly `1/150` of the failed load, a much gentler failure mode.

**Worked example — choosing vnode count.** To keep node share within ±10% of average with reasonable confidence: since relative stddev ≈ `1/sqrt(V)`, solving `1/sqrt(V) ≈ 0.10` gives `V ≈ 100`. Round up for safety margin (Cassandra's historical default was 256), and 150-200 vnodes per physical node is a defensible, commonly-used choice — the number used in the earlier ring-size calculation.

The cost of vnodes is a bigger ring (still trivially small, as computed earlier) and slightly more coordination overhead during membership changes, since one physical node join/leave now touches many small arcs instead of one.

### Weighting heterogeneous nodes, and naming the alternatives

Real fleets aren't homogeneous — you buy servers with double the RAM two years after the original cluster, or run a mixed fleet mid-migration. Virtual nodes give a natural knob: **assign vnode count proportional to capacity** instead of a flat count per node. A node with twice the baseline disk/RAM gets 300 vnodes where a baseline gets 150; half-capacity gets 75. Since expected load share is proportional to vnode count, this translates capacity ratio directly into load ratio without touching the lookup algorithm at all.

Two alternatives are worth naming, since interviewers and design docs bring them up:

- **Jump consistent hash** (Lamping & Veach, Google) computes a bucket index directly from a key and bucket count via a tight loop, no ring at all — faster, zero memory overhead. Catch: it only supports adding/removing buckets at the *end* of a numbered sequence, so arbitrary removal or per-node weighting need extra layering. Good fit for interchangeable nodes and append-only membership changes.
- **Rendezvous hashing (HRW)** scores every node per key (`score = hash(key, node_id)`) and picks the highest scorer. No ring needed, handles weighting and arbitrary removal cleanly — but naive lookup is `O(N)` instead of `O(log N)`, which matters at thousands of nodes.

The ring's advantage is `O(log N)` lookup with straightforward incremental rebalancing and a long production track record — why it remains the default for large key-value stores.

## Trade-offs

| Approach | Lookup cost | Movement on membership change | Handles arbitrary weighting | Handles arbitrary node removal | Operational maturity |
|---|---|---|---|---|---|
| Modulo hashing (`hash % N`) | O(1) | ~100% of keys | Awkward (fake duplicate slots) | Yes, but rehashes everything | Simple, but effectively unusable at scale |
| Consistent hashing, no vnodes | O(log N) | ~1/N of keys, but uneven per-node | No | Yes | Rarely used alone; uneven balance in practice |
| Consistent hashing with vnodes | O(log(N·V)) | ~1/N of keys, evenly spread | Yes (vary V per node) | Yes | Industry standard (Dynamo, Cassandra) |
| Jump consistent hash | O(log N), no memory | ~1/N of keys | Not natively | Only from the end of the sequence | Great for stateless, append-only bucket sets |
| Rendezvous hashing | O(N) naive, O(log N) with tricks | ~1/N of keys | Yes, naturally | Yes | Common in CDN/cache client libraries |

The practical decision: heterogeneous nodes with arbitrary removal → ring with vnodes. Stable, append-only, interchangeable buckets, minimal memory → jump consistent hash. Small fleet where `O(N)` lookup is cheap and clean weighting matters more than raw speed → rendezvous hashing.

## Failure Modes and Pitfalls

- **Forgetting replica placement constraints.** Taking the first N distinct *physical* nodes clockwise (not just N distinct vnodes, which might share a machine) is essential — naive code can replicate a key onto vnodes owned by the same machine, silently dropping effective replication factor to 1.
- **Ignoring rack/AZ awareness.** A topology-blind ring can place all 3 replicas in the same AZ by chance, defeating replication when that AZ has an outage. Production rings (Cassandra's `NetworkTopologyStrategy`) skip candidates that would violate a "distinct rack/AZ" constraint.
- **Too few virtual nodes.** Picking a small vnode count (10-20) to save memory invites uneven balance — one node quietly runs 40% hotter than average for months before a capacity review catches it.
- **Client rings falling out of sync.** If routers pull updates lazily or via slow gossip, clients can briefly disagree who owns a key, producing a spurious miss or a lost update without read-repair or quorum.
- **Treating consistent hashing as a substitute for quorum/consensus.** The ring answers "who owns this key," not "how do we agree on the value when replicas disagree." You still need conflict resolution (quorum reads/writes, vector clocks, last-write-wins) layered on top.
- **Hot single keys, not just hot partitions.** Virtual nodes fix *arc* imbalance, not one viral key getting disproportionate traffic — that's still a single ring point. Needs separate mitigation: client caching, key-level fan-out, or request coalescing.

## Real-World Systems

Amazon's Dynamo paper (2007) put ring hashing with virtual nodes on the map for production key-value storage, pairing the ring with vector clocks for conflict resolution and sloppy quorums for availability during partitions — it explicitly cited uneven load from a naive ring as the problem virtual nodes were built to solve. Apache Cassandra's partitioner descends directly from that design, historically using a configurable virtual-node count per node (`num_tokens`) and iterating on placement to improve balance during bootstrap and decommission. CDNs and layer-7 load balancers commonly use ring-style or rendezvous-style hashing to pick which origin serves a given object key, keeping hit ratios stable as pools autoscale — a naive modulo scheme would cause a wave of misses on every scaling event. Memcached client libraries across ecosystems adopted consistent hashing so adding or removing a node wouldn't invalidate the entire cache, a well-known pain point with modulo-based sharding before ring hashing became the default.

## Interview Q&A

**Q: Why not just use a bigger, well-tuned modulo hash instead of consistent hashing?**
Collision quality isn't the problem — the problem is what happens to the *mapping* when N changes. No matter how good the hash function is, `hash(key) mod N` and `hash(key) mod (N±1)` disagree for almost every key. Consistent hashing decouples key placement from the current node count, which a better hash function can't do.

**Q: How do you pick the number of virtual nodes per physical node?**
Balance relative standard deviation of load (`~1/sqrt(V)`) against memory and lookup cost. Most production systems land between 100 and 300 vnodes per node; higher gives diminishing balance improvement while making rebalancing (which touches every vnode's arc) proportionally more expensive.

**Q: How would you replicate a key across 3 availability zones using this ring?**
Walk clockwise from the key's position, taking the first 3 distinct physical nodes that also satisfy "no two replicas share an AZ," skipping candidates from an already-represented AZ — exactly what topology-aware strategies in systems like Cassandra do.

**Q: A node fails. Walk me through what happens to the ring and in-flight requests.**
The control plane detects it via missed heartbeats, removes the node's vnode entries, and publishes an updated ring. Keys from the failed arcs resolve to the next clockwise node — for a replicated store that node likely already has a live replica; for a pure cache those keys are cold and miss through to origin until repopulated.

**Q: How is jump consistent hash different, and when would you pick it?**
It replaces the ring's memory and pointer-chasing with a closed-form arithmetic computation of bucket index from key and bucket count, giving O(log N) time with zero extra memory. Pick it when the bucket set only grows/shrinks by appending or removing the highest-numbered bucket and you don't need per-node weighting.

**Q: What does consistent hashing not solve that you'd still need to design separately?**
Conflict resolution when replicas diverge (vector clocks, CRDTs, last-write-wins), read/write quorum semantics for consistency guarantees, and single-hot-key overload, which needs request coalescing or key-level fan-out instead.

## Glossary

| Term | Common misconception | Precise definition |
|---|---|---|
| Consistent hashing | A specific hash function | A scheme mapping keys to nodes via a shared coordinate space (typically a ring) so membership changes move only a small, bounded fraction of keys |
| Virtual node (vnode) | A separate machine or process | One of several logical positions a single physical node claims on the ring, used to improve balance and shrink failure blast radius |
| Hash ring | A literal circular data structure | A conceptual model, implemented as a sorted array of hash positions, where wrapping from max value back to zero gives the circular property |
| Rebalancing | Something that only happens on failure | Any key redistribution triggered by a membership change — planned scale-out, decommission, or unplanned failure all trigger it |
| Hotspot key | Any node with high load | Specifically one key (not a range or partition) receiving disproportionate traffic, which no ring or partitioning scheme alone fixes |
| Replication factor (RF) | The number of backup copies | The total distinct nodes holding a copy of data, including the primary — RF=3 means 3 total copies, not 1 primary plus 3 backups |
| Rendezvous hashing (HRW) | A ring-based variant of consistent hashing | An independent algorithm that scores every node per key and picks the highest scorer, with no ring involved |
| Jump consistent hash | A drop-in replacement for any ring | An algorithm restricted to sequentially numbered, appendable/removable-from-the-end bucket sets, trading that restriction for zero memory overhead |
| Partition (in this context) | A database partition/shard file | The arc of the ring — and the set of keys — owned by one node or virtual node |
| Sloppy quorum | A quorum that ignores consistency | A Dynamo-style technique where, if a ring-designated node is unavailable, a temporary "hinted handoff" node accepts the write to preserve availability, reconciling later |

## Further Reading

- [Dynamo: Amazon's Highly Available Key-value Store (2007)](https://www.allthingsdistributed.com/files/amazon-dynamo-sosp2007.pdf) — the paper that made the ring-plus-virtual-nodes design standard in production distributed storage, alongside vector clocks and sloppy quorums.
- [Consistent Hashing and Random Trees (Karger et al., 1997)](https://www.cs.princeton.edu/courses/archive/fall09/cos518/papers/chash.pdf) — the original academic paper introducing consistent hashing, developed for web cache load distribution.
- [A Fast, Minimal Memory, Consistent Hash Algorithm (Lamping & Veach, Google, 2014)](https://arxiv.org/abs/1406.2294) — the jump consistent hash paper, useful for contrasting a ring-free approach against the ring.
- [Apache Cassandra documentation: data distribution and replication](https://cassandra.apache.org/doc/latest/cassandra/architecture/dynamo.html) — describes how a production system implements token ranges, virtual nodes, and topology-aware replica placement.
- [Random Rendezvous Hashing (Thaler & Ravishankar, 1996 concept, various public summaries)](https://en.wikipedia.org/wiki/Rendezvous_hashing) — background on the highest-random-weight alternative to ring-based hashing.
- [Maglev: A Fast and Reliable Software Network Load Balancer (Google, NSDI 2016)](https://research.google/pubs/pub44824/) — a real production load-balancing system using a consistent-hashing-style lookup table with its own balance and stability guarantees, useful for contrasting with a plain ring.
