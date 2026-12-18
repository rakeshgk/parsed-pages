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

If many-to-many relationships are very common in your data it becomes natural to start modeling that data as a graph. A graph consists of two kinds of objects: vertices (also known as nodes or entities) and edges (also known as relationships or arcs). Many kinds of data can be modeled as a graph.

1. Social Graphs
2. The web graph
3. Road or rail networks

Graphs can be represented in several ways. In the adjacency list model, each vertex stores the IDs of its neighbor vertices that are one edge away. Alternatively, you can use an adjacency matrix, a two-dimensional array in which each row and column corresponds to a vertex, where the value is 0 when there is no edge between the row vertex and the column vertex and 1 when there is an edge. An adjacency list is good for graph traversals, and matrices are good for machine learning. 

### Property Graphs 

In the property graph (also known as labeled property graph) model, each vertex consists of the following:

1. A unique identifier
2. A label (string) to describe the type of object this vertex represents
3. A set of outgoing edges
4. A set of incoming edges
5. A collection of properties (key-value pairs)

Each edge consists of the following:

1. A unique identifier
2. The vertex at which the edge starts (the tail vertex)
3. The vertex at which the edge ends (the head vertex)
4. A label to describe the kind of relationship between the two vertices
5. A collection of properties (key-value pairs)

This graph model allows people to do the following

1. Any vertex can have an edge connecting it with any other vertex. There is no schema that restricts which kinds of things can or cannot be associated.
2. Given any vertex, you can efficiently find both its incoming and its outgoing edges and thus traverse the graph
3. By using different labels for different kinds of vertices and relationships, you can store several kinds of information in a single graph, while still maintaining a clean data model.

Cypher is a query language for property graphs, originally created for the Neo4j graph database and later developed into an open standard as openCypher. 

### Triple Stores

The triple store model is mostly equivalent to the property graph model. In a triple store, all information is stored in the form of very simple three-part statements: (subject, predicate, object). For example, in the triple (Jim, likes, bananas), Jim is the subject, likes is the predicate (verb), and bananas is the object.

The subject of a triple is equivalent to a vertex in a graph. The object is one of two things.

1. A value of a primitive datatype, such as a string or a number. In that case, the predicate and object of the triple are equivalent to the key and value of a property on the subject vertex. For example - (lucy, birthYear, 1989) is like a vertex lucy with properties {"birthYear": 1989}.
2. Another vertex in the graph. In that case, the predicate is an edge in the graph, the subject is the tail vertex, and the object is the head vertex. For example, in (lucy, marriedTo, alain), the subject and object lucy and alain are both vertices, and the predicate marriedTo is the label of the edge that connects them.

### GraphQL

GraphQL is a query language that, by design, is much more restrictive than the others we have seen in this chapter. It’s intended for OLTP queries; its purpose is to allow client software running on a user’s device (such as a mobile app or a JavaScript web app frontend) to request a JSON document with a particular structure, containing the fields necessary for rendering its UI.

GraphQL interfaces allow developers to rapidly change queries in client code without changing server-side APIs. That flexibility comes at a cost. Organizations that adopt GraphQL often need tooling to convert the queries into requests to internal services, which commonly use REST or gRPC. The language is also intentionally limited, because GraphQL queries come from untrusted sources. It does not allow anything that could be expensive to execute, since otherwise users could (perhaps unintentionally) cause a denial-of-service condition on a server by running lots of expensive queries.

Even though the response to a GraphQL query looks similar to a response from a document database, and even though it has “graph” in its name, GraphQL can be implemented on top of any type of database—relational, document, or graph.
