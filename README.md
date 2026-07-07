# MongoDB Interview Questions & Answers (Basic → Advanced)

A complete, well-explained collection of **111 MongoDB interview questions** — from fundamentals to advanced production-level concepts. Useful for interview preparation, revision, and teaching.

## Table of Contents

- [Basic Level](#basic-level) (Q1–16)
- [Intermediate Level](#intermediate-level) (Q17–34)
- [Advanced Level](#advanced-level) (Q35–52)
- [Aggregation Framework](#aggregation-framework) (Q53–61)
- [Indexing & Performance](#indexing--performance) (Q62–70)
- [Replication & High Availability](#replication--high-availability) (Q71–76)
- [Sharding & Scalability](#sharding--scalability) (Q77–81)
- [Transactions & Data Integrity](#transactions--data-integrity) (Q82–86)
- [Security](#security) (Q87–91)
- [Administration & Real-World Scenarios](#administration--real-world-scenarios) (Q92–100)
- [Data Modeling Patterns](#data-modeling-patterns) (Q101–106)
- [Drivers, Tools & Ecosystem](#drivers-tools--ecosystem) (Q107–111)
- [Quick Reference Cheat Sheet](#quick-reference-cheat-sheet)

---

## Basic Level

### 1. What is MongoDB?

MongoDB is an open-source, document-oriented **NoSQL database** that stores data in flexible, JSON-like documents called **BSON (Binary JSON)**. Unlike relational databases, it doesn't require a fixed schema, which makes it ideal for applications with evolving or unstructured data.

**Key characteristics:**
- Document-based (not table/row based)
- Schema-less / flexible schema
- Horizontally scalable via sharding
- High availability via replica sets
- Rich query language and aggregation framework

### 2. What is the difference between SQL and MongoDB (NoSQL)?

| SQL (RDBMS) | MongoDB (NoSQL) |
|---|---|
| Table | Collection |
| Row / Record | Document |
| Column | Field |
| Primary Key | `_id` field |
| Joins (foreign keys) | Embedded documents / `$lookup` |
| Fixed schema | Dynamic/flexible schema |
| Vertically scalable | Horizontally scalable (sharding) |
| Uses SQL | Uses JSON-like query syntax (MQL) |

**Explanation:** Relational databases enforce structure and relationships strictly (normalization, foreign keys), while MongoDB favors flexibility and denormalization — related data is often embedded within a single document to avoid joins and improve read performance.

### 3. What is a Document in MongoDB?

A document is the basic unit of data in MongoDB, represented as a **BSON object** (binary form of JSON). It's similar to a row in SQL but can have nested structures, arrays, and varying fields between documents in the same collection.

```json
{
  "_id": "64f1a2b3c4d5e6f7a8b9c0d1",
  "name": "Alice",
  "age": 28,
  "skills": ["MongoDB", "Node.js"],
  "address": {
    "city": "Bangalore",
    "zip": "560001"
  }
}
```

### 4. What is a Collection?

A collection is a group of MongoDB documents, equivalent to a table in RDBMS. Collections don't enforce a schema, so documents within the same collection can have different fields and structures.

### 5. What is `_id` in MongoDB?

`_id` is a special, mandatory field that acts as the **primary key** for every document. If not explicitly provided, MongoDB auto-generates a unique `ObjectId` for it.

**ObjectId structure (12 bytes):**
- 4 bytes — timestamp (seconds since epoch)
- 5 bytes — random value (unique per machine/process)
- 3 bytes — incrementing counter

This structure makes ObjectIds roughly sortable by creation time and unique across distributed systems without coordination.

### 6. What are the data types supported by MongoDB (BSON)?

BSON supports more data types than JSON, including:
- String, Integer (32-bit/64-bit), Double, Boolean
- Date, Timestamp
- ObjectId
- Array, Embedded Document (Object)
- Null
- Binary Data
- Decimal128 (for high-precision financial calculations)
- Regular Expression

### 7. How do you perform basic CRUD operations in MongoDB?

```javascript
// CREATE
db.users.insertOne({ name: "Bob", age: 30 });
db.users.insertMany([{ name: "Carol" }, { name: "Dave" }]);

// READ
db.users.find({ age: { $gt: 25 } });
db.users.findOne({ name: "Bob" });

// UPDATE
db.users.updateOne({ name: "Bob" }, { $set: { age: 31 } });
db.users.updateMany({ age: { $lt: 30 } }, { $inc: { age: 1 } });

// DELETE
db.users.deleteOne({ name: "Bob" });
db.users.deleteMany({ age: { $lt: 18 } });
```

**Explanation:** `insertOne`/`insertMany` add documents, `find`/`findOne` query them, `updateOne`/`updateMany` modify matching documents using update operators (`$set`, `$inc`, etc.), and `deleteOne`/`deleteMany` remove documents matching a filter.

### 8. What is the difference between `find()` and `findOne()`?

- `find()` returns a **cursor** to all matching documents (can be iterated, supports `.limit()`, `.sort()`, `.skip()`).
- `findOne()` returns only the **first matching document** as an object (or `null` if none found).

### 9. What is the purpose of the `$` operators in MongoDB?

MongoDB uses special operators prefixed with `$` for queries, updates, and aggregation:
- **Query operators:** `$eq`, `$ne`, `$gt`, `$gte`, `$lt`, `$lte`, `$in`, `$nin`, `$and`, `$or`, `$not`, `$exists`, `$regex`
- **Update operators:** `$set`, `$unset`, `$inc`, `$push`, `$pull`, `$addToSet`, `$rename`
- **Aggregation operators:** `$match`, `$group`, `$project`, `$sort`, `$sum`, etc.

```javascript
db.products.find({ price: { $gte: 100, $lte: 500 } });
db.products.find({ category: { $in: ["electronics", "books"] } });
```

### 10. What is the difference between embedded documents and references (linking)?

**Embedding** (denormalization) — store related data inside the same document:
```json
{ "name": "Order1", "items": [{ "product": "Book", "qty": 2 }] }
```
- Pros: Single query fetches all data, atomic updates, better read performance.
- Cons: Document size grows (16MB limit), data duplication.

**Referencing** (normalization) — store an ObjectId reference to another collection:
```json
{ "name": "Order1", "userId": ObjectId("...") }
```
- Pros: Avoids duplication, smaller documents.
- Cons: Requires `$lookup` (join) or multiple queries.

**Rule of thumb:** Embed when data is accessed together and doesn't grow unbounded (1:few relationships). Reference when data is large, shared across documents, or grows unbounded (1:many or many:many relationships).

### 11. What is the maximum document size in MongoDB?

**16 MB** per document. This limit ensures documents don't hog RAM or excessive network bandwidth. For larger data (e.g., files, videos), MongoDB provides **GridFS**, which splits files into chunks (default 255KB) stored across multiple documents.

### 12. What is a Namespace in MongoDB?

The combination of the database name and collection name (e.g., `mydb.users`) is called a namespace. It uniquely identifies a collection within a MongoDB deployment.

### 13. What is `mongosh`?

`mongosh` (MongoDB Shell) is the modern, official interactive JavaScript command-line interface for connecting to and administering MongoDB deployments. It replaces the legacy `mongo` shell (deprecated) and adds features like syntax highlighting, better error messages, and improved auto-completion.

```bash
mongosh "mongodb://localhost:27017/mydb"
```

### 14. What is the difference between MongoDB Community, Enterprise, and Atlas editions?

- **Community Edition** — free, open-source, self-hosted; includes core database features.
- **Enterprise Edition** — commercial, self-hosted; adds features like LDAP/Kerberos auth, encryption at rest, auditing, and in-memory storage engine.
- **MongoDB Atlas** — fully managed **Database-as-a-Service (DBaaS)** offering, hosted on AWS/Azure/GCP, handling provisioning, scaling, backups, patching, and monitoring automatically. Available with a free tier for learning/small projects.

### 15. What is a Cursor in MongoDB?

A cursor is a pointer to the result set of a query, returned by `find()`. Instead of loading all matching documents into memory at once, MongoDB returns results in batches as the cursor is iterated, which is memory-efficient for large result sets.

```javascript
const cursor = db.users.find({ age: { $gt: 20 } });
while (cursor.hasNext()) {
  printjson(cursor.next());
}
```

Cursors support chaining methods like `.sort()`, `.limit()`, `.skip()`, and `.batchSize()`, and by default they time out after 10 minutes of inactivity unless configured otherwise.

### 16. What are Projections in MongoDB queries?

A projection specifies which fields to include or exclude in the returned documents, reducing network payload and memory usage by not returning unnecessary data.

```javascript
// Include only name and email (and _id, included by default)
db.users.find({}, { name: 1, email: 1 });

// Exclude password field, return everything else
db.users.find({}, { password: 0 });
```

**Note:** You cannot mix inclusion and exclusion in the same projection (except for `_id`, which can always be explicitly excluded).

---

## Intermediate Level

### 17. What is an Index in MongoDB, and why is it needed?

An index is a special data structure (typically a **B-Tree**) that stores a small portion of the collection's data in an easy-to-traverse form, allowing MongoDB to quickly locate documents without scanning every document (a "collection scan").

```javascript
db.users.createIndex({ email: 1 }); // ascending index
```

**Without an index:** MongoDB performs a `COLLSCAN` — O(n) — checking every document.
**With an index:** MongoDB performs an `IXSCAN` — O(log n) — using the B-Tree structure.

Trade-off: Indexes speed up reads but slow down writes (every insert/update/delete must also update the index) and consume additional disk/RAM.

### 18. What types of indexes does MongoDB support?

- **Single Field Index** — index on one field.
- **Compound Index** — index on multiple fields (order matters, follows "prefix" rule).
- **Multikey Index** — automatically created when indexing an array field; indexes each array element.
- **Text Index** — supports text search on string content.
- **Geospatial Index (2dsphere/2d)** — for location-based queries.
- **Hashed Index** — hashes the field value; used for sharding with hashed shard keys.
- **Wildcard Index** — indexes all fields or a subset matching a pattern, useful for dynamic/unpredictable schemas.
- **Unique Index** — ensures no duplicate values for the indexed field(s).
- **TTL (Time-To-Live) Index** — automatically deletes documents after a specified time.
- **Partial Index** — indexes only documents that meet a filter condition (saves space).
- **Sparse Index** — excludes documents that don't have the indexed field.

```javascript
db.orders.createIndex({ createdAt: 1 }, { expireAfterSeconds: 3600 }); // TTL index
db.products.createIndex({ name: "text", description: "text" }); // text index
db.locations.createIndex({ geo: "2dsphere" }); // geospatial index
```

### 19. What is a Compound Index, and how does field order matter?

A compound index is built on multiple fields. The **order of fields matters** because MongoDB can only use the index efficiently if the query follows the same left-to-right prefix.

```javascript
db.users.createIndex({ lastName: 1, firstName: 1, age: 1 });
```

This index efficiently supports queries on:
- `{ lastName }`
- `{ lastName, firstName }`
- `{ lastName, firstName, age }`

But **not** efficiently on `{ firstName }` alone or `{ age }` alone, because those don't follow the leading prefix (`lastName`) of the index.

### 20. What is the ESR (Equality, Sort, Range) Rule for compound indexes?

When designing a compound index, order fields as:
1. **Equality** fields first (`$eq` matches)
2. **Sort** fields next
3. **Range** fields last (`$gt`, `$lt`, `$in`)

This ordering lets MongoDB narrow down results with equality matches first, then use the index for sorting (avoiding an in-memory sort), and finally filter the range.

### 21. What is the aggregation framework?

The aggregation framework processes data records and returns computed results by passing documents through a **pipeline** of stages, similar to Unix pipes. Each stage transforms the documents as they pass through.

```javascript
db.orders.aggregate([
  { $match: { status: "completed" } },
  { $group: { _id: "$customerId", total: { $sum: "$amount" } } },
  { $sort: { total: -1 } },
  { $limit: 10 }
]);
```

### 22. What is the difference between `$match` and `find()`?

Functionally similar (both filter documents), but `$match` is used **within an aggregation pipeline** and can leverage indexes only when placed early in the pipeline (ideally as the first stage). `find()` is a standalone query operation.

### 23. Explain `$group` in aggregation.

`$group` groups documents by a specified key (`_id`) and computes aggregated values using accumulator operators like `$sum`, `$avg`, `$max`, `$min`, `$push`, `$addToSet`.

```javascript
db.sales.aggregate([
  { $group: { _id: "$product", totalSales: { $sum: "$amount" }, avgPrice: { $avg: "$price" } } }
]);
```

### 24. What is the difference between `$lookup` and SQL JOIN?

`$lookup` performs a **left outer join** to a collection in the same database, matching a field from the input documents with a field from the "joined" collection.

```javascript
db.orders.aggregate([
  {
    $lookup: {
      from: "customers",
      localField: "customerId",
      foreignField: "_id",
      as: "customerInfo"
    }
  }
]);
```

**Key difference:** MongoDB `$lookup` is generally more expensive than SQL JOINs because MongoDB isn't optimized for joins the way relational engines are — it's best to design schemas (via embedding) to avoid frequent `$lookup` usage where possible.

### 25. What is Schema Validation in MongoDB?

Although MongoDB is schema-less by default, it supports optional **JSON Schema validation** at the collection level to enforce structure/rules on documents.

```javascript
db.createCollection("users", {
  validator: {
    $jsonSchema: {
      bsonType: "object",
      required: ["name", "email"],
      properties: {
        name: { bsonType: "string" },
        email: { bsonType: "string", pattern: "^.+@.+$" },
        age: { bsonType: "int", minimum: 0 }
      }
    }
  }
});
```

### 26. What is the difference between `updateOne`, `updateMany`, and `replaceOne`?

- `updateOne()` — updates the first matching document using update operators (`$set`, etc.), preserving unspecified fields.
- `updateMany()` — updates all matching documents.
- `replaceOne()` — **replaces the entire document** (except `_id`) with a new one; any fields not included in the replacement are removed.

### 27. What is `upsert`?

An upsert (update + insert) creates a new document if no document matches the filter, instead of doing nothing.

```javascript
db.users.updateOne(
  { email: "new@example.com" },
  { $set: { name: "New User" } },
  { upsert: true }
);
```

### 28. What are Capped Collections?

Fixed-size collections that maintain insertion order and automatically overwrite the oldest documents when the allocated space is full — like a circular buffer. Useful for logging, caching, and real-time data (e.g., MongoDB's replication oplog is a capped collection).

```javascript
db.createCollection("logs", { capped: true, size: 100000, max: 1000 });
```

### 29. What is the Aggregation `$project` stage used for?

`$project` reshapes documents — including, excluding, renaming, or computing new fields.

```javascript
db.users.aggregate([
  { $project: { name: 1, email: 1, isAdult: { $gte: ["$age", 18] }, _id: 0 } }
]);
```

### 30. What is the difference between `explain()` outputs — `COLLSCAN` vs `IXSCAN`?

Running `db.collection.find(query).explain("executionStats")` shows the query plan:
- **COLLSCAN** — Collection scan; MongoDB scans every document (slow, no index used).
- **IXSCAN** — Index scan; MongoDB uses an index to locate documents directly (fast).
- **FETCH** — Retrieves full documents after an index scan identifies matching keys.
- **SORT** — In-memory sort performed because no index supported the requested sort order (can be costly and is limited by `allowDiskUse` and memory limits).

### 31. What is the difference between `countDocuments()` and `estimatedDocumentCount()`?

- `countDocuments(filter)` — performs an accurate, aggregation-based count that respects a query filter, but requires scanning matching documents/index entries (can be slower on huge collections).
- `estimatedDocumentCount()` — returns a fast, approximate count based on the collection's metadata (no filter support), ideal when an exact number isn't critical (e.g., dashboard stats).

The older `count()` method is deprecated in favor of these two more explicit alternatives.

### 32. What are the common array update operators in MongoDB?

- `$push` — appends a value (or values, with `$each`) to an array.
- `$addToSet` — appends a value only if it doesn't already exist (avoids duplicates).
- `$pull` — removes all array elements matching a condition.
- `$pop` — removes the first (`-1`) or last (`1`) element of an array.

```javascript
db.users.updateOne({ _id: 1 }, { $push: { tags: "mongodb" } });
db.users.updateOne({ _id: 1 }, { $addToSet: { tags: { $each: ["node", "js"] } } });
db.users.updateOne({ _id: 1 }, { $pull: { tags: "deprecated" } });
db.users.updateOne({ _id: 1 }, { $pop: { tags: 1 } }); // removes last element
```

### 33. What are the verbosity levels of `explain()`?

- `"queryPlanner"` (default) — shows the chosen plan and rejected candidate plans, without executing the query.
- `"executionStats"` — additionally executes the winning plan and returns runtime statistics (docs examined, keys examined, execution time).
- `"allPlansExecution"` — executes **all** candidate plans partially, useful for deep debugging of why the query planner chose a particular plan.

### 34. What is the positional `$` operator and `arrayFilters` used for in updates?

- The positional `$` operator updates the **first array element** that matches the query condition.
- `arrayFilters` lets you target **specific array elements** (including multiple) that match custom conditions, referenced via `$[identifier]`.

```javascript
// Update the first matching item in the "items" array
db.orders.updateOne(
  { "items.sku": "ABC" },
  { $set: { "items.$.qty": 5 } }
);

// Update all items with qty < 10 using arrayFilters
db.orders.updateOne(
  { _id: 1 },
  { $set: { "items.$[elem].lowStock": true } },
  { arrayFilters: [{ "elem.qty": { $lt: 10 } }] }
);
```

---

## Advanced Level

### 35. What is the difference between WiredTiger and older storage engines (MMAPv1)?

**WiredTiger** (default since MongoDB 3.2) offers:
- **Document-level locking** (vs. collection-level locking in MMAPv1) → much higher write concurrency.
- **Compression** (snappy/zlib/zstd) → reduced disk footprint.
- **Checkpointing** for durability, plus a write-ahead journal.
- Better memory management via an internal cache (default: 50% of RAM minus 1GB, or 256MB, whichever is greater).

MMAPv1 is deprecated/removed in modern MongoDB versions (removed entirely since 4.2).

### 36. Explain MongoDB's read/write concern and how they affect consistency.

**Write Concern** — specifies the level of acknowledgment requested from MongoDB for write operations:
- `w: 0` — no acknowledgment (fire and forget).
- `w: 1` (default) — acknowledged by the primary only.
- `w: "majority"` — acknowledged by a majority of replica set members (durable against failover).
- `j: true` — additionally requires the write to be committed to the on-disk journal.

**Read Concern** — specifies the consistency/isolation guarantee for reads:
- `local` (default) — returns the most recent data, but it could be rolled back.
- `available` — similar to local, used in sharded clusters for lower latency.
- `majority` — returns data acknowledged by a majority of nodes (won't be rolled back).
- `linearizable` — guarantees reads reflect all previously completed majority-committed writes.
- `snapshot` — used with multi-document transactions for a consistent snapshot view.

```javascript
db.orders.insertOne(
  { item: "book" },
  { writeConcern: { w: "majority", j: true, wtimeout: 5000 } }
);
```

### 37. What is Read Preference in a Replica Set?

Read preference determines which replica set member(s) handle read operations:
- `primary` (default) — all reads from the primary.
- `primaryPreferred` — primary if available, else a secondary.
- `secondary` — reads only from secondaries.
- `secondaryPreferred` — secondary if available, else primary.
- `nearest` — lowest network latency member, regardless of type.

**Trade-off:** Reading from secondaries can reduce load on the primary and reduce latency for geographically distributed apps but risks reading **stale data** due to asynchronous replication lag.

### 38. What are Multi-Document (ACID) Transactions in MongoDB?

Since MongoDB 4.0 (replica sets) and 4.2 (sharded clusters), MongoDB supports multi-document ACID transactions, allowing multiple operations across multiple documents/collections to be executed atomically.

```javascript
const session = client.startSession();
try {
  session.startTransaction();
  await accounts.updateOne({ _id: "A" }, { $inc: { balance: -100 } }, { session });
  await accounts.updateOne({ _id: "B" }, { $inc: { balance: 100 } }, { session });
  await session.commitTransaction();
} catch (error) {
  await session.abortTransaction();
  throw error;
} finally {
  session.endSession();
}
```

**Note:** Transactions have performance overhead and hold locks longer, so MongoDB recommends designing schemas (via embedding) to minimize the need for transactions where possible.

### 39. What is Change Streams in MongoDB?

Change Streams allow applications to subscribe to real-time data changes (inserts, updates, deletes, replaces) on a collection, database, or entire deployment — without polling. Built on top of the oplog, and requires a replica set or sharded cluster.

```javascript
const changeStream = db.collection("orders").watch();
changeStream.on("change", (change) => {
  console.log("Change detected:", change);
});
```

Use cases: real-time notifications, cache invalidation, data synchronization/ETL pipelines, audit logging.

### 40. What is the Oplog (Operations Log)?

The oplog (`local.oplog.rs`) is a special **capped collection** on the primary that records all write operations in order. Secondaries continuously tail (read) the oplog and apply the same operations to stay in sync — this is how MongoDB implements replication.

Key properties:
- Idempotent operations (applying the same op twice has the same effect as once).
- Fixed size — if secondaries fall too far behind and the required oplog entries are overwritten, they require a full resync.
- `rs.printReplicationInfo()` shows oplog size and time window.

### 41. What is a Replica Set, and how does failover work?

A replica set is a group of `mongod` instances maintaining the same data set for high availability, consisting of:
- **One Primary** — receives all write operations.
- **One or more Secondaries** — replicate data from the primary asynchronously via the oplog.
- **(Optional) Arbiter** — participates in elections but holds no data.

**Failover process:**
1. Secondaries send heartbeats to the primary every 2 seconds.
2. If the primary is unreachable for the `electionTimeoutMillis` (default 10s), an election is triggered.
3. Eligible secondaries vote; the member with the most up-to-date oplog and highest priority typically wins.
4. The new primary is elected (requires a majority of voting members), and clients automatically redirect writes to it.

### 42. What is Sharding, and why is it needed?

Sharding is MongoDB's method for **horizontal scaling** — distributing data across multiple machines (shards) when a single server can't handle the data volume or throughput.

**Components of a sharded cluster:**
- **Shards** — each holds a subset of the sharded data (usually a replica set itself for HA).
- **Config Servers** — store cluster metadata and the mapping of data (chunks) to shards.
- **`mongos` (Query Router)** — routes client operations to the appropriate shard(s); acts as the interface between applications and the cluster.

### 43. What is a Shard Key, and how do you choose a good one?

The shard key is the field (or fields) used to distribute documents across shards. MongoDB splits data into **chunks** based on shard key ranges (or hashes) and distributes chunks across shards.

**A good shard key should have:**
- **High cardinality** — many distinct values, allowing fine-grained distribution.
- **Low frequency** — avoid values that repeat too often (prevents "jumbo chunks").
- **Non-monotonic distribution** (for range-based sharding) — avoid ever-increasing values like timestamps or auto-incrementing IDs as the sole key, which cause all new writes to hit a single shard (hotspotting). Consider a **hashed shard key** to distribute writes evenly.

```javascript
sh.shardCollection("mydb.orders", { customerId: "hashed" });
```

**Note:** The shard key is immutable once set (in older versions) and hard to change afterward — choosing it correctly upfront is critical (though MongoDB 5.0+ allows resharding).

### 44. What are Chunks in a Sharded Cluster?

Chunks are contiguous ranges of shard key values that MongoDB uses to partition data. The **balancer** process automatically migrates chunks between shards to keep data evenly distributed as the dataset grows or shrinks.

### 45. What is the Balancer in MongoDB?

A background process running on the config servers (via `mongos`) that monitors the distribution of chunks across shards and automatically migrates chunks from over-loaded shards to under-loaded ones to maintain even distribution.

### 46. Explain MongoDB's Locking Mechanism.

WiredTiger uses **multi-granularity locking** with intent locks at the global, database, and collection levels, with actual document-level locking for most operations. This means multiple clients can read and write to different documents in the same collection concurrently without blocking each other, whereas conflicting operations on the *same* document are serialized.

Certain operations (e.g., some DDL commands like `createIndex` in the foreground, or `dropDatabase`) may still take broader locks and briefly block other operations.

### 47. What is the difference between Horizontal and Vertical Scaling, and how does MongoDB support each?

- **Vertical Scaling** — adding more resources (CPU, RAM, disk) to a single server. Simple, but has physical/cost limits.
- **Horizontal Scaling** — adding more servers/nodes to distribute load. MongoDB natively supports this via **sharding**, allowing near-linear scalability for both storage and throughput.

### 48. What is Write Concern `"majority"` and why is it recommended for critical writes?

`w: "majority"` ensures the write is acknowledged only after it's been replicated to a majority of voting replica set members, meaning the write is durable even if the primary fails immediately afterward (it won't be rolled back during failover, since the new primary must have the most up-to-date majority-committed data).

### 49. What is Causal Consistency in MongoDB?

Causal consistency guarantees that a sequence of read/write operations within a **client session** respects the order in which they logically occurred — e.g., a read is guaranteed to see the effects of a write that "happened before" it in the same session, even when reading from a secondary.

```javascript
const session = client.startSession({ causalConsistency: true });
```

This is achieved via **logical clusters times (cluster time)** tracked per session, without requiring the stronger (and costlier) `linearizable` read concern globally.

### 50. What are Retryable Writes and Retryable Reads?

**Retryable writes** automatically retry certain write operations once if they fail due to transient network errors or a replica set election, without the application needing custom retry logic — enabled by default in modern drivers via `retryWrites=true` in the connection string. MongoDB achieves this safely (avoiding duplicate writes) by attaching a unique transaction number to each write, allowing the server to detect and deduplicate retries.

**Retryable reads** provide similar automatic retry behavior for read operations affected by transient errors, enabled by default via `retryReads=true`.

### 51. What is MongoDB Atlas Search?

Atlas Search is a fully-managed full-text search engine built on **Apache Lucene**, integrated directly into MongoDB Atlas. It enables advanced text search capabilities (fuzzy matching, relevance scoring, autocomplete, faceting, synonyms, highlighting) directly on your MongoDB data via the `$search` aggregation stage, without needing to sync data to a separate search engine like Elasticsearch.

```javascript
db.products.aggregate([
  { $search: { text: { query: "wireless headphones", path: "description" } } }
]);
```

### 52. What are Logical Sessions in MongoDB, and why do they matter?

A logical session (`ClientSession`) represents a set of related read/write operations that the server groups together, forming the foundation for several advanced features:
- **Causal consistency** (see Q49)
- **Retryable writes** (see Q50)
- **Multi-document transactions** (all operations in a transaction must share the same session)

Sessions are typically managed automatically by the driver (implicit sessions) but can be created explicitly (`client.startSession()`) when these advanced guarantees are required.

---

## Aggregation Framework

### 53. What are some commonly used aggregation stages?

| Stage | Purpose |
|---|---|
| `$match` | Filters documents (like `find()`) |
| `$group` | Groups documents and computes aggregates |
| `$project` | Reshapes documents (include/exclude/compute fields) |
| `$sort` | Sorts documents |
| `$limit` / `$skip` | Pagination |
| `$unwind` | Deconstructs an array field into multiple documents |
| `$lookup` | Left outer join with another collection |
| `$addFields` | Adds new computed fields (keeps existing ones) |
| `$facet` | Runs multiple aggregation pipelines within a single stage |
| `$bucket` / `$bucketAuto` | Groups documents into buckets/ranges |
| `$merge` / `$out` | Writes aggregation results to a collection |
| `$graphLookup` | Performs recursive search (graph traversal) |

### 54. What does `$unwind` do?

`$unwind` deconstructs an array field, producing one output document for each element of the array.

```javascript
// Input: { _id: 1, tags: ["a", "b", "c"] }
db.items.aggregate([{ $unwind: "$tags" }]);
// Output: three documents, one for each tag: {_id:1, tags:"a"}, {_id:1, tags:"b"}, {_id:1, tags:"c"}
```

### 55. What is `$facet` used for?

`$facet` allows running multiple independent aggregation pipelines within a single stage on the same set of input documents, useful for generating multiple result sets in one query (e.g., paginated results + total count, or faceted search filters).

```javascript
db.products.aggregate([
  {
    $facet: {
      totalCount: [{ $count: "count" }],
      paginatedResults: [{ $skip: 20 }, { $limit: 10 }],
      priceRanges: [{ $bucket: { groupBy: "$price", boundaries: [0, 50, 100, 500] } }]
    }
  }
]);
```

### 56. What is `$graphLookup` used for?

Performs a recursive search on a collection to traverse hierarchical or graph-like relationships (e.g., organizational charts, category trees, social networks) in a single query.

```javascript
db.employees.aggregate([
  {
    $graphLookup: {
      from: "employees",
      startWith: "$reportsTo",
      connectFromField: "reportsTo",
      connectToField: "_id",
      as: "reportingHierarchy"
    }
  }
]);
```

### 57. What is the difference between `$out` and `$merge`?

Both write aggregation pipeline results to a collection:
- `$out` — **replaces** the entire target collection with the pipeline output (must be the last stage).
- `$merge` — **merges** results into an existing collection with configurable behavior on matches/conflicts (insert, update, replace, keep existing, or fail), and can write to a different database. More flexible for incremental updates.

### 58. How do you handle pagination efficiently in MongoDB?

**Skip/Limit (simple but inefficient for large offsets):**
```javascript
db.posts.find().sort({ _id: 1 }).skip(1000).limit(10);
```
This becomes slow for large skips because MongoDB still has to scan and discard all skipped documents.

**Range-based / cursor pagination (recommended for large datasets):**
```javascript
// First page
db.posts.find().sort({ _id: 1 }).limit(10);
// Next page: use the last _id seen as a bookmark
db.posts.find({ _id: { $gt: lastSeenId } }).sort({ _id: 1 }).limit(10);
```
This leverages the index directly and avoids scanning skipped documents, giving consistent O(log n) performance regardless of page depth.

### 59. What is the difference between `$bucket` and `$bucketAuto`?

- `$bucket` — groups documents into buckets based on **manually specified boundaries**.
- `$bucketAuto` — automatically determines bucket boundaries to distribute documents as evenly as possible into a specified **number of buckets**, without requiring you to define ranges upfront.

```javascript
db.products.aggregate([
  { $bucket: { groupBy: "$price", boundaries: [0, 100, 500, 1000], default: "Other" } }
]);

db.products.aggregate([
  { $bucketAuto: { groupBy: "$price", buckets: 4 } }
]);
```

### 60. What is the difference between `$addFields` and `$set` in the aggregation pipeline?

`$addFields` and `$set` are functionally **identical aliases** of each other in the aggregation pipeline — both add new fields or overwrite existing ones while keeping all other fields intact (unlike `$project`, which requires explicitly listing fields to keep). `$set` was introduced later as a more intuitive name mirroring the update operator of the same name, though it behaves differently in the aggregation context (it doesn't touch the actual documents, only pipeline output).

### 61. What is `allowDiskUse`, and when would you use it?

By default, aggregation pipeline stages that require holding data in memory (like `$sort` or `$group`) are limited to **100MB** of RAM per stage. Setting `allowDiskUse: true` allows MongoDB to spill intermediate results to temporary files on disk when this limit is exceeded, enabling aggregations over very large datasets at the cost of slower performance.

```javascript
db.orders.aggregate([{ $sort: { amount: -1 } }], { allowDiskUse: true });
```

---

## Indexing & Performance

### 62. How do you analyze slow queries in MongoDB?

1. Enable the **Database Profiler**: `db.setProfilingLevel(1, { slowms: 100 })` logs queries slower than 100ms.
2. Inspect `db.system.profile` collection for slow query details.
3. Use `.explain("executionStats")` on the query to inspect the winning plan, execution time (`executionTimeMillis`), documents examined vs. returned (`totalDocsExamined` vs `nReturned`), and whether an index was used.
4. Use `mongotop` and `mongostat` for real-time read/write activity monitoring.
5. Consider **Atlas Performance Advisor** (if using MongoDB Atlas) for automated index suggestions.

**Red flag:** If `totalDocsExamined` is much larger than `nReturned`, it indicates the index isn't selective enough or is missing.

### 63. What is a Covered Query?

A query where all the fields requested are present in the index itself, so MongoDB can satisfy the entire query using only the index without accessing the actual documents — much faster since it avoids the `FETCH` stage.

```javascript
db.users.createIndex({ email: 1, name: 1 });
db.users.find({ email: "a@b.com" }, { email: 1, name: 1, _id: 0 }); // covered query
```

### 64. What is Index Selectivity, and why does it matter?

Selectivity refers to how well an index narrows down the result set. A **highly selective** index (e.g., on unique/near-unique fields like email) filters out most documents quickly. A **low-selectivity** index (e.g., on a boolean `isActive` field with mostly `true` values) doesn't reduce the search space much and might not be used by the query planner at all, even if it exists.

### 65. What is the 16MB document limit's impact on schema design, and how does GridFS solve it?

For data exceeding 16MB (e.g., videos, large images, PDFs), MongoDB provides **GridFS**, which:
- Splits large files into chunks (default 255KB each) stored in a `fs.chunks` collection.
- Stores file metadata separately in `fs.files`.
- Allows streaming large files without loading them entirely into memory.

### 66. What is the difference between `$in` performance vs multiple `$or` conditions?

`$in` is generally optimized better than an equivalent chain of `$or` conditions on the same field, since MongoDB can convert `$in` into a single, efficient index scan across the specified values, whereas `$or` may generate separate index scans per clause that then need to be merged/deduplicated.

### 67. How does MongoDB handle memory management, and what is the working set?

The **working set** is the portion of data (plus indexes) that's actively accessed and ideally should fit in RAM for optimal performance. WiredTiger uses an internal cache (default ~50% of (RAM − 1GB)) to keep frequently accessed data and indexes in memory. If the working set exceeds available RAM, MongoDB must read from disk more often, causing **page faults** and degraded performance — a key signal to consider scaling (vertically or via sharding).

### 68. What is Index Intersection?

When no single compound index covers a query's filter conditions, MongoDB can sometimes use **multiple single-field indexes together** (intersecting their results) to satisfy the query, instead of falling back to a full collection scan. However, a well-designed compound index tailored to the query pattern is generally more efficient than relying on index intersection.

### 69. What is the difference between Foreground and Background (Rolling) Index Builds?

- **Foreground builds** (legacy) locked the entire collection for the duration of the build — blocking reads/writes.
- Since MongoDB 4.2, index builds run as a **hybrid build** by default: they no longer block the collection for the whole duration, only taking brief exclusive locks at the start and end, allowing concurrent reads/writes for most of the build.
- On **replica sets**, index builds are further coordinated so secondaries build indexes without becoming unavailable, and in sharded clusters, index builds run collection-wide across shards automatically.

For very large collections, it's still best practice to build indexes during low-traffic windows and monitor resource usage.

### 70. What is `hint()` used for in MongoDB queries?

`hint()` forces the query planner to use a **specific index** rather than the one it would normally choose, useful for testing/debugging index performance or working around cases where the query planner picks a suboptimal plan.

```javascript
db.orders.find({ status: "shipped", region: "APAC" }).hint({ status: 1 });
```

---

## Replication & High Availability

### 71. How does MongoDB handle a network partition (split-brain scenario)?

MongoDB uses a **majority-based consensus** (similar to Raft) for elections. If a network partition splits a replica set such that no side has a majority of voting members, **no primary can be elected on either side**, preventing a split-brain scenario where two primaries accept writes simultaneously. The side with the majority (if any) elects/retains a primary; the minority side has only secondaries and cannot accept writes.

### 72. What is Replica Set Priority, and how does it affect elections?

Each member can be assigned a `priority` value (0–1000, default 1). Higher-priority members are preferred as primary during elections. Setting `priority: 0` makes a member ineligible to ever become primary (useful for dedicated backup/analytics nodes or delayed/hidden members).

### 73. What are Hidden and Delayed Replica Set Members used for?

- **Hidden members** — not visible to client applications (excluded from `db.hello()` responses) and never become primary; useful for dedicated backup or reporting workloads without affecting production traffic.
- **Delayed members** — maintain a copy of the data set with an intentional time delay (e.g., 1 hour), providing a rolling "point-in-time" recovery option to recover from accidental data corruption or bad application deployments.

### 74. What happens to in-flight writes during a primary election?

During an election (typically a few seconds), the replica set has **no primary**, so writes fail temporarily and the driver returns a "not primary" error or retries (depending on **retryable writes** configuration, enabled by default in modern MongoDB drivers). Once a new primary is elected, the driver automatically re-routes operations to it.

### 75. What is the role of an Arbiter in a Replica Set, and what are its trade-offs?

An arbiter is a `mongod` instance that participates in elections (casting a vote) to help achieve a majority, but it **does not hold any data** and cannot become primary. It's used to break ties in replica sets with an even number of data-bearing members, using minimal resources.

**Trade-off:** Arbiters don't provide data redundancy — if you need both fault tolerance and read scaling, an additional data-bearing secondary is generally preferred over an arbiter. MongoDB's official recommendation leans toward using an odd number of data-bearing members rather than arbiters where possible.

### 76. What does `rs.stepDown()` do, and when would you use it?

`rs.stepDown(60)` forces the current primary to step down and become a secondary for the specified number of seconds (during which it won't be re-elected as primary). It's commonly used before planned maintenance (e.g., OS patching, MongoDB version upgrades) on the primary node, allowing a controlled failover instead of an abrupt one.

```javascript
rs.stepDown(60); // step down and prevent re-election for 60 seconds
```

---

## Sharding & Scalability

### 77. What is Zone (Tag) Sharding?

Zone sharding lets you associate ranges of shard key values with specific shards (zones), enabling data locality strategies such as keeping data physically closer to users in specific geographic regions, or isolating specific customers/tenants to dedicated hardware.

```javascript
sh.addShardToZone("shard0000", "US");
sh.updateZoneKeyRange("mydb.users", { region: "US", _id: MinKey }, { region: "US", _id: MaxKey }, "US");
```

### 78. What is a Jumbo Chunk, and why is it problematic?

A chunk that exceeds the configured maximum chunk size but **cannot be split** further — usually because too many documents share the same shard key value. Jumbo chunks can't be migrated by the balancer, leading to uneven data distribution across shards. This reinforces why high-cardinality shard keys are critical.

### 79. Can you change the shard key of an existing collection?

Historically, shard keys were immutable after being set. Since **MongoDB 5.0**, the `reshardCollection` command allows changing a collection's shard key without downtime, though it's a resource-intensive operation that copies and re-distributes all data according to the new key.

### 80. What is the difference between a Targeted Query and a Scatter-Gather Query in a sharded cluster?

- **Targeted query** — includes the shard key in the query filter, so `mongos` can route the request directly to the specific shard(s) holding the relevant data — fast and efficient.
- **Scatter-gather query** — omits the shard key, forcing `mongos` to broadcast the query to **all shards** and merge the results — slower and more resource-intensive, especially as the cluster grows.

This is a key reason shard key selection should align closely with the application's most common query patterns.

### 81. What is a Config Server Replica Set (CSRS)?

The config servers in a sharded cluster store critical metadata (chunk ranges, shard mappings, cluster settings). Since MongoDB 3.4, config servers **must** be deployed as a replica set (CSRS) rather than standalone mirrored servers, providing the same consistency and failover guarantees as a regular replica set for this critical metadata.

---

## Transactions & Data Integrity

### 82. What are the limitations of Multi-Document Transactions in MongoDB?

- Default transaction time limit is 60 seconds (configurable).
- Higher performance overhead compared to single-document atomic operations.
- Not recommended for high-throughput operations; best used for less-frequent, critical multi-document consistency needs (e.g., financial transfers).
- In sharded clusters, cross-shard transactions have additional coordination overhead (two-phase commit internally).

### 83. Why are single-document operations always atomic in MongoDB, even without transactions?

MongoDB guarantees atomicity for operations on a **single document**, even if that document contains nested arrays/sub-documents and the update modifies multiple fields at once. This is a core reason schema design often favors embedding — it naturally provides atomicity without needing multi-document transactions.

### 84. What is Optimistic Concurrency Control, and how can it be implemented in MongoDB?

Since MongoDB doesn't have built-in row-versioning like some RDBMS, developers implement optimistic concurrency manually using a version field:

```javascript
// Read document with its version
const doc = db.accounts.findOne({ _id: id });

// Update only if version hasn't changed (prevents lost updates from concurrent writes)
db.accounts.updateOne(
  { _id: id, version: doc.version },
  { $set: { balance: newBalance }, $inc: { version: 1 } }
);
```
If the update matches 0 documents, it means another process modified the document concurrently — the application should retry.

### 85. What is "Read Your Own Writes" consistency, and how does MongoDB provide it?

This guarantee ensures that after a client performs a write, its subsequent reads (within the same causally-consistent session) will always reflect that write, even if load-balanced to a different node. MongoDB provides this via **causally consistent sessions** combined with appropriate read/write concerns (e.g., writing with `majority` and reading with at least `local` concern within the same session), which is particularly important when reading from secondaries.

### 86. How did applications achieve multi-document atomicity before MongoDB 4.0 introduced transactions?

Before native transactions, developers used the **two-phase commit pattern** — a manual application-level pattern that simulates atomic multi-document updates:
1. Record a "pending" transaction document describing the intended changes.
2. Apply the changes to each involved document, marking them as "pending" too.
3. Once all updates succeed, mark the transaction as "committed" and clean up the pending markers.
4. If a failure occurs mid-way, a recovery process inspects pending transactions and either rolls forward or back based on their state.

This pattern is more complex and slower than native transactions, which is why it's largely obsolete for replica-set deployments today, but understanding it helps explain *why* native transactions were such a significant addition.

---

## Security

### 87. What security mechanisms does MongoDB provide?

- **Authentication** — verifies user identity (SCRAM-SHA-256 by default; also supports x.509 certificates, LDAP, Kerberos in Enterprise edition).
- **Authorization (RBAC)** — Role-Based Access Control; users are granted predefined or custom roles (`read`, `readWrite`, `dbAdmin`, `clusterAdmin`, etc.) scoped to specific databases/collections.
- **Encryption at Rest** — encrypts data files on disk (Enterprise/Atlas feature, via WiredTiger's encryption options).
- **Encryption in Transit** — TLS/SSL for client-server and intra-cluster communication.
- **Field-Level Encryption (Client-Side Field Level Encryption / Queryable Encryption)** — encrypts specific sensitive fields client-side before they're sent to the server, so even database administrators can't view plaintext values.
- **IP Whitelisting / Network Access Control** — restricting which hosts can connect (e.g., Atlas Network Access Lists, firewall rules, VPC peering).
- **Auditing** — Enterprise feature to log system activity for compliance.

### 88. How do you create a user with a specific role in MongoDB?

```javascript
db.createUser({
  user: "appUser",
  pwd: "securePassword",
  roles: [{ role: "readWrite", db: "myAppDB" }]
});
```

### 89. What is the principle of least privilege, and how does it apply to MongoDB RBAC?

Users/applications should be granted the **minimum permissions** necessary to perform their function — e.g., an application that only reads data should use a `read`-only role rather than `readWrite` or `dbAdmin`, reducing the blast radius if credentials are ever compromised.

### 90. How do you define a Custom Role in MongoDB?

Beyond built-in roles (`read`, `readWrite`, `dbAdmin`, etc.), MongoDB lets you define custom roles with precisely scoped privileges (specific actions on specific resources), useful when built-in roles are either too broad or too narrow.

```javascript
db.createRole({
  role: "reportViewer",
  privileges: [
    { resource: { db: "salesDB", collection: "reports" }, actions: ["find"] }
  ],
  roles: []
});
```

### 91. What are some MongoDB network security best practices?

- Bind `mongod`/`mongos` to specific interfaces via `bindIp` rather than `0.0.0.0`, limiting network exposure.
- Always enable **authentication** (`--auth` / `security.authorization: enabled`) — MongoDB does not enable it by default on self-managed installs.
- Enforce **TLS/SSL** for all client and internal cluster traffic.
- Use a **firewall / VPC / security groups** to restrict which hosts can reach MongoDB ports (default `27017`).
- Regularly rotate credentials and use short-lived credentials (e.g., via LDAP/Kerberos or Atlas's temporary access features) where possible.
- Keep MongoDB patched to the latest stable release to receive security fixes.

---

## Administration & Real-World Scenarios

### 92. How do you back up and restore a MongoDB database?

- **`mongodump` / `mongorestore`** — logical backup/restore tools that export/import BSON data; simple but not the fastest for very large datasets.
- **Filesystem snapshots** (e.g., LVM, EBS snapshots) — fast, consistent backups when combined with proper journaling/flushing, commonly used for large production deployments.
- **MongoDB Atlas Continuous Backup / Cloud Backup** — automated, point-in-time recovery for managed Atlas clusters.

```bash
mongodump --uri="mongodb://localhost:27017/mydb" --out=/backup/
mongorestore --uri="mongodb://localhost:27017/mydb" /backup/mydb/
```

### 93. How would you design a schema for a blogging platform (posts + comments)?

**Approach depends on access patterns:**
- If comments are usually few and always displayed with the post → **embed** comments as an array within the post document.
- If comments can grow unbounded (viral posts with thousands of comments) → **reference** comments in a separate collection with a `postId` field, and paginate them independently to avoid exceeding the 16MB document limit.

A common hybrid: embed the **latest N comments** in the post for fast initial display, and store the full history in a separate `comments` collection for pagination/"load more" functionality.

### 94. How do you handle schema migrations in a schema-less database like MongoDB?

Since MongoDB doesn't enforce schema, migrations are typically handled at the **application level**:
1. **Versioning documents** — add a `schemaVersion` field and handle multiple versions in application code until fully migrated.
2. **Lazy migration** — update documents to the new format only when they're read/written ("migrate on access").
3. **Bulk migration scripts** — run a script using `bulkWrite()` to transform existing documents in batches during a maintenance window.
4. Use **schema validation** (`$jsonSchema`) going forward to prevent regressions once migrated.

### 95. What is the difference between `mongos`, `mongod`, and `mongo`/`mongosh`?

- **`mongod`** — the core database server process that stores data and handles requests.
- **`mongos`** — the query router used in sharded clusters; routes operations to the appropriate shard(s) and merges results.
- **`mongosh`** (modern shell, replacing the legacy `mongo` shell) — the interactive command-line client used to connect to and administer a MongoDB deployment.

### 96. How would you design a MongoDB schema for a high-write-throughput IoT/time-series application?

- Use the **Time Series Collections** feature (native since MongoDB 5.0), purpose-built for storing sequences of measurements over time, with automatic bucketing/compression for storage efficiency.

```javascript
db.createCollection("deviceReadings", {
  timeseries: { timeField: "timestamp", metaField: "deviceId", granularity: "seconds" }
});
```
- Alternatively (pre-5.0 pattern), use the **bucket pattern** — group multiple readings within a time window into a single document (e.g., one document per device per hour) to reduce document count and improve write/read efficiency.
- Choose a shard key combining `deviceId` (or a hash of it) to distribute write load evenly and avoid a monotonically increasing key like `timestamp` alone.

### 97. What is the difference between `mongoimport`/`mongoexport` and `mongodump`/`mongorestore`?

- **`mongoimport` / `mongoexport`** — work with JSON/CSV/TSV formats; useful for interoperability with other systems but can lose some BSON type fidelity (e.g., precise types like `Date`, `Decimal128`).
- **`mongodump` / `mongorestore`** — work with native BSON format, preserving all data types exactly; best suited for MongoDB-to-MongoDB backups/migrations.

### 98. What tools are available for monitoring a MongoDB deployment?

- **MongoDB Atlas built-in monitoring** — real-time and historical metrics, alerts, and the Performance Advisor for managed clusters.
- **Ops Manager / Cloud Manager** — for self-managed Enterprise deployments, offering monitoring, backup, and automation.
- **`mongostat` / `mongotop`** — lightweight CLI tools for real-time operation counters and per-collection read/write activity.
- **`db.serverStatus()` / `db.stats()` / `db.currentOp()`** — built-in diagnostic commands.
- **Prometheus + `mongodb_exporter`**, Datadog, Grafana — popular third-party/open-source monitoring integrations.

### 99. What do `db.currentOp()` and `db.killOp()` do?

- `db.currentOp()` — lists all currently running operations on the server, including their runtime, the query/command being executed, and the connection/client info — essential for diagnosing long-running or stuck operations.
- `db.killOp(opid)` — terminates a specific running operation by its operation ID, useful for killing a runaway query that's consuming excessive resources or blocking other operations.

```javascript
db.currentOp({ "secs_running": { $gt: 30 } }); // ops running longer than 30s
db.killOp(12345);
```

### 100. What is the purpose of `compact` and when should you use it?

`db.collection.compact()` rewrites a collection's data and indexes on disk to reclaim space left by deleted/updated documents and reduce fragmentation. It's an I/O-intensive operation that, on WiredTiger, briefly blocks operations on that collection, so it's typically run during maintenance windows rather than under normal production load. In replica sets, it's best run on secondaries one at a time (via a rolling maintenance procedure) to avoid impacting availability.

---

## Data Modeling Patterns

### 101. What is the Polymorphic Pattern?

Used when documents in the same collection have similar but not identical structures (e.g., different product types with different attributes). All variants are stored in a single collection, often with a `type` field to distinguish them, allowing a single query to retrieve heterogeneous but related documents without needing separate collections per subtype.

```json
{ "type": "book", "title": "Dune", "pages": 412 }
{ "type": "ebook", "title": "Dune", "fileSizeMb": 3.2, "format": "epub" }
```

### 102. What is the Attribute Pattern?

Used when documents have many similar fields that are only sparsely populated, or when you need to search/sort across a set of fields that vary between documents (e.g., product specifications that differ by category). Instead of many top-level fields, key-value pairs are stored in an array, which can then be indexed once for the whole array rather than per-field.

```json
{
  "name": "Laptop",
  "specs": [
    { "k": "ram", "v": "16GB" },
    { "k": "storage", "v": "512GB SSD" }
  ]
}
```

### 103. What is the Bucket Pattern?

Groups multiple related, sequentially generated data points (commonly time-series or event data) into a single document instead of one document per data point, reducing the total number of documents and associated index overhead while still keeping documents reasonably sized.

```json
{
  "sensorId": "A1",
  "date": "2026-07-07",
  "readings": [
    { "time": "00:00", "value": 21.5 },
    { "time": "00:05", "value": 21.7 }
  ]
}
```

### 104. What is the Subset Pattern?

Used when a document embeds a large array (e.g., thousands of product reviews) that isn't all needed on every read — only a subset (e.g., the 10 most recent/helpful reviews) is embedded in the main document for fast access, while the full data lives in a separate collection for on-demand pagination. This keeps the frequently-accessed document small and fast to load, avoiding hitting the 16MB limit or loading unnecessary data into the working set.

### 105. What is the Extended Reference Pattern?

A hybrid between full embedding and pure referencing: instead of embedding an entire related document or storing just its ID, you copy over **only the frequently-needed fields** from the related document (e.g., embedding a customer's `name` and `shippingAddress` directly into an order document, alongside a `customerId` reference for the full record). This reduces the need for `$lookup` joins on common read paths while keeping the source of truth in one place, at the cost of needing to update the duplicated fields if the source data changes.

### 106. What is the Computed Pattern?

Used when the application performs expensive calculations (e.g., aggregating totals, running averages, counts) repeatedly on the same data. Instead of recomputing the result on every read, the computed value is calculated periodically (or on write) and stored directly in the document, trading a small amount of write-time cost/staleness for significantly faster reads — very useful for dashboards, analytics, and leaderboard-style features with high read-to-write ratios.

---

## Drivers, Tools & Ecosystem

### 107. What is MongoDB Compass?

Compass is MongoDB's official **GUI (graphical user interface)** application for visually exploring and manipulating data, building and testing queries and aggregation pipelines, analyzing schemas, managing indexes, and monitoring performance — useful for developers who prefer a visual tool over the shell for exploration and debugging.

### 108. How do official MongoDB drivers handle connection pooling?

Official drivers (Node.js, Python/PyMongo, Java, etc.) maintain an internal **connection pool** per `MongoClient` instance, reusing TCP connections across operations instead of opening a new connection per request. Best practice is to create a **single `MongoClient` instance** for the lifetime of the application (not per-request), letting the driver manage pooling, health checks, and automatic reconnection/failover internally. Pool size is configurable (e.g., `maxPoolSize`, default 100 in most drivers).

### 109. What is MongoDB Atlas, and what does it manage for you?

MongoDB Atlas is the official fully-managed cloud database service, handling: cluster provisioning across AWS/Azure/GCP, automated patching and version upgrades, continuous backups with point-in-time recovery, built-in monitoring/alerting, auto-scaling (storage and, optionally, compute), network security (VPC peering, private endpoints), and integrated features like Atlas Search and Atlas Data Federation — significantly reducing operational overhead compared to self-managing MongoDB.

### 110. How do you connect to MongoDB using the Node.js driver?

```javascript
const { MongoClient } = require("mongodb");

const uri = "mongodb+srv://user:password@cluster0.mongodb.net/mydb?retryWrites=true&w=majority";
const client = new MongoClient(uri);

async function main() {
  await client.connect();
  const db = client.db("mydb");
  const users = db.collection("users");

  const result = await users.findOne({ email: "alice@example.com" });
  console.log(result);

  await client.close();
}

main().catch(console.error);
```

The `mongodb+srv://` scheme uses DNS SRV records to automatically discover all replica set members (or `mongos` routers), simplifying connection strings for Atlas and other managed deployments.

### 111. When should aggregation be done in MongoDB vs. in the application layer?

**Prefer aggregation in MongoDB when:**
- The operation can filter/reduce data significantly before it leaves the database (e.g., `$match` + `$group`), minimizing network transfer.
- The logic maps naturally onto pipeline stages (grouping, joining, reshaping).
- You want to leverage indexes (e.g., an early `$match`/`$sort` using an index).

**Prefer application-layer processing when:**
- The logic is highly complex, involves external service calls, or is easier to test/maintain in application code.
- The dataset involved is already small after an initial simple query, so there's little benefit to pipeline complexity.
- You need functionality not well-supported by the aggregation framework (e.g., certain complex conditional business logic better expressed in a general-purpose language).

In practice, a hybrid approach is common — push heavy filtering/grouping to MongoDB, then finish lightweight formatting or business-rule logic in the application.

---

## Quick Reference Cheat Sheet

**Explain plan stages:** `COLLSCAN` (full scan) < `IXSCAN` (index scan) + `FETCH` (retrieve doc) < `IXSCAN` alone (covered query, fastest)

**Write concern levels (durability, low → high):** `w:0` → `w:1` → `w:"majority"` → `w:"majority", j:true`

**Read preference (freshness → distribution):** `primary` → `primaryPreferred` → `secondaryPreferred` → `secondary` → `nearest`

**When to embed vs reference:**
| Embed when... | Reference when... |
|---|---|
| Data is read together | Data is large / grows unbounded |
| 1:1 or 1:few relationship | 1:many or many:many relationship |
| Data doesn't change often | Data is shared across many documents |

**Common shell commands:**
```javascript
show dbs
use mydb
show collections
db.collection.stats()
db.collection.getIndexes()
db.collection.explain("executionStats").find({...})
rs.status()          // replica set status
sh.status()          // sharding status
db.serverStatus()    // server metrics
db.currentOp()       // running operations
```

**Schema design patterns quick-pick:**
| Pattern | Use case |
|---|---|
| Polymorphic | Similar but varying document shapes in one collection |
| Attribute | Sparse/varying fields needing a common index |
| Bucket | High-volume time-series/event data |
| Subset | Large arrays where only a slice is usually needed |
| Extended Reference | Avoid frequent `$lookup` for a few key fields |
| Computed | Expensive, frequently-read aggregate values |

---

## How to Use This Guide

- **Beginners:** Focus on the [Basic Level](#basic-level) and [Intermediate Level](#intermediate-level) sections to build a strong foundation in CRUD operations, indexing, and the aggregation framework.
- **Experienced developers:** Focus on [Advanced Level](#advanced-level), [Replication & High Availability](#replication--high-availability), [Sharding & Scalability](#sharding--scalability), and [Transactions & Data Integrity](#transactions--data-integrity) for senior/architect-level interviews.
- **System design interviews:** Study the [Data Modeling Patterns](#data-modeling-patterns) and [Administration & Real-World Scenarios](#administration--real-world-scenarios) sections closely — these are frequently used to test practical schema design skills.
- **Practice tip:** Don't just memorize answers — spin up a local MongoDB instance (or use MongoDB Atlas's free tier) and try out every query/example in this guide yourself.

---

*Contributions welcome — feel free to open a PR to add more questions or improve explanations.*
