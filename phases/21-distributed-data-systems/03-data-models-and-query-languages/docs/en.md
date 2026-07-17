# Data Models and Query Languages

> The data model is not a detail; it is the shape of the problem you can solve.

**Type:** Learn
**Prerequisites:** Defining Nonfunctional Requirements
**Time:** ~55 min

---

## Source

This lesson is an original explanation of the ideas covered in **Chapter 3** of *[Designing Data-Intensive Applications](https://dataintensive.net/) (2nd ed.)* by Martin Kleppmann (O'Reilly, 2020). No text from the book is reproduced here — the prose, examples, and diagrams below are an independent teaching adaptation written for this course. For the definitive, in-depth treatment, read the chapter itself.

---

## The Problem

You are about to design the storage layer for a new product, and the first decision you make — tables versus documents versus a graph — will quietly constrain every feature request for the next three years. Pick tables and you get strong invariants and painless ad-hoc reporting, but every "just add a list of tags" feature turns into a migration and a join. Pick documents and you get fast iteration and natural mapping to your API responses, but the day product wants "show me everyone who reports, transitively, to this manager," you are writing recursive application code that a graph database would answer in one query. There is no universally correct choice, only a choice that fits the shape of your access patterns — and most teams make this decision by copying whatever the last project used, not by looking at their actual queries.

The pain compounds because switching models later is expensive in a way that switching, say, your web framework is not. Data model choices leak into your application code (every layer that reads or writes records assumes a shape), your query patterns (SQL joins, document nesting, graph traversals are not interchangeable), and your operational tooling (backup, replication, and schema migration all differ by model). Get the model wrong and you do not get a clean refactor — you get a dual-write migration project that takes months and risks data loss along the way.

This lesson gives you the vocabulary and the decision framework to make that first call deliberately: what relational, document, and graph models are actually good at, where the seams show (the impedance mismatch, the join problem, the schema-flexibility trade-off), and how declarative query languages let you describe *what* you want instead of *how* to fetch it — freeing the database to optimize execution without you rewriting queries every time the data grows.

---

## The Concept

### Relational vs Document: The Shape of Your Data

Every data model is a bet about which operations will be cheap and which will be expensive. The **Relational Model** — data organized into tables (relations) of rows (tuples), connected by foreign keys — bets that you don't know your future queries yet, so it keeps data in small, normalized pieces and lets a query planner assemble any view you ask for via joins. The **Document Model** bets the opposite: that you *do* know your dominant access pattern (fetch this user and everything about them, in one shot), so it stores a whole aggregate — a JSON or BSON tree — as a single self-contained unit.

Concretely, imagine modeling a professional profile: a person, their work history, their education, and their contacts. In the relational model you'd have a `users` table, a `positions` table with a `user_id` foreign key, an `education` table with the same, and a `contacts` table. Reading a full profile means four queries or one four-way join. In the document model, all of that lives inside one document under the user's ID: `positions`, `education`, and `contacts` are arrays nested inside the user object. Reading a full profile means one lookup by key, no join at all.

```mermaid
flowchart LR
    subgraph Relational["Relational Model"]
        A["users table"] --> B["positions table"]
        A --> C["education table"]
        A --> D["contacts table"]
    end
    subgraph Document["Document Model"]
        E["User document"] --> F["positions array"]
        E --> G["education array"]
        E --> H["contacts array"]
    end
```

Neither shape is wrong. The relational side pays a join cost on read but gets referential integrity, easy updates to shared data (change a company's name once), and painless queries across the whole dataset ("find everyone who worked at Acme"). The document side pays almost nothing on the common read but duplicates data (the company name is copied into every profile that mentions it) and struggles the moment you need to query *across* documents rather than *within* one.

### The Object-Relational Impedance Mismatch

The friction between how your application thinks about data (objects with references and nested structure sitting in memory) and how a relational database stores it (flat tables of rows connected by keys) is called the **Impedance Mismatch**. It is the entire reason Object-Relational Mapping (ORM) libraries exist: something has to translate a `Profile` object graph in your code into four `INSERT` statements and back again, transparently, on every read and write.

The mismatch is not merely aesthetic. It shows up as real engineering cost:

- **N+1 query bugs.** An ORM that lazily loads `profile.positions` for each of 1,000 profiles in a list view fires 1,000 extra queries unless eager loading is requested explicitly.
- **Partial-update ambiguity.** Is updating one field of a nested object a full replace, a patch, or an upsert into a child table? Something has to decide.
- **Leaky abstractions under load.** ORMs work fine until a hot path needs a hand-tuned query, at which point you drop to raw SQL and now maintain two data-access styles.

Document databases largely dissolve this mismatch for aggregate-shaped data because the storage format (a tree) matches the in-memory format (an object graph) almost one-to-one — there's no assembly step. That is the single biggest reason teams reach for a document store: not "SQL doesn't scale," but "I am tired of writing mapping code for a shape that was already a tree in my program."

### One-to-Many and Many-to-Many: Where Documents Strain

One-to-many relationships — a person has many positions, a position belongs to one person — are exactly what documents were built for: nest the many side as an array inside the one side. This is where document databases win outright.

Many-to-many relationships are where the strain shows. Consider skills: a person has many skills, and a skill (say, "Kubernetes") is shared by millions of people. Nest skills as free-text strings inside each document and you cannot answer "how many people know Kubernetes" without scanning every document. Nest them as references to a separate `skills` collection and you've reinvented a foreign key — except your database can no longer enforce or efficiently join it the way a relational join operator can.

**Worked example:** Suppose your platform has 5 million user documents, each listing an average of 8 skills drawn from a pool of 2,000 distinct names. Storing skill names as raw strings duplicated in every document means a rename of "JS" to "JavaScript" requires rewriting roughly 5,000,000 × (fraction of users with that skill). At a popular-skill frequency of 15%, that's 750,000 document rewrites — a background migration job, not a single `UPDATE skills SET name = ... WHERE id = ...` touching one row in a normalized `skills` table. That's the direct cost of denormalization: cheap reads, expensive corrections.

### Normalization vs Denormalization

Normalization means storing each fact once and referencing it everywhere it's needed, which is what a foreign key from `positions.company_id` to a `companies` table achieves. Denormalization means copying that fact directly into every place that uses it, which is what embedding `"company": "Acme Corp"` as a plain string inside every document achieves.

The trade is read speed versus update integrity:

| Dimension | Normalized (relational-style) | Denormalized (document-style) |
|---|---|---|
| Read cost for one aggregate | Multiple joins | Single lookup |
| Update cost when a shared fact changes | One row updated | Every copy must be found and updated |
| Risk of inconsistent copies | Low (single source of truth) | Real (copies can drift if an update misses one) |
| Cross-entity queries ("all users at company X") | Natural, indexed join | Requires a separate index or scan |
| Storage footprint | Smaller (facts stored once) | Larger (facts duplicated) |

Neither extreme is a serious production strategy. Most systems normalize the facts that change and get corrected (company names, prices, addresses) and denormalize the facts that are read far more often than they change (a display name cached alongside a foreign key, a computed total stored instead of recomputed on every read). Denormalization is a deliberate cache, and like any cache it needs an invalidation story — usually an asynchronous job or event stream that repairs stale copies.

### Schema-on-Read vs Schema-on-Write

A relational table enforces its schema at write time: every row must have the columns the table defines, in the types the table defines, or the write is rejected. This is **schema-on-write** — the database is the gatekeeper, and every row obeys the same contract.

A document store typically enforces nothing at write time; the schema is implicit, applied by whatever code reads the document later and expects certain fields to be present. This is **schema-on-read** — the contract lives in application code, not the storage engine, and it can differ read to read.

The practical consequence is how each model handles change. Adding a `middle_name` field to every user in a schema-on-write system with 50 million rows means an `ALTER TABLE` that, on some engines, locks or rewrites the table (modern Postgres handles nullable-column additions as a fast metadata-only change — the expensive case is a `NOT NULL` column with a default that needs backfilling). In a schema-on-read system, you simply start writing the new field on new documents; old documents lack it, and every reader must handle its absence with a default. You've traded an upfront migration for permanent defensive code.

**Worked example:** You are migrating a users table with 50 million rows to add a required, non-null `region` column with a computed default. Under schema-on-write with a naive `ALTER TABLE users ADD COLUMN region TEXT NOT NULL DEFAULT 'unknown'`, older Postgres versions rewrite all 50 million rows — at a conservative 20,000 rows/second for a rewrite, that's 2,500 seconds (about 42 minutes) of table-level lock contention. Under schema-on-read (a document store), the equivalent change is: deploy new code that writes `region` on every new document, and add a fallback `doc.region ?? 'unknown'` everywhere `region` is read. Zero migration downtime, but now every reader carries that fallback branch indefinitely, or until a background backfill job (which you still eventually need) finishes touching all 50 million old documents. Schema-on-read doesn't eliminate the migration — it defers and spreads the cost into your application layer.

### Data Locality and Access Patterns

Storage engines physically place bytes on disk or in memory, and that placement determines how many I/O operations a query costs. A document is usually stored as one contiguous blob, so reading the whole aggregate is one seek — this is **data locality**: everything you need for a typical read sits physically together. A normalized relational schema spreads the same information across several tables, so reading the equivalent aggregate means several seeks unless the query planner can satisfy them from a cache.

Locality is a genuine performance lever, but it's double-edged: the same contiguous layout that makes reading a whole document fast makes reading *part* of a large document wasteful. Store a 2 MB document but need one 200-byte field, and you pay to transfer the whole 2 MB. Relational storage lets you select exactly the columns you need. Locality is a bet that your read pattern matches your storage pattern — when it doesn't, you pay for bytes you didn't want.

### Model Convergence: JSON in Relational Databases

By the mid-2010s, the sharp line between "relational" and "document" databases had blurred substantially. PostgreSQL's `jsonb` column type, MySQL's `JSON` type, and SQL Server's native JSON support all let you store a schema-flexible document *inside* a column of an otherwise normalized table, and query into its fields with SQL operators. Meanwhile, document databases like MongoDB added multi-document ACID transactions and aggregation pipelines that look increasingly like relational joins.

This convergence means the honest modern framing isn't "relational versus document" as two separate universes — it's "for this column, do I want a rigid schema or a flexible one?" A common pattern: keep core, frequently-joined, frequently-validated fields (user ID, email, account status) as typed columns, and push a genuinely variable, rarely-joined payload (custom UI preferences, a webhook's raw request body) into a `jsonb` column. You get referential integrity and indexing where you need it, and schema flexibility where rigidity would only add migration overhead for no query-planning benefit.

```sql
CREATE TABLE users (
    id BIGINT PRIMARY KEY,
    email TEXT NOT NULL UNIQUE,
    status TEXT NOT NULL,
    preferences JSONB
);

-- Query into the flexible column with a normal index-backed predicate
SELECT id FROM users WHERE preferences->>'theme' = 'dark';
```

### Graph-Like Data Models

Some domains are dominated not by hierarchy (one-to-many trees, which documents handle well) but by dense, irregular, many-to-many relationships where the relationship itself carries meaning: social networks, recommendation graphs, fraud rings, dependency graphs, road networks. Modeling these as tables works, but every traversal of more than one hop needs another self-join, and the query gets uglier and slower with each additional hop. The **Graph Model** makes this explicit: data is nodes (entities) and edges (relationships), and the edges are first-class, queryable, and typed — you don't simulate a relationship with a foreign key, you declare it.

### Property Graphs and Cypher

The most common graph representation in practice is the **property graph**: nodes and edges that can each carry an arbitrary set of key-value properties, plus a label (node type or edge type). A node might be labeled `Person` with properties `{name: "Alice", age: 34}`; an edge might be labeled `WORKS_AT` connecting that node to a `Company` node, itself carrying a `since: 2019` property on the edge.

```mermaid
flowchart TD
    P1["Person Alice"] -->|"FRIEND_OF"| P2["Person Bob"]
    P2 -->|"WORKS_AT"| C1["Company Acme"]
    P3["Person Carol"] -->|"WORKS_AT"| C1
    P1 -->|"WORKS_AT"| C2["Company Globex"]
    P2 -->|"FRIEND_OF"| P3
```

Cypher, the query language popularized by Neo4j, describes graph queries as ASCII-art-like pattern matches rather than joins:

```cypher
MATCH (me:Person {name: "Alice"})-[:FRIEND_OF]->(friend)-[:WORKS_AT]->(company)
      <-[:WORKS_AT]-(colleague)
WHERE NOT (me)-[:FRIEND_OF]->(colleague) AND colleague <> me
RETURN colleague.name, company.name
```

Read that pattern aloud: "find Alice, follow a friendship edge, follow a works-at edge to a company, follow a works-at edge backward to a colleague, where Alice isn't already friends with that colleague." The equivalent in SQL requires the same table (`people`) joined to itself twice through a `friendships` join table and a `positions` join table — readable, but every additional hop in the relationship chain adds another self-join, and the query grows linearly uglier while the Cypher pattern grows only as long as the path you're describing.

### Triple Stores and SPARQL

A related but distinct graph representation is the **triple store**, which represents all facts as `(subject, predicate, object)` triples — the shape used by RDF (Resource Description Framework) and the semantic web. Instead of typed nodes and edges as schema objects, everything is a triple: `(Alice, worksAt, Acme)`, `(Alice, friendOf, Bob)`, `(Acme, locatedIn, Springfield)`. This uniform shape makes triple stores well suited to combining data from many independently-produced sources, because every fact, regardless of origin, fits the same three-column format.

SPARQL is the query language for triple stores, structurally similar to Cypher's pattern-matching style but expressed over triples directly:

```sparql
SELECT ?colleague ?company
WHERE {
  ?alice foaf:name "Alice" .
  ?alice :friendOf ?friend .
  ?friend :worksAt ?company .
  ?colleague :worksAt ?company .
  FILTER NOT EXISTS { ?alice :friendOf ?colleague }
}
```

Triple stores trade some of the property graph's convenience (a property graph lets you attach many properties directly to one node without decomposing them into individual triples) for maximum schema uniformity and easy federation across data sources that were never designed to work together.

### When Graphs Beat Relational

Reach for a graph model when the *relationships*, not just the entities, are what your queries are actually about, and especially when you don't know in advance how many hops a query will need to traverse. Concretely:

- Recommendation systems ("people who bought X also bought Y, who was also bought by...")
- Fraud detection (rings of accounts sharing devices, payment methods, or addresses across unknown depth)
- Permission and access-control systems (does this user, through any chain of group memberships, have access to this resource?)
- Knowledge graphs and semantic search (entities connected by typed, meaningful relationships)

Avoid a graph model when your queries are mostly aggregate lookups ("give me this user's full profile") or mostly tabular reporting ("total revenue by region by month") — those are exactly what documents and relational star schemas do better, cheaper, and with a much larger hiring pool of engineers who already know the tooling.

### Recursive Queries

The traversal problem graphs solve natively is not unsolvable in SQL — it's solved with recursive Common Table Expressions (CTEs) — but the query complexity and performance characteristics differ sharply.

```sql
WITH RECURSIVE org_chart AS (
    SELECT employee_id, manager_id, 1 AS depth
    FROM employees
    WHERE employee_id = 42          -- starting employee
    UNION ALL
    SELECT e.employee_id, e.manager_id, oc.depth + 1
    FROM employees e
    JOIN org_chart oc ON e.manager_id = oc.employee_id
)
SELECT * FROM org_chart;
```

**Worked example:** You need every employee who reports, at any depth, up to employee 42. The org chart has a branching factor of roughly 4 direct reports per manager and a maximum depth of 6 levels. A recursive CTE evaluates depth by depth: level 1 returns 1 row, level 2 up to 4, level 3 up to 16, level 4 up to 64, level 5 up to 256, level 6 up to 1,024 — a worst-case total of 1,365 rows, each level requiring a full join pass against the `employees` table. A graph database with an index on `manager_id` walks the same tree as pointer-chasing: no join re-execution per level, just edge traversal — which is why graph engines pull ahead sharply as branching factor or depth grows, while the recursive-CTE cost grows multiplicatively with both.

### Star and Snowflake Schemas for Analytics

Operational databases (OLTP: online transaction processing) optimize for many small reads and writes of individual records — one customer places one order. Analytical databases (OLAP: online analytical processing) optimize for the opposite: scanning millions of historical records to compute aggregates ("total revenue by product category by quarter"), and they're typically loaded in bulk from operational systems rather than written to directly by users.

The dominant schema shape for OLAP is the **star schema**: one large central *fact table*, where each row represents one business event (one sale, one page view, one shipment), surrounded by smaller *dimension tables* that describe the who/what/when/where of that event (a `date` dimension, a `product` dimension, a `store` dimension, a `customer` dimension). The fact table is mostly foreign keys plus numeric measures (quantity, revenue); the dimension tables carry the descriptive, rarely-changing attributes.

```mermaid
flowchart TD
    Fact["Fact table: sales"] --- Dim1["Dimension: date"]
    Fact --- Dim2["Dimension: product"]
    Fact --- Dim3["Dimension: store"]
    Fact --- Dim4["Dimension: customer"]
```

A **snowflake schema** is the same idea taken one normalization step further: dimension tables themselves get broken into sub-dimensions (a `product` dimension referencing a separate `product_category` table instead of embedding the category name). Snowflaking trades a bit of query simplicity (more joins) for less redundancy in the dimension data — usually not worth it, since dimension tables are small relative to the fact table and the storage saved is negligible next to the query complexity added.

| Aspect | Star schema | Snowflake schema |
|---|---|---|
| Dimension tables | Denormalized (flat) | Normalized (nested references) |
| Typical join count per query | Fewer | More |
| Storage redundancy in dimensions | Higher (small cost, dimensions are tiny vs. fact table) | Lower |
| Query readability | Simpler | More joins to reason about |
| Common choice in practice | Default | Used when a dimension itself is large and reused across many stars |

**Worked example:** A fact table logs 200 million sales rows over 3 years, each referencing `date_id`, `product_id`, `store_id`, and `customer_id`, plus `quantity` and `revenue`. A star-schema query for total revenue by product category by month joins the 200-million-row fact table to the ~2,000-row `product` dimension and the ~1,095-row `date` dimension — both dimensions fit comfortably in memory, so the join is effectively a fast in-memory lookup broadcast against a full fact-table scan. A snowflake version that normalizes `product_category` into its own table adds one more small in-memory join — total cost barely changes, because the fact-table scan dominates either way. The lesson: dimension-table design rarely matters for star-schema performance; fact-table scan cost is what you optimize, via partitioning, columnar storage, and compression.

### Declarative vs Imperative Query Languages

An **imperative** query language tells the system the exact steps to take: open this file, iterate these rows, check this condition, append matches to this list. A **declarative** query language — SQL, Cypher, SPARQL, and the relational algebra underneath all of them — instead states *what result* you want, and leaves the execution plan (which index to use, which join order, whether to parallelize) to the query optimizer.

This distinction matters operationally far more than it looks. A declarative query can be re-optimized by the database as data grows or as you add an index, with zero application code changes — the optimizer picks a different physical plan for the same logical request. An imperative traversal, hand-written against a specific storage layout, has to be rewritten by a human every time the access pattern or data volume changes enough to make the old approach slow.

```python
# Imperative: you specify exactly how to find the answer
results = []
for row in scan_table("orders"):
    if row["status"] == "shipped" and row["region"] == "EU":
        results.append(row)
```

```sql
-- Declarative: you specify what you want; the optimizer chooses how
SELECT * FROM orders WHERE status = 'shipped' AND region = 'EU';
```

The **MapReduce / DataFrame** family sits in an interesting middle ground. Classic MapReduce is deliberately more imperative than SQL — you write a `map` function and a `reduce` function as actual code, giving you the flexibility to run arbitrary logic (a custom similarity score, a machine-learning feature extractor) that a fixed SQL grammar can't express — but you still hand that logic to a framework that handles the distribution, retries, and scheduling, so it's not fully imperative either. Modern DataFrame APIs (Spark, Pandas-on-Spark, Polars) split the difference further: you write a chain of declarative-feeling operations (`.filter(...).groupBy(...).agg(...)`) that compiles down to an optimized execution plan, giving you SQL's optimizability with a general-purpose programming language's expressiveness for the steps SQL can't naturally express.

```mermaid
flowchart TD
    Start["What is the dominant access pattern"] --> Q1{"Read as one self-contained aggregate"}
    Q1 -->|"Yes"| Doc["Document model"]
    Q1 -->|"No"| Q2{"Queries traverse many relationship hops of unknown depth"}
    Q2 -->|"Yes"| Graph["Graph model"]
    Q2 -->|"No"| Q3{"Bulk aggregation over millions of historical rows"}
    Q3 -->|"Yes"| Star["Star schema OLAP"]
    Q3 -->|"No"| Rel["Relational OLTP model"]
```

### Putting It Together: Choosing a Model

None of these models is a permanent commitment to purity. Production systems routinely run all three side by side: a relational core for anything needing strong invariants and ad-hoc reporting, a document layer for aggregate-shaped, high-read entities (profiles, catalogs) where the impedance mismatch would otherwise cost real engineering time, and a graph layer bolted on specifically for the handful of features — recommendations, permissions, fraud — where relationship traversal is the entire point. The skill this lesson builds is not "pick the right database forever," it's "look at your actual access pattern, name which shape it matches, and let that decide the model for *that* data, one bounded context at a time."

---

## Key Terms

| Term | What people say | What it actually means |
|------|----------------|----------------------|
| **Relational Model** | Tables and SQL | Data organized into relations (tables) of unordered tuples (rows), connected by foreign keys; the dominant OLTP model since the 1980s. |
| **Document Model** | JSON in a DB | A schema-flexible model where each record is a self-contained tree (JSON/BSON); good for one-to-many and aggregations, weak on joins. |
| **Graph Model** | Vertices and edges | A model where data is nodes and relationships are first-class edges; ideal when the query *is* the relationship. |
| **Impedance Mismatch** | ORM pain | The friction between the relational model (sets, joins) and the in-memory object model (graphs, references) — the reason ORMs exist. |
| **MapReduce / DataFrame** | Batch on docs | A programming model (and its modern descendants like Spark DataFrames) for bulk reads and aggregations over a collection of records. |

---

## Exercises

**Easy:** Express a LinkedIn-style résumé (positions, education, contacts) as (a) a relational schema, (b) a JSON document, and (c) a graph with 3 query types per model. Note which is shortest.

**Medium:** Pick one access pattern from the LinkedIn example (e.g. 'friends of friends who worked at the same company as me'). Implement it in SQL and in Cypher. Compare query length and clarity.

**Hard:** For a multi-tenant SaaS app, decide when document, relational, and graph models should be used *together* in the same product. Sketch the data flow between them.

---

## Further Reading

- [Designing Data-Intensive Applications (2nd ed.) — Martin Kleppmann, O'Reilly 2020](https://dataintensive.net/) — the source of this chapter. Read the entire book; it is the single best foundation for any data-systems work.
- The companion lessons in this phase cover the same ground from a systems-design perspective; work through them in order (Ch 1 → Ch 14) for the most coherent build-up.
- Phase 4 lessons (Databases & Storage) and Phase 6 (Scalability) put this theory into production-tooling context.
