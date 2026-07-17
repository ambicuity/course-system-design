# Batch Processing

> If your data is older than an hour, a batch job is the right tool. If it is older than a day, it is the only tool.

**Type:** Learn
**Prerequisites:** Consistency and Consensus
**Time:** ~45 min

---

## Source

This lesson is an original explanation of the ideas covered in **Chapter 11** of *[Designing Data-Intensive Applications](https://dataintensive.net/) (2nd ed.)* by Martin Kleppmann (O'Reilly, 2020). No text from the book is reproduced here — the prose, examples, and diagrams below are an independent teaching adaptation written for this course. For the definitive, in-depth treatment, read the chapter itself.

---

## The Problem

You are about to compute something that touches every row in a dataset that no single machine can hold in memory, or even scan in a reasonable amount of wall-clock time. Maybe it is "recompute every user's recommendation profile," or "rebuild the search index from the last three years of documents," or "join a trillion-row clickstream against a dimension table to produce tomorrow's reporting tables." Whatever it is, the job does not fit the shape of the request-response systems you have spent the rest of this course on. There is no client waiting synchronously for a reply within 200ms. There is a dataset, a transformation, and an output that needs to exist by the time someone looks for it in the morning.

If you reach for the tools you already know — a service that reads rows one at a time and writes to a database — you will discover that the job takes days, falls over when one worker dies six hours in, and produces inconsistent results if you have to restart it partway through. You need a different set of guarantees: guarantees about what happens when a machine among thousands fails mid-job, about how much data crosses the network when two enormous datasets need to be joined, and about what a "correct" output even means when the job might run twice.

This lesson is about the architecture that answers those questions: how a batch system splits a job across a cluster, why the shuffle step between "map" and "reduce" is almost always where your job lives or dies, how to join data at scale without blowing up a single machine's memory, and why the industry moved from MapReduce's rigid two-phase model to dataflow engines that treat a job as a general graph of computation. By the end, you should be able to look at a batch workload and reason about which join strategy it needs, what its failure recovery story looks like, and why its output should almost always be a brand-new, immutable file rather than an in-place update.

---

## The Concept

### Batch philosophy via Unix tools

Long before anyone talked about clusters, the Unix command line already had a working answer to "how do you process a large stream of data reliably." The philosophy is worth understanding on its own terms, because every big-data engine since has been an attempt to scale the same three ideas out to thousands of machines.

The first idea is the **uniform interface**. Every classic Unix tool — `grep`, `sort`, `uniq`, `wc`, `awk` — reads lines of text from standard input and writes lines of text to standard output. Because the interface is just "a stream of bytes, conventionally newline-delimited," any tool can be connected to any other tool without either one knowing what's on the other end. `cat access.log | grep "500" | sort | uniq -c | sort -rn | head` is five independently-written programs, from different authors, over different decades, chained into a single pipeline. None of them imports the others as a library. None of them needs to know that its input came from a file, a network socket, or the output of a completely different tool. This is the same lesson distributed systems designers eventually re-learned: agree on a boundary format (bytes on a pipe; rows in a distributed file) and let independent components interoperate across it without coupling their internals.

The second idea is **composability over configuration**. You do not configure `grep` with a plugin system that knows about `sort`. You compose small, single-purpose tools with the shell's `|` operator, and the shell handles connecting standard output of one process to standard input of the next, running processes concurrently, and applying backpressure automatically — the OS pipe buffer blocks a writer when a slow reader hasn't caught up. This concurrent, backpressured execution model is exactly what a modern batch engine needs to replicate to keep a producer from running far ahead of a slow consumer and exhausting memory.

The third idea, and the one worth calling out by name because you will use it constantly at scale, is **sort as the workhorse operation**. A huge share of practical data processing reduces to "get related records adjacent to each other, then do something as you stream through them." `sort` followed by `uniq -c` counts occurrences without needing an in-memory hash table sized to the cardinality of the data — because once sorted, all instances of a given value are contiguous, so you can count in a single streaming pass with `O(1)` extra memory (aside from the sort's own working set). This exact trick — sort to bring related keys together, then do a bounded-memory streaming pass — is the backbone of the reduce-side join strategy you'll see below, and it's why "distributed sort" gets so much engineering attention in every batch framework: if you can sort efficiently at scale, joins, grouping, and deduplication all fall out almost for free.

```mermaid
flowchart LR
    A["access.log"] --> B["grep 500"]
    B --> C["sort"]
    C --> D["uniq -c"]
    D --> E["sort -rn"]
    E --> F["head"]
```

The limitation of the classic Unix pipeline is that it assumes a single machine with a single disk. Once your log file is 50 TB spread across a thousand disks, `sort` on one box is not an option — you need a distributed equivalent of the same idea, and that is exactly what the next section builds.

### MapReduce and distributed filesystems

**MapReduce** takes the Unix pipeline's philosophy and rebuilds it for a cluster where the data itself, not just the processing, is distributed. The starting point is a distributed filesystem — Hadoop's HDFS is the canonical example — which splits every file into fixed-size blocks (traditionally 64–128 MB) and replicates each block across several machines. This buys you two things simultaneously: durability (losing one disk doesn't lose data, because two other replicas exist), and — critically for batch performance — the ability to schedule computation next to the data instead of shipping data to the computation. Moving a few kilobytes of job code to where a 128 MB block already sits on local disk is dramatically cheaper than moving that 128 MB across a shared network link, and at cluster scale the network is almost always the scarcer resource.

A MapReduce job runs in two user-defined phases connected by one framework-managed phase:

1. **Map** — the framework runs your map function once per input record (or per block, streaming through its records), producing zero or more key-value pairs. Map tasks are scheduled on or near the machine holding the input block, so this phase is almost purely local disk and CPU work.
2. **Shuffle** — the framework partitions every mapper's output by key (typically `hash(key) mod numReducers`), sorts each partition by key, and ships each partition across the network to the reducer responsible for it. This is the phase with no user code, and it is where the job's network and disk I/O cost actually lives — every byte the mappers emitted (unless heavily reduced by a combiner) crosses the network once here.
3. **Reduce** — the framework runs your reduce function once per distinct key, handing it an iterator over the sorted, already-grouped values for that key. Because the shuffle already sorted and grouped, the reducer can stream through arbitrarily many values for a key using bounded memory — the same trick as `uniq -c` above, just distributed.

```mermaid
flowchart TD
    A["HDFS input blocks"] --> M1["Map task 1"]
    A --> M2["Map task 2"]
    A --> M3["Map task 3"]
    M1 --> S["Shuffle: partition + sort by key"]
    M2 --> S
    M3 --> S
    S --> R1["Reduce task 1"]
    S --> R2["Reduce task 2"]
    R1 --> O["HDFS output files"]
    R2 --> O
```

The reason this model tolerates failure so gracefully is that every task's output is written to disk before the next phase reads it, and every task is a pure function of an immutable input partition. If a machine running a reduce task dies, the scheduler simply reruns that reduce task elsewhere — no coordination with any other task is needed, because the shuffle output it depends on is already durably sitting on disk, replicated, waiting to be re-read. Compare that to a long-running streaming pipeline where killing a downstream consumer might require replaying upstream state — batch's willingness to materialize everything to disk between phases is what buys this simple, no-drama recovery story. The cost, as you'll see in "beyond MapReduce" below, is that every intermediate result touches disk even when a smarter engine could have kept it in memory.

This is also where **idempotent reducer** design earns its keep: because any task can be speculatively re-run (the scheduler often launches a duplicate of a straggling task and takes whichever finishes first) or fully re-executed after a failure, your reduce function's output must depend only on the *set* of input values for a key, never on how many times the framework happened to invoke it. A reducer that appends to an external counter on every invocation, instead of returning a value computed fresh from its inputs, will silently double-count under retry — and because retries are a normal, expected part of large-cluster operation rather than a rare edge case, this bug will not stay hypothetical for long.

### Reduce-side joins vs. map-side joins

Joining two datasets at batch scale is the single most consequential design decision in a MapReduce-style job, because the wrong strategy can mean shuffling terabytes across the network that a smarter approach would have avoided entirely. There are two families of strategy, and the right one depends almost entirely on the size of the two inputs relative to each other and to a single machine's memory.

**Reduce-side join** (the general-purpose default) works when neither input fits in memory. You tag every record from both datasets with its join key, feed both datasets through the same shuffle, and let the framework's partition-and-sort step bring matching keys from *both* datasets together at the same reducer. The reducer then sees, for each key, an interleaved stream of records from side A and side B and performs the join logic locally — commonly by buffering the (usually much smaller) records from one side in memory per key and streaming the other side past them. This is exactly a **sort-merge join**: because the shuffle already sorted both inputs by key, the reducer merges two sorted streams, which is the classic external-sort-merge pattern applied at cluster scale. `GROUP BY` is the same mechanism minus the second dataset — group all records sharing a key at one reducer and fold them with an aggregation function.

The single biggest risk in reduce-side joins is **skew**: real-world join keys are rarely uniform. A "join clicks to users" job will send every click from a celebrity account, or a bot-generated fake account, or a shared corporate NAT IP, to one unlucky reducer, while every other reducer finishes in a minute. Two standard mitigations exist. **Salting** splits a hot key into several synthetic sub-keys (`hot_key_0`, `hot_key_1`, ... `hot_key_9`) distributed round-robin across reducers, with a subsequent, cheaper step recombining the partial results. **Skewed-join handling** built into frameworks like Hive and Pig detects keys above a frequency threshold at runtime and routes them through a separate, broadcast-style path instead of the standard shuffle.

**Map-side joins** avoid the shuffle-based join entirely, trading generality for speed, and come in two flavors:

- **Broadcast hash join**: if one input is small enough to fit in memory (say, a dimension table of a few hundred MB), ship a full copy of it to every mapper, build an in-memory hash table from it once per mapper, and probe that hash table as you stream the large side past — no shuffle of the large dataset at all.
- **Partitioned hash join**: if both inputs are already partitioned identically by join key (the same number of partitions, the same partitioning function, ideally already sorted), a mapper can join partition *i* of dataset A directly against partition *i* of dataset B with no shuffle, because matching keys are guaranteed to already sit in the same partition on both sides.

| Strategy | When to use | Data moved over network | Failure/skew risk |
|---|---|---|---|
| **Sort-Merge Join** (reduce-side) | Both inputs large, no useful pre-partitioning | Both full datasets, once, through shuffle | High under key skew; needs salting/skew handling |
| **GROUP BY** (reduce-side) | Aggregating one dataset by key | Full dataset once, through shuffle | Same skew risk as sort-merge join |
| **Broadcast Hash Join** (map-side) | One input small enough to fit in a mapper's memory | Small side replicated to every mapper; large side not shuffled | Fails if the "small" side grows past memory; no shuffle skew |
| Partitioned hash join (map-side) | Both inputs pre-partitioned identically by key | None — purely local joins per partition | Requires upstream jobs to maintain matching partitioning |

**Worked example — choosing a join strategy.** Say you have a 10 TB `events` table and a 10 MB `users` dimension table, and you need to join every event to its user's attributes. Running this as a reduce-side sort-merge join means shuffling the full 10 TB (plus a negligible 10 MB) across the network, then having every reducer merge-stream two sorted inputs — a huge, avoidable cost given how small one side actually is. Instead, pick a broadcast hash join: replicate the 10 MB `users` table to, say, 200 mappers (2 GB of total network traffic and memory across the cluster, trivial next to shuffling 10 TB), have each mapper build an in-memory hash map keyed by user ID once, and then stream its slice of the 10 TB `events` table past that hash map with a probe per record. Net effect: the 10 TB side never leaves its original location, no shuffle happens for it at all, and the job's cost is dominated by a single local read pass over `events` rather than a read-plus-write-plus-network-plus-read across the whole shuffle pipeline.

**Worked example — sizing a hot key under skew.** Suppose your `clicks` table has 2 billion rows and one bot-farm IP address accounts for 40 million of them (2% of the total) while the other ~10 million distinct keys average roughly 196 rows each. With 100 reducers and naive hash partitioning, 99 reducers finish in the time it takes to process ~19.8 million rows apiece, but one reducer is stuck processing 40 million rows alone — over 2x the average partition size, and because that reducer also does more work per record if the join fans out, the wall-clock skew is frequently far worse than the raw row-count ratio suggests. Salting that single key into, say, 20 synthetic sub-keys spreads the 40 million rows into ~2 million-row chunks, each comparable to or smaller than a normal partition, at the cost of a small second-stage job to recombine the 20 partial aggregates for that original key.

### Output of batch workflows

A batch job's output looks nothing like the row-by-row writes a transactional database expects, and that difference is a deliberate design choice, not an oversight. Two output shapes dominate in practice.

The first is **building a search index**: a nightly (or hourly) job reads the full corpus of documents, computes an inverted index (term → posting list of document IDs), and writes it out as a brand-new, complete set of index files — never patching the previous night's index in place. The second is **producing key-value store files**: a job computes, say, a recommendation score per user for the entire user base, and writes the result as a new set of immutable, sorted, sstable-like files that a serving system can bulk-load and swap in atomically.

Both cases share the same underlying principle: **the output of a batch job should be a new, immutable artifact, not an in-place mutation of the previous one.** This matters for three concrete reasons. First, atomic rollback: if the new index or the new key-value files turn out to be wrong — a bug in the job, bad input data, whatever — you point the serving layer back at yesterday's already-known-good artifact and you are done; there is no "undo" to perform on data that was never mutated in place. Second, safe re-runs: because the job never touches the previous output, you can re-run it as many times as you like (the whole job, or just a failed partition) without ever risking a half-written, inconsistent index being served to users mid-run — a downstream consumer either sees the complete old artifact or the complete new one, never a partial mix of both. Third, this maps directly onto the **idempotent reducer** guarantee from earlier: if reducer output only depends on its input set and gets written to a fresh output location every run, re-running the whole job after a partial failure reproduces the exact same artifact rather than compounding errors on top of a previous partial run.

### Beyond MapReduce

MapReduce's rigid two-phase shape — map, shuffle, reduce, write everything to disk, repeat for the next stage — was a huge step forward from hand-rolled distributed scripts, but it has one structural cost: every stage boundary is a **materialization** point. Every intermediate result, even ones a downstream stage will consume moments later, gets written to disk and read back, because MapReduce has no concept of "keep this in memory and hand it directly to the next operator." For a single map-shuffle-reduce job this cost is bearable. For a realistic pipeline of ten or twenty chained stages — filter, then join, then aggregate, then join again, then sort — paying full disk round-trips at every single boundary adds up to enormous, avoidable I/O.

**Dataflow engines** — Spark, Flink's batch mode, and Tez are the standard names here — solve this by representing an entire job as a single directed acyclic graph (DAG) of operators up front, rather than as a sequence of independently-scheduled MapReduce jobs glued together by an external workflow tool. Because the engine can see the whole DAG before running anything, it can choose, operator by operator, whether to **pipeline** data directly from one operator to the next in memory (skipping the disk round-trip entirely) or to materialize it to disk only where genuinely necessary — for instance, right before a shuffle boundary, or where the data needs to be re-read by multiple downstream consumers, or where the operator is a natural checkpoint for fault tolerance. This single change — replacing "always materialize" with "materialize only when the DAG says you must" — is most of what makes a well-tuned multi-stage Spark or Tez job dramatically faster than the same logical pipeline expressed as chained MapReduce jobs.

```mermaid
flowchart LR
    subgraph MR["Chained MapReduce jobs"]
        direction LR
        A1["Job 1 map"] --> A2["Job 1 reduce"]
        A2 --> A3["disk write"]
        A3 --> A4["Job 2 map"]
        A4 --> A5["Job 2 reduce"]
    end
    subgraph DF["Dataflow engine DAG"]
        direction LR
        B1["Filter operator"] --> B2["Join operator"]
        B2 --> B3["Aggregate operator"]
    end
```

Fault tolerance in a dataflow engine cannot lean on "every stage boundary is already durably on disk" the way MapReduce does, precisely because pipelined operators skip that disk write. Instead, engines like Spark track **lineage**: a record of exactly which upstream partitions and which deterministic transformation produced each output partition. If a machine holding a partition dies, the engine does not need a snapshot of that partition — it recomputes just that partition by re-running its recorded lineage against the still-available upstream data, in parallel with the rest of the job continuing unaffected. This only works because each operator is expected to be a deterministic, pure function of its inputs — the exact same discipline the **idempotent reducer** term captures, generalized from "a MapReduce reducer" to "any operator in the DAG."

```mermaid
sequenceDiagram
    participant Sched as Scheduler
    participant W1 as Worker A
    participant W2 as Worker B
    participant W3 as Worker C
    Sched->>W1: Assign partition 4
    Sched->>W2: Assign partition 5
    Sched->>W3: Assign partition 6
    W1--xSched: Worker A crashes
    Sched->>Sched: Detect missing partition 4
    Sched->>W2: Recompute partition 4 from lineage
    W2-->>Sched: Partition 4 result
    Note over Sched,W3: Partitions 5 and 6 unaffected, job continues
```

**Worked example — recomputation cost.** Imagine a five-stage Spark job over 200 partitions, where each stage takes 10 minutes across the whole cluster and stage 3 is a shuffle boundary (so its output is materialized). If a worker dies during stage 4 and takes one partition's in-memory state with it, the engine does not restart the whole job — it walks that partition's lineage back to the nearest materialized point (the stage 3 shuffle output) and re-runs stages 4 for just that one partition. With 200 partitions sharing 10 minutes of stage-4 work roughly evenly, recomputing a single lost partition costs on the order of 10 minutes / 200 ≈ 3 seconds of re-execution work, not a 40-minute restart of stages 1 through 4. This is the concrete payoff of lineage-based recovery: the "blast radius" of a failure shrinks to the partitions actually lost, not the whole job.

Not every batch problem is naturally expressed as flat records flowing through filter/join/aggregate operators. **Graph processing** — PageRank-style algorithms, shortest paths, connected components — is naturally iterative: every vertex repeatedly exchanges messages with its neighbors and updates its own state, over and over, until the whole graph stabilizes. Google's **Pregel** model (and its open-source descendants like Apache Giraph) structures this as a sequence of **supersteps**: in superstep *N*, every vertex processes the messages sent to it in superstep *N-1*, updates its own state, and sends new messages to its neighbors for superstep *N+1*; the whole computation halts once no vertex has any message left to send and every vertex has voted to halt. This "think like a vertex, iterate synchronously" model maps naturally onto a batch engine's strengths — deterministic, partition-parallel, checkpoint-able computation — while avoiding the trap of expressing a graph algorithm as dozens of chained, whole-dataset MapReduce jobs, one per iteration, each paying a full shuffle for what is really a small, local, per-vertex update.

Finally, almost nobody writing production batch pipelines hand-codes operator DAGs directly against a MapReduce or Spark API anymore. **High-level declarative APIs** — Hive and Pig's dataflow languages historically, Spark SQL and DataFrame APIs today — let you describe *what* result you want (this join, that aggregation, this filter) and leave the engine's query optimizer to decide the physical execution plan: which join strategy to use, where to materialize, how many partitions to use at each stage. This mirrors exactly why relational databases succeeded with SQL over hand-written access paths decades earlier: separating the "what" from the "how" lets the underlying engine improve its execution strategy — smarter join selection, better skew handling, tighter pipelining — without every existing job needing to be rewritten to benefit.

The throughline across this entire lesson is the same idea appearing at increasing scale: bring related data together (via sort, via partitioning, via a hash table), stream through it with bounded memory, make every stage's output a deterministic function of its input so failures are cheap to recover from, and never mutate a previous result in place when you can produce a new, immutable one instead.

---

## Key Terms

| Term | What people say | What it actually means |
|------|----------------|----------------------|
| **MapReduce** | Two-phase batch | A programming model: map each input record, then reduce per-key; the runtime handles distribution, sort, and fault tolerance. |
| **Sort-Merge Join** | Join by sort | Join two large datasets by first sorting each by join key, then streaming through both. Cheap and scalable; requires that fit. |
| **Broadcast Hash Join** | Small side in memory | Load the small side into a hash table on every mapper, then probe with the large side. Best for one small and one large input. |
| **Dataflow Engine (Spark / Flink batch)** | Operator graph | A DAG of operators that re-uses partitions across stages; better than MapReduce for multi-stage jobs. |
| **Idempotent Reducer** | Safe to retry | A reducer whose output depends only on its input set, not on the number of times it ran — the key to safe fault tolerance. |

---

## Exercises

**Easy:** Run a word-count MapReduce on a small text file. What does the shuffle step actually do, and where would it be the bottleneck?

**Medium:** Given a 10 TB events table and a 10 MB user-dim table, which join strategy do you pick and why? Sketch the operator graph.

**Hard:** Make a batch job idempotent under partial retry: show how to design the output key and value so re-running a partition cannot corrupt the final result.

---

## Further Reading

- [Designing Data-Intensive Applications (2nd ed.) — Martin Kleppmann, O'Reilly 2020](https://dataintensive.net/) — the source of this chapter. Read the entire book; it is the single best foundation for any data-systems work.
- The companion lessons in this phase cover the same ground from a systems-design perspective; work through them in order (Ch 1 → Ch 14) for the most coherent build-up.
- Phase 4 lessons (Databases & Storage) and Phase 6 (Scalability) put this theory into production-tooling context.
