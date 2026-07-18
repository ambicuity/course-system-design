# S3-like Object Storage

## The Problem

You're asked to design a storage system that lets any application store and retrieve arbitrary blobs of data — images, video segments, log files, database backups, ML training shards — by name, over HTTP, at a scale where "how many files do we have" stops being meaningful because the answer is trillions. Callers `PUT` a blob and get it back byte-for-byte with a `GET`, never thinking about which disk, rack, or datacenter it landed on. The interface is almost insultingly simple: put an object, get an object, delete an object, list objects under a prefix. The hard part is everything behind that interface.

The difficulty isn't the API surface — it's the combination of constraints that all have to hold at once and keep holding as the system grows by orders of magnitude. Objects range from a few bytes to multiple terabytes, so the same system must be efficient for a tiny config file and a multi-hundred-gigabyte video master. Data has to survive disk, node, rack, and occasional datacenter failures without losing a single byte across exabytes — durability measured in "nines" so extreme that "just keep three copies" stops being obviously sufficient once you account for correlated failures. Cost matters enormously, since storage is billed by the byte-month and small per-GB markups multiply into line items executives notice. And it runs multi-tenant, with thousands of teams issuing puts, gets, and lists concurrently, without one tenant's hot bucket melting the metadata layer for everyone else.

What makes this genuinely interesting, rather than "a key-value store with a REST API," is that the namespace design, the durability mechanism, and the physical data layout all pull against each other. A flat, freely listable namespace is convenient for users but brutal on metadata partitioning. Strong durability wants independent copies or parity fragments spread across failure domains, but every fragment added costs storage and write fanout. Bytes on disk want to be packed into large sequential files for throughput, which conflicts with cheap, fine-grained deletes. Good object storage design is mostly about picking defensible compromises among these tensions, not eliminating any of them.

## Requirements and Scope

**Functional requirements**

- `PUT object` — upload an object (0 bytes to several TB) under a bucket + key, overwriting any prior object unless versioning is enabled.
- `GET object` — retrieve a full object or byte range, by key, optionally by version.
- `DELETE object` — remove an object (or write a tombstone under versioning).
- `LIST objects` — enumerate keys under a bucket, filterable by prefix, paginated.
- `Multipart upload` — upload a large object as independently uploaded parts, assembled server-side.
- Bucket configuration: versioning on/off, default storage class, lifecycle rules, access policy.

**Nonfunctional requirements — with concrete targets for this lesson's scenario**

- **Scale**: 8 billion objects today, growing to ~40 billion in three years; 6 PB of unique data today, growing toward 50 PB.
- **Durability**: no more than 1 object lost per 10 billion object-years (the "eleven nines" class of claim).
- **Availability**: 99.9% for reads and writes per region (~8.7 hours/year allowed downtime).
- **Latency**: p50 GET time-to-first-byte under 100 ms for objects under 1 MB; p99 under 400 ms; sustained upload throughput ≥ 80 MB/s per multipart connection.
- **Consistency**: read-after-write consistency for both new objects and overwrites.
- **Cost**: median storage cost under $0.02/GB-month standard tier, under $0.005/GB-month cold tier.

**Scoping questions worth asking**

- Single-region, or does this need cross-region replication and DR from day one?
- What's the object size distribution — mostly small config/thumbnails, or mostly large video/backups?
- Does every read path need strong read-after-write consistency, or is eventual consistency acceptable somewhere for lower latency?
- Is versioning core or opt-in? It reshapes the metadata schema.
- Are tenants a handful of large internal services, or millions of external customers with wildly different access patterns?
- Do we need server-side encryption, and whose keys — ours or the customer's?

## Back-of-the-Envelope

**Average object size.** 6 PB ÷ 8 billion objects ≈ 750 KB average — plausible for a mix of many small images/JSON blobs and a smaller number of very large files.

**Storage with durability overhead.** 3x replication turns 6 PB unique into 18 PB physical. 6-of-9 erasure coding (defined below) at 1.5x overhead turns the same 6 PB into 9 PB physical — the entire economic case for erasure coding in one line.

> **Worked example — request rate.** Assume each object is read on average once every 30 days, with writes at 1/20th the read rate.
> - Reads/day = 8,000,000,000 ÷ 30 ≈ 267,000,000
> - Reads/sec (average) = 267,000,000 ÷ 86,400 ≈ 3,090
> - Peak factor 4x for daily skew → peak reads ≈ 12,400/sec
> - Writes/sec (average) ≈ 3,090 ÷ 20 ≈ 155/sec, peak ≈ 620/sec
>
> These look modest for cloud scale, which is realistic: traffic is dominated by a small number of very hot buckets, not uniform load across all 8 billion objects — capacity planning has to model the top few buckets separately.

> **Worked example — bandwidth.** At 12,400 peak reads/sec × 750 KB ≈ 9.3 GB/s ≈ 74 Gbps aggregate egress. Spread across 50 storage nodes, that's ~1.5 Gbps/node — comfortably inside a 10 Gbps NIC with headroom for writes and repair traffic.

**Metadata size.** At ~300 bytes per object record (key, bucket ID, size, checksum, locations, timestamps, version ID), 8 billion objects need ≈ 2.4 TB raw metadata — too large for one machine, but easily partitioned across ~100 shards of ~24 GB each.

**Node count.** At 9 PB physical (erasure-coded) and 16 TB usable per node, we need 9,000,000 ÷ 16,000 ≈ 560 storage nodes minimum — round up to 700-800 deployed nodes for growth headroom and maintenance slack.

These numbers calibrate design decisions rather than needing memorization: metadata must be partitioned (2.4 TB doesn't fit on one box), per-node bandwidth is not the bottleneck (so durability overhead dominates cost), and hundreds of nodes means failure is a daily, not theoretical, occurrence.

## High-Level Architecture

The system splits into three planes: a stateless API/routing plane, a metadata plane that knows where every object's bytes live, and a data plane that stores bytes on disk.

```mermaid
flowchart TD
    Client["Client / SDK"] --> LB["Load balancer"]
    LB --> API["API service (stateless)"]
    API --> Auth["Auth and quota check"]
    API --> Meta["Metadata service"]
    API --> Data["Storage node cluster"]
    Meta --> MetaDB["Partitioned metadata store"]
    Data --> Node1["Storage node A"]
    Data --> Node2["Storage node B"]
    Data --> Node3["Storage node C"]
    API --> Cache["Hot metadata cache"]
    Placement["Placement service"] --> Data
    API --> Placement
    GC["GC / compaction workers"] --> Data
    GC --> MetaDB
```

A `PUT` arrives at the API service, which authenticates the caller, checks bucket policy and quota, asks placement where to put the object's chunks (spread across failure domains), streams bytes to the chosen nodes, and — only once durably written — commits a metadata record pointing at those chunk locations. A `GET` looks up the metadata record (often from a cache, since reads massively outnumber writes) then fetches chunks in parallel and streams them back. `LIST` is served entirely from the metadata plane, since it never touches object bytes. GC and scrubbing run continuously in the background, reclaiming space from deletes and repairing checksum failures.

The three planes stay separate because they scale and fail differently: metadata is small, hot, and needs transactional guarantees; data is huge, cold on average, and needs raw disk throughput. Coupling them means a metadata spike contends with disk I/O, and a storage-node failure risks losing routing information along with the data it described.

## Deep Dives

### Object storage vs. block and file storage, and why the service splits into three planes

**Block storage** (a VM's virtual disk) exposes fixed-size blocks by logical block number, supports in-place overwrites of arbitrary byte ranges, and is mounted by one host at a time. **File storage** (NFS, a distributed filesystem) exposes a hierarchical directory tree, supports partial writes and POSIX semantics like rename, and is built for many clients sharing a mutable tree. **Object storage** exposes a flat namespace of immutable-once-written blobs, addressed by an opaque key, accessed via HTTP verbs — you cannot seek-write into the middle of an object, only replace it wholesale or write a new version.

That immutability is the reason the system scales: because objects are replaced wholesale rather than mutated in place, the storage layer never has to solve distributed in-place-update consistency for object bytes, only for metadata pointers. That's why the architecture splits into three services rather than one monolithic storage server: the API service is stateless and scales horizontally without coordination; the metadata service owns `(bucket, key, version) → chunk locations, size, checksum` and needs strong consistency and fast lookups, a good fit for a partitioned transactional store; the data service owns raw bytes and cares about sequential throughput, a concern unrelated to what a "key" means. Bundling all three means a listing storm from one tenant can starve disk I/O for everyone else, and a disk failure can take down routing information for objects living elsewhere on that box.

### The write path: placement, persistence, then commit

The rule: **never make an object visible to readers until its bytes are durably persisted.**

```mermaid
sequenceDiagram
    participant C as Client
    participant A as API service
    participant P as Placement service
    participant S1 as Storage node 1
    participant S2 as Storage node 2
    participant M as Metadata service
    C->>A: PUT bucket/key (stream bytes)
    A->>P: Request placement for N chunks
    P-->>A: Chunk targets S1, S2, S3
    A->>S1: Write chunk + checksum
    A->>S2: Write chunk + checksum
    S1-->>A: Ack fsynced
    S2-->>A: Ack fsynced
    A->>M: Commit metadata record
    M-->>A: Commit ok
    A-->>C: 200 OK with ETag
```

Three steps happen in strict order: placement picks *where* chunks go, spreading replicas or erasure-coded shards across independent racks and power feeds; the API service streams bytes and waits for durable acknowledgment (fsync to disk, not socket receipt); only after enough acks return does the metadata service commit the pointer record. If the API service crashes after writing chunks but before committing metadata, those chunks sit as orphaned, unreferenced data — harmless, eventually reclaimed by GC — rather than a metadata record pointing at bytes never written. Reversing the order produces "the object exists but reading it 404s or returns garbage," a far worse failure than wasted disk space. Placement also weights choices by current disk utilization and in-flight load, not a static hash, to avoid hotspotting nodes during concurrent uploads.

### Durability: replication vs. erasure coding, and what "eleven nines" really means

**Replication** stores N full copies across independent failure domains. N=3 means 1 GB of unique data costs 3 GB physical — 200% overhead. Reading any single copy suffices; recovery is just re-copying from a survivor.

**Erasure coding** splits an object into *k* data fragments plus *m* parity fragments, such that any *k* of the *k+m* suffice to reconstruct it. A common choice: k=6, m=3.

> **Worked example — overhead comparison.** For 1 GB of unique data:
> - 3x replication: 3 GB physical, 200% overhead.
> - (6+3) erasure coding: each of 9 fragments is 1/6 GB, so total = 9 × (1/6 GB) = 1.5 GB, 50% overhead.
>
> Erasure coding uses a third of the extra space that replication does, while tolerating loss of any 3 of 9 fragments versus replication tolerating loss of only 2 of 3 copies — strictly better fault tolerance at lower overhead, which is why large object stores use erasure coding for cold, large objects and reserve replication for small objects or hot metadata where encode/decode CPU cost isn't worth the tiny space saved.

The catch: erasure coding trades storage efficiency for reconstruction cost. Reading a healthy object is as fast as replication; reconstructing a missing fragment requires fetching *k* survivors from *k* different nodes plus a decode computation — a poor fit for very small objects (fixed split overhead swamps savings), a good fit for large, rarely-modified objects where savings compound across petabytes.

**Where "eleven nines" comes from.** It's a *model output*, not an empirical measurement — computed from a Markov chain over degraded states, tracking annualized per-fragment failure probability, mean time to detect (scrubbing interval), and mean time to repair before *another* fragment in the same stripe fails. A 9-fragment stripe needing any 6 only loses data if 4 of 9 fail *before repair completes*; since repair takes hours and failures are mostly independent, that compound probability is astronomically small. The model's honesty depends entirely on independence holding — a rack losing power, or a bad firmware batch hitting every disk at once, is exactly what breaks it.

### Data layout, garbage collection, and metadata scaling

**Data layout.** Storage nodes never keep one file per object — billions of objects would collapse filesystem inode and open/close overhead long before disk capacity became the limit. Instead, chunks append to large, sealed container files (a few GB each), and the node keeps a lightweight index mapping `(object-id, chunk-id) → (container-file, offset, length)`. Writes are sequential appends, the fastest pattern any disk supports; a container hitting its target size is sealed and becomes eligible for compaction.

```text
container_007.dat:
  [chunk A][chunk B][chunk C][chunk D]...
index:
  objectA/chunk0 -> (container_007, offset=0,       length=524288)
  objectB/chunk0 -> (container_007, offset=524288,  length=1048576)
```

**Garbage collection.** Objects are deleted logically (a metadata tombstone) but their bytes sit packed inside sealed containers alongside still-live objects — you can't delete a container that's 90% live. GC workers scan sealed containers, compute the live/dead ratio from the index, and once a container drops below a threshold (say 50% live), copy survivors into a fresh container and delete the old one — the log-structured compaction idea LSM-trees use, applied to whole containers. Compact too aggressively and you waste rewrite bandwidth for little space recovered; too laxly and the system silently wastes most of its disk holding garbage.

**Metadata scaling.** The key space is partitioned, often by a hash of `(bucket, key)` for uniform load, or by key ranges for ordered listing. Hashing the raw key spreads load well but scatters a prefix listing across every shard. A common resolution: partition by bucket (or bucket + key-prefix), so a prefix listing fans out to a small, predictable shard set — accepting that one enormous bucket still needs its own range-splitting once it outgrows a shard.

```mermaid
flowchart LR
    Key["bucket=logs key=2026-07-17.log"] --> Hash["hash(bucket) mod N"]
    Hash --> Shard0["Metadata shard 0"]
    Hash --> Shard1["Metadata shard 1"]
    Hash --> ShardN["Metadata shard N-1"]
    List["LIST logs/2026-07"] --> Shard1
```

> **Worked example — sizing metadata shards.** 2.4 TB raw metadata across 100 shards is ~24 GB/shard; add listing indexes and versioning rows and a realistic multiplier is ~3x, pushing each shard to ~72 GB. On a 128 GB RAM shard machine, that fits comfortably in page cache — the target, since metadata lookups should almost never be disk-bound.

**Multipart upload.** For large objects (roughly 100 MB and up), a single HTTP request is fragile — a dropped connection near the end restarts from byte zero. A client requests an upload ID, uploads numbered parts (5 MB-5 GB each) independently and in parallel, then calls `CompleteMultipartUpload` to assemble them in order. Each part gets its own checksum, verified on receipt; the final commit verifies the manifest is complete and contiguous before writing metadata, using the same persist-before-commit discipline as single-request writes.

**Consistency model.** Object storage historically offered *eventual* consistency on overwrite — a `GET` from a different node could return stale data briefly. Modern systems commit to strong, read-after-write consistency by making the metadata commit a single linearization point: once committed via a majority ack across consensus-replicated partitions, every subsequent read sees the new state — single-digit added milliseconds in exchange for never explaining a stale read to a developer.

### Versioning, storage classes, lifecycle, and checksums

**Versioning.** When enabled, a repeat `PUT` on a key lays down a fresh version instead of replacing the old bytes, and `DELETE` writes a tombstone rather than removing data — the previous version stays retrievable by version ID, keyed as `(bucket, key, version-id)` with a separate pointer to "current." It's what makes accidental-overwrite protection possible, at the cost of every version consuming full storage until a lifecycle rule purges it — leaving versioning on without pruning is a classic production cost surprise.

**Storage classes and lifecycle.** A freshly uploaded log is read constantly for a day, then almost never again. Storage classes move the same logical object between physically different backing tiers — a "standard" tier with fast replication or erasure coding, and a "cold" tier with higher-ratio coding trading minutes-to-hours retrieval latency for a fraction of the cost. Lifecycle rules automate transitions ("move objects older than 30 days to cold; expire after 365 days") as a background job rewriting storage-location pointers, with no client-visible change to identity.

**Checksums and scrubbing.** Every chunk gets a checksum (CRC32C for speed, or a stronger hash for integrity) verified on every read — cheap insurance against a bit flip silently corrupting served data. Read-time verification only catches corruption in data actually read, though, and cold archival data might not be read for years. Background scrubbing fixes this: a continuous, low-priority job walks every stored chunk and recomputes its checksum, catching silent bit rot before it exceeds what replication or erasure coding can repair. Scrub too aggressively and you compete with client traffic for disk I/O; too rarely and corruption may exceed the repair threshold between passes.

## Trade-offs

| Dimension | 3x Replication | Erasure coding (6+3) | Single copy, no redundancy |
|---|---|---|---|
| Storage overhead | 200% (3x) | ~50% (1.5x) | 0% |
| Write latency | Low — parallel full-copy writes | Moderate — encode + spread fragments | Lowest |
| Read latency (healthy) | Low | Low | Lowest |
| Read latency (degraded) | Low — read a surviving copy | Higher — reconstruct from k survivors | N/A — data is lost |
| Fault tolerance | Tolerates loss of N-1 copies | Tolerates loss of any m fragments | Tolerates nothing |
| Best fit | Small objects, hot metadata | Large, colder objects at scale | Never in a durability-bearing system |
| Ops burden | Simple repair logic | More complex repair/rebalance | None — data loss is inevitable |

Consistency is a similar trade: strong read-after-write costs a quorum commit per write but gives predictable behavior; eventual consistency is cheaper per write but pushes defensive re-read logic onto every caller — a cost most modern stores decide isn't worth passing on.

## Failure Modes and Pitfalls

- **Committing metadata before data is durable.** The single most damaging ordering bug — a crash between "bytes written" and "metadata committed" produces a phantom object: listable, but corrupt or missing on `GET`.
- **Hot-key/hot-prefix overload.** One viral file or a misconfigured retry-looping client can overwhelm a single metadata shard or node set even while aggregate cluster capacity looks healthy.
- **Treating erasure coding as a free lunch.** Aggressive high-ratio coding applied uniformly, including to small or frequently-updated objects, produces surprising CPU-bound reconstruction latency and fixed per-fragment overhead that dominates tiny objects.
- **Ignoring correlated failure domains.** Durability math assumes independence; co-locating all replicas or fragments of a stripe on one rack or power feed silently invalidates the "eleven nines" claim.
- **GC lag causing silent cost creep.** If compaction can't keep pace with deletes, logically-deleted data keeps consuming physical disk and bills grow — a slow-burning failure easy to miss until capacity alarms fire.
- **Unbounded list operations.** A `LIST` with no prefix or page limit against a billion-key bucket can scan every shard; production systems cap page size and require pagination tokens.
- **Underestimating versioning growth.** Versioning without a lifecycle expiration policy means every overwrite is pure storage growth forever — a common bill surprise unrelated to any actual new data.

## Real-World Systems

Amazon S3 popularized the object-storage model at internet scale, and its API (bucket/key addressing, multipart upload, versioning, tiered storage classes, lifecycle transitions) has become the de facto interface most alternative object stores implement for compatibility.

Google Cloud Storage and Azure Blob Storage follow the same broad shape — flat namespace, HTTP verbs, tiers differentiated by access frequency — while differing in consistency history and in how listing is exposed across regions.

OpenStack Swift and Ceph's RADOS Gateway are well-known open-source approaches, both publicly documenting consistent-hashing and placement-group designs; Ceph's CRUSH algorithm computes placement deterministically from a cluster map rather than a central directory, a meaningfully different design point from a lookup-based placement service.

MinIO is a widely deployed, S3-API-compatible store commonly self-hosted or run at the edge, and its docs are a good concrete reference for how erasure-coding parameters are exposed as operator-facing configuration. Backblaze has published detailed engineering posts and long-running hard drive failure-rate statistics widely cited as real-world grounding for the failure-rate inputs used in durability modeling, since the numbers come from years of production fleet data rather than vendor spec sheets.

## Interview Q&A

**Q: Why not just use a regular filesystem or NFS mount for all these objects?**
A: POSIX filesystems assume a mutable namespace with byte-range writes and rename semantics that don't parallelize across thousands of machines; object storage drops those guarantees for a flat, immutable-object model that scales horizontally with simple replication.

**Q: Walk me through what happens if a storage node crashes mid-write.**
A: The API service waits on acks from all placement targets before committing metadata; if a node crashes before acking, the write retries against a different target, and the metadata record is never committed, so no reader ever sees a partial object.

**Q: How would you decide between replication and erasure coding for a bucket?**
A: It comes down to object size and access temperature — small or frequently-overwritten objects favor replication's cheap reads and repairs, while large, rarely-modified objects favor erasure coding's lower overhead, since fixed split cost and reconstruction CPU matter less amortized over big, rarely-read objects.

**Q: How do you support efficient prefix listing without scanning the whole namespace?**
A: Partition metadata so keys sharing a bucket land on the same shard, so a prefix listing fans out to a small, bounded shard set; the trade-off is one enormous bucket needs its own range-splitting to avoid overloading a single shard.

**Q: What breaks if you get the write-then-commit ordering backwards?**
A: You get phantom objects — metadata claims existence but bytes were never durably written, so reads fail unpredictably or return incomplete data, far worse than a delayed write.

**Q: How do "eleven nines" durability claims get computed, and what's the biggest risk to their validity?**
A: They come from a probabilistic model over per-disk failure rate, detection time, and repair time within a redundancy group, not direct observation; the biggest blind spot is correlated failures — if fragments aren't actually spread across independent power and hardware domains, the independence assumption underneath the calculation breaks down.

## Glossary

| Term | Common misconception | Precise definition |
|---|---|---|
| Object storage | A file server with an HTTP API | Immutable, whole-object put/get/delete over a flat namespace, split into API, metadata, and data planes |
| Erasure coding | A fancier form of replication | Splitting data into k fragments plus m parity fragments so any k of k+m reconstruct the original, trading overhead for reconstruction cost |
| Durability | The same thing as availability | The probability data is never permanently lost, independent of current reachability — durable but briefly unavailable is possible, and vice versa |
| Multipart upload | A convenience feature only for huge files | A protocol uploading an object as independently-transferred, checksummed parts assembled server-side, enabling parallel and resumable uploads |
| Read-after-write consistency | Just fast eventual consistency | A guarantee that a read immediately after a successful write observes that write, enforced by a single metadata linearization point |
| Garbage collection | Frees disk space the instant you delete | The background process reclaiming space from logically-deleted data inside shared containers, asynchronous to the logical delete |
| Storage class | Just a pricing label | A distinct physical backing configuration (redundancy, media, retrieval path) trading latency for cost, applied per-object via lifecycle |
| Scrubbing | The same as read-time checksum verification | A proactive background pass re-verifying checksums on rarely-read data, catching bit rot before it exceeds repair capacity |
| Namespace partitioning | Sharding by evenly hashing every key | A load-vs-listing trade-off, often partitioning by bucket (or bucket+prefix) rather than raw key hash to keep prefix listing cheap |
| Versioning | Free, unlimited object history | An opt-in feature preserving prior versions on overwrite or delete, consuming storage per version until pruned by a lifecycle rule |

## Further Reading

- [Amazon S3 documentation — Storage Classes](https://docs.aws.amazon.com/AmazonS3/latest/userguide/storage-class-intro.html) — the canonical reference for how tiering and lifecycle transitions are exposed to users.
- [Ceph documentation — CRUSH placement](https://docs.ceph.com/en/latest/rados/operations/crush-map/) — a real, widely deployed alternative to lookup-based placement that computes location algorithmically.
- [Backblaze Blog — Hard Drive Stats](https://www.backblaze.com/blog/backblaze-drive-stats-for-2023/) — publicly reported, multi-year fleet failure-rate data used to ground durability modeling in reality.
- [MinIO documentation — Erasure Coding](https://min.io/docs/minio/linux/operations/concepts/erasure-coding.html) — a concrete, operator-facing explanation of data/parity shard configuration in a real open-source system.
- [OpenStack Swift documentation — Overview and Architecture](https://docs.openstack.org/swift/latest/overview_architecture.html) — an open architectural description of a production object store's ring-based placement and consistency approach.
- [Google Cloud Storage documentation — Consistency](https://cloud.google.com/storage/docs/consistency) — a clear public statement of strong consistency guarantees, useful for comparing models across providers.
