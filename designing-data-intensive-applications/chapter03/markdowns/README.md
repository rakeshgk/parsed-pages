# Chapter 03 - Data Models and Query Languages

A data model is a form of **layered abstraction**. It hides underlying complexity to allow work at a useful level.

## Relational vs Document models

The best-known model is **SQL**, based on the **relational model** proposed by Edgar Codd in 1970. Data organizes into **relations** (**tables**), which are unordered collections of **tuples** (**rows**). While other competitors generated hype, none lasted; SQL evolved to include XML, JSON, and graph support.

In the 2010s, **NoSQL** challenged relational dominance. It refers not to a single technology but ideas around flexibility, scalability, and open licensing. **NewSQL** databases aimed for NoSQL scalability plus relational guarantees. While terms faded as principles were adopted, these ideas significantly influenced system design.

A lasting effect is the document model (often JSON). Originally popularized by MongoDB and Couchbase, most relational databases now support it. Compared to rigid schemas, documents offer flexibility.

### The Object-Relational mismatch

Modern app development uses object-oriented programming, leading to criticism of SQL: translation is needed between code objects and database tables/rows/columns. This disconnect is the **impedance mismatch**. Object-relational mapping (ORM) frameworks reduce boilerplate but are criticized for complexity and are suited mostly for OLTP (not analytics or NoSQL).

### The document data model for one-to-many relationships

Let's assume a LinkedIn profile. Users have multiple jobs, education periods, and contacts. One method uses separate tables with foreign keys; another embeds this info in a JSON document. This maps naturally to object structures, improving locality and avoiding multi-way joins.

These are often one-to-few relationships (e.g., resumes). If related items are large in number (thousands of social comments), embedding becomes unwieldy, making the relational approach preferable.

### Normalization, Denormalization, and Joins

**Normalization** stores info once, referencing elsewhere via ID. **Denormalization** duplicates data. Using IDs prevents inconsistency even if underlying info changes (human-meaningful info may change). Denormalization reduces write operations but risks inconsistency across copies and consumes more disk space.

Normalized representations require lookups to resolve IDs into human-readable values. Relational models use joins for this; document databases often avoid it by storing denormalized data, though many support joining in application code (fetch ID, then fetch detail).

General principle: Normalized data writes faster but queries slower (requires joins); denormalized reads faster but writes more expensively. Normalization suits OLTP (fast updates/reads), while analytics favors denormalization for read performance and bulk updates. For small-to-moderate scales, normalization is best due to consistency costs; very large-scale systems face join overhead issues.

### Many-to-one and many-to-many relationships

In relational models, these use **associative** or **join tables**. These support bidirectional queries (e.g., finding organizations for a user vs. users for an organization) by holding both IDs. In this example, `positions` table serves as the join table to model the many-to-many relationships between `users` and `organizations`.

![Join Table Example](../assets/JoinTableExample.png)

### Stars and Snowflakes: Schemas for Analytics

A **star schema** centers on a fact table (representing events) linked to dimension tables (who, what, where). Visually, dimensions radiate from the central fact table.

A **snowflake schema** further normalizes dimensions into subdimensions. While more normalized than star schemas, they are often less preferred due to complexity. Some schemas use **One Big Table (OBT)**, denormalizing dimensions directly into fact columns. This requires more storage but enables faster queries.

![Star Schema Example](../assets/StarSchemaExample.png)

### When to use which model?

Document models offer flexibility, locality, and proximity to object structures. Relational models counter with better join and relationship support.

If data forms a document-like tree loaded at once, use a document model. For referencing nested items without loading entire documents, relational is better.

Document databases are often called "schemaless," but code assumes structure (**schema-on-read**), unlike relational databases which enforce schema on write (**schema-on-write**). There is no clear winner; enforcement remains contentious.

Related data locality isn't unique to documents. Spanner allows interleaving rows; Oracle uses multi-table index clusters. Wide-column models (Bigtable, HBase) use column families for similar purposes. Most relational databases use SQL, while document queries vary from key-value access to rich languages and secondary indexes.

## Graph-Like Data Models

Many-to-many relationships often make graph modeling natural. A graph consists of **vertices** (nodes/entities) and **edges** (relationships/arcs). Common examples include social graphs, the web graph, and road/rail networks.

### Representation Methods

1. **Adjacency List:** Vertices store neighbor IDs. Best for graph traversals.
2. **Adjacency Matrix:** Two-dimensional array where cells represent edge presence (`0` = no edge, `1` = edge). Best for machine learning.

### Property Graphs

In the labeled property graph model, both vertices and edges have identifiers, labels, and properties:

**Vertex Components:**
1. Unique identifier
2. Label (object type)
3. Set of outgoing edges
4. Set of incoming edges
5. Properties (key-value pairs)

**Edge Components:**
1. Unique identifier
2. Tail vertex (start) & Head vertex (end)
3. Label (relationship kind)
4. Properties (key-value pairs)

**Capabilities:**
1. **Flexible Schema:** Any vertex can connect to any other without restrictions.
2. **Efficient Traversal:** Easily access incoming/outgoing edges from any node.
3. **Rich Modeling:** Store diverse information in a single graph using labels to distinguish types.

Query language: **Cypher** (originally for Neo4j, now the open standard openCypher).

### Triple Stores

The triple store model is equivalent to property graphs, storing data as `(subject, predicate, object)` tuples.
1. **Subject:** Equivalent to a vertex in a property graph.
2. **Object:**
    * **Primitive Value:** Predicate/Object act as Key/Value properties on the Subject (e.g., `birthYear: 1989`).
    * **Vertex:** Predicate acts as an edge label connecting Subject (tail) and Object (head) (e.g., `marriedTo`).

Query language: **SPARQL**

### GraphQL

GraphQL is a restrictive query language for OLTP operations, allowing clients to request specific JSON structures without changing server APIs.

1. **Flexibility vs. Cost:** Clients modify queries easily, but organizations often need gateway tooling to translate these requests to internal services (REST/gRPC).
2. **Security:** Queries are intentionally limited (untrusted sources) to prevent expensive computations that could cause Denial-of-Service (DoS) attacks.
3. **Implementation:** DB-agnostic; can be implemented over relational, document, or graph databases.

## Event Sourcing and CQRS

Complex applications often struggle to find a single data representation that satisfies all query needs. In such cases, it is beneficial to write data in one form and derive read-optimized representations from it. Since we must derive a representation anyway, we can choose distinct versions optimized for writing (command) and reading (query).

The simplest way to write data is an event log: every state change is encoded as an immutable record (e.g., JSON with a timestamp), appended to a sequence. Events are never changed or deleted; only new events append. Append-only logs trigger updates to materialized views (projections or read models) immediately upon writing.

Using events as the source of truth, where every state change is expressed as an event, is known as **Event Sourcing**. Maintaining separate read-optimized representations derived from a write-optimized source is called **Command Query Responsibility Segregation (CQRS)**.

![CQRS](../assets/CQRS.png)

User requests are treated as commands and validated first. Upon validation, they become facts, and the corresponding event is appended to the log. The event log should contain only valid events; materialized view consumers cannot reject them once committed.

When modeling data in an Event Sourcing style, name events in the past tense (e.g., "Seats Booked") because they record historical facts. For instance, if a user changes or cancels an order, the history remains: `OrderPlaced`, then `OrderCancelled`.

A drawback of CQRS is event immutability regarding user privacy. An event might contain personal data, and users may request deletion. If the log is per-user, deleting the whole log works, but this fails if events mix multiple users. Solutions include storing personal data separately or encrypting it with a key suitable for crypto-shredding (deletion), though this complicates recomputing derived state.

You can implement event sourcing on any database, but dedicated systems support it better: EventStoreDB, MartenDB (PostgreSQL-based), or Axon Framework. Alternatively, message brokers like Apache Kafka store logs, while stream processors update views.

## DataFrames, Matrices and Arrays

DataFrames are popular for data exploration, statistical analysis, and ML model training. Like relational tables, they support bulk operations such as filtering, grouping, aggregating, and merging rows across datasets.

Rather than declarative SQL, DataFrames use imperative commands to structure and wrangle data incrementally. This matches the typical workflow where data scientists refine local copies of datasets before sharing results.

A common use case is transforming relational-like data into multidimensional arrays (matrices) required by ML algorithms. These matrices are often sparse (many null values), which requires specialized handling. While relational databases struggle with thousands of columns, DataFrames and libraries like NumPy manage them efficiently using sparse array representations. Once numericalized (e.g., via one-hot encoding), the data supports linear algebra operations used in most ML algorithms.

Specialized **Array Databases** (e.g., TileDB) handle large multidimensional numerical datasets specifically for scientific use cases like geospatial measurements, medical imaging, or astronomical observations.
