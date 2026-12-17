# Chapter 03 - Data Models and Query Languages 

A data model is about **layered abstraction**. Each model hides the complexity of what's beneath it so people can work with data and build applications at a useful level.

## Relational vs Document models

The best-known data model today is probably that of **SQL**, based on the **relational model** proposed by Edgar Codd in 1970. In this model, data is organized into **relations** (called tables in SQL), where each relation is an unordered collection of **tuples** (rows in SQL). Each competitor to the relational model generated a lot of hype in its time, but none lasted. Instead, SQL has grown to incorporate other types of data—for example, adding support for XML, JSON, and graph data.

In the 2010s, **NoSQL** was the latest buzzword that tried to overthrow the dominance of relational databases. NoSQL refers not to a single technology but a loose set of ideas around new data models, schema flexibility, scalability, and a move toward open source licensing models. Some databases branded themselves as **NewSQL**, reflecting their aim to provide the scalability of NoSQL systems along with the data model and transactional guarantees of traditional relational databases. NoSQL and NewSQL ideas have been very influential in the design of data systems, but as the principles have become widely adopted, use of those terms has faded.

One lasting effect of the NoSQL movement is the popularity of the document model, which usually represents data as JSON. This model was originally popularized by specialized document databases such as MongoDB and Couchbase, although most relational databases have now also added JSON support. Compared to relational tables, which are often seen as having a rigid and inflexible schema, JSON documents are thought to be more flexible.

### The Object-Relational mismatch

Much application development today is done in object-oriented programming languages, which leads to a common criticism of the SQL data model: if data is stored in relational tables, an awkward translation layer is required between the objects in the application code and the database model of tables, rows, and columns. The disconnect between the models is sometimes called an impedance mismatch.

Object-relational mapping (ORM) frameworks like ActiveRecord and Hibernate reduce the amount of boilerplate code required for this translation layer, but they are often criticized as they can be complex and are suited mostly for OLTP application development (not for analytics or noSQL use cases)

### The document data model for one-to-many relationships

Lets assume you are trying to model a LinkedIn profile. Most people have had more than one job (position) in their career, and people may have varying numbers of periods of education and any number of pieces of contact information. One way of representing such one-to-many relationships is to put positions, education, and contact information in separate tables, each with a foreign-key reference to the users table. Another way of representing the same information, which is perhaps more natural and maps more closely to an object structure in application code, is as a JSON document. The JSON models helps with data locality and avoids messy multiway joins between a table and its subordinate tables. 

A one-to-many relationship is sometimes called one-to-few, since a résumé typically has a small number of positions. If you have a genuinely large number of related items—say, comments on a celebrity’s social media post, of which there could be many thousands—embedding them all in the same document may be too unwieldy, so the relational approach is preferable.

### Normalization, Denormalization, and Joins

Normalization allows you to store the required information in one place and reference it in other places through an ID. If you instead prefer to store the required information everywhere leading to duplication then you are using denormalization. The advantage of using an ID is that because it has no meaning to humans, it never needs to change: the ID can remain the same even if the information it identifies changes. Anything that is meaningful to humans may need to change sometime in the future—and if that information is duplicated, all the redundant copies will need to be updated. That requires more code, more write operations, and more disk space, and it risks inconsistencies (as some copies of the information are updated but others aren’t).

The downside of a normalized representation is that every time you want to display a record containing an ID, you have to do an additional lookup to resolve the ID into something human-readable. In a relational data model, this is done using a join.

Document databases can store both normalized and denormalized data, but they are often associated with denormalization—partly because the JSON data model makes it easy to store additional denormalized fields, and partly because the weak support for joins in many document databases makes normalization inconvenient. Some document databases don’t support joins at all, so you have to perform them in application code—that is, you first fetch a document containing an ID, then perform a second query to resolve that ID into another document.

As a general principle, normalized data is usually faster to write (since there is only one copy) but slower to query (since it requires joins); denormalized data is usually faster to read (fewer joins) but more expensive to write (more copies to update, more disk space used).

Normalization tends to be better for OLTP systems, where both reads and updates need to be fast; analytical systems often fare better with denormalized data, since they perform updates in bulk and the performance of read-only queries is the dominant concern. In systems of small to moderate scale, a normalized data model is often best because you don’t have to worry about keeping multiple copies of the data consistent with one another, and the cost of performing joins is acceptable. However, in very large-scale systems, the cost of joins can become problematic.

### Many-to-one and many-to-many relationships

In a relational model, many-to-many / many-to-one relationships are usually represented as an associative table, or join table. Many-to-many relationships often need to be queried in “both directions”—for example, finding all the organizations that a particular person has worked for, and finding all the people who have worked at a particular organization. The associative/join table works in this scenario because it holds both IDs. 

### Stars and Snowflakes: Schemas for Analytics

A star schema is built around a central fact table surrounded by dimension tables. At the center of the schema is a so-called fact table, and each row of the fact table represents an event that occurred at a particular time (for example, a customer's purchase of a product). The fact table links out to dimension tables that give context: other columns in the fact table are foreign-key references to other tables, called dimension tables, and as each row in the fact table represents an event, the dimensions represent the who, what, where, when, how, and why of the event. It gets its name from its shape: the name star schema comes from the fact that when the table relationships are visualized, the fact table is in the middle, surrounded by its dimension tables; the connections to these tables are like the rays of a star.

The snowflake schema is essentially a more normalized variant where the dimensions are further broken into subdimensions. Snowflake schemas are more normalized than star schemas, but star schemas are often preferred because they are simpler for analysts to work with.

Some data warehouse schemas take denormalization even further and leave out the dimension tables entirely, folding the information in the dimensions into denormalized columns in the fact table instead (essentially, precomputing the join between the fact table and the dimension tables). This approach is known as one big table (OBT), and while it requires more storage space, it sometimes enables faster queries. 

### When to use which model?

The main arguments in favor of the document data model are schema flexibility, better performance due to locality, and that for some applications it is closer to the object model used by the application. The relational model counters by providing better support for joins and many-to-one and many-to-many relationships.

If the data in your application has a document-like structure (i.e., a tree of one-to-many relationships, where typically the entire tree is loaded at once), then it’s probably a good idea to use a document model. If you need to reference nested items then a relational approach is better as in a document model, the entire document will have to be loaded. 

Document databases are sometimes called schemaless, but that’s misleading as the code that reads the data usually assumes some kind of structure—that is, there is an implicit schema, but it is not enforced by the database. A more accurate term is schema-on-read (the structure of the data is implicit and interpreted only when the data is read), in contrast with schema-on-write (the traditional approach of relational databases, where the schema is explicit and the database ensures that all data conforms to it when the data is written). Enforcement of schemas in databases is a contentious topic, and in general there’s no clear winner.

Storing related data together for locality is not limited to the document model. For example, Google’s Spanner database offers the same locality properties in a relational data model, by allowing the schema to declare that a table’s rows should be interleaved (nested) within a parent table. Oracle allows the same thing, using a feature called multi-table index cluster tables. The wide-column data model popularized by Google’s Bigtable and used, for example, in HBase and Accumulo has column families, which have a similar purpose of managing locality.

Most relational databases are queried using SQL, but document databases are more varied. Some allow only key-value access by primary key, while others also offer secondary indexes to query for values inside documents, and some provide rich query languages. 
