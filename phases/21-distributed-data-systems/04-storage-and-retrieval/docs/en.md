# Storage and Retrieval

> The shape of the on-disk structure is the shape of every query you will ever run.

**Type:** Learn
**Prerequisites:** Data Models and Query Languages
**Time:** ~60 min

---

## Source

This lesson is an original explanation of the ideas covered in **Chapter 4** of *[Designing Data-Intensive Applications](https://dataintensive.net/) (2nd ed.)* by Martin Kleppmann (O'Reilly, 2020). No text from the book is reproduced here — the prose, examples, and diagrams below are an independent teaching adaptation written for this course. For the definitive, in-depth treatment, read the chapter itself.

---

## The Problem

You are about to pick a database for a new service, and the vendor page in front of you lists "storage engine: LSM-tree" or "storage engine: B-tree" as if it were a footnote. It is not a footnote. It is the single decision that determines whether your write-heavy ingestion pipeline falls over under load, whether your point lookups stay fast as the dataset grows past memory, and whether that "quick analytical query" your product manager wants next quarter takes 200 milliseconds or 20 minutes. Pick the wrong engine and no amount of application-layer cleverness — caching, read replicas, sharding — fixes the fact that every write is fighting the disk's physical layout.

The trouble is that "database" hides two almost unrelated jobs behind one API. One job is transactional: find the one row for this user, update it, commit, move on — thousands of times a second, each touching a tiny sliver of the data. The other job is analytical: scan a billion rows, but only three columns of them, and produce one number. A storage engine tuned for the first job (random-access point lookups) is structurally bad at the second (large sequential scans), and vice versa. If you don't know which job you're building for, you'll reach for the default and be surprised later when it can't do both.

This lesson gives you the vocabulary and the mental model to read a "storage engine" section of any database's documentation and immediately know its write path, its read path, and its failure mode under your workload — before you've written a single row of production data into it.

---

## The Concept

### Two philosophies for turning bytes into a database

Every database, however exotic its query language, eventually answers one physical question: given a key, where on disk are the bytes for its value? Two structurally different answers have stood the test of decades of production use.

The first: **never overwrite anything, just keep appending, and periodically rewrite everything into a sorted, compacted form.** This is the log-structured family, whose most common modern shape is the **Log-Structured Storage (LSM)** tree.

The second: **maintain a fixed layout of fixed-size pages on disk, and update pages in place.** This is the page-oriented family, whose dominant member is the **B-Tree**.

Almost every general-purpose database you've heard of is a variation on one of these two designs. PostgreSQL, MySQL/InnoDB, and SQLite use B-trees. Cassandra, HBase, RocksDB, and LevelDB use LSM-trees. Understanding both — and *why* each is shaped the way it is — is what lets you predict how a database will behave before you load a single byte into it.

### Log-structured storage: starting from an append-only log

Strip a database to its simplest implementation and you get an append-only log: every write, whatever key it touches, is appended to the end of a file. Writes are fast — appending is sequential, close to the best-case throughput any storage medium offers. No seeking, no page allocation, no in-place rewrite.

The problem is reads. A raw sequence of write records means finding a key's current value requires scanning the whole file, since it could sit at any offset and the latest write wins. That's an O(n) read for a system whose entire point was serving reads. You need an index.

The simplest fix is a hash index: an in-memory map from key to the *byte offset* of its most recent log entry. A read becomes: hash the key, look up the offset, seek, read the value. This is genuinely how some production key-value stores work (Bitcask, behind parts of Riak, is the canonical example) — fast as long as the key set fits in memory, since only the *offsets* need to live in RAM, not the values.

Two problems remain, and they define almost everything interesting about log-structured engines:

1. **The log grows forever.** You need to reclaim space from overwritten and deleted keys.
2. **The hash index must fit in RAM.** There's no good on-disk hash index supporting efficient range queries, since hashing destroys key order.

The fix for growth is **compaction**: break the log into fixed-size segments, and once a segment is "closed," a background process reads it, keeps only the latest value per key, and writes a smaller, denser replacement — merging several old segments into one along the way.

The fix for range queries, and for bounding how much must live in memory, is where the real engineering happens — and it leads directly to the SSTable.

### SSTables and memtables: how LSM-trees actually work

A **Sorted String Table (SSTable)** is a segment file with one crucial extra invariant beyond "append-only": the key-value pairs inside it are stored **sorted by key**. That single property buys a lot:

- **Merging becomes a simple merge-sort.** Compacting multiple sorted segments into one is a single linear pass over all inputs at once — the same algorithm as merging sorted arrays — even when the inputs dwarf available memory.
- **You no longer need every key in the in-memory index.** Since the file is sorted, a sparse index (one key every few kilobytes, pointing to a byte offset) is enough: binary-search the sparse index for the range, then scan that small range on disk.
- **Range queries are cheap.** Keys adjacent in sort order are physically adjacent on disk, so "all keys between X and Y" is one contiguous read, not scattered seeks.

Writes still arrive in arbitrary key order, though — so how do you produce a sorted file without re-sorting on every write? The **memtable**: an in-memory sorted structure (a red-black tree or skip list) that absorbs writes at memory speed. Once it crosses a size threshold, it's flushed to disk as a new, immutable SSTable in one sequential pass (trivial, since it's already sorted), and a fresh memtable takes over.

To survive a crash before that flush, every write is also appended to an on-disk **write-ahead log (WAL)** in arrival order — unsorted, but durable, and read only to rebuild the memtable after a restart.

The read path in an LSM-tree therefore has to check multiple places, from newest to oldest, since the same key might live in the memtable, in a recently flushed SSTable, and in older SSTables simultaneously:

```mermaid
flowchart TD
    Q["Read request for key K"] --> M{"Key in memtable?"}
    M -- "yes" --> R1["Return value from memtable"]
    M -- "no" --> B1["Check Bloom filter for SSTable 1 newest"]
    B1 -- "maybe present" --> S1["Search SSTable 1"]
    B1 -- "definitely absent" --> B2["Check Bloom filter for SSTable 2"]
    S1 -- "found" --> R2["Return value"]
    S1 -- "not found" --> B2
    B2 -- "maybe present" --> S2["Search SSTable 2"]
    B2 -- "definitely absent" --> B3["Check Bloom filter for older SSTables"]
    S2 -- "found" --> R2
    S2 -- "not found" --> B3
    B3 --> S3["Search remaining SSTables in order"]
    S3 --> R2
```

Worth naming explicitly what makes this correct even though a key can exist in several places at once: whichever SSTable is *newest* wins, and the search always stops at the first place the key is found, checking newer sources before older ones.

### Compaction strategies

Left unmanaged, an LSM-tree accumulates an unbounded number of SSTables, and every read must check all of them — latency grows with total writes ever made. **Compaction** keeps this bounded, via two dominant strategies:

- **Size-tiered compaction**: merge SSTables of similar size into a larger one as they accumulate, producing a small number of exponentially larger tiers. Favors write throughput, at the cost of temporary extra disk space and more tables per read.
- **Leveled compaction**: organize SSTables into levels, each a fixed multiple larger than the one above (commonly 10x), with non-overlapping key ranges per level. Merging into the next level only touches the few files whose range overlaps. Favors predictable read latency and lower space overhead, at the cost of more total write work over time.

Deletes aren't physical removals — you can't edit an immutable SSTable. A delete writes a **tombstone**, a marker meaning "deleted as of here." Reads that hit a tombstone before an older value stop and report "not found." Compaction reclaims the space once it merges past every older copy of that key.

### Bloom filters: skipping SSTables you don't need to touch

Notice the diagram above checks a **Bloom filter** before searching each SSTable. A Bloom filter is a compact, probabilistic set-membership structure: it can say with certainty that a key is *not* in a set, but only that a key is *probably* in the set, at a tunable false-positive rate. It uses a fixed-size bit array and a few hash functions per key, costing a small, fixed number of bits per key regardless of key size — commonly under two bytes per key for a 1% false-positive rate.

Without it, an LSM read for a missing key would have to check every SSTable, since there's no way to know in advance which might contain it. With one filter per table, "might this table contain this key" costs a few hash computations and bit lookups — no disk I/O — ruling out most non-existent keys before you ever touch disk.

**Worked example: sizing a Bloom filter and estimating wasted disk reads.**

Suppose an LSM-tree has 6 SSTables, and you look up a key that only exists in the oldest one. Without Bloom filters, worst case you check all 6 — mostly wasted seeks. With filters tuned to a 1% false-positive rate:

- Expected wasted seeks = 5 tables without the key × 1% false-positive rate ≈ 0.05.
- So instead of ~6 seeks worst case, you average roughly 1.05: the one real hit, plus a small tail of false positives.

That's the gap between a one-read lookup and a six-read one, from a few bytes of bookkeeping per key — why RocksDB, Cassandra, HBase, and LevelDB all ship Bloom filters by default.

### Page-oriented storage: the B-tree

The B-tree takes the opposite approach: instead of many immutable files merged over time, keep one on-disk structure, broken into fixed-size **pages** (traditionally 4 KB), and update pages **in place**.

Each page holds a sorted set of keys and, for interior pages, pointers to child pages covering sub-ranges of the key space; leaf pages hold the actual values. A lookup starts at the root and walks down: at each level, binary-search the current page for which child pointer to follow, load that page, repeat until reaching a leaf.

```mermaid
flowchart TD
    Root["Root page: keys 1, 50, 200"] -->|"key less than 50"| A["Interior page: keys 10, 30"]
    Root -->|"50 to 200"| B["Interior page: keys 80, 150"]
    Root -->|"key 200 or more"| C["Interior page: keys 300, 500"]
    A -->|"key near 42"| Leaf1["Leaf page: 40, 41, 42, 45"]
    B --> Leaf2["Leaf page: 90, 100"]
    C --> Leaf3["Leaf page: 400, 450"]
```

This is why B-tree lookup cost is O(log n) in *pages visited*, and a tree holding hundreds of millions of rows is usually only 3-4 levels deep, since each page holds hundreds of keys.

**Worked example: counting disk reads for a 4-level B-tree.**

Say your B-tree has roughly 200 keys per 4 KB page, and you're looking up `key = 42` in a table of 100 million rows. Depth needed is log₂₀₀(100,000,000) ≈ 3.4, rounded to 4 levels: root → interior → interior → leaf. Worst case, that's 4 disk reads. In practice the root and top interior level are almost always cached in RAM, so a warm lookup often costs only 1-2 real disk reads.

Writing a value means finding its leaf page and overwriting it in place. If the write overflows the page's fixed size, the page **splits**: half its contents move to a new page, and a reference is inserted into the parent — which might itself overflow and split, cascading upward and occasionally deepening the whole tree by one level. This in-place overwrite of an arbitrary page is also the biggest performance risk: it's a random disk write, not a sequential one.

Because a page overwrite interrupted mid-write (crash, power loss) can corrupt the tree around it, B-trees need the same durability mechanism LSM engines use for their memtable: a **write-ahead log (WAL)**. Before modifying any page, the engine appends the intended change to a sequential log and only then modifies the page. After a crash, replaying the WAL from the last checkpoint redoes whatever didn't reach the actual pages.

### B-tree vs. LSM-tree: where the trade-offs actually come from

Both designs solve the same problem, and both are correct and durable. The differences show up entirely in *amplification* — how much actual disk work one logical operation triggers.

- **Write amplification**: bytes physically written per byte logically written. B-trees write a whole page even to change a few bytes, plus the WAL entry. LSM-trees write compactly to the memtable and WAL, but rewrite the same logical data repeatedly as compaction migrates it through levels.
- **Read amplification**: physical reads per logical read. A B-tree read is bounded and predictable — one page per tree level, with interior levels usually cached. An LSM-tree read may check the memtable and several SSTables (heavily, not fully, mitigated by Bloom filters), so worst-case latency has more variance.
- **Space amplification**: disk space used beyond the logical data size. LSM-trees temporarily hold multiple versions of a key across SSTables until compaction catches up, plus lingering tombstones. B-trees have less overhead per row but waste space through page fragmentation after splits and deletes.

| Dimension | B-Tree | LSM-tree (log-structured) |
|---|---|---|
| Write pattern | Random, in-place page overwrites | Sequential appends (memtable + WAL), sequential SSTable flushes |
| Write amplification | Moderate — whole page rewritten per change | Higher — same data rewritten across compaction levels |
| Read amplification | Low, predictable — bounded by tree depth | Variable — bounded by SSTable count and Bloom filter accuracy |
| Space amplification | Lower, but subject to page fragmentation | Higher until compaction catches up; tombstones linger |
| Best workload | Balanced read/write, point lookups, range scans | Write-heavy ingestion, high write throughput |
| Crash recovery | Replay WAL to redo unfinished page writes | Replay WAL to rebuild lost memtable |
| Maturity / tooling | Decades of production hardening (relational databases) | Newer but battle-tested (Cassandra, RocksDB, HBase) |

Rule of thumb: if your workload is dominated by writes — event ingestion, time-series, logging — an LSM-tree's sequential write path outperforms a B-tree's random writes by a wide margin, often 10x or more in sustained throughput. If it's dominated by unpredictable point lookups and range scans with modest write volume — the classic OLTP shape — a B-tree's bounded, predictable read cost usually wins.

### Beyond the primary key: other index structures

Everything above describes a **primary index** — the structure mapping a table's primary key to its row. Real applications need to find rows by other attributes too.

A **secondary index** is built the same way (B-tree or LSM-tree) but maps a non-primary-key value to the primary key or row location of matching rows. Unlike a primary index, its keys are frequently *not unique* — many rows share one value — so it handles a list of matches per key, not a single one.

Whether a secondary index needs an extra lookup depends on how rows are stored:

- A **clustered index** stores the row data itself at the leaf pages, sorted by the indexed key — reaching the leaf gives you the whole row, no second lookup. But only one key per table can be clustered, so every other index on the table is necessarily non-clustered.
- A **covering index** stores extra, non-key columns alongside the indexed key at the leaf level, so common queries are answered entirely from the index without a second fetch to the underlying table. It's a targeted way to get clustered-index-like speed for one query shape without the one-key-per-table constraint.

A **multi-column index** (composite index) indexes a concatenation of columns in a fixed order — say, `(country, city)`. It efficiently supports queries filtering on a matching prefix (`country` alone, or `country` and `city` together) but not `city` alone, since rows aren't sorted by city independently. Column order is a design decision — put the most selective, most-often-filtered-alone column first.

Finally, when a working set fits in RAM — reference data, session caches, leaderboards — an **in-memory database** (Redis, Memcached, VoltDB) skips disk-oriented structures almost entirely, using pointer-based hash maps, skip lists, or trees too slow to page in and out of disk. Durability, if needed, comes from periodic snapshots or an append-only log for crash recovery — the WAL idea again, in a different role.

### Analytics storage: why column-oriented layout exists

Everything so far assumes you're mostly fetching whole rows: get user 42, update user 42's email. That's the OLTP shape. Now consider: "what's the average session duration across 500 million users last month?" A row-oriented table forces you to read every column of every matching row just to get the one or two columns the query needs — most of the I/O is wasted on data you'll throw away.

**Columnar Storage** inverts the physical layout: instead of storing all of row 1's columns together, then all of row 2's columns, you store all values of column 1 together, then all values of column 2 together, and so on.

```mermaid
flowchart LR
    subgraph RowStore["Row-oriented layout"]
        R1["Row 1: id, name, age, city"]
        R2["Row 2: id, name, age, city"]
        R3["Row 3: id, name, age, city"]
    end
    subgraph ColStore["Column-oriented layout"]
        C1["id column: all rows"]
        C2["name column: all rows"]
        C3["age column: all rows"]
        C4["city column: all rows"]
    end
    Q1["Query needs only age"] -.-> RowStore
    Q2["Query needs only age"] -.-> ColStore
```

For a query touching only `age`, the row store reads every row's full width and discards everything else; the column store reads only the contiguous `age` column. On a table with 50 columns, that alone can be a 50x reduction in bytes read for a single-column aggregation.

Two further effects compound the win:

- **Compression.** A column holds one type with far less variety than a row, so classic compression is dramatically more effective. **Bitmap encoding** suits low-cardinality columns (a `status` column with 5 values): store one bit per row per distinct value, so "status=`active`?" becomes a single bit — and these bitmaps compress extremely well with run-length encoding when values repeat across consecutive rows. Combined with dictionary encoding (repeated strings replaced with small integer codes) and delta encoding (storing differences between sorted values instead of the values themselves), column stores routinely reach 5-10x compression versus row storage.
- **Vectorized execution.** A column is one contiguous, single-type array, so engines process it with tight, cache-friendly loops (and SIMD) instead of pointer-chasing through scattered row objects.

**Worked example: comparing I/O for row store vs. column store on an aggregation query.**

Say a table has 20 columns averaging 8 bytes each (160-byte rows), with 100 million rows (16 GB total). You want `AVG(session_seconds)`, one 8-byte column.

- Row store: reads all 160 bytes per row → the full 16 GB.
- Column store, uncompressed: reads only that column → 8 bytes × 100M rows = 800 MB, a 20x reduction from layout alone.
- Column store, compressed (a conservative 4x ratio): 800 MB / 4 ≈ 200 MB read — an 80x reduction versus the row store, before counting vectorized CPU gains.

That's the entire economic argument for **column-oriented layout**: analytical queries like `average session time per user` become nearly I/O-free, while `fetch user profile by id` — the OLTP shape — is exactly the case column stores are bad at, since it must reassemble one row from dozens of separate column files. This is why production systems commonly run both: a row-oriented OLTP database for the transactional path, and a column-oriented warehouse (fed by change-data-capture or ETL) for the analytical path, rather than forcing one engine to serve both **OLTP vs. OLAP** shapes well.

### Sort order and writes in column stores

Since a column store's leaf-level layout is just column arrays, you can choose a global sort order for the whole table — typically the column filtered on most often (say, `event_date`), since a sorted column compresses better and lets range queries skip whole blocks outside the requested range. Some systems keep several copies of a table, each sorted differently, trading storage for query speed.

The catch: sorting is table-wide, so inserting one row means placing it at the *correct sorted position* in every column file at once — expensive if done in place, on every write. Production column stores borrow the LSM insight: buffer writes in an unsorted, row-oriented, in-memory structure, then periodically merge that buffer into the sorted columnar files in bulk. This is why column stores are good at bulk loads and batch writes, but weak at high-frequency single-row inserts.

### Materialized views and data cubes

A **materialized view** is a query result computed once, physically stored, and kept up to date as underlying data changes, rather than recomputed on every read. It trades storage and write-side maintenance for read-side speed — the same trade as picking an index, applied to a whole aggregate query instead of a single lookup.

A **data cube** (OLAP cube) is a common shape of materialized view: precompute an aggregate across every meaningful combination of a fixed set of dimensions — say, sales summed by `(region, product, month)` — so any query slicing along those dimensions is a direct lookup, not a fresh scan-and-aggregate.

```mermaid
flowchart TD
    Raw["Raw fact table: one row per sale"] --> Agg["Aggregation job: group by region, product, month"]
    Agg --> Cube["Precomputed cube: sums per region x product x month"]
    Query1["Query: total sales by region"] --> Cube
    Query2["Query: total sales by product this month"] --> Cube
    Cube -.->|"cannot answer"| Query3["Query: sales filtered by a dimension not in the cube"]
```

The trade-off is rigidity: a cube answers pre-anticipated slice-and-dice queries almost instantly, but any question along a dimension that wasn't precomputed falls back to scanning raw data — cubes work as an accelerator layered over the underlying store, not a replacement for it.

**Worked example: deciding whether a materialized view pays for itself.**

Suppose a dashboard query — "total revenue per region for the last 30 days" — scans a 200 GB fact table on every page load, at 400 loads a day, taking 12 seconds uncached: 400 × 12s = 80 minutes of scan time daily. A view refreshed hourly costs 24 × 12s ≈ 5 minutes of compute daily, and each load then reads a tiny precomputed table in under 50ms. You've traded 80 minutes of repeated work for 5 minutes of scheduled work plus modest storage — the real cost is that numbers can be up to an hour stale, a business decision, not a technical one.

---

## Key Terms

| Term | What people say | What it actually means |
|------|----------------|----------------------|
| **OLTP vs OLAP** | Transactional vs analytical | OLTP workloads are short, indexed, point queries; OLAP workloads are large scans, aggregations, and column reads. |
| **Log-Structured Storage (LSM)** | Append-only | Writes go to an in-memory memtable and are flushed as sorted SSTables; reads consult Bloom filters and merge trees. |
| **B-Tree** | In-place updates | An in-place, page-oriented tree that breaks the key space into fixed-size blocks; the workhorse of relational OLTP. |
| **Columnar Storage** | Store by column | Each file stores one column's values for a row group; enables vectorized scans and huge compression on analytical workloads. |
| **SSTable** | Sorted string table | An on-disk, sorted, immutable file of key-value pairs; the building block of LSM engines and Bigtable-style stores. |

---

## Exercises

**Easy:** Draw a B-Tree index lookup for key=42 across a 4-level tree. Show which pages are visited and the disk-read count.

**Medium:** Sketch a compaction step for an LSM tree: given 4 SSTables, show how the merged output is written and how tombstones are handled.

**Hard:** Compare a columnar store (Parquet) vs. a row store (Postgres heap) for two queries: (a) 'average session time per user' and (b) 'fetch user profile by id'. Which wins, and by how much, and why?

---

## Further Reading

- [Designing Data-Intensive Applications (2nd ed.) — Martin Kleppmann, O'Reilly 2020](https://dataintensive.net/) — the source of this chapter. Read the entire book; it is the single best foundation for any data-systems work.
- The companion lessons in this phase cover the same ground from a systems-design perspective; work through them in order (Ch 1 → Ch 14) for the most coherent build-up.
- Phase 4 lessons (Databases & Storage) and Phase 6 (Scalability) put this theory into production-tooling context.
