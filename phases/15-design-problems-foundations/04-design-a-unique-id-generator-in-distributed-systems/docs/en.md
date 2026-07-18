# Design A Unique ID Generator In Distributed Systems

## The Problem

Every row in a database, every event in a log, every order in a checkout flow needs a name that no other row, event, or order will ever share. On a single machine this is trivial: `AUTO_INCREMENT` in MySQL, a `SERIAL` column in Postgres, or an in-memory counter guarded by a mutex. One process owns the sequence, so it never repeats itself.

The moment you split that database into ten shards, run five API regions behind a load balancer, or accept writes on three continents at once, the single sequence stops existing. Several processes now want to mint IDs independently, at the same instant, without a round trip to each other on every request — because a synchronous check-in on every insert turns a 2 ms write into a 40 ms write, and turns "one server is down" into "the whole system can't accept writes." The generator has to produce IDs that are unique across every node, fast enough for production traffic, and small enough to use as primary keys and cache keys, all without any node ever consulting another before stamping out the next value.

This is deceptively rich for an "interview problem." It touches clock synchronization, bit-packing, and the tension between human-readable and machine-efficient identifiers. Get it wrong and IDs silently collide under load, or your daily order volume leaks to competitors through sequential numbers, or the system stalls whenever a data center's clock drifts. Get it right and you've built infrastructure so boring nobody thinks about it again — which is the actual goal.

## Requirements and Scope

**Functional requirements**

- Generate an identifier for every new entity (order, message, user, session) with no external coordination required at request time.
- IDs must be unique across all nodes, all shards, and all time.
- IDs should be requestable at high volume from many independent services simultaneously.
- Optionally: IDs should sort roughly by creation time, so "list the newest 50 orders" doesn't need a secondary index scan.

**Nonfunctional requirements — example numbers for this lesson**

- **Availability**: the generation path must not be a single point of failure; target 99.99% (roughly 52 minutes of downtime/year).
- **Latency**: p99 under 2 ms per ID, ideally sub-millisecond, since minting sits directly on the write hot path.
- **Throughput**: at least 200,000 IDs/sec sustained fleet-wide, bursting to 1,000,000/sec during a flash-sale spike.
- **Size**: fit inside a 64-bit integer — clean `BIGINT` storage, and safe under JavaScript's 2^53 integer precision ceiling if any client is a browser.
- **Lifetime**: keep working, unmodified, for at least 50 years.

**Scoping questions worth asking**

- Do IDs need strict total order, or just rough time-ordering? These cost very differently.
- Must IDs be unguessable (public API enumeration risk), or is internal-only opacity enough?
- How many data centers write concurrently, and can that number grow?
- Is 128 bits acceptable, or is there a hard constraint forcing 64 bits?
- Must the system survive a node's clock jumping backward (NTP correction, VM migration)?
- Will IDs be user-visible, where readability and copy-paste friendliness matter?

## Back-of-the-Envelope

**Worked example: peak QPS from daily volume.** Say the product logs 300 million write-worthy events per day.

```
Average QPS = 300,000,000 / 86,400 sec/day ≈ 3,472 events/sec
Peak QPS (6x peak-to-average) ≈ 3,472 × 6 ≈ 20,833 IDs/sec
```

That's comfortably inside a single generator's budget — pure in-memory bit-packing can produce millions of IDs/sec on one machine. 20,833/sec is not a throughput problem; it's a *fan-out* problem: this rate has to be available at every app node, in every region, without a network hop to one server.

**Worked example: storage overhead of ID choice.** At 300 million rows/day for 5 years, that's roughly 5.5 × 10^11 rows.

```
64-bit ID:   8 bytes/row × 5.5×10^11 ≈ 4.4 TB just for the ID column
128-bit UUID: 16 bytes/row × 5.5×10^11 ≈ 8.8 TB just for the ID column
```

That gap compounds: the ID is duplicated across every secondary index, every foreign-key column, and every replica. With three child tables and three replicas, 16-byte vs. 8-byte IDs is roughly the difference between 35 TB and 70 TB of overhead system-wide over five years — a real budget line, not a rounding error.

**Worked example: bandwidth for a centralized ticket server.** At 20,833 QPS with a 20-byte request and 20-byte response:

```
Bandwidth = 20,833 req/sec × 40 bytes ≈ 833 KB/sec
```

Trivially small — bandwidth was never the constraint. The real cost is **latency and blast radius**: every write now depends on a network hop to one logical service, which is why ticket servers run as active-active pairs at minimum, and why most high-scale systems avoid the round trip entirely.

## High-Level Architecture

Application nodes generate IDs locally from a small piece of state — a machine ID and a sequence counter — combined with the current time, so no network call happens per ID. A lightweight coordination service hands out that state once, at startup, not per request.

```mermaid
flowchart LR
    A["Client request"] --> B["App server / order service"]
    B --> C["Local ID generator (in-process library)"]
    C --> D["Coordination service (assigns machine ID at boot)"]
    C --> E["System clock / NTP-synced clock"]
    C --> F["Generated 64-bit ID"]
    F --> G["Write to database shard"]
    F --> H["Write to event log / Kafka"]
    D --> I["ZooKeeper / etcd / config service"]
```

1. **Coordination happens rarely, not per request.** At boot, an instance registers with a coordination layer (ZooKeeper, etcd, or a config-database row) to claim a small integer — its *machine ID*. This is the only network round trip in the scheme, once per process lifetime.
2. **The local generator does the real work.** Every ID request is served in-process: read the timestamp, combine it with the machine ID and a monotonic sequence counter, bit-pack the result. No cross-machine locks, no shared state to race on.
3. **The clock is an input, not a dependency to phone home to** — but it's consulted on every single ID, which is why it needs the most defensive engineering (see Deep Dives).
4. **The ID fans out to storage and messaging** — often the same value serves as both the primary key and the event-stream key.

The core decision here: **push coordination to boot time, not request time.** Every distributed ID scheme that scales well shares this shape.

## Deep Dives

### What "unique" actually needs to mean here

- **Global uniqueness** — no two nodes ever produce the same value. Non-negotiable.
- **Roughly time-ordered, not strictly ordered.** A true total order across writers needs a single leader or a consensus round — expensive and usually unnecessary. Most systems just need IDs minted a second apart to *sort* a second apart.
- **64-bit friendly.** A signed 64-bit integer fits every mainstream `BIGINT` column, avoids the 2^53 precision cliff in JSON/JavaScript, and keeps indexes small.
- **High throughput per node with zero coordination on the hot path.** A single node must mint thousands of IDs per millisecond without a network call.

### Four ways to generate an ID, compared

**1. Multi-master auto-increment with a step size.** Each writable database node gets a different starting offset and the same step. With 4 nodes and step 4: node A yields 1, 5, 9, 13...; node B yields 2, 6, 10, 14.... *Strength*: near-zero new infrastructure (MySQL's `auto_increment_increment`/`auto_increment_offset`). *Weakness*: node count is baked into the step; adding a node means re-partitioning the offsets, and a missed step means silent collisions.

**2. UUID v4 (random) and UUID v7 (time-ordered).** A UUID is 128 bits. v4 is 122 bits of randomness — collision odds are astronomically low with zero coordination, generated anywhere. *Strength*: truly zero coordination, no clock dependency. *Weakness*: double the storage of a 64-bit scheme, and random values scattered across the keyspace cause B-tree page splits on insert-heavy tables. *UUID v7* fixes ordering by putting a 48-bit millisecond timestamp in the high bits and randomness in the low bits — standardized in RFC 9562 (2024), increasingly the default when 128 bits is affordable.

**3. A ticket / counter server.** A small centralized service (MySQL auto-increment used purely as a counter, or Redis `INCR`) hands out the next integer per request — Flickr's publicly documented "ticket server" pattern. *Strength*: simple, strictly increasing. *Weakness*: a request-time dependency that caps throughput and needs an active-active pair with range partitioning to avoid a single point of failure — which starts to resemble approach #1, just centralized.

**4. Timestamp + machine ID + sequence, bit-packed** — the "Snowflake" family. Each node locally combines the current millisecond, its own machine ID (assigned at boot), and a per-millisecond sequence into one 64-bit integer. *Strength*: the best throughput-to-coordination ratio here; what most high-QPS systems converge on. *Weakness*: correctness depends on the clock behaving, and the machine-ID space is finite.

```mermaid
flowchart TD
    A["Need an ID"] --> B{"How many bits can you afford?"}
    B -->|"128 bits OK"| C{"Need time order?"}
    C -->|"No"| D["UUID v4"]
    C -->|"Yes"| E["UUID v7"]
    B -->|"Must fit 64 bits"| F{"Tolerate one network hop per ID?"}
    F -->|"Yes, low volume"| G["Ticket / counter server"]
    F -->|"No, high volume"| H["Snowflake-style bit-packed ID"]
```

### The bit budget: designing a 64-bit Snowflake-style ID

This is where the arithmetic has to actually happen. A 64-bit signed integer leaves 63 usable bits if the sign bit stays 0.

**Worked example: laying out the 63 bits**

```
1 bit  — unused sign bit (always 0)
41 bits — milliseconds since a custom epoch
10 bits — machine / worker ID
12 bits — per-millisecond sequence counter
```

*Timestamp range with 41 bits:*

```
2^41 ms = 2,199,023,255,552 ms ÷ 1,000 ÷ 60 ÷ 60 ÷ 24 ÷ 365.25 ≈ 69.7 years
```

Counting from a *custom* epoch (your launch date, not 1970) buys back the decades that would otherwise be burned on years before the system existed — comfortably past the 50-year requirement.

*Machine ID space with 10 bits:* `2^10 = 1,024` distinct machine IDs — the ceiling on concurrently running generator processes before a redesign, worth flagging early since containers multiply process counts fast.

*Sequence throughput with 12 bits:*

```
2^12 = 4,096 IDs/ms per machine → 4,096 × 1,000 = 4,096,000 IDs/sec per machine
```

Against the 20,833 peak QPS estimated earlier, one generator node has roughly 200x the needed headroom. The sequence resets to zero each new millisecond; if it overflows within a millisecond, the generator spins until the clock ticks over rather than reusing a value.

If real machine count will exceed 1,024, rebalance the budget — trade 2 sequence bits for 2 more machine-ID bits, dropping per-node throughput to 1,024,000/sec (still enormous) while raising the ceiling to 4,096 machines. There's no universal split, only the one matching your actual node count and throughput.

### Clocks lie: handling backward jumps and NTP

The whole scheme assumes time moves forward. NTP periodically corrects a machine's clock; most corrections are tiny forward nudges, but a drifted clock, a VM resuming with a stale hardware clock, or a leap-second bug can step the clock *backward*. A generator that naively reads `now()` can then mint an ID that collides with, or sorts behind, one already issued.

```mermaid
sequenceDiagram
    participant G as Generator
    participant C as Clock
    G->>C: read current time
    C-->>G: 1,000,050 ms (last used 1,000,048 ms)
    G->>G: proceed normally, sequence resets
    Note over G,C: later, clock steps backward
    G->>C: read current time
    C-->>G: 999,990 ms (behind last used timestamp)
    G->>G: detect timestamp < last, refuse to mint
    G->>G: wait for clock to catch up, or raise alarm
```

The defensive pattern: track the last timestamp used in memory; on every request, compare the fresh reading against it; if the new reading is behind, block for small drifts or refuse and alarm for large jumps (blocking for seconds would blow the latency SLA). Run NTP in slewing mode (`chrony`) so corrections are gradual, not stepped. Monitor NTP offset directly, not just the generator's error rate — by the time IDs fail, the clock has already been wrong for a while.

There's no way to make this perfectly safe against a badly broken clock without *some* coordination. The goal is making backward jumps rare and their failure mode safe — not impossible.

### Encodings that travel well: ULID and KSUID, and choosing per use case

A raw integer or UUID is efficient to store but unpleasant to log or paste into a URL. **ULID** encodes a 48-bit millisecond timestamp plus 80 bits of randomness into a 26-character Base32 string that sorts lexicographically like the timestamp. **KSUID** (Segment) encodes a 32-bit second-resolution timestamp plus 128 bits of randomness into a 27-character Base62 string. Both are larger than a 64-bit Snowflake ID, but their sortable, copy-paste-safe string form often wins for logs, support tooling, and URLs.

Matching scheme to constraint:

- High-write sharded table, hard 64-bit limit → **Snowflake-style**.
- Public resource ID, guessability matters, 128 bits fine → **UUID v4/v7**.
- Small system, simplicity over throughput → **ticket server** or **multi-master + step**.
- Human-read/logged/URL-embedded IDs → **ULID/KSUID**.
- Legacy `BIGINT` schema, migration too risky right now → **multi-master + step**.

## Trade-offs

| Approach | Latency (per ID) | Complexity to operate | Storage cost | Time-ordering | Coordination needed | Node scaling ceiling |
|---|---|---|---|---|---|---|
| Multi-master auto-increment + step | Low (local DB call) | Low | 8 bytes | Weak across nodes | None per request; manual at node-add time | Fixed by step size at setup |
| UUID v4 | Very low (in-process) | Very low | 16 bytes | None | None, ever | Unlimited |
| UUID v7 | Very low (in-process) | Low | 16 bytes | Strong (ms) | None, ever | Unlimited |
| Ticket / counter server | Medium (network round trip) | Medium (HA pair, failover) | 8 bytes | Strong (strict) | Every request | Bounded by server throughput |
| Snowflake bit-packed | Very low (in-process) | Medium (clock + machine-ID mgmt) | 8 bytes | Strong (ms) | Only at boot | Bounded by machine-ID bit width |
| ULID / KSUID | Very low (in-process) | Low | ~16-20 bytes | Strong | None, ever | Unlimited |

The "coordination needed" column determines whether an approach survives a traffic spike; "node scaling ceiling" determines whether it survives the next three years of growth, not just today's fleet.

## Failure Modes and Pitfalls

- **Sequence overflow silently wraps instead of waiting.** If the counter resets to zero without waiting for the next millisecond, you mint a duplicate. Always spin-wait for the clock to advance on overflow.
- **Machine ID reuse after a crash-restart.** Without leases and TTLs, a redeployed instance can boot with a stale or duplicate machine ID and silently collide with whoever else is using it.
- **"Roughly sortable" mistaken for "strictly sortable."** IDs minted in the same millisecond on different machines aren't ordered relative to each other. Code assuming ID comparison equals happens-before will misbehave in race-sensitive logic like last-write-wins.
- **Forgetting the epoch choice is permanent.** Changing it later either breaks backward compatibility or resets the timestamp bits. Choose deliberately and document it.
- **Random UUIDs as a clustered primary key.** Scattering inserts across the keyspace causes constant B-tree page splits and poor cache locality — a slow-motion performance cliff on growing tables.
- **No monitoring on clock skew.** Teams watch generator error rates but not NTP offset, so the first signal is a spike in refused mints or a collision found during a data audit.
- **Assuming the coordination service is always reachable at boot.** If new instances can't get a machine ID during an outage, deploys stall exactly when you're trying to scale during an incident.
- **Interview-specific pitfall:** naming "Snowflake" without stating the throughput and lifetime numbers that justify the 41/10/12 split. The arithmetic *is* the answer.

## Real-World Systems

**Twitter's Snowflake**, open-sourced in 2010, is the namesake for the 64-bit timestamp-machine-sequence pattern, built to replace an incrementing MySQL scheme that couldn't keep up once tweets were sharded — settling on a sign bit, a millisecond timestamp against a custom epoch, a datacenter/worker field, and a sequence.

**Instagram**, in a widely read engineering post on sharding, generates IDs directly inside Postgres via a custom function packing a millisecond timestamp, a logical shard ID, and a per-shard sequence (from Postgres's own sequence objects) into a 64-bit `bigint`, computed at insert time rather than by application code.

**Discord** uses Snowflake-style IDs for messages, channels, and users with a custom epoch at its launch date. Because these IDs are public and time-ordered, client code routinely derives an object's creation time from the ID itself, skipping a separate timestamp column.

**MongoDB's `ObjectId`** takes a different shape: 12 bytes of a 4-byte Unix timestamp, a 5-byte per-process random value, and a 3-byte counter — a hybrid of the timestamp-plus-state idea and the "enough randomness to skip coordination" idea, tuned for BSON rather than a 64-bit column.

**Sony's `sonyflake`**, **Baidu's UidGenerator**, and **Meituan's Leaf** are public open-source variations tuned for different constraints — sonyflake trades 1 ms precision for 10 ms resolution to grow the machine-ID space; Leaf offers both a segment/ticket-style mode and a Snowflake mode side by side, letting teams pick per use case.

## Interview Q&A

**Q: Why not just use a UUID everywhere and skip this design problem?**
UUID v4 solves uniqueness with zero coordination, but costs double the storage of a 64-bit scheme and fragments a clustered index under high write volume. Right answer when 128 bits is affordable and index locality doesn't matter; wrong answer when either is tight.

**Q: How do you pick bits for machine ID vs. sequence?**
Work backward from the max concurrent generator processes and the peak IDs-per-millisecond a single node must produce; size each field to comfortably exceed its number, then check the remainder still covers your required lifetime. It's a three-way negotiation, not an independent choice.

**Q: What happens if two nodes get assigned the same machine ID?**
Every ID minted by both during the overlap risks collision, since uniqueness rested entirely on machine-ID uniqueness. Assignment needs a single leased source of truth, monitored continuously — not a static config trusted forever.

**Q: How would you migrate a live table from auto-increment to Snowflake-style IDs with no downtime?**
Add a new ID column, backfill it preserving relative order, dual-write both schemes while updating foreign keys and app code, cut over reads, then drop the old column — expand-migrate-contract, complicated here by needing the new IDs to stay collision-free against the old max value.

**Q: Is strict global ordering ever actually required?**
Rarely — it implies a single sequencer or a consensus protocol, reintroducing the coordination bottleneck this design avoids. Most systems that think they need it actually need "correct within a partition, roughly ordered across partitions," which Snowflake-style IDs already give.

**Q: Why is a custom epoch better than the Unix epoch?**
Every bit spent on years already elapsed before your system existed is a bit you can't get back; a launch-date epoch reclaims that range, which is what pushed the 41-bit field from a shorter remaining lifespan to nearly 70 years from launch.

**Q: How do you test that a generator is actually collision-free under load?**
Spin up the target number of instances, fire sustained and burst traffic at realistic peak QPS per node, and pipe every ID into a distributed dedup check — collisions here are almost always a multi-node or clock-skew phenomenon a single-process test can't surface.

## Glossary

| Term | Common misconception | Precise definition |
|---|---|---|
| Snowflake ID | One specific fixed format everyone must copy exactly | A family of 64-bit schemes bit-packing a timestamp, machine identifier, and sequence counter; bit widths are a tunable choice, not a fixed standard |
| UUID | All UUIDs are random and unordered | A 128-bit identifier format with multiple versions; v4 is random, but v1, v6, and v7 embed a timestamp and can be roughly time-ordered |
| Epoch | Must be the Unix epoch (Jan 1, 1970) | The reference zero-point a timestamp field counts from; a custom, later epoch reclaims otherwise-wasted bits in a fixed-width field |
| Monotonic clock | Same thing as the wall clock (`time.Now()`) | A clock guaranteed never to move backward within a process, used to measure elapsed time safely even if the wall clock is NTP-adjusted |
| Ticket server | A fancy name for any ID-generating service | Specifically a centralized pattern where a lightweight counter (often a database auto-increment) is queried per request for the next value |
| Idempotency key | Same thing as a unique ID for the row | A client-supplied token that makes a retried request produce one effect, not a duplicate — related to, but distinct from, minting the row's own identity |
| Clock skew | Only matters if it's a large, dramatic jump | Any divergence between a node's clock and true time, including small drifts that accumulate and matter for ordering even without a dramatic jump |
| Sharding key vs. ID | The shard key and the row's unique ID are the same field | The shard key decides *where* data lives; the ID identifies *which row* it is — a Snowflake ID often embeds a shard-relevant machine ID, but the concepts differ |
| Lexicographic sortability | Any two IDs from a scheme sort correctly as strings | True only when the encoding preserves order matching numeric/temporal order (e.g., ULID's Base32); a naive Base64 encoding of the same bits would not sort the same |
| Coordination service | Must be involved on every ID request | In well-designed schemes it's consulted only rarely — typically once at process boot for a machine ID — not on the per-ID hot path |

## Further Reading

- [Announcing Snowflake (Twitter Engineering Blog, 2010)](https://blog.twitter.com/engineering/en_us/a/2010/announcing-snowflake) — the original write-up that popularized timestamp-machine-sequence bit-packing.
- [Sharding & IDs at Instagram (Instagram Engineering Blog)](https://instagram-engineering.com/sharding-ids-at-instagram-1cf5a71e5a5c) — generating IDs inside Postgres itself rather than via a separate service.
- [Ticket Servers: Distributed Unique Primary Keys on the Cheap (Flickr Engineering Blog)](https://code.flickr.net/2010/02/08/ticket-servers-distributed-unique-primary-keys-on-the-cheap/) — the classic centralized counter-server pattern and its failover setup.
- [RFC 9562 — Universally Unique IDentifiers (UUID)](https://www.rfc-editor.org/rfc/rfc9562.html) — the current IETF standard, including the time-ordered UUID v7 format.
- [ULID specification (GitHub: ulid/spec)](https://github.com/ulid/spec) — the canonical spec for the Base32-encoded, sortable ID format.
- [KSUID (GitHub: segmentio/ksuid)](https://github.com/segmentio/ksuid) — Segment's K-sortable unique ID implementation and design rationale.
- [Leaf — Meituan's distributed ID generation service (GitHub: Meituan-Dianping/Leaf)](https://github.com/Meituan-Dianping/leaf) — an open-source generator supporting both segment/ticket-style and Snowflake-style modes.
- [Sonyflake (GitHub: sony/sonyflake)](https://github.com/sony/sonyflake) — a Snowflake variant with coarser timestamp resolution and a larger machine-ID space, a useful bit-budget contrast.
