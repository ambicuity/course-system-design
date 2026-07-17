# Trade-Offs in Data Systems Architecture

> There are no solutions; there are only trade-offs — and a good data-system architect is one who can name them.

**Type:** Learn
**Prerequisites:** None
**Time:** ~40 min

---

## Source

This lesson is an original explanation of the ideas covered in **Chapter 1** of *[Designing Data-Intensive Applications](https://dataintensive.net/) (2nd ed.)* by Martin Kleppmann (O'Reilly, 2020). No text from the book is reproduced here — the prose, examples, and diagrams below are an independent teaching adaptation written for this course. For the definitive, in-depth treatment, read the chapter itself.

---

## The Problem

You are about to pick a database, a hosting model, and a deployment topology for a system that doesn't exist yet, and every vendor pitch you read tells you their answer is correct for everyone. Postgres marketing says relational is the answer. DynamoDB marketing says managed key-value at infinite scale is the answer. A conference talk says microservices freed a unicorn from its monolith; another says a monolith saved a startup from drowning in distributed-systems debt. None of this is lying to you exactly — it's all true in the context the speaker was in. The problem is that you have no context yet, and the decision you make now will be extraordinarily expensive to unmake in eighteen months once real data, real traffic, and real customers are sitting on top of it.

The deeper issue is that "data-intensive" is not a synonym for "big." A system handling 200 requests a second with a 4 KB average payload can be more architecturally demanding than a system handling 2,000 requests a second with a 40-byte payload, because the first one has five interrelated entities, three consistency requirements, and a compliance regime, while the second one is a counter. If you reach for the same toolkit — "we'll use whatever the last project used" — regardless of which situation you're in, you will either over-engineer a simple problem into an unmaintainable distributed mess, or under-engineer a genuinely hard problem until it falls over during your first viral spike, your first regulator audit, or your first 3 a.m. page.

This lesson gives you the vocabulary and the decision framework to reason about these choices explicitly, instead of by vibes or by whatever was popular on Hacker News the week you started the project. By the end, you should be able to look at a system requirement and say, out loud, which properties you are optimizing for and which you are deliberately willing to sacrifice — and defend that call to another engineer.

---

## The Concept

Every data system design decision is a trade — you are never choosing "the best" option, you are choosing which set of problems you'd rather have. This section walks through four recurring axes where that trade shows up: how you shape data for reading versus writing, whether you run it yourself or rent it, whether you spread it across machines or keep it on one, and what happens when the law and your users start caring about what's inside it.

### Operational vs. analytical systems

Start with a distinction that shapes almost every other decision downstream: the difference between a system that runs your business moment-to-moment and a system that helps you understand your business over time.

An **online transaction processing** (OLTP) system is the one behind your checkout button, your login form, your ride-matching engine. Its defining trait is the *point query* — "give me this one customer's cart," "update this one row," "has this one email been used before." Each request touches a small, well-indexed slice of the data, needs to return in single-digit or low double-digit milliseconds, and needs to be correct *right now* because a human or another service is waiting on it. OLTP workloads are read-and-write heavy in roughly equal measure, and they are merciless about latency: a checkout page that takes 800ms to load a cart is a checkout page that loses money.

An **online analytical processing** (OLAP) system is a different animal entirely. It answers questions like "what was our week-over-week revenue by region for the last two years" or "which cohort of signups churns fastest." These are *aggregate scans* — they touch millions or billions of rows, group and sum and window-function their way across huge swaths of history, and a query that takes 20 seconds is often perfectly fine because a human analyst is reading a dashboard, not waiting on a spinner during checkout. OLAP workloads are overwhelmingly read-heavy, and the reads are wide rather than narrow.

The trouble is that these two workloads want opposite physical layouts. OLTP wants a *row store*: give me everything about order #48213 in one disk read. OLAP wants a *column store*: give me only the `revenue` and `region` columns across 400 million rows, and don't waste I/O reading the twenty other columns nobody asked about. Running heavy analytical queries directly against your production OLTP database is a classic mistake — a marketing analyst's ad-hoc query can lock rows, evict your hot cache pages, and cause a latency spike for paying customers checking out at the same moment. This is why organizations built a second system, the **data warehouse**: a separate store, physically and often organizationally distinct from production, optimized purely for scanning and aggregation, fed by a pipeline that copies and reshapes operational data on a schedule.

That pipeline has a name, or rather two names depending on when you draw the boundary. **ETL** (Extract, Transform, Load) means you pull data out of the OLTP source, reshape it — flatten nested structures, join reference tables, compute derived fields, drop PII — and *then* load the clean result into the warehouse. **ELT** (Extract, Load, Transform) inverts the last two steps: dump the raw data into the warehouse first, and let the transformation happen inside the warehouse itself using its own compute. ELT became popular once warehouses got cheap and elastic enough that "just load everything and figure out the shape later" stopped being wasteful and started being convenient — you keep the raw, unopinionated data around in case tomorrow's question needs a column nobody transformed today.

Sitting one layer further out is the **data lake**: cheap, schema-flexible object storage (think: a bucket full of Parquet or JSON files) that holds not just business transaction data but logs, clickstreams, sensor telemetry, and anything else you might someday want to query, before anyone has decided on a strict schema for it. A data lake trades structure for optionality — you pay for that flexibility later, in the discipline required to keep the lake from turning into what practitioners bluntly call a "data swamp": mountains of files nobody can find, trust, or reason about.

```mermaid
flowchart LR
    A["OLTP database"] --> B["ETL or ELT pipeline"]
    A --> C["Data lake raw storage"]
    B --> D["Data warehouse columnar store"]
    C --> B
    D --> E["Aggregate scan query"]
    A --> F["Point query"]
    F --> G["Checkout page 15ms"]
    E --> H["Revenue dashboard 20s"]
```

**Worked example: point query vs. aggregate scan cost.** Say your `orders` table has 500 million rows, each about 200 bytes wide, and it's indexed on `order_id`. A point query — "fetch order #48213" — walks a B-tree index roughly `log(500,000,000)` levels deep, around 29 comparisons, then does one targeted disk (or page-cache) read. That's why it returns in low single-digit milliseconds even at this scale: the index means you never touch the other 499,999,999 rows. Now run "total revenue for Q3" with no index that helps, on a row-oriented store: the engine must read every row's full 200 bytes even though it only needs the 8-byte `amount` column, so 500,000,000 × 200 bytes ≈ 100 GB has to move through the query engine. At a generous 1 GB/s effective scan rate for a row store doing extra deserialization work, that's roughly 100 seconds. Switch the same query to a column store that only reads the `amount` and `order_date` columns — say 16 bytes per row instead of 200 — and the scan drops to 500,000,000 × 16 bytes = 8 GB, roughly 8 seconds at the same throughput, and typically much faster still because columnar formats compress repetitive values aggressively. The lesson isn't "columnar is better" — it's that the physical layout that makes point queries fast (rows kept together) is precisely the layout that makes aggregate scans slow, and vice versa. You cannot have both for free; you choose based on which query shape dominates your traffic.

| Dimension | OLTP | OLAP |
|---|---|---|
| Typical query | Point lookup / small update | Aggregate scan across history |
| Latency target | Single-digit to low double-digit ms | Seconds to tens of seconds |
| Storage layout | Row-oriented | Column-oriented |
| Read/write ratio | Balanced | Overwhelmingly read-heavy |
| Data freshness | Real-time, authoritative | Batch or micro-batch, derived |
| Who queries it | Application code, end users | Analysts, BI tools, ML pipelines |

### Cloud services vs. self-hosting

The next axis is about who owns the pager. When you stand up a data system, you're choosing between operating the hardware and software yourself (self-hosting, whether on your own racks or on rented cloud VMs you administer) or paying a provider to run a managed version of it (a cloud-native, fully managed service where you interact only through an API and a bill).

The economics run in a predictable direction. Self-hosting has a lower marginal cost per unit of compute once you're at meaningful scale — you're not paying someone else's margin — but it has a much higher fixed cost in engineering time: someone has to patch the OS, tune the database, plan capacity, handle failover, rotate certificates, and get paged when a replica falls behind. A managed service inverts that: you pay a premium, sometimes 2-4x the raw compute cost, in exchange for offloading that operational burden onto a team of specialists who do nothing else. For a five-person startup, that premium is almost always worth it, because the alternative isn't "save money," it's "the one engineer who understands Postgres replication is now also your on-call SRE, your DBA, and your feature developer, simultaneously, forever." For a 200-person engineering org running a mature product at predictable scale, the calculus can flip: you have the headcount to build real platform expertise, and the accumulated premium on a huge fleet becomes a number a CFO notices.

Beyond raw dollars, there's the question of what a **cloud-native architecture** actually buys you architecturally, not just financially. Cloud-native isn't merely "runs on someone else's computer" — it means designing the system to lean on managed primitives (object storage, managed queues, managed control planes, autoscaling compute) so that elasticity and failure recovery are handled by the platform rather than hand-rolled. A cloud-native design assumes instances are disposable, storage is decoupled from compute, and scaling is a configuration change rather than a hardware order. That's a genuine capability upgrade for teams that couldn't previously afford to build that resilience themselves.

The bill for that convenience is **vendor lock-in**. The more you adopt a provider's proprietary APIs — their specific stream-processing service, their specific serverless database dialect, their specific message queue semantics — the more expensive it becomes to leave, and the more your architecture's behavior is dictated by a roadmap you don't control. Lock-in isn't automatically bad; it's a trade you make consciously in exchange for velocity, the same way choosing a framework locks you into that framework's conventions. The mistake is treating a managed service as risk-free just because someone else operates the servers — you've traded operational risk for a different kind of risk: pricing changes, feature deprecations, regional outages you can't personally fix, and a contract negotiation replacing a 3 a.m. page.

| Dimension | Self-hosted | Managed / cloud service |
|---|---|---|
| Marginal cost at scale | Lower | Higher (2-4x typical premium) |
| Fixed engineering cost | High (DBA, SRE, patching) | Low (abstracted away) |
| Time-to-first-deploy | Weeks | Hours |
| Failure recovery | Your responsibility | Provider SLA |
| Customization ceiling | Unlimited | Bounded by provider's API surface |
| Exit cost | Low (portable) | High (**vendor lock-in**) |

**Worked example: three-year total cost of ownership.** Suppose you need a database cluster sized for roughly 8 vCPUs and 32 GB RAM per node, three nodes, running continuously. Self-hosted on reserved cloud VMs, that's roughly $450/month per node in raw compute, or about $1,350/month for the cluster, plus you still need someone to operate it — say 0.25 of a senior engineer's time at a loaded cost of $180,000/year, which is $45,000/year or $3,750/month. Total: roughly $5,100/month, or about $183,600 over three years. The same shape of cluster as a managed offering might list at $1,050/node/month, or $3,150/month for the cluster, with operational burden folded into the provider's fee — call it 0.05 of an engineer's time for oversight, or $750/month. Total: roughly $3,900/month, or $140,400 over three years. In this scenario the managed service is *cheaper* over three years, not more expensive, because the dominant cost wasn't compute — it was the human operating it. That flips again if your team is large enough that the 0.25 FTE is already being paid for other reasons (shared platform staff), in which case the marginal cost of self-hosting one more cluster drops toward just the compute line, and self-hosting wins. There's no universal answer; you have to actually run the numbers for your team's shape, not someone else's.

### Distributed vs. single-node systems

The next fork: does your data and workload live on one machine, or does it have to be spread across many? This is not a stylistic preference — it's forced by physics and economics once a single machine can no longer hold your data, serve your throughput, or survive being turned off.

A single-node system is dramatically simpler to reason about. There is one place data lives, transactions are trivially consistent because there's no coordination needed between replicas, and failure modes are limited to "this one machine is up or down." You should default to single-node until you have a concrete, measured reason not to — not a hypothetical one. The reasons that actually force distribution are: your data no longer fits on one disk or in one machine's memory at an acceptable cost; your write or read throughput exceeds what one machine can serve even with the best indexing and caching you can throw at it; or you need geographic redundancy because your users (or your regulators) are on multiple continents and a single data center outage or single country's data residency law is unacceptable.

Distribution is not free — it is a trade of simplicity for capacity and resilience. The moment you have more than one node holding related data, you inherit an entire category of problems that simply don't exist on a single machine: network calls can be slow or can fail outright and you often can't tell which happened, clocks on different machines disagree, and you need a strategy for what happens when nodes can't reach each other (a network partition) but both sides are still receiving writes from someone. Every distributed database, message queue, or cache is, underneath its marketing copy, a specific set of answers to "how do we keep multiple copies of the truth close enough to agreeing that applications don't break."

This same fork—one unit of deployment vs. many—shows up one layer up the stack, in how you structure your *application*, not just your *data*. A **monolith** is one deployable service holding all your business logic; it shares the single-node system's virtue of simplicity: one thing to deploy, one process to profile, one log stream to grep. **Microservices** split that logic into many independently deployable services, each owning its own data, communicating over the network — trading that simplicity for independent scaling and independent team ownership, at the cost of inheriting the same network-partition, versioning, and partial-failure problems that distributed data systems have, now applied to your business logic too. **Serverless** (or Function-as-a-Service, FaaS) pushes further: you stop managing servers or even long-running processes at all, and instead deploy individual functions that the platform invokes on demand and scales to zero when idle. FaaS is superb for spiky, event-driven, stateless work — a thumbnail generator that fires on image upload — and painful for anything requiring a long-lived connection, fine-grained latency control, or heavy local state, because you're renting compute in short, cold-start-prone bursts rather than owning a warm, tunable process.

```mermaid
flowchart TD
    A["Does data fit on one machine at acceptable cost?"] -->|"No"| B["Distribute for capacity"]
    A -->|"Yes"| C["Does throughput exceed one machine's serving capacity?"]
    C -->|"Yes"| B
    C -->|"No"| D["Do you need multi-region redundancy or residency?"]
    D -->|"Yes"| B
    D -->|"No"| E["Stay single-node"]
    B --> F["Accept network partitions, clock skew, partial failure"]
    E --> G["Simple consistency, one failure domain"]
```

Once you do distribute, one of the most common coordination patterns is the **quorum**: rather than requiring every replica to acknowledge a write (slow, and impossible if even one replica is briefly unreachable) or just one (fast, but unsafe — a read could hit a replica that never got the write), you require a large-enough overlapping subset of replicas to participate in both writes and reads that at least one replica in any read set is guaranteed to have seen the most recent write.

**Worked example: quorum overlap.** Take a cluster with N = 5 replicas of a key. You configure writes to require acknowledgment from W = 3 replicas, and reads to require responses from R = 3 replicas. Because W + R = 6 > N = 5, any set of 3 replicas you write to and any set of 3 replicas you read from must share at least one replica in common — 3 + 3 = 6 selections drawn from only 5 slots means at least one slot was picked twice, by the pigeonhole principle. That shared replica is guaranteed to hold the latest acknowledged write, so at least one of the responses in your read quorum reflects the newest value, even though you never had to wait for all 5 replicas to answer. Drop W to 2 while keeping R at 3 (W + R = 5, not > N), and that guarantee disappears: it becomes possible to write to replicas {1,2}, then read from {3,4,5}, and never see the write at all. This single inequality, W + R > N, is the arithmetic underneath an enormous amount of distributed-database configuration — and it's also why "just add more replicas for safety" without adjusting W and R can silently weaken your guarantees rather than strengthen them.

**Worked example: latency budget under fan-out.** Imagine a single user-facing API call in a microservices architecture that, internally, fans out to 5 downstream services in parallel and waits for all 5 before responding. If each downstream service has a p99 latency of 100ms (i.e., 99% of its calls finish within 100ms, 1% take longer), the probability that *all five* finish within 100ms is roughly 0.99^5 ≈ 0.951, meaning about 4.9% of user requests will be gated by whichever one of the five services happened to have a slow tail call that round — even though each individual service is "fast" 99% of the time. Fan out to 20 services instead of 5, and 0.99^20 ≈ 0.818: nearly 1 in 5 requests now waits on somebody's tail latency. This is why distributed architectures with deep fan-out need aggressive p99/p999 latency budgets on every hop, not just an average — the more services you touch per request, the more your overall tail latency is dominated by your *worst*, not your typical, dependency.

| Style | Deploy unit | Scaling | Failure blast radius | Best for |
|---|---|---|---|---|
| Monolith | One service | Vertical, or replicate the whole thing | Whole app, if unhandled | Small teams, early-stage products |
| Microservices | Many services | Per-service, independent | Contained to owning service, if designed well | Large teams, independently-scaling domains |
| Serverless / FaaS | Individual functions | Automatic, to zero and back | Contained to invocation | Spiky, event-driven, stateless workloads |

### Data systems, law and society

The last axis isn't technical at all, but it constrains every technical choice above it: what you're allowed to do with the data, and what you owe the people it describes.

Regulations like the EU's GDPR (and similar regimes since, from Brazil's LGPD to California's CCPA) turned data modeling from a purely engineering exercise into a legal one. "Delete this user's data" is no longer a nice-to-have feature — it's a legal deadline, typically 30 days, and it applies not just to your primary OLTP store but to every downstream copy: your backups, your data warehouse, your data lake, your third-party analytics vendor, your ML training set. If your ETL pipeline replicated a user's row into six systems and you never built a way to trace and delete all six, you have a compliance failure baked into your architecture, not a bug you can hotfix. Similarly, "tell me everything you have about this person" (a data subject access request) and "don't move this EU citizen's data outside the EU" (data residency) are requirements that directly shape whether you can use a single global database or must partition data by region — pushing you right back toward the distributed-systems trade-offs discussed above, except now the driver isn't throughput, it's law.

These aren't just compliance checkboxes; they're a proxy for a genuine ethical stake in how systems are built. A **data-intensive application** that aggregates enough seemingly-harmless signals — location pings, purchase history, app-usage timing — can re-identify individuals who were promised anonymity, or enable discriminatory outcomes (denied loans, inflated insurance premiums, biased hiring filters) that no single field in the schema looks discriminatory in isolation. The architectural decisions in this lesson — what you store, how long you retain it, how widely you replicate it, who can query it — are also, whether you intend it or not, decisions about the amount of power a system holds over the people described in its rows. Treating "can we technically build this" and "should we build this this way" as the same question is how well-intentioned engineering produces harmful systems; keeping them separate, and asking the second question explicitly during design rather than after a breach, is what this lesson is ultimately arguing for.

```mermaid
sequenceDiagram
    participant U as User
    participant App as Application OLTP store
    participant WH as Data warehouse
    participant Lake as Data lake
    participant Vendor as Third party analytics
    U->>App: Request account deletion
    App->>App: Delete primary row
    App->>WH: Propagate deletion
    App->>Lake: Propagate deletion
    App->>Vendor: Propagate deletion
    WH-->>App: Confirm purged
    Lake-->>App: Confirm purged
    Vendor-->>App: Confirm purged
    App-->>U: Deletion confirmed within legal deadline
```

### Naming the trade-off explicitly

Everything above collapses into a single habit worth building: for any design decision, state out loud which of **reliability**, **scalability**, and **maintainability** you are prioritizing, and which you are consciously willing to spend down. A system optimized purely for reliability — extra replicas, extensive validation, conservative rollout — will typically cost you in scalability (more nodes to keep in sync) or maintainability (more moving parts to understand). A system optimized purely for scalability — sharded, eventually consistent, denormalized for read speed — will typically cost you some reliability guarantees (staler reads, more complex failure recovery) and some maintainability (more operational surface area). There is no configuration that maximizes all three simultaneously; the entire discipline of data-systems architecture is choosing, deliberately and defensibly, which **trade-off** your specific product and organization can actually afford right now — and being honest that the choice will likely need revisiting once the load, the team, or the regulation changes under you.

---

## Key Terms

| Term | What people say | What it actually means |
|------|----------------|----------------------|
| **Data-Intensive Application** | An app that uses lots of data | An application where data management — volume, complexity, or change rate — is the primary design challenge, as opposed to compute-intensive work. |
| **Reliability** | It works | The system continues to perform correctly even in the face of hardware faults, software errors, and human mistakes. |
| **Scalability** | Bigger is better | The system's ability to cope with increased load — measured along axes like traffic, data volume, or query complexity — without breaking down or making users wait. |
| **Maintainability** | Easy to fix | The ease with which engineers can keep the system working productively over its lifetime: operability, simplicity, and evolvability. |
| **Trade-off** | Compromise | A deliberate sacrifice in one dimension (e.g. write latency) to gain something else (e.g. read throughput) — the entire backbone of data-system design. |

---

## Exercises

**Easy:** Pick one application you use daily (e.g. Twitter, Google Maps, WhatsApp). List three ways it stores data and what trade-off each choice expresses (e.g. timeline cache vs. cold storage).

**Medium:** For a global ride-hailing service expected to handle 10M rides/day, sketch which of reliability, scalability, or maintainability dominates — and which two are explicitly *deprioritized*. Justify the call.

**Hard:** Two teams at your company want different DBs for the same data: Team A wants PostgreSQL, Team B wants DynamoDB. Write a one-page memo picking one and explaining how you weighed the trade-offs using the framing from this chapter.

---

## Further Reading

- [Designing Data-Intensive Applications (2nd ed.) — Martin Kleppmann, O'Reilly 2020](https://dataintensive.net/) — the source of this chapter. Read the entire book; it is the single best foundation for any data-systems work.
- The companion lessons in this phase cover the same ground from a systems-design perspective; work through them in order (Ch 1 → Ch 14) for the most coherent build-up.
- Phase 4 lessons (Databases & Storage) and Phase 6 (Scalability) put this theory into production-tooling context.
