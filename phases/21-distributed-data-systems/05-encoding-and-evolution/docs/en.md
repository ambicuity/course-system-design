# Encoding and Evolution

> Data outlives code. Every format you choose is a promise to future engineers.

**Type:** Learn
**Prerequisites:** Storage and Retrieval
**Time:** ~50 min

---

## Source

This lesson is an original explanation of the ideas covered in **Chapter 5** of *[Designing Data-Intensive Applications](https://dataintensive.net/) (2nd ed.)* by Martin Kleppmann (O'Reilly, 2020). No text from the book is reproduced here — the prose, examples, and diagrams below are an independent teaching adaptation written for this course. For the definitive, in-depth treatment, read the chapter itself.

---

## The Problem

You are about to ship v2 of a service that three other teams depend on. Somewhere in production there are still pods running v1, a message queue holding events written by v1, and a database full of rows that predate both versions. The moment you add a field, rename one, or tighten a type, you have created at least four possible pairings of "who wrote this data" and "who is about to read it." Get even one of those pairings wrong and you get a 500 error at 2 a.m., a silently dropped field that corrupts a downstream report, or — worse — a deserializer that throws on a payload nobody thought was possible, taking down a consumer that has nothing to do with the change you made.

The instinct to reach for whatever serialization your language ships with — pickle it, `Serializable` it, `JSON.stringify` it — feels free in the moment and expensive forever after. It works fine in a demo where one process writes and the same process reads a millisecond later. It falls apart the instant a byte you wrote today has to be read by code you haven't deployed yet, or code from eighteen months ago that nobody has touched since. Encoding is not a formatting detail bolted on at the end; it is a contract between every past and future version of every process that will ever touch that data, and contracts need rules for how they can change.

This lesson gives you those rules: how to pick an encoding that won't paint you into a corner, how to change a schema without breaking the systems on either side of it, and how the three dataflow paths — through a database, through a service call, through a message broker — each impose a different, non-negotiable compatibility requirement on you.

---

## The Concept

### Why your language's built-in serializer is a liability

Every mainstream language ships a way to turn an in-memory object graph into bytes and back: Java's `Serializable`, Python's `pickle`, Ruby's `Marshal`, .NET's `BinaryFormatter`. They require zero ceremony — no schema file, no code generation, just annotate a class and call a function. That convenience is exactly what makes them dangerous, for three reasons.

First, they are almost always tied to one language, so the moment your architecture grows a second language — and it will — you have to introduce a real encoding anyway, paying the integration cost twice. Second, they typically embed enough information to reconstruct arbitrary classes on the receiving end, so a crafted payload can instantiate objects and run constructors nobody intended to run — a large share of the highest-severity vulnerabilities disclosed against enterprise Java and .NET applications have been deserialization gadget chains reachable this way. A decoder that can be tricked into executing code has no business sitting at a network boundary. Third, built-in serializers version by accident, not design — they snapshot whatever the class layout happens to be on the writing side, and if the reading side has drifted, behavior ranges from silently wrong values to a hard crash, with no documented resolution rule for either.

None of this means "never serialize a native object" — it means don't let an accident of language tooling become your wire format. Choose an encoding deliberately, one designed to survive the class definition changing out from under it.

### Text-based formats and where they run out of road

JSON, XML, and CSV are the formats most engineers reach for first, and for good reason: they're human-readable, every language has a library for them, and they need no compilation step. But each has sharp edges that only show up at scale.

JSON has no native distinction between integers and floating-point numbers, and its numeric precision is bounded by what a JavaScript `Number` can represent exactly — 2^53. A 64-bit account ID serialized as a bare JSON number silently loses precision under a strict reader; that's why large IDs get shipped as JSON strings in mature APIs. JSON also has no first-class encoding for binary data — you base64-encode raw bytes into a string, inflating the payload by roughly a third. And critically, plain JSON carries no schema: nothing states what fields must exist, what type they should be, or what an unknown field means. Extensions like JSON Schema retrofit that, but they're opt-in and rarely enforced consistently.

XML solves some of this — it has an actual schema language (XSD) and a mature validation ecosystem — but pays for it with verbosity: tags for every field, attributes versus elements as two competing ways to represent the same fact, and a document model that's expensive to parse compared to line-oriented formats.

CSV looks simple until a value contains a comma, a newline, or the escape character itself. Tools disagree on escaping rules, there's no standard way to encode a value's type, and column meaning is positional — insert a column in the middle and every downstream consumer silently misreads every column after it. CSV has no mechanism at all for a schema; a header row, if present, is just more text.

All three text formats share one more cost that matters at scale: field names repeat in every record. A hundred million JSON records each carrying the string `"transaction_amount"` is a lot of redundant bytes moving across the network, compared to a format that says "field 4" once, in a schema everyone already has.

### Binary encodings: trading readability for size, speed, and structure

Binary formats fix the redundancy and ambiguity problem by moving field names and types out of every individual message and into a schema both sides already agree on. You lose the ability to eyeball a payload in a terminal; you gain a wire format that's a fraction of the size and needs no parser guesswork about what a bare number means.

**MessagePack** is the least disruptive step: essentially "JSON's data model, encoded as binary" — the same maps, arrays, strings, and numbers, packed tightly with type tags instead of ASCII punctuation. There's no schema and no code generation, so you get a smaller, faster payload with almost no workflow change, but you keep JSON's core weakness: nothing enforces what fields exist or what type they hold.

**Thrift**, originally built at Facebook, and **Protocol Buffers** (Protobuf), originally built at Google, take the opposite approach: write an interface definition file describing your data structure, run a compiler against it, and get generated classes in your target language. The wire format doesn't repeat field names at all — every field is assigned a small integer **tag**, and the encoded bytes are just a sequence of tag-type-value triples. A consumer's generated code knows tag 3 means `email` because the same `.thrift` or `.proto` file was compiled on both sides.

**Avro**, built at Apache for Hadoop-scale data pipelines, takes a third approach: there are no field tags in the wire format at all. A record is encoded as values packed tightly in the exact order the schema declares, with no type tags and no field identifiers in the bytes — you cannot decode an Avro record without its schema in hand. That schema is written in JSON and is normally stored once, alongside the data (a file header, a schema registry, or negotiated once per RPC connection) rather than repeated per record, which is what makes Avro exceptionally compact for large batch datasets: the schema overhead is paid once, not per row.

| Format | Human-readable | Needs schema to decode | Schema enforced at write | Typical size vs. JSON | Code generation |
|---|---|---|---|---|---|
| JSON | Yes | No | No (unless JSON Schema is bolted on) | baseline | No |
| XML | Yes | Optional (XSD) | Optional | larger | No |
| CSV | Yes | No | No | smaller, but ambiguous | No |
| MessagePack | No | No | No | smaller | No |
| Thrift | No | Yes (compiled) | Yes | much smaller | Yes |
| Protocol Buffers | No | Yes (compiled) | Yes | much smaller | Yes |
| Avro | No | Yes (schema must accompany data) | Yes | smallest for bulk data | No — schema is data, not compiled types |

**Worked example:** take a single event, `{"user_id": 48213, "event_type": "checkout_completed", "amount_cents": 129900, "currency": "USD"}`. As JSON that's roughly 95 bytes counting every quote, colon, and brace. Encode the same four values with Protobuf using pre-agreed field tags 1 through 4 — each field costs a one-byte tag-and-type header plus the value, and the two string fields also carry a one-byte length prefix, since Protobuf still stores string bytes verbatim rather than compressing them — and it lands around 33 bytes: 4 for `user_id`, 20 for `event_type` (the 18-character string plus tag and length), 4 for `amount_cents`, and 5 for `currency`. That's roughly a third of the JSON size, not an order of magnitude smaller, because the savings come from dropping field names and packing the integers tightly, not from shrinking the two strings — there's still zero ambiguity, though, about whether `amount_cents` is a string or a number. Multiply that gap by a hundred million events a day and it's still the difference between a comfortable network budget and paying for cross-AZ bandwidth you didn't need to burn. That's why high-throughput internal services default to binary, schema-driven encoding and reserve JSON for externally facing APIs where readability outweighs the byte cost.

### Schemas and code generation as a forcing function

The reason Thrift and Protobuf feel heavier to adopt than JSON is also their biggest advantage: the schema is a single, checked-in file that is the source of truth for your data's shape, and the compiler generates strongly typed accessor code from it in every target language. A field renamed in the schema fails to compile everywhere it's referenced, instead of failing silently at runtime wherever a mismatch first hits. That schema file also doubles as documentation the compiler enforces — it cannot drift from reality the way a hand-maintained doc can, because if it did, nothing would build.

### Schema evolution: the rules that keep old and new code talking

This matters day to day, because schemas do not stay fixed — services grow new fields, deprecate old ones, and deploy gradually across a fleet never running exactly one version at any moment. Two properties determine whether a change is safe:

**Backward Compatibility** means new code can read data that was written by old code. You need this whenever data has been sitting in storage or in a queue for a while and a newly deployed reader has to make sense of it — the classic case is a database column added last year that today's application code has never heard of but must not choke on.

**Forward Compatibility** means old code can read data that was written by new code. You need this during any rolling deployment: for the minutes (or hours) that new producers and old consumers are both live, the old consumer will receive messages shaped by the new schema, and it must not fall over.

Both directions matter simultaneously because a rolling deploy is, by definition, a period where old and new code run against the same data at once. Miss either direction and somebody's request fails during the rollout window — exactly the moment nobody wants a fresh page.

**Field tags in Thrift and Protobuf make this tractable.** Because every field is identified by a small integer tag rather than by its position in the byte stream, you can add a new field with a new tag number, and old code — which has never heard of that tag — simply skips the unrecognized bytes and moves on. That's forward compatibility for free, provided the field is *optional* with a sensible fallback for when it's missing. The one rule you must never break: never reuse a tag once assigned to a different field, even after deletion — old data encoded under the old meaning is still out there, and reuse means new code misreads it. Retire a tag permanently; don't recycle it.

Removing a field is the mirror image: safe as long as it was optional (never `required`) and its tag is never reassigned. A field ever marked required cannot be removed without breaking readers that expect it — why mature schema languages push toward optional-by-default and treat `required` as a fossil best avoided.

**Avro takes a fundamentally different resolution strategy**, because its wire format carries no tags at all — a reader cannot make sense of Avro bytes without a schema in hand, but that schema doesn't have to be the *same* one the writer used. Avro defines an explicit reconciliation step between the **writer schema** (whatever the data was encoded with) and the **reader schema** (whatever the code doing the reading currently expects). The two are matched by field *name*, not position or tag number: a field in the reader schema but missing from the writer schema is filled in with a declared **default value**; a field in the writer's data but absent from the reader schema is ignored. This lets you add a new field and stay compatible in both directions in one move, on the sole condition that the field declares a default — no default means no safe value to substitute for older records, and reconciliation fails for exactly the data you needed to stay compatible with.

To make the resolution step concrete:

```json
// writer schema (what the producer used last month)
{"type": "record", "name": "Order", "fields": [
  {"name": "orderId", "type": "string"},
  {"name": "amountCents", "type": "long"}
]}

// reader schema (what today's consumer code expects)
{"type": "record", "name": "Order", "fields": [
  {"name": "orderId", "type": "string"},
  {"name": "amountCents", "type": "long"},
  {"name": "currency", "type": "string", "default": "USD"}
]}
```

The consumer resolves the mismatch by matching `orderId` and `amountCents` by name, then filling `currency` with `"USD"` because the writer never produced it. No exception, no null-pointer surprise — a well-defined default fills the gap.

A short flowchart of that reconciliation, since it's the mental model worth keeping:

```mermaid
flowchart TD
    A["Writer schema stored with the data"] --> C["Schema resolution"]
    B["Reader schema the app compiled against"] --> C
    C --> D{"Field name in both?"}
    D -->|"Yes"| E["Use the encoded value"]
    D -->|"Only in reader schema"| F["Fill in the declared default"]
    D -->|"Only in writer schema"| G["Ignore the extra field"]
```

**Worked example:** suppose your team adds a field, `shippingRegion`, to an Avro-backed `Order` schema and — against the advice above — marks it required with no default, reasoning "every new order will obviously have one." You deploy the producer fleet across 40 pods with a rolling strategy that replaces roughly 8 pods per minute, so the rollout takes 5 minutes end to end. For those 5 minutes both old- and new-schema producers write to the same Kafka topic, while a consumer fleet still on last week's reader schema reads from it. Records from the new producers decode fine — the reader schema doesn't know `shippingRegion` exists, so it ignores the extra field; that direction is safe. But flip the rollout order — upgrade the consumer first to *require* a field the producers haven't started sending — and resolution fails for every record the old producers write during that window. At 200 orders/second and a 5-minute rollout, that's up to 60,000 events hitting a decode error. The fix: never ship a required field with no default; add new fields as optional with a default, and only tighten the constraint later, once every writer has caught up.

| Change | Backward compatible (new code reads old data)? | Forward compatible (old code reads new data)? |
|---|---|---|
| Add optional field with a default | Yes | Yes |
| Add required field, no default | No | Yes, but breaks the *other* direction the moment it's read by old code expecting it |
| Remove optional field | Yes | Yes, if reader tolerates absence |
| Remove required field | No | No |
| Reuse a retired tag/field name for a new meaning | No | No |
| Rename a field (same tag/position) | Depends on matching rule (name vs. tag) | Depends on matching rule (name vs. tag) |

### Schema-on-write versus schema-on-read

Relational databases and Protobuf/Thrift enforce **Schema-on-Write**: the writer must conform to a declared structure before the data is accepted, catching malformed data early but requiring every writer to agree on the schema up front. Document databases and Avro's reader-side resolution instead lean toward **Schema-on-Read**: whatever was written is accepted as-is, and the reader interprets the bytes at consumption time. This is more forgiving of writers evolving independently, but it pushes the cost of interpreting missing or ambiguous fields onto every reader, forever. Neither is strictly better — **Schema-on-Write** suits systems where a small number of writers can coordinate a migration; **Schema-on-Read** suits systems with many independent producers you don't fully control.

### Dataflow through databases: data outlives code

A database is, among other things, a message sent from your code today to your code six months from now — except "your code" by then might be a different engineer, a different service version, or a rollback to last Tuesday's build. Rows written under last year's schema are still sitting in the table when this year's application starts up, so you need backward compatibility just to read your own historical data. Less obviously, you also need forward compatibility: roll the release back after deploying a new schema, and the older code now has to cope with rows the newer code already wrote. You're not just supporting the past — you're supporting a hypothetical near-future rollback of yourself.

Migrations that add a nullable column with a sensible default are safe in both directions for the same reason Avro resolution is safe: old code ignores the column it's never heard of, new code fills gaps with the default. Migrations that rewrite an existing column's meaning in place, or make a previously optional column mandatory, break one direction or the other and need a multi-step migration — add the column, backfill it, dual-write for a transition period, then drop the old column only once every reader has moved on.

### Dataflow through services: REST, RPC, and gRPC

When processes talk to each other directly rather than through shared storage, you're choosing between **REST** — resource-oriented HTTP calls, typically JSON over well-known verbs (GET, POST, PUT, DELETE), self-describing enough that a human with `curl` can poke at it — and **RPC**, a style that tries to make a network call look like calling a local function, historically hiding the fact that the network can fail in ways a local call never does: a request can time out having actually succeeded on the far side, and blindly retrying a non-idempotent call can double-charge a customer or double-ship an order.

**gRPC** is the modern answer to old RPC's problems: built directly on Protobuf, so every request and response is schema-defined and evolves under the same field-tag rules covered above, with first-class streaming (client, server, and bidirectional) over multiplexed HTTP/2, plus generated stubs in every major language. Because the evolution rules are identical to plain Protobuf, a gRPC API stays compatible under the same discipline: new optional fields with sane defaults, retired tags never reused, nothing switched from optional to required after the fact.

REST APIs evolve by convention instead, since no compiler enforces a schema on either side: additive JSON fields that old clients simply ignore, a version marker in the URL or a media-type header for unavoidable breaking changes, and any field removal or type change treated as a breaking change requiring a new version. The trade-off is real: REST's looseness makes the API easy to explore with `curl`, at the cost of no compile-time guarantee that client and server agree on shape; gRPC's generated stubs give you that guarantee, at the cost of needing the `.proto` toolchain on both sides.

| Dimension | REST (JSON over HTTP) | RPC / gRPC (schema-driven) |
|---|---|---|
| Human explorable | Yes — curl, browser, Postman | No — needs generated client |
| Schema enforced | By convention only | By the compiler, both sides |
| Streaming | Awkward (long polling, SSE) | Native (client/server/bidi streams) |
| Evolvability mechanism | URL versioning, additive fields | Field tags, optional fields, defaults |
| Failure modes to design for | Standard HTTP semantics, idempotency by convention | Must explicitly handle partial failure, timeouts, retries |

### Dataflow through asynchronous message passing

The third path avoids direct request/response entirely: a producer publishes a message to a **message broker** — Kafka, RabbitMQ, Amazon SQS — and consumers read it whenever they're ready, with the broker durably holding messages in between. This decouples producer and consumer in time and topology, but a message written today might not be read for hours or days, so backward compatibility is often stricter here than anywhere else: a consumer restarting after an outage may decode messages spanning weeks of schema changes in one catch-up run.

**Distributed actor frameworks** — Akka on the JVM, Microsoft Orleans on .NET, Erlang/OTP's process model — push the idea further by making "send a message to an actor" the *only* way objects interact, whether that actor is in the same process or on a different machine. That uniformity aids reasoning about concurrency, but it means actor messages face exactly the same encoding and evolution rules as any network payload the moment two actors end up on different hosts during a rolling deploy — in a cluster large enough to matter, most of the time.

One diagram ties the three dataflow paths together — each imposes the same underlying question, "who might be on the other end, and when":

```mermaid
flowchart LR
    W["Writer: today's code"] --> DB["Database table"]
    W --> SVC["Service call REST or gRPC"]
    W --> MQ["Message broker topic"]
    DB --> R1["Reader: code from any past or future deploy"]
    SVC --> R2["Reader: whichever version answers the call right now"]
    MQ --> R3["Reader: consumer that may lag by hours or weeks"]
```

And the rolling-deploy scenario from the worked example above, as a sequence over the 5-minute window:

```mermaid
sequenceDiagram
    participant OldProducer as "Old producer v1"
    participant NewProducer as "New producer v2"
    participant Broker as "Kafka topic"
    participant OldConsumer as "Consumer still on v1 reader schema"
    OldProducer->>Broker: "Order without shippingRegion"
    NewProducer->>Broker: "Order with shippingRegion required"
    Broker->>OldConsumer: "Deliver both shapes during rollout"
    OldConsumer-->>OldConsumer: "Unknown field ignored, decodes fine"
    Note over OldConsumer: "Safe direction: new data, old reader"
```

### Choosing among the formats in practice

Put the trade-offs into one decision: plain JSON at a public, human-facing API boundary where explorability outweighs size; Protobuf or Thrift with gRPC for internal service-to-service calls where you control both ends and want compile-time safety; Avro for large volumes written to storage or a log, where the schema lives once, separately from the data, and consumers will read it far into the future under schemas that don't exist yet. In every case, the format matters less than the evolution discipline you commit to on day one — additive changes, defaults on everything new, retired tags never reused — because that discipline, not the wire format, is what keeps a rolling deploy from becoming an incident.

---

## Key Terms

| Term | What people say | What it actually means |
|------|----------------|----------------------|
| **Schema-on-Read** | Flexible input | The interpreter infers the schema at read time (document stores, Avro with reader schema); allows divergent writers but shifts work to readers. |
| **Schema-on-Write** | Strict input | The writer must conform to a declared schema (relational tables, Protobuf); rejects bad data early, costs write-time overhead. |
| **Forward Compatibility** | New code reads old data | A new decoder can read records produced by an old encoder — required for rolling upgrades. |
| **Backward Compatibility** | Old code reads new data | An old decoder can read records produced by a new encoder — required when older clients still exist. |
| **Avro / Protobuf / Thrift** | Schema-driven serialization | Binary formats that carry a schema (Avro) or generate code from one (Protobuf, Thrift); vastly smaller and faster than JSON. |

---

## Exercises

**Easy:** Add a new optional field to a JSON API response. Is the change forward-compatible? Backward-compatible? What if you remove a field instead?

**Medium:** Design a Kafka message schema for an 'Order' event. Show the Protobuf and Avro versions. State the rules for adding a new field and for deprecating one.

**Hard:** Specify a rolling deploy of a service that adds a *required* field to its Avro schema, with 5 minutes of mixed-version traffic. What happens? How do you make it safe?

---

## Further Reading

- [Designing Data-Intensive Applications (2nd ed.) — Martin Kleppmann, O'Reilly 2020](https://dataintensive.net/) — the source of this chapter. Read the entire book; it is the single best foundation for any data-systems work.
- The companion lessons in this phase cover the same ground from a systems-design perspective; work through them in order (Ch 1 → Ch 14) for the most coherent build-up.
- Phase 4 lessons (Databases & Storage) and Phase 6 (Scalability) put this theory into production-tooling context.
