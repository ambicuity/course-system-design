# Design Google Drive

## The Problem

You're asked to design a cloud file storage and sync service: something like Google Drive, Dropbox, or OneDrive. A user drags a folder into a desktop client, and within seconds that folder — and every file inside it — shows up on their phone, their laptop at the office, and in a browser tab their coworker just opened after being invited to collaborate. Delete a file on one device and it disappears everywhere. Edit a spreadsheet offline on a flight and the change merges in cleanly once you land. Roll back to last Tuesday's version of a document without losing today's edits from someone else.

This is a staple interview topic because it isn't really one problem — it's four problems wearing a single UI. A *storage* problem (exabytes of binary blobs, stored durably and cheaply). A *sync* problem (propagate changes to multiple, sometimes offline, clients with minimal latency and bandwidth). A *consistency* problem (many writers touching the same file, sometimes concurrently, sometimes disconnected). And a *metadata* problem (folder hierarchies, permissions, and version history must stay correct even though the bytes they describe live in a separate tier). None of these is solvable with a single database and a file server; the skill being tested is whether you can decompose the problem instead of reaching for "S3 plus a database" and calling it done.

It's also a good vehicle for showing you understand blocks vs. files, content-addressing, eventual consistency, and long-lived client connections — concepts that show up constantly in infrastructure work far outside file sync.

## Requirements and Scope

### Functional requirements

- Users can upload and download files and folders, including nested folder hierarchies.
- Changes on one device (create, edit, move, rename, delete) propagate to all of a user's other signed-in devices.
- The system keeps a version history per file and lets a user restore an older version.
- Users can share a file or folder with another user or a public link, with read-only or read-write permission.
- Clients can work offline; edits queue locally and reconcile when connectivity returns.
- Basic search over file names (and, as a stretch, file contents) within a user's own files.

### Out of scope (state this explicitly in an interview)

- Real-time co-editing inside a single document (that's closer to the "design Google Docs" problem — operational transforms / CRDTs over a shared text buffer — and deserves its own design).
- Full-text search ranking and content indexing pipelines.
- Billing/quota enforcement details beyond "each account has a storage cap."

### Nonfunctional requirements

- **Durability** first: losing a user's file is worse than a slow upload. Target 99.999999999% (11 nines) annual durability per block, the order of magnitude object stores like S3 advertise.
- **Availability**: 99.95% for the control plane (metadata, sharing, listing); brief content unavailability is more tolerable than wrong metadata.
- **Low sync latency**: a change on device A should be visible on device B within a couple of seconds under normal conditions.
- **Bandwidth efficiency**: editing three sentences in a 40 MB document should not re-upload 40 MB.
- **Scale target**: 150 million registered accounts, 25 million monthly active devices, average 900 files/account, average file size 2.5 MB (skewed toward small documents/photos, long tail of large video files).

### Scoping questions worth asking the interviewer

- Is this consumer-facing (personal accounts) or an enterprise product with org-wide admin controls and audit logs?
- Do we need to support arbitrarily large files (multi-GB video) or can we cap at, say, 10 GB per file?
- Is real-time co-editing inside a single document in scope, or just "last write wins" file-level sync?
- Do shared links need expiration and granular ACLs (view/comment/edit), or is a single "shared with these users" flag enough?
- Is client-side (end-to-end) encryption a requirement, or is server-side encryption at rest sufficient?

## Back-of-the-Envelope

**Worked example — storage footprint.**

- 150,000,000 accounts × 900 files/account = 135,000,000,000 files total.
- 135,000,000,000 × 2.5 MB average ≈ 337.5 petabytes of *logical* data.
- Version history and replication multiply this. Assume 4 retained versions per file on average and 3-way replication: 337.5 PB × 4 × 3 ≈ 4.05 exabytes of raw disk.
- That's why real systems lean hard on deduplication (many "versions," and even "different" files across users, are bit-identical blocks) and erasure coding for older data — both covered below.

**Worked example — request rate.**
25 million monthly active devices, 40% daily active (10 million), each performing ~20 sync-relevant ops/day (edits, new files, deletes, metadata checks):

- 10,000,000 × 20 = 200,000,000 ops/day ≈ 2,315 ops/sec average.
- Traffic is bursty (morning/evening spikes); at an 8x peak-to-average ratio: ~18,500 ops/sec peak on the metadata/API tier.
- Most ops are metadata reads, not content transfers. If 15% touch file bytes: 18,500 × 0.15 ≈ 2,775 content-transfer ops/sec at peak.

**Worked example — bandwidth.**
At 2,775 content ops/sec, each moving one changed 256 KB block (not a whole file, thanks to chunking):

- 2,775 × 256 KB ≈ 694 MB/sec ≈ 5.5 Gbps sustained at peak, before CDN caching for downloads.
- Compare to re-uploading whole 2.5 MB files on every edit: roughly 10x the bandwidth, ~55 Gbps. That tenfold gap is the entire argument for block-level, delta-only sync.

**Metadata store sizing.** Each file's row (id, owner, path, size, version pointer, permissions) costs roughly 1 KB with indexing overhead. 135 billion files × 1 KB ≈ 135 TB — small enough for a well-sharded relational or KV store, a useful contrast to the exabyte-scale blob tier.

## High-Level Architecture

The system splits into a **control plane** (small, structured, consistency-sensitive: ownership, permissions, current version) and a **data plane** (huge, unstructured, throughput-sensitive: the actual bytes). Keeping these physically separate — different services, storage engines, and scaling knobs — is the single most important architectural decision here.

```mermaid
flowchart TD
    C["Client (desktop/mobile/web)"] --> LB["API gateway / load balancer"]
    LB --> META["Metadata service"]
    LB --> BLOCK["Block service"]
    META --> MDB["Metadata DB (sharded relational store)"]
    BLOCK --> CACHE["Hot block cache"]
    BLOCK --> BLOB["Blob storage (block store, erasure coded)"]
    META --> NOTIFY["Notification service"]
    NOTIFY --> C
    BLOCK --> COLD["Cold storage tier"]
    META --> SEARCH["Search index"]
```

**Client** — watches the local filesystem, chunks changed files into blocks, and talks to two backend surfaces: the metadata service ("what changed, where does it live") and the block service ("give me/take these bytes").

**API gateway** — terminates TLS, authenticates requests, rate-limits, and routes to the right internal service.

**Metadata service** — owns the file/folder tree, version pointers, and permissions. Backed by a relational store sharded by account ID, since almost every query is scoped to one account. System of record for "what exists," not "what the bytes are."

**Block service** — handles chunking coordination, dedup lookup, and reads/writes to the blob store. It operates at block granularity, which is what makes delta sync possible.

**Blob storage** — the byte store, addressed by content hash rather than file path — the key that enables cross-file and cross-user deduplication.

**Notification service** — holds long-lived connections to online clients and pushes a bare "something changed, go check" signal, never the payload itself, keeping this tier lightweight.

**Cold storage tier** — older versions and rarely-accessed blocks migrate here on a schedule, trading retrieval latency for a large per-GB cost reduction.

**Search index** — indexes file names (and optionally extracted text) so listing/searching doesn't hit the metadata store's transactional path.

Edit flow: the client chunks a changed file, asks the block service which chunks are new, uploads only those, then calls the metadata service to atomically point the file's current version at the new block list. The metadata service fans a change event out through the notification service to the user's other online devices, each of which pulls the updated block list and downloads whatever it's missing.

## Deep Dives

### Chunking, content-addressed blocks, and delta sync

The single decision that separates "toy file uploader" from "real sync engine" is storing files as an ordered list of content-addressed blocks instead of as opaque whole-file blobs.

Each file is split into blocks — either fixed-size (say, 4 MB) or, better, using **content-defined chunking (CDC)**, where a rolling hash (a Rabin fingerprint is the classic choice) picks chunk boundaries from local content rather than fixed byte offsets. This matters because inserting one byte at the start of a file shifts every subsequent fixed-size boundary and makes every block "new," while CDC re-syncs its boundaries within a window so only the chunks actually touched by the edit change. Each block is hashed (SHA-256 is standard) and that hash becomes its address in blob storage — identical bytes, from any file or user, land on the same block, which is the mechanism dedup rides on.

A file's metadata record is then just an ordered list of block hashes plus a size and a MIME type. "Downloading a file" means resolving that list and pulling any blocks the client doesn't already have cached locally; "uploading an edit" means diffing the new block list against the old one and pushing only the blocks that changed.

```mermaid
flowchart LR
    A["Original file: blocks 1-2-3-4"] --> B["Edited paragraph in block 3"]
    B --> C["New block list: 1-2-3'-4"]
    C --> D{"Which blocks changed?"}
    D -->|"1, 2, 4 unchanged"| E["Skip — already in blob store"]
    D -->|"3' is new content"| F["Upload only block 3'"]
```

**Worked example — delta sync savings.** Take a 20 MB slide deck split into 4 MB blocks (5 blocks total). A user edits one slide's text, touching only one block. Whole-file re-upload: 20 MB. Delta sync: 4 MB plus a few hundred bytes for the new block list — an 80% reduction on this single edit. It compounds: a document edited 50 times over its life re-uploads ~200 MB total under delta sync versus ~1,000 MB under naive whole-file replace. The smaller the edit relative to file size, the bigger the gap — a rename or move touches zero content blocks and approaches a 100% reduction.

### Metadata store: files, blocks, versions, permissions

The metadata service needs a schema that cleanly separates "what a file is" from "what bytes it currently points to," because those two things change at very different rates and need very different consistency guarantees.

```sql
-- simplified schema sketch
files(file_id, owner_id, parent_folder_id, name, is_deleted, created_at)
versions(version_id, file_id, block_list_id, size_bytes, created_at, created_by_device)
block_lists(block_list_id, ordered_block_hashes)
blocks(block_hash, size_bytes, storage_tier, ref_count)
permissions(file_id, principal_id, role, granted_at)  -- role: owner|editor|viewer
```

`files` rarely changes shape (rename, move, delete-flag). `versions` is append-only — a new row per saved version, never mutated, which makes "restore version 7" a cheap pointer flip rather than a data-copy. `blocks.ref_count` is what makes dedup and garbage collection possible: increment on new reference, decrement on prune, physically delete only at zero.

Consistency needs differ sharply by table. **Permissions must be strongly consistent** — a revoked share should never be honored a few seconds late, which argues for reading permission checks from the primary shard, not a replica. **The current-version pointer must update atomically** — one transaction inserts the new `versions` row and flips `files.current_version_id` together, so no reader ever observes a file pointing at a half-written version. **Everything else — listings, size totals, history display — is fine as eventually consistent replica reads**, because a stale folder listing is invisible to the user, while a wrong permission or a torn version pointer is a correctness bug.

### Real-time sync and the notification service

Clients need to learn about changes quickly without every device polling the metadata service every second — that's 25 million devices hammering your API tier for no reason most of the time. The standard answer is a lightweight **notification/pubsub tier** that holds a connection per online client and pushes a bare "something changed, go check" signal, never the payload.

**Long polling vs. WebSockets**: long polling (client opens a request, server holds it open until an event or timeout, client immediately reopens) is the pragmatic default here because change notifications are low-frequency and mostly server-to-client, it survives corporate proxies that mangle raw WebSocket upgrades, and it degrades gracefully — a dropped connection just delays the next poll, no connection-state machine to recover. A persistent WebSocket or gRPC stream is lower-latency and worth it for true sub-second or bidirectional needs, but its connection-management overhead (heartbeats, reconnect/backoff, sticky load-balancing) isn't justified by a "shows up within a couple seconds" requirement.

```mermaid
sequenceDiagram
    participant A as Device A
    participant M as Metadata service
    participant N as Notification service
    participant B as Device B

    A->>M: Commit new version (block list, file id)
    M->>M: Atomically update current_version_id
    M->>N: Publish change event (file id, account id)
    B->>N: Long-poll request (waiting for events)
    N-->>B: Event: file id changed
    B->>M: Fetch updated metadata for file id
    M-->>B: New block list
    B->>B: Download missing blocks, apply locally
```

The notification service only needs to be reliable enough that a missed event gets corrected on the next reconnect — every client, on re-establishing its long-poll connection, also runs a delta sync against a "changes since cursor X" endpoint, so a dropped notification is a latency blip, not a correctness bug. The push channel is a *hint to look sooner*; the pull-based reconciliation is the actual source of truth.

### Conflicts, deduplication, and offline edits

Three related problems live here: what happens when two devices edit the same file before either has seen the other's change, how you avoid storing the same bytes twice, and how a client behaves while disconnected.

**Conflict resolution.** When device A and device B both save changes starting from the same base version, the metadata service detects it at commit time (the incoming commit's "based on version" doesn't match current). Two policies are common: **last-writer-wins**, where the later commit becomes current and the earlier one is discarded — simple, fine when losing a small edit is an acceptable, rare cost; or **keep-both-versions**, where the losing commit is saved as a separate file (`report (conflicted copy from Device A, 2026-07-15).docx`) so nothing is silently dropped, at the cost of a mess the user must resolve manually. Most products default to keep-both for documents and last-writer-wins for low-stakes metadata like folder location.

```mermaid
flowchart TD
    A["Two commits arrive for same file, same base version"] --> B{"Conflict policy"}
    B -->|"Last-writer-wins"| C["Keep later commit; discard earlier"]
    B -->|"Keep both"| D["Keep later commit as current"]
    D --> E["Save earlier commit as new file: conflicted copy"]
```

**Deduplication.** Because blocks are content-addressed, the block service can check `blocks.ref_count` before accepting an upload and simply increment it instead of transferring bytes at all if the block already exists anywhere. **Worked example:** a company-wide onboarding PDF shared by 4,000 employees, each 3 MB, stored naively costs 4,000 × 3 MB ≈ 12 GB. With content-addressed dedup, its blocks are stored exactly once (plus a few KB of per-reference metadata) — roughly 3 MB total, a reduction of over 99.9%. Real workloads see smaller but still large gains, since most "different" files share long common byte runs.

**Offline edits.** A disconnected client keeps writing locally as normal and appends every change to a durable local **pending-operations queue** (create/edit/move/delete, each tagged with its base version). On reconnect, it replays the queue against the metadata service in order; each operation either applies cleanly or triggers the conflict path above if the server-side version has moved on. This queue must survive app restarts — losing it means silently losing offline edits, a far worse failure than a slow sync.

### Storage lifecycle and security

**Cold storage for old versions.** Most version history is never read again after a short window — a user restores last week's version far more often than last year's. A background job migrates blocks belonging to versions past some threshold (say, 30 days, and unreferenced by any file's current version) from the hot tier to a cheaper, higher-latency cold tier (erasure-coded, fewer replicas). Version history dominates total storage volume at scale, so moving 90%+ of it to a tier costing a fraction as much per GB is one of the largest cost levers in the system.

**Encryption at rest.** Every block is encrypted before being written to disk via envelope encryption: a per-block data-encryption key (DEK) encrypts the bytes, and that DEK is itself encrypted by a master key held in a key-management service (KMS), so a compromised disk alone yields nothing without KMS access. TLS everywhere is table stakes and worth stating explicitly.

**ACLs.** Every read or write must pass a permission check against the `permissions` table, resolved through the folder hierarchy (sharing a folder cascades access to its contents unless overridden deeper). Public share links are effectively an anonymous principal with a scoped, often expiring, role, and must be checked through the same code path as authenticated shares — special-casing "public link" access is a classic place authorization bugs creep in.

## Trade-offs

| Decision | Option A | Option B | When A wins | When B wins |
|---|---|---|---|---|
| Change delivery | Long polling | Persistent WebSocket/stream | Infrequent events, flaky proxy-heavy networks, minimal connection state | Sub-second latency or true bidirectional traffic (e.g., live cursors) |
| Chunking strategy | Fixed-size blocks | Content-defined chunking (CDC) | Simplicity, uniform sizes ease bin-packing | Small mid-content edits (documents, logs) — dedup and delta sync work far better |
| Conflict policy | Last-writer-wins | Keep-both-versions | Low-stakes metadata where losing an edit is cheap | User documents, where silent data loss is unacceptable |
| Metadata store | Sharded relational (SQL) | Wide-column / KV store | Transactional multi-row updates and rich permission queries | Extreme write scale, simpler access patterns, looser consistency |
| Old version storage | Keep on hot tier | Migrate to cold/archive tier | Frequent, latency-sensitive restores expected | Bulk of version history (the common case) — large cost savings |
| Block replication | Full replication (3x copies) | Erasure coding (~1.5x overhead) | Hot data needing fast, simple reads/repairs | Cold/archival data at scale, where storage cost dominates |

## Failure Modes and Pitfalls

**Designing at file granularity instead of block granularity.** The most common interview mistake: treating "upload a file" as the atomic operation. It immediately breaks delta sync, dedup, and bandwidth efficiency — usually the single biggest signal an interviewer is watching for.

**Forgetting the notification channel is a hint, not a guarantee.** If "client got the push" is treated as what keeps devices in sync, one dropped connection silently desyncs a client forever. The reconciliation pull ("what changed since cursor X") has to be the real source of truth; push only accelerates it.

**Torn writes on the version pointer.** Updating `files.current_version_id` and inserting the new `versions` row as two separate, non-transactional writes is a real bug pattern: a crash between them leaves a file pointing at a version whose blocks were never fully committed. This must be one atomic transaction.

**Unbounded conflict-copy proliferation.** A keep-both-versions policy with no user-facing surfacing or cleanup leaves folders quietly filling with `(conflicted copy)` files nobody resolves, eating quota.

**Reference-counting bugs in dedup.** Decrementing a block's ref count outside a transaction that also covers "delete this version" can leak storage forever, or worse, delete a block still referenced elsewhere — a data-loss bug caused by an optimization meant to save space.

**Treating offline sync as an edge case.** Mobile clients disconnect constantly. A bolted-on-late offline queue tends to have ordering bugs — replaying queued operations out of order, or missing that the base version they were queued against no longer exists.

**Ignoring metadata hot-spotting.** Sharding by account ID is natural, but a few very large shared accounts can overwhelm a single shard. Design a path to further split hot shards.

## Real-World Systems

Dropbox famously started as a thin client over Amazon S3 and later moved most of its exabyte-scale block storage in-house onto a system called Magic Pocket, publicly discussed in their engineering blog, specifically because a general-purpose object store's cost and access-pattern assumptions stopped matching a sync product's actual workload — huge numbers of small, cold, deduplicated blocks — at their scale.

Dropbox's client sync engine, rewritten and publicly documented around 2020–2021, moved from a single-threaded design to a multi-threaded, block-based Rust engine specifically to make delta sync, dedup, and conflict handling faster and more reliable — proof that block-level sync isn't just an interview concept.

Google Drive sits on top of Google's internal distributed file systems (the lineage running from GFS through Colossus, per Google's public research papers), giving it exabyte-scale, erasure-coded, multi-datacenter storage without Drive's team building a blob store from scratch — a real instance of the control-plane/data-plane split this lesson describes.

Content-defined chunking predates all of these products — it comes out of network file system research (LBFS) and rsync's delta-transfer algorithm, both aimed at saving bandwidth over slow links rather than at dedup, a reminder that "sync efficiently" and "store efficiently" often converge on the same mechanism from different motivations.

## Interview Q&A

**Q: Why not just store whole files and diff them at the byte level on every sync, instead of maintaining a persistent block store?**
Byte-level diffing needs both sides to hold a full copy of the old version, which fails when a device has been offline for weeks or is brand new. A persistent, content-addressed block store lets any client reconstruct any version by fetching whichever blocks it's missing, independent of any other device's state.

**Q: How do you handle a user deleting a folder with 10,000 files in it?**
Mark the folder and its descendants deleted in one transaction or bounded batch, let a background job handle ref-count cleanup asynchronously, and keep soft-deleted rows around for a trash window before actual purge.

**Q: What happens if the block service accepts an upload but the metadata commit fails?**
The block becomes an orphan — uploaded but unreferenced. That's fine as long as garbage collection is ref-count-driven and only reclaims zero-count blocks after a grace period; avoid the opposite failure, a metadata commit succeeding while pointing at blocks never actually written.

**Q: How would you support real-time collaborative editing on top of this design?**
You wouldn't, directly — file-level version commits are far too coarse for keystroke-level collaboration. That needs a different model (operational transforms or CRDTs over a shared, mergeable structure) layered beside this system, with the collaborative editor treating its document as a special file type with its own real-time path.

**Q: How do you prevent a public share link from becoming a permanent, unrevocable backdoor?**
Store links as rows with an expiration and a revocation flag, checked on every access, not just at creation. Treat "revoke" as invalidating any cached permission decision immediately — keep permission checks off long-TTL caches.

**Q: Your notification service is a single point of connection for 25 million devices — how do you scale it?**
Shard connections across many notification servers (consistent-hashed by account ID), keep each server's state to "which accounts have an open connection right now," and route the metadata service's change-publish step to the right shard via an internal pub/sub layer.

**Q: How do you decide chunk size?**
It trades metadata overhead against dedup/delta granularity: smaller chunks catch smaller edits and dedup better but multiply block rows and hash lookups; larger chunks cut metadata volume but waste bandwidth around a small edit. CDC with a target average size (a few hundred KB to low single-digit MB) and bounded min/max is the common middle ground.

## Glossary

| Term | Common misconception | Precise definition |
|---|---|---|
| Content-addressed storage | It's just a cache key convention | An object's address is derived from a hash of its own bytes, so identical content always maps to the same address regardless of source, enabling automatic dedup |
| Content-defined chunking (CDC) | Same as fixed-size chunking, just fancier | Block boundaries are chosen from local content via a rolling hash, so a mid-file edit doesn't shift every subsequent chunk boundary |
| Delta sync | Any incremental upload | Transferring only the blocks that changed between two versions, identified via content-addressed diffing — not just "avoiding a full re-upload" in a vague sense |
| Long polling | A worse version of WebSockets | The server holds a request open until an event or timeout, then the client immediately reopens; chosen for simplicity and proxy/firewall compatibility, not as a lesser fallback |
| Eventual consistency | The system is often wrong | Replicas converge to the same state given no new writes, with no bound on how quickly — correctness is about the *eventual* state, not the interim one |
| Last-writer-wins | The "wrong" answer to conflicts | A valid conflict-resolution policy where the most recent write becomes authoritative and earlier concurrent writes are discarded; appropriate when losing a write is an acceptable cost |
| Erasure coding | A form of compression | Data is split into fragments plus parity fragments so the original can be rebuilt from any subset of a given size — durability with less overhead than full replication |
| Reference counting (blocks) | A nice-to-have for tidiness | The mechanism that makes safe dedup possible: bytes are only deleted once no version of any file references that block |
| Envelope encryption | Encrypting a file twice for safety | Data is encrypted with a data key, and that data key is itself encrypted by a separate master key in a KMS, limiting the blast radius of a single key's compromise |
| Cold storage tier | A backup copy of the data | A cheaper, higher-latency storage class for infrequently accessed data — the *primary* copy, not a backup of a hot-tier copy |

## Further Reading

- [Andrew Tridgell and Paul Mackerras, "The rsync algorithm" (1996)](https://rsync.samba.org/tech_report/) — the original delta-transfer algorithm underlying the idea of syncing only changed regions of a file over a slow link.
- [Muthitacharoen, Chen, and Mazières, "A Low-bandwidth Network File System" (LBFS), SOSP 2001](https://pdos.csail.mit.edu/papers/lbfs:sosp01/lbfs.pdf) — the paper that popularized content-defined chunking for bandwidth-efficient file sync.
- [Dropbox Tech Blog, "Rewriting the heart of our sync engine"](https://dropbox.tech/infrastructure/rewriting-the-heart-of-our-sync-engine) — a real production account of moving a file-sync engine to a block-based, multi-threaded architecture.
- [Dropbox Tech Blog, "Inside the Magic Pocket"](https://dropbox.tech/infrastructure/inside-the-magic-pocket) — how Dropbox built and operates its own exabyte-scale block storage system.
- [DeCandia et al., "Dynamo: Amazon's Highly Available Key-value Store", SOSP 2007](https://www.allthingsdistributed.com/files/amazon-dynamo-sosp2007.pdf) — foundational reading on eventual consistency and conflict handling in distributed storage, directly relevant to the metadata consistency trade-offs above.
- [Google Cloud Storage documentation, "Object Versioning"](https://cloud.google.com/storage/docs/object-versioning) — a concrete, current spec of how a large-scale object store models version retention and lifecycle, useful for grounding the version/cold-storage design.
