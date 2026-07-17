# Replication

> If your data lives on one node, it is already lost.

**Type:** Learn
**Prerequisites:** Encoding and Evolution
**Time:** ~60 min

---

## Source

This lesson is an original explanation of the ideas covered in **Chapter 6** of *[Designing Data-Intensive Applications](https://dataintensive.net/) (2nd ed.)* by Martin Kleppmann (O'Reilly, 2020). No text from the book is reproduced here — the prose, examples, and diagrams below are an independent teaching adaptation written for this course. For the definitive, in-depth treatment, read the chapter itself.

---

## The Problem

You are about to put a single database behind a service that matters, and you already know a single node is a ticking failure: disks die, kernels panic mid-write, cloud providers reboot the host under you at 3am. You also know that one node bounds how much read traffic you can serve, and how physically close that data can sit to a user on the other side of the planet. The moment you add a second copy of the data to solve either problem, you've created a new one: the two copies must agree on the truth, and they cannot always agree instantly while also both staying reachable. That tension doesn't go away because you bought a bigger instance.

If you don't reason through that tension before you ship, you will produce a specific, embarrassing class of bug in production, not a theoretical one. A user posts a comment, refreshes the page, and it's gone — because their refresh hit a replica that hasn't caught up yet. A payment writes to one node while the balance check reads from another, and the numbers don't match for a few hundred milliseconds that turn into a support ticket. A network partition heals and you discover two nodes both believed they were "the" primary for six minutes, and they now disagree about who charged whom. None of this is exotic — it is the default behavior of naively-configured replication, which is exactly why replication has to be a deliberate design decision with named trade-offs, not a checkbox in a managed-database console.

This lesson builds the vocabulary and mental models to make that decision on purpose: when a single leader is enough and how it fails, when you need multiple leaders and what conflict-handling bill that brings, when you should abandon leaders entirely in favor of quorums, and how to reason about the gap between "written" and "visible to the user" so it stops being a surprise and starts being a number you can defend in a design review.

---

## The Concept

### Single-leader replication: the default shape

The most common way to keep more than one copy of your data consistent is to make exactly one node the arbiter of write order. In **Leader-Based Replication**, every write is routed to a single leader node. The leader applies the write locally, records it in a replication log, and streams that log to one or more follower nodes, which replay it in the same order. Reads can be served by the leader or by any follower, which is the entire point: you scale read capacity by adding followers, without touching how writes are ordered.

This design earns its popularity because it sidesteps the hardest problem in replication — deciding which of two conflicting writes "won" — by making conflicts impossible at the source. There is only ever one node accepting writes for a given piece of data, so there is only ever one order of events to agree on. The cost of that simplicity shows up in two other places: how far behind the followers are allowed to get, and what happens when the leader itself disappears.

```mermaid
flowchart LR
    C1["Write request"] --> L["Leader node"]
    L -->|"replication log"| F1["Follower A"]
    L -->|"replication log"| F2["Follower B"]
    L -->|"replication log"| F3["Follower C"]
    C2["Read request"] --> F1
    C3["Read request"] --> L
```

### Synchronous, asynchronous, and semi-synchronous replication

The leader has to decide when to tell the client "your write succeeded." That decision is the single biggest lever you have over the durability-versus-latency trade-off in a replicated system.

- **Synchronous replication** means the leader waits for at least one follower to confirm it has received and applied the write before acknowledging the client. You get a durability guarantee — if the leader dies the instant after acknowledging, that follower already has the data — at the cost of every write's latency now including a network round trip to that follower, and the leader's availability now depending on that follower being reachable.
- **Asynchronous replication** means the leader acknowledges the write immediately and forwards it to followers in the background. Writes are fast and the leader stays available even if every follower is unreachable, but you've introduced a window in which acknowledged writes exist only on the leader. If the leader fails inside that window, those writes are gone, permanently, even though the client was told they succeeded.
- **Semi-synchronous replication** is the pragmatic middle: the leader waits for synchronous confirmation from exactly one follower (often chosen dynamically, so the "synchronous" follower rotates if it goes down) and lets the rest replicate asynchronously. You get a durability guarantee — at least two nodes have every acknowledged write — without paying the latency and availability cost of waiting for *every* follower.

| Mode | Write latency | Durability if leader dies | Availability if a follower is down |
|------|---------------|---------------------------|-------------------------------------|
| Synchronous (all followers) | Highest | Strongest | Worst — a stuck follower blocks writes |
| Asynchronous | Lowest | Weakest — recent writes can vanish | Best — followers don't gate writes |
| Semi-synchronous (one follower) | Moderate | Good — one confirmed copy always exists | Good — only degrades if the sync follower is unreachable, and that role can fail over |

**Worked example: pricing the durability trade-off in milliseconds.**
Say your leader is in `us-east`, one follower is in the same availability zone (0.5 ms round trip) and a second follower is in `eu-west` (75 ms round trip). Fully synchronous replication to both followers means every write waits on the slowest one: your write latency floor becomes roughly 75 ms, no matter how fast your disk is. Semi-synchronous replication against only the local follower keeps your floor near 0.5 ms while still guaranteeing the write survives the loss of any single node, including the leader. If you need the write to survive the loss of the entire `us-east` region, you have no choice but to wait on the cross-region follower — the 75 ms is the price of that specific guarantee, not a config you can tune away. This is why "how synchronous should replication be" is really the question "which failure am I willing to pay latency to survive," asked node by node.

### Setting up a new follower

You can't just point a new node at the leader and start streaming the log — the log only contains *changes*, not the full dataset, so a follower joining with an empty disk would end up applying edits to rows that were never there. The standard sequence is: take a consistent snapshot of the leader's data at a known log position (most storage engines can do this without stopping writes), copy the snapshot to the new node, then stream the log starting exactly at that position. The follower replays everything since the snapshot and, once caught up, is a normal member of the replica set. Get the position wrong and you either replay changes twice or silently skip some — the second failure mode is always a bug.

### Failover hazards: split brain and lost writes

Losing the leader is not a hypothetical — it is the event the whole replication scheme exists to survive, so the failover path deserves as much design attention as the happy path. A typical automated failover: detect the leader is unreachable (missed heartbeats past some timeout), elect a follower to take over — ideally the one furthest along in the log — and reconfigure clients and other followers to point at the new leader.

Every step in that sequence has a documented failure mode:

- **Split brain.** The old leader wasn't actually dead — it was just partitioned from the monitoring system — and it keeps accepting writes from clients with its address cached, while the newly elected leader also accepts writes. Two nodes now believe they're authoritative and will diverge until an operator or a fencing mechanism forcibly shuts one down.
- **Lost writes.** If replication was asynchronous, the promoted follower may be missing the last few writes the old leader had acknowledged. Those writes are gone from the new leader's history — and if the old leader rejoins the cluster, its copies of those "lost" writes are usually discarded to keep the cluster consistent, a second loss stacked on the first.
- **Timeout tuning is a trade-off, not a solved problem.** Too short a heartbeat timeout triggers failovers during ordinary network jitter; too long means longer real outages before recovery starts. There's no universally correct number — it depends on how expensive an unnecessary failover is versus extra downtime.

```mermaid
sequenceDiagram
    participant Old as "Old leader"
    participant Mon as "Monitor"
    participant New as "Promoted follower"
    participant Cl as "Stale client"
    Old->>Mon: "heartbeat lost during network partition"
    Mon->>New: "promote to leader"
    New->>New: "accepts new writes"
    Cl->>Old: "write using stale cached address"
    Old->>Old: "accepts write unaware of promotion"
    Note over Old,New: "Split brain: two leaders diverge"
```

### How the replication log actually moves

Followers don't magically stay in sync — the leader has to ship something concrete, and *what* it ships determines what bugs and coupling you inherit.

- **Statement-based replication** forwards the literal write statements (think SQL) and re-executes them on each follower. It's compact, but breaks the moment a statement isn't deterministic twice — a statement using the current timestamp, a random value, an autoincrement counter, or a subquery over already-diverged data produces different results on different followers.
- **Write-ahead log (WAL) shipping** forwards the physical, byte-level log the storage engine already writes for crash recovery. It's deterministic and cheap since the engine writes it anyway, but ties leader and follower to the same storage-engine version: a WAL format change on the leader is a WAL format change everywhere, making zero-downtime upgrades awkward and cross-engine replication effectively impossible.
- **Logical (row-based) replication** forwards a description of the logical change — "row X in table Y now has these column values" — independent of storage format. It decouples replication from storage internals, which is what makes rolling upgrades and heterogeneous targets (a search index, a warehouse) practical, and is the mechanism underneath most change-data-capture pipelines.

| Log format | Deterministic across nodes | Coupled to storage engine version | Typical use |
|---|---|---|---|
| Statement-based | No — breaks on non-deterministic functions | No | Legacy setups, simple read replicas |
| WAL shipping | Yes | Yes — tightly | Same-engine standby replicas |
| Logical / row-based | Yes | No | Rolling upgrades, CDC pipelines, cross-system sync |

```sql
-- Statement-based replication danger: this looks harmless...
UPDATE inventory SET last_checked = NOW(), qty = qty - 1 WHERE sku = 'ABC123';
-- ...but NOW() and the current value of qty can differ by the time
-- a lagging follower re-executes this statement, producing a different
-- result than the leader actually stored.
```

### Replication lag anomalies and how to fix each one

**Replication Lag** — the delay between a write landing on the leader and becoming visible on a follower — is the single most common source of "it works on my machine, it's flaky in prod" bugs in a replicated system, because it turns "eventually consistent" from a slide-deck phrase into a specific, user-visible glitch. Three named anomalies cover almost everything you'll hit, and each has a standard fix.

- **Read-your-writes violations.** A user writes something, then immediately reads it back from a follower that hasn't caught up, and sees stale data — their own comment appears to have vanished. The guarantee you want here is **Read-After-Write Consistency**: for a short window after a user's own write, route their reads for that data to the leader (or to a follower you know has caught up past that write's log position), then fall back to any replica once enough time has passed.
- **Monotonic read violations.** A user refreshes twice in quick succession and, because the two requests happen to land on different followers with different amounts of lag, the second read shows *older* data than the first — time appears to move backwards from the user's point of view. The fix is to pin a given user's reads to the same replica for the duration of their session (a form of sticky routing), so their view of the data only ever moves forward.
- **Consistent prefix violations.** Two writes that are causally related — a question and its answer — are applied out of order on some follower because they went through different partitions or replication paths with different lag, so a reader sees the answer before the question. The fix is to guarantee that causally related writes travel through the same replication path, or to explicitly track and enforce the causal order at read time.

**Worked example: a monotonic-read bug timeline.** A user updates their profile bio at `T+0ms` on the leader. Follower A has 20ms of lag; Follower B has 300ms of lag. At `T+50ms` the user's browser polls and happens to route to Follower A — bio shows the update. At `T+120ms` the browser polls again and the load balancer routes to Follower B, which is still 300ms behind and hasn't applied the write yet — the bio reverts to the old value in the UI, with zero user action in between. From the user's perspective their own edit "un-happened." The fix isn't more hardware; it's sticky routing so both polls in that session hit the same follower.

### Multi-leader replication: when one writer genuinely isn't enough

Single-leader replication assumes a single point where writes get ordered is acceptable. That assumption breaks in three common situations: you operate in multiple datacenters and want writes accepted locally in each region instead of forced across an ocean to one leader; your clients can go offline (mobile apps, laptops with an offline mode) and must keep accepting writes locally, syncing later; or you're building something like collaborative document editing where every participant is effectively a concurrent local writer.

**Multi-Leader Replication** answers all three by letting more than one node accept writes, with each leader replicating its writes to the others asynchronously. The benefit is obvious — no cross-region or offline round trip gates a write — but the cost is now unavoidable: two leaders can accept conflicting writes to the same piece of data before either has heard from the other, and something has to decide what the merged result means.

Multi-leader deployments typically pick one of three topologies for how writes propagate between leaders:

```mermaid
flowchart TD
    subgraph Circular["Circular topology"]
      A1["Leader NYC"] --> A2["Leader London"] --> A3["Leader Tokyo"] --> A1
    end
    subgraph Star["Star topology"]
      B0["Hub leader"]
      B1["Leader NYC"] --> B0
      B0 --> B2["Leader London"]
      B0 --> B3["Leader Tokyo"]
    end
    subgraph AllToAll["All-to-all topology"]
      C1["Leader NYC"] --> C2["Leader London"]
      C2 --> C1
      C1 --> C3["Leader Tokyo"]
      C3 --> C1
      C2 --> C3
      C3 --> C2
    end
```

Circular and star topologies route writes through a fixed path, which makes it easy to detect a message looping back to its origin, but a single node failure on that path can stall propagation to everyone downstream. All-to-all avoids that single point of stalling but has to work harder to keep write ordering consistent, since messages between any two leaders can arrive out of order relative to messages from a third.

### Write conflicts and how to resolve them

The moment two leaders accept writes to the same record before synchronizing, you have a conflict, and it has to be resolved somehow — silently picking one and discarding the other is a decision, just an unexamined one. The main strategies, roughly in order of how much application awareness they require:

1. **Last-write-wins (LWW).** Attach a timestamp to every write and keep whichever is higher, discarding the other. Simple, but it silently and permanently deletes data — including when "later" is just clock skew between nodes, not the user's actual intent.
2. **Merge at read time.** Store both conflicting versions and let the application, or the end user, decide how to merge them when next read — some document databases expose conflicts as sibling values instead of hiding them.
3. **Custom conflict handlers.** Run application-specific logic when a conflict is detected — "sum both deltas" for a counter, "union both sets" for a tag list — so the merge reflects the data's actual semantics rather than a generic timestamp comparison.
4. **Convergent, conflict-free data structures.** Design the data type so any two concurrent versions merge into the same result regardless of order — covered below as CRDTs.

Conflict detection can also be **synchronous** (the write waits until all leaders agree there's no conflict, which defeats multi-leader replication's low-latency point) or **asynchronous** (writes are acknowledged locally and conflicts resolved later — what almost every real multi-leader system does).

### Leaderless replication: quorums instead of an elected authority

**Leaderless Replication** throws out the idea of a single ordering authority entirely. A client writes directly to several replicas in parallel and reads directly from several replicas in parallel, and the system uses simple counting rules — quorums — to guarantee correctness without anyone being "in charge." A write is considered successful once **W** replicas out of **N** total acknowledge it; a read is considered valid once it has collected responses from **R** replicas and returned the most recent value among them.

The guarantee that makes this work is the inequality **W + R > N**. If every write must reach at least W replicas and every read must contact at least R replicas, then any read set and any write set are guaranteed to overlap in at least one replica — so at least one node in every read has to have seen the most recent write. Get the inequality backwards (W + R ≤ N) and reads can complete entirely against replicas that never received the latest write, silently returning stale data with no error at all.

```mermaid
flowchart LR
    Cl["Client write"] --> R1["Replica 1: ack"]
    Cl --> R2["Replica 2: ack"]
    Cl --> R3["Replica 3: no response"]
    Rd["Client read"] --> R1
    Rd --> R3
    Rd -.->|"overlap guaranteed since W plus R exceeds N"| R1
```

**Worked example: sizing W and R for N=5.** With five replicas, W=3 and R=3 gives W+R=6 > N=5, so any write set and any read set share at least one node — the system tolerates up to two replicas being slow or unreachable on a write or a read while still guaranteeing the read sees the latest write. Choose W=2 and R=2 instead (W+R=4, not greater than 5) and you could write to replicas {1,2}, then read from {3,4} — zero overlap, returning data from before the write happened with no indication anything is wrong. The inequality isn't a nicety; it's the entire correctness argument.

### Sloppy quorums, hinted handoff, read repair, and anti-entropy

Strict quorums assume the same N designated replicas are always reachable, which isn't realistic during a network hiccup. A **sloppy quorum** relaxes this: if some "home" replicas for a key are unreachable, the write is temporarily accepted by other, nearby nodes instead, so writes keep succeeding through partial outages. Those temporary holders use **hinted handoff** — tagging the data "this belongs to node X" — and forward it once node X is reachable again.

Because writes can land on temporary nodes, replicas drift out of sync even in normal operation. Two mechanisms claw them back into agreement:

- **Read repair** piggybacks on normal reads: when a client (or a coordinator on its behalf) contacts multiple replicas for a read and notices one has a stale value, it immediately pushes the fresher copy to the lagging replica, fixing the drift as a side effect of ordinary traffic.
- **Anti-entropy** is a background process, independent of client traffic, that continuously compares replicas against each other (often using structures like Merkle trees to compare large ranges efficiently) and pushes any differences it finds, so even keys that are never read stay in sync eventually.

### Detecting concurrent writes: version vectors versus last-write-wins

Once several nodes can each take writes without coordinating first, you need a way to tell whether two versions of a record are "one caused the other" or "genuinely concurrent," requiring reconciliation. A plain timestamp can't distinguish these reliably — clocks drift, and two nodes can stamp concurrent writes with times that make one look "later" purely by chance.

**Version vectors** solve this properly: each replica keeps a per-replica counter, and every write is tagged with the full vector of counters the writer had seen at the time. Comparing two vectors tells you, unambiguously, whether one is a strict descendant of the other (no conflict) or whether neither is an ancestor of the other (a true concurrent conflict requiring reconciliation) — strictly more information than a single timestamp can carry, at the cost of extra metadata per record.

**Worked example: catching a concurrent write with version vectors.** A shopping cart starts at version vector `{A:1, B:1}` after both replicas have seen the same initial write. A client adds an item through replica A, producing `{A:2, B:1}`. Before that update reaches replica B, a different client (maybe the same shopper on a second device) removes an item through replica B, producing `{A:1, B:2}`. Comparing `{A:2, B:1}` against `{A:1, B:2}`: neither vector's counters are all greater-than-or-equal to the other's — A leads on its own counter, B leads on its own counter — so the system correctly flags this as a genuine concurrent conflict rather than picking one arbitrarily. A naive last-write-wins scheme, by contrast, would just keep whichever write had the later wall-clock timestamp and silently drop the other cart mutation — the customer's removed item might reappear, or their added item might vanish, with no error surfaced anywhere.

That worked example is exactly why **last-write-wins hazards** deserve their own warning: LWW is popular because it needs zero metadata and never blocks, but it resolves every genuine conflict by deleting one side of it, and it does so based on clock values that are never perfectly synchronized across machines. It is an acceptable choice only when you've confirmed the data is the kind where losing one of two concurrent writes is truly harmless — a "last viewed" timestamp, say — and a dangerous default everywhere else.

### CRDTs: making merges mathematically safe

**CRDTs** (conflict-free replicated data types) sidestep conflict resolution by construction: instead of detecting a conflict and running a merge function, you pick a data structure whose merge operation is commutative, associative, and idempotent, so applying the same concurrent updates in any order, on any replica, converges to the identical result. A grow-only counter that merges by taking the maximum per-replica count, or a set that merges by union, are the simplest examples — there's no order where the outcome changes, so there's nothing to "resolve."

The trade-off is expressive power: CRDTs exist for counters, sets, registers, and richer structures like collaborative-text sequences, but not every data model has a known conflict-free formulation, and forcing one usually produces worse semantics than a well-designed custom conflict handler. Where a good CRDT fits your data shape, though, it removes an entire category of incident — the kind where a merge function had a subtle bug and silently corrupted data for months.

---

## Key Terms

| Term | What people say | What it actually means |
|------|----------------|----------------------|
| **Leader-Based Replication** | Primary + replicas | All writes go to one leader node; followers pull the log and apply changes asynchronously or synchronously. |
| **Multi-Leader Replication** | Write-anywhere | Multiple nodes accept writes; they exchange changes via a conflict-resolution layer. Good for geo-distribution, painful for conflicts. |
| **Leaderless Replication** | Quorum writes | Clients write to N replicas and read from R; conflicts resolved by last-write-wins, vector clocks, or CRDTs. |
| **Read-After-Write Consistency** | I should see my own post | A guarantee that the writer, on refresh, sees their own write — usually achieved by reading from the leader or using sticky sessions. |
| **Replication Lag** | Eventual consistency | The delay between a write landing on the leader and appearing on a follower; drives almost every distributed-system bug you've ever debugged. |

---

## Exercises

**Easy:** In a leader-follower setup, a user posts a comment and immediately refreshes. They don't see it. List three causes and the fix for each.

**Medium:** Design a multi-leader topology for an editing app with users in NYC, London, and Tokyo. Where do you put each leader, and which conflicts do you expect?

**Hard:** Implement a simple quorum-based read/write loop (W=2, R=2 of N=3) and show why read-your-own-writes fails without a leader hint.

---

## Further Reading

- [Designing Data-Intensive Applications (2nd ed.) — Martin Kleppmann, O'Reilly 2020](https://dataintensive.net/) — the source of this chapter. Read the entire book; it is the single best foundation for any data-systems work.
- The companion lessons in this phase cover the same ground from a systems-design perspective; work through them in order (Ch 1 → Ch 14) for the most coherent build-up.
- Phase 4 lessons (Databases & Storage) and Phase 6 (Scalability) put this theory into production-tooling context.
