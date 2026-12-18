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

In complex applications it can sometimes be difficult to find a single data representation that is able to satisfy all the ways that the data needs to be queried and presented. In such situations, it can be beneficial to write data in one form and then derive from it representations that are optimized for different types of reads. If we are going to derive one data representation from another anyway, we can choose different representations that are optimized for writing and reading, respectively.

The simplest, fastest, and most expressive way of writing data is an event log: every time you want to write some data, you encode it as a self-contained string (perhaps as JSON), including a timestamp, and then append it to a sequence of events. Events in this log are immutable; you never change or delete them, but only ever append more events to the log (which may supersede earlier events). An event can contain arbitrary properties. Whenever an event is appended to the log, several materialized views (also known as projections or read models) are also updated to reflect the effect of that event.

The idea of using events as the source of truth and expressing every state change as an event is known as event sourcing. The principle of maintaining separate read-optimized representations and deriving them from the write-optimized representation is called command query responsibility segregation (CQRS). 

When a request from a user comes in, it is called a command, and it first needs to be validated. Once the command has been executed and has been determined to be valid, it becomes a fact, and the corresponding event is added to the log. Consequently, the event log should contain only valid events, and a consumer of the event log that builds a materialized view is not allowed to reject an event.

When modeling your data in an event sourcing style, it is recommended that you name your events in the past tense (e.g., “the seats were booked”), because an event is a record of the fact that something has happened. Even if the user later decides to change or cancel their event. 

One of the downsides with CQRS comes from the fact that events are immutable. An event might contain personal data and users might exercise their right to request deletion of their data. If the event log is on a per-user basis, you can just delete the whole log for that user, but that doesn’t work if your event log contains events relating to multiple users. You can try storing the personal data outside of the actual event, or encrypting it with a key that you can later choose to delete (a technique known as crypto-shredding). This also makes it harder to recompute derived state when needed. 

You can implement event sourcing on top of any database, but some systems are specifically designed to support this pattern, such as EventStoreDB, MartenDB (based on PostgreSQL), and Axon Framework. You can also use message brokers such as Apache Kafka to store the event log, and stream processors can keep the materialized views up-to-date. 

## Dataframes, Matrices and Arrays

DataFrames are a popular tool for data scientists preparing data for training ML models, but they are also widely used for data exploration, statistical data analysis, data visualization, and similar purposes. At first glance, a DataFrame is similar to a table in a relational database or a spreadsheet. A DataFrame supports relational-like operators that perform bulk operations on its contents; for example, applying a function to all the rows, filtering the rows based on a condition, grouping rows by some columns and aggregating other columns, and joining the rows in one DataFrame with another DataFrame based on a key (called a merge operation). 

Instead of using a declarative query language such as SQL, a DataFrame is generally manipulated through a series of commands that modify its structure and content. This matches the typical workflow of data scientists, who incrementally “wrangle” the data into a form that allows them to find answers to the questions they are asking. These manipulations usually take place on the data scientist’s private copy of the dataset, often on their local machine, although the end result may be shared with other users.

A common use of DataFrames is to transform data from a relational-like representation into a matrix or multidimensional array representation, which is the form in which many ML algorithms expect their input. The matrix will usually be sparse, which means there is no data for a lot of row-column combinations, but this is fine. This matrix may have many thousands of columns and would therefore not fit well in a relational database, but DataFrames and libraries that offer sparse arrays (such as NumPy for Python) can handle such data easily. One the data is is in the form of a matrix of numbers, (non-numerical data can be transformed using techniques such as one-hot encoding or transforming them into floating point numbers) it is amenable to linear algebra operations, which form the basis of many ML algorithms. 

Some databases, such as TileDB, specialize in storing large multidimensional arrays of numbers; they are called array databases and are most commonly used for scientific datasets such as geospatial measurements, medical imaging, or observations from astronomical telescopes.
