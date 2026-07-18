# Real-time Gaming Leaderboard

## The Problem

You're asked to build the leaderboard for a competitive mobile game. Every time a match ends, a player's score changes, and that change has to surface somewhere: "you're #4,382 globally," a top-10 panel on the home screen, and "the two players just above and below you." It sounds like a glorified `ORDER BY score DESC` query. It isn't, and the gap between those two descriptions is the whole lesson.

The reason it's hard: a leaderboard is a global, constantly-shifting total order over tens of millions of rows, and you're asked to answer three different questions against that order in real time — top-K, one player's rank, and that player's neighbors. Each is a different access pattern. Top-K is a range scan from the front. A single player's rank is "how many elements precede this one," which is `O(log n)` on a structure that maintains ordering continuously, but a full scan on a table that doesn't. And every read has to reflect writes arriving thousands of times a second without serving stale or wildly inconsistent standings.

The naive design — a `players` table, a `score` column, a B-tree index, `RANK() OVER (ORDER BY score DESC)` — works fine at 10,000 rows. It collapses at exactly the scale and update frequency that makes a leaderboard worth building. Getting this right means picking a data structure whose native operations *are* the leaderboard's requirements, not a general-purpose store bent into that shape.

## Requirements and Scope

**Functional requirements**

- Submit a score update after a match ends.
- Fetch the global top *K* players (K typically 10–100) with username, score, rank.
- Fetch one player's current rank and score.
- Fetch a player's neighborhood — the *N* players immediately above and below (N ≈ 4–5 each side).
- Support periodic season resets without discarding history.

**Nonfunctional requirements** (own example numbers, used throughout)

- 18 million daily active players (DAU), 30 million total registered accounts.
- Leaderboard reads return in under 100 ms at p99.
- Score writes reflected in rank queries within 2 seconds — near real-time, not sub-second global consistency.
- Survives a single node failure with zero committed scores lost.
- Read:write ratio roughly 15:1.

**Scoping questions worth asking**

- One global leaderboard, or millions of small ones (per-friend-group, per-guild)? The answer changes the architecture entirely.
- Do ties need deterministic ordering?
- Is exact rank required everywhere, or only near the top?
- Is historical rank ("what was I ranked on March 3rd") required?
- Can scores only increase, or can they also decrease?

## Back-of-the-Envelope

**Worked example: write throughput.** Assume each of 18M DAU finishes an average of 6 scored matches/day.

```
total score updates/day = 18,000,000 × 6 = 108,000,000
average writes/sec      = 108,000,000 / 86,400 ≈ 1,250 writes/sec
peak writes/sec (8× regional-peak multiplier) ≈ 10,000 writes/sec
```

**Worked example: read throughput.** Each active player checks the leaderboard an average of 10 times/day.

```
total reads/day   = 18,000,000 × 10 = 180,000,000
average reads/sec ≈ 2,080 reads/sec
peak reads/sec (6× multiplier) ≈ 12,500 reads/sec
```

**Storage.** 30M accounts × ~80 bytes/record (player ID, name, score, small metadata) ≈ 2.4 GB of cold data — trivial for a relational table. The interesting number is the in-memory footprint of whatever structure serves rank queries, worked out precisely in the deep dive below, because "score is 8 bytes so 30M scores is under 1 GB" is wrong by several times once the real data structure is accounted for.

**Bandwidth.** A write is ~350 bytes round-trip; at 10,000 peak writes/sec that's ≈ 3.5 MB/sec — never the bottleneck. The bottleneck is where and how rank gets computed, not bytes on the wire.

## High-Level Architecture

```mermaid
flowchart TD
    C["Game client"] --> LB["Load balancer"]
    LB --> API["Leaderboard API service"]
    API --> Cache["Rank engine (sharded sorted set)"]
    API --> Queue["Write-behind queue"]
    Queue --> DB["Source-of-truth DB"]
    API --> Edge["Edge cache for top-K"]
    DB -. "reconciliation job" .-> Cache
    Cache --> Replica["Read replicas"]
```

The client submits a match result to the stateless **API service**. On write, the service updates the **rank engine** — an in-memory sorted structure, almost always Redis sorted sets in production — synchronously, so rank queries see the change immediately, and enqueues the same update onto a **write-behind queue** that asynchronously persists it to the **source-of-truth database**. The rank engine is optimized for "give me a position"; the database is optimized for "never lose this write, let me query history." Reads (top-K, single-player rank) hit the rank engine directly, with a short-TTL **edge cache** in front of the hottest path (global top-10), since that view changes far less often than the QPS against it. **Read replicas** absorb the 15:1 read-heavy load without contending with writes. A periodic **reconciliation job** diffs the rank engine against the database and self-heals drift from any write lost between the queue and the cache.

## Deep Dives

### Core operations, and why the write rate breaks naive designs

Three operations, three access patterns: **update score** (idempotent, keyed by match ID so retries don't double-apply), **top-K** (an ordered range from the front), **rank + neighbors** (position, plus a small window around it).

The write-rate math above — 1,250 average / 10,000 peak writes/sec — is what breaks a relational design, and it's worth being precise about why, because "SQL doesn't scale" is a lazy answer.

```sql
SELECT player_id, score, RANK() OVER (ORDER BY score DESC) AS rank
FROM players WHERE player_id = :id;
```

For top-10, an index scan stops after 10 rows — cheap. For "what's my rank" at position 4,382,001 of 30 million, the engine has to count everything ahead of you, and no B-tree operation gives "count of rows greater than X" better than scanning matching rows — that's not what a B-tree index maintains.

**Worked example: relational rank-query cost.** A naive `COUNT(*) WHERE score > :my_score` at 30M rows means walking tens of millions of index entries for a low-ranked player. At a generous 5M entries/sec scan rate:

```
30,000,000 / 5,000,000 ≈ 6 seconds, worst case, for one rank lookup
```

Multiply by even 1,000 concurrent rank lookups/sec — well under our 2,080 average read QPS — and the database's I/O is saturated by rank computation alone, with nothing left for writes. Relational engines make range/equality lookups on an index cheap; "position in a total order" isn't naturally one of those, and every workaround (materialized rank columns, triggers) turns every write into an operation that costs proportional to table size, not to the size of the change.

### The Redis sorted set solution

A Redis sorted set (`ZSET`) keeps (member, score) pairs always ordered, backed by a skip list plus a hash table for O(1) member lookup. The three operations map directly onto it:

| Operation | Command | Time complexity |
|---|---|---|
| Update score | `ZADD leaderboard <score> <player_id>` | O(log n) |
| Top-K | `ZREVRANGE leaderboard 0 K-1 WITHSCORES` | O(log n + K) |
| Player's rank | `ZREVRANK leaderboard <player_id>` | O(log n) |
| Neighbors | `ZREVRANK` then `ZREVRANGE rank-N rank+N` | O(log n + N) |

Every operation is logarithmic (plus the small K/N you asked for), because the skip list maintains ordering incrementally on write instead of deriving it per-read — log₂(30M) ≈ 25, versus a full-table scan.

**Worked example: memory for 30 million players.** It's tempting to estimate "8-byte score + 16-byte ID ≈ 24 bytes/member, so ~720 MB total" — and be surprised later. A skip list node needs forward pointers across multiple levels (average ~1.33 levels/node, 8 bytes/pointer), a backward pointer, span counters, plus a hash-table entry for reverse lookup and Redis's own string/object wrapper overhead for the member. A reasonable engineering estimate for a short numeric-string ID is ~130 bytes/member once all of that is counted:

```
30,000,000 × 130 bytes ≈ 3.9 GB
```

Round up for fragmentation and replica overhead and you're provisioning 8–16 GB for a single global sorted set — not the sub-gigabyte figure the naive estimate suggests. This is also why "one giant ZSET" stops being a casual decision past roughly 50–100 million members: single-node memory and Redis's single-threaded command execution on a given key both start to bind, motivating the sharding discussion below.

### Durability: Redis persistence plus a write-through source of truth

Redis is fast because it's in-memory, and "in-memory" and "durable" are in tension. **RDB snapshots** are cheap to restore but can lose the last few minutes of writes; **AOF** logs every write and can `fsync` every second or every write, trading latency for durability. Neither alone is a guarantee worth betting competitive integrity on — a node can still be lost between snapshots.

The more important piece: Redis is never the only copy. The **source-of-truth database** is written on every update, and the rank engine is a derived, rebuildable cache over it.

```mermaid
sequenceDiagram
    participant Client as Client
    participant API as API service
    participant Redis as Rank engine
    participant Queue as Write queue
    participant DB as Source-of-truth DB

    Client->>API: Submit match result
    API->>Redis: ZADD leaderboard score player_id
    Redis-->>API: OK
    API->>Queue: Enqueue write-through record
    API-->>Client: Ack new rank and score
    Queue->>DB: Persist score row
    DB-->>Queue: Commit ack
```

The client is acknowledged as soon as the fast path succeeds, keeping p99 low, while the durable write happens asynchronously. If the queue write fails, the reconciliation job catches the discrepancy on its next pass. Rule of thumb: Redis holds the hot, queryable view; the database holds the durable, authoritative one; and the system must tolerate Redis being wiped and rebuilt from the database without losing a confirmed score.

### Scaling beyond one node

A single Redis instance at 30M members and 10,000 writes/sec works but has no failure headroom and caps well below what a truly global game needs. Two sharding strategies come up.

**Hash-sharding by player ID.** Split players across, say, 16 shards by `hash(player_id) % 16`. Writes and single-player rank lookups are trivially single-shard. The cost lands on **top-K**: each shard only knows its own local order, so global top-10 means querying all 16 shards for their local top-10 and merging.

```mermaid
flowchart LR
    A["Shard 1 top-10"] --> M["Merge and re-sort"]
    B["Shard 2 top-10"] --> M
    C["Shard ... top-10"] --> M
    D["Shard 16 top-10"] --> M
    M --> R["Global top-10"]
```

**Worked example: merge cost.** 16 shards × 10 candidates = 160 elements to re-sort — microseconds, `O(160 log 160)`. The real cost is the fan-out: 16 parallel round trips, so tail latency tracks the slowest shard, not the average.

**Range-sharding by score band.** Shard 1 owns scores 0–999, shard 2 owns 1,000–1,999, and so on. Top-K becomes trivial — always inside the top band, no merge. But real score distributions are skewed: if 80% of 30M players sit in the bottom two bands, those shards carry disproportionate write and storage load while the small top band absorbs nearly all leaderboard *reads*. Worse, a player crossing a band boundary must migrate shards — not atomic the way a hash-sharded write is.

| Approach | Top-K cost | Write routing | Hot-spot risk | Rebalancing |
|---|---|---|---|---|
| Hash-sharding | Fan-out + merge | O(1) | Low — writes spread evenly | Simple (consistent hashing) |
| Range-sharding | O(1), top shard only | O(1) | High — skewed distribution, read-hot top band | Hard — players migrate shards |

Most production systems choose hash-sharding: the fan-out-and-merge cost is small (160 elements) and easy to cache, since global top-10 changes far less often than it's read.

### Approximate ranks, tie-breaking, and seasonal resets

**Approximate vs. exact rank.** A player at rank 40 wants an exact number; a player at rank 8.4 million doesn't — and exact rank there is no more expensive (still O(log n)) than anywhere else. What *is* expensive is percentile/tier bands (top 1%, gold tier) across sharded data, since those need a periodically-refreshed view of the global distribution, not a single lookup, so they're usually computed on a schedule rather than per-request.

**Tie-breaking.** Two equal scores need a deterministic secondary order, or the leaderboard visibly reshuffles those players on every render. It's tempting to fold both signals into one sortable number, but the arithmetic has to respect what a ZSET score actually is under the hood: an IEEE-754 double, exact for integers only up to 2^53 (≈9.007×10^15). A scheme like `combined_score = score * 10^13 - timestamp` blows through that ceiling almost immediately — a score of 900 alone already produces 9.0×10^15, at the edge of the safe range, and by the time score reaches five digits the product's rounding gap (the double's ULP) is larger than the Unix timestamp being subtracted, so the subtraction has no effect and ties silently stop breaking. The fix is to bound both terms deliberately instead of reaching for a large round multiplier. Because each season lives in its own ZSET key (see below), a season's score realistically stays under, say, 10^8, and the tie-break term can be "seconds remaining until this season's end" rather than a raw epoch timestamp — bounded by season length, comfortably under 10^7 for a 30-day season. `combined_score = score * 10^7 + (season_end_ts - match_ts)` keeps the product around 10^15, safely inside the 2^53 ceiling, while the remaining-seconds term never grows large enough to bleed into the score's digits, and an earlier match timestamp yields a larger remainder, so it wins the tie. An alternative that sidesteps the arithmetic entirely: leave the score alone and let a ZSET's default lexicographic tie-break on the *member* string do the work, by making the member value `zero_padded_timestamp:player_id` instead of a bare player ID — ties then resolve on that prefix without ever touching score precision.

**Seasonal resets.** Zeroing everyone out destroys history players and support teams want later. The standard pattern: key each season separately (`leaderboard:season:2026-07`), resolve "current" to the active key, create a fresh empty set at rollover, and archive prior-season keys once read traffic drops rather than deleting them.

### An alternative design without Redis

If Redis is off the table, the same operations can be built on a wide-column or document store, at the cost of more application-side bookkeeping:

```
Table: leaderboard_by_score
Partition key: score_bucket (score // 1000)
Clustering key: score DESC, player_id

Table: player_rank_cache
Partition key: player_id
Attributes: score, rank, last_updated
```

Top-K is a range query starting at the highest bucket — cheap, and exactly what wide-column stores (Cassandra, DynamoDB with a sorted GSI) are good at. The hard part is `rank`: there's no free "count of rows above this one," so a background job periodically re-walks the sorted table and writes updated ranks into `player_rank_cache`. Rank is now only as fresh as the last pass — trading Redis's near-instant exact rank for a batch job. Legitimate when second-level freshness isn't actually required, but a deliberate consistency trade, not a free substitution.

## Trade-offs

| Dimension | Redis (single node) | Redis (hash-sharded) | Wide-column + batch rank |
|---|---|---|---|
| Write latency | Very low, O(log n) in-memory | Low, single-shard write | Low for the write; rank stale until next batch |
| Top-K latency | Very low | Low (fan-out + small merge) | Low (range query) |
| Single-player rank | Very low, always exact | Low, always exact | Only as fresh as last batch |
| Consistency | Strong within node | Strong per-shard; eventual across shards for top-K | Eventually consistent by design |
| Scale ceiling | Tens of millions, single point of failure | Hundreds of millions+, no SPOF | Very high, freshness degrades under load |
| Ops burden | Low | Medium — routing, rebalancing, merge logic | Medium-high — batch scheduling, staleness monitoring |
| Cost profile | Cheapest at moderate scale (RAM-bound) | Linear RAM growth with shard count | Often cheaper per-GB at huge scale, more engineering |

## Failure Modes and Pitfalls

**Treating the cache as the database.** The most common incident: a Redis node fails or is flushed and there's no tested path to rebuild it from the source of truth, because write-through was "nice to have" rather than mandatory.

**Hot keys inside a shard.** Hash-sharding balances global load, but a viral event (last day of a season) or a small number of always-hit keys (the top-10 cache key itself) can still produce a hot spot regardless of shard count.

**Tie-breaking discovered too late.** Teams frequently skip it until QA reports the leaderboard "flipping" for equal scores — retrofitting it means re-scoring every existing member, not just shipping new code.

**Underestimating rank-engine memory.** The gap between "8 bytes per score" intuition and the real ~130 bytes/member cost is exactly the kind of mistake that surfaces as an out-of-memory eviction at 2 a.m., not in a design review.

**Season-reset races.** Flipping the "active season" key at exactly midnight while writes are in flight can misfile a few seconds of matches into the wrong season — needs an explicit short cutover window, not an instantaneous swap.

**Assuming eventual consistency is free.** In hash-sharded designs, a player's rank from one shard and a top-K merged across all shards can momentarily disagree — harmless for a game, but worth stating as an accepted trade-off, not discovering it later as a "bug."

## Real-World Systems

Riot Games' public engineering writing describes leaning on Redis and in-memory structures for fast-changing ranked-ladder data at the scale of concurrent global matches. Discord's engineering blog has separately described rewriting a hot in-process counting path — the Read States service that tracks each user's unread-message counts — from Go to Rust, not because a single-node Redis hit a memory or throughput ceiling, but because Go's garbage collector produced latency spikes against a large concurrent LRU cache; it's a real example of moving a latency-critical counting workload off a managed runtime under GC pressure, a relevant caution for any hot-path service in this space, though it isn't a leaderboard-ranking rewrite or a Redis-capacity story specifically. Live-service mobile studios commonly describe the same pattern covered here: Redis (or an equivalent in-memory sorted structure) as the hot path, paired with a relational or NoSQL system of record for durability, exactly the write-through split above. Teams running seasonal competitive ladders (fighting games, battle royale titles) routinely describe keeping prior-season standings queryable well past rollover, because players and esports tooling both expect to reference last season's final numbers. The recurring theme across these public accounts: the hard problem is rarely the score update itself, it's maintaining a cheap, continuously-correct ordering over a large, constantly mutating set.

## Interview Q&A

**Q: Why not a relational database with an index on score?**
An index accelerates range/equality lookups, but "position in the full ordering" isn't one of those — it requires counting everything ahead of a row, which scales with table size, not with the size of the change. A skip list maintains ordering incrementally on every write, making rank O(log n) instead of O(n).

**Q: How do you keep Redis and your database consistent given Redis's persistence gaps?**
Never treat Redis as the sole copy — every write also goes through to a durable store, synchronously or via a queue, and a periodic reconciliation job diffs the two and repairs drift. Redis should be fully rebuildable from the database at any time.

**Q: How would you shard past a single node's capacity?**
Hash-shard by player ID so writes and single-player rank stay single-shard; top-K becomes a fan-out to all shards for their local top-K plus a small in-memory merge, cheap because the merge set stays small even at high shard counts.

**Q: What breaks with range-sharding by score band instead?**
Real score distributions are skewed, so bands don't balance load evenly, and a player's score change can require migrating them between shards mid-update — much harder to do atomically than a hash-sharded write that never moves.

**Q: How do you handle rank lookups for a player at position 9 million?**
Rank computation is still O(log n) regardless of depth, so exact rank isn't inherently expensive there; the actual optimization needed is caching percentile/tier boundaries separately, since those require a periodically-recomputed global view rather than one player's position.

**Q: How would you add tie-breaking without changing your storage format?**
Encode both signals into a single sortable value before writing it as the score — e.g., subtracting a scaled timestamp from a scaled score — so the underlying structure keeps a single numeric ordering key with no schema change.

**Q: How do you handle seasonal resets without losing history?**
Key each season's leaderboard separately, resolve "current" to the active season key, and archive prior keys to durable storage once read traffic drops, rather than mutating one leaderboard in place.

**Q: What would you monitor to catch this system quietly breaking?**
Drift between rank engine and database (via the reconciliation job's diff count), rank-engine memory headroom, per-shard read/write QPS to catch emerging hot shards, and staleness of percentile/tier caches.

## Glossary

| Term | Common misconception | Precise definition |
|---|---|---|
| Sorted set (ZSET) | "Just a sorted list" | A skip list plus a hash table combined, so ordered range/rank queries and O(1) member lookup both stay fast at the same time. |
| Skip list | "A fancy linked list, not really faster" | A probabilistic multi-level linked structure where higher levels skip more elements, giving expected O(log n) search, insert, and rank without balanced-tree rebalancing. |
| Rank | "Same as array index" | How many elements precede a given element under a total order — cheap only if the structure maintains ordering continuously rather than deriving it per query. |
| Write-through cache | "Just writing to two places" | A pattern where every write hits the fast cache and the durable store as one operation, so the cache never holds data the durable store lacks. |
| Hash-sharding | "Splitting data randomly" | Routing each key to a partition via a hash function, so a key's location is always computable without a lookup table, at the cost of any natural ordering across partitions. |
| Range-sharding | "Same idea as hash-sharding, by value" | Partitioning by contiguous value ranges so range queries stay in one partition, at the cost of uneven load when the value distribution is skewed. |
| Eventual consistency | "The system is broken" | A guarantee that replicas or shards converge given no further writes, but may disagree briefly during concurrent operations — an accepted trade-off, not a defect. |
| Reconciliation job | "A backup, just in case" | A scheduled process that actively compares two systems expected to agree and repairs divergence — an ongoing guarantee, not a passive safety net. |
| Percentile/tier bucket | "Same as exact rank" | A coarse classification computed from a periodically-refreshed distribution view, intentionally decoupled from any single player's live exact rank. |
| Season key | "Just a timestamp column" | A distinct namespace per competitive period, letting the active season swap without mutating or discarding prior seasons' data. |

## Further Reading

- [Redis documentation: Sorted sets](https://redis.io/docs/latest/develop/data-types/sorted-sets/) — canonical reference for ZSET semantics and command complexity used throughout this lesson.
- [Redis documentation: Persistence (RDB and AOF)](https://redis.io/docs/latest/operate/oss_and_stack/management/persistence/) — the durability trade-offs referenced in the durability deep dive.
- [William Pugh, "Skip Lists: A Probabilistic Alternative to Balanced Trees" (1990)](https://homepage.cs.uiowa.edu/~ghosh/skip.pdf) — the original paper behind the data structure underlying Redis sorted sets.
- [Riot Games Engineering blog](https://technology.riotgames.com/) — public engineering writing from a company operating real-time competitive ranking at large scale.
- [Discord Engineering blog](https://discord.com/blog/engineering) — includes the Read States case study on moving a GC-latency-bound Go counting service to Rust, relevant context for hot-path counting infrastructure generally, not a leaderboard-specific rewrite.
- [AWS documentation: DynamoDB Global Secondary Indexes](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/GSI.html) — background for the NoSQL-without-Redis range-query pattern.
- [Apache Cassandra documentation: Data modeling](https://cassandra.apache.org/doc/latest/cassandra/data_modeling/index.html) — clustering-key-sorted partitions used in the wide-column alternative design.
