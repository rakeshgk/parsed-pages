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

In relational models, these use **associative** or **join tables**. These support bidirectional queries (e.g., finding organizations for a user vs. users for an organization) by holding both IDs.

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
