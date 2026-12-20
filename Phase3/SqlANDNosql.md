# SQL vs. NoSQL Databases

> A practical system-design guide to relational and non-relational databases, data modeling, consistency, scaling, and database selection.

Databases are the system of record for applications. SQL and NoSQL are not simply two names for "traditional" and "modern" storage; they represent different data models, consistency guarantees, scaling strategies, and query patterns.

## At a glance

| Database type | Common data model | Typical strengths | Common use cases |
| :--- | :--- | :--- | :--- |
| **SQL / relational** | Tables, rows, columns, relationships | Fixed schemas, joins, constraints, transactions | Accounts, orders, payments, inventory |
| **NoSQL / non-relational** | Documents, key-value pairs, columns, or graphs | Flexible models and distributed scale for suitable workloads | Catalogs, sessions, caches, social graphs, event data |

### Contents

1. [What is a SQL database?](#1-what-is-a-sql-database)
2. [SQL architecture](#2-sql-architecture)
3. [What is a NoSQL database?](#3-what-is-a-nosql-database)
4. [Types of NoSQL databases](#4-types-of-nosql-databases)
5. [SQL vs. NoSQL](#5-sql-vs-nosql)
6. [ACID properties](#6-acid-properties)
7. [Consistency and the CAP trade-off](#7-consistency-and-the-cap-trade-off)
8. [Scaling database architectures](#8-scaling-database-architectures)
9. [When to use SQL vs. NoSQL](#9-when-to-use-sql-vs-nosql)
10. [Polyglot persistence](#10-polyglot-persistence)
11. [Common interview questions](#11-common-interview-questions)

---

## 1. What is a SQL database?

**SQL** stands for **Structured Query Language**. A SQL database is a relational database that stores data in structured tables made from rows and columns.

Most SQL databases use a predefined schema and support relationships between tables. Tables are commonly connected through primary keys and foreign keys.

### Example

**students**

| id | name | age | city |
| ---: | :--- | ---: | :--- |
| 1 | Rahul | 21 | Delhi |
| 2 | Amit | 22 | Jaipur |
| 3 | Priya | 20 | Mumbai |

- **Table:** A collection of records, such as `students`.
- **Row:** One complete record.
- **Column:** An attribute, such as `name` or `city`.
- **Primary key:** A column or set of columns that uniquely identifies a row.
- **Foreign key:** A reference to a key in another table.

### Basic SQL operations

```sql
-- Read
SELECT *
FROM students
WHERE id = 1;

-- Insert
INSERT INTO students (id, name, age, city)
VALUES (4, 'Debraj', 21, 'Jaipur');

-- Update
UPDATE students
SET age = 22
WHERE id = 4;

-- Delete
DELETE FROM students
WHERE id = 4;
```

### Common SQL databases

- PostgreSQL
- MySQL
- Microsoft SQL Server
- Oracle Database

> [!NOTE]
> SQL is both a database category and a query language. A database can support SQL while using very different internal storage and distributed architectures.

---

## 2. SQL architecture

A typical application uses a database through a connection pool. The pool reuses connections instead of opening and closing one TCP/database connection for every request.

```mermaid
flowchart LR
    C["Clients"] --> API["Application/API server"]
    API --> P["Connection pool"]
    P --> DB["SQL database"]

    DB --> T["Tables"]
    DB --> I["Indexes"]
    DB --> CT["Constraints"]

    T <--> PK["Primary keys"]
    T <--> FK["Foreign keys"]
```

### Important SQL concepts

| Concept | Purpose |
| :--- | :--- |
| Schema | Defines tables, columns, data types, and constraints |
| Constraints | Enforce rules such as uniqueness and valid references |
| Index | Speeds up reads that match indexed columns |
| Transaction | Groups multiple operations into one all-or-nothing unit |
| Join | Combines related rows from multiple tables |
| Query planner | Chooses an execution plan for a SQL query |

Indexes improve lookups but consume storage and make writes more expensive. An index on every column is therefore not always a good design.

---

## 3. What is a NoSQL database?

**NoSQL** commonly means **“Not Only SQL.”** It includes databases that use data models other than, or in addition to, relational tables.

Many NoSQL databases provide flexible schemas. For example, documents in the same collection may contain different fields:

```json
{
  "id": 1,
  "name": "Rahul",
  "age": 21,
  "city": "Delhi"
}
```

```json
{
  "id": 2,
  "name": "Amit",
  "age": 22,
  "city": "Jaipur",
  "skills": ["Java", "Spring Boot"]
}
```

Flexible schema means the database can store documents with different structures. It does not remove the need for an application-level data contract, validation, or migration strategy.

---

## 4. Types of NoSQL databases

### Document database

A document database stores self-contained records in JSON-like or BSON formats.

```json
{
  "productId": "P-101",
  "name": "Laptop",
  "price": 75000,
  "attributes": {
    "brand": "Example",
    "ram": "16 GB"
  }
}
```

**Common example:** MongoDB  
**Typical use cases:** User profiles, product catalogs, content management

### Key-value database

A key-value database maps an exact key to a value.

```text
"session:101"  →  session data
"cart:101"     →  cart items
"limit:user:42" → request count
```

**Common example:** Redis  
**Typical use cases:** Caching, sessions, counters, rate limiting

### Column-family database

A column-family database stores and distributes data in structures optimized for large-scale reads and writes across a cluster.

**Common example:** Apache Cassandra  
**Typical use cases:** High-volume event data, telemetry, time-series workloads

### Graph database

A graph database stores nodes and relationships as first-class entities.

```mermaid
flowchart LR
    A["User: Priya"] -->|"FRIEND"| B["User: Amit"]
    B -->|"FOLLOWS"| C["Topic: System Design"]
    A -->|"LIKES"| C
```

**Common example:** Neo4j  
**Typical use cases:** Social networks, recommendation engines, fraud and relationship analysis

---

## 5. SQL vs. NoSQL

| Feature | SQL | NoSQL |
| :--- | :--- | :--- |
| Database type | Relational | Non-relational or multi-model |
| Common data structure | Tables with rows and columns | Documents, key-value pairs, column families, or graphs |
| Schema | Generally predefined and enforced | Often flexible, enforced by application or database rules |
| Relationships | Joins and foreign keys | Embedding or references, depending on the database |
| Scaling | Vertical scaling is common; distributed SQL and sharding are also possible | Often designed for horizontal distribution |
| Transactions | Strong ACID support is widely available | Varies by database and operation |
| Query language | Standard SQL with database-specific extensions | Database-specific APIs and query languages |
| Best fit | Strong constraints, joins, and transactional data | Specific access patterns, flexible data, or distributed workloads |

> [!IMPORTANT]
> SQL vs. NoSQL is a database-model decision, not a guarantee of performance or scalability.
>
> - SQL databases can scale horizontally.
> - NoSQL databases can support transactions.
> - NoSQL does not automatically mean better performance.

---

## 6. ACID properties

**ACID** describes guarantees for database transactions:

- **Atomicity**
- **Consistency**
- **Isolation**
- **Durability**

### Real-world example: account transfer

Account A and Account B initially contain ₹5,000 and ₹2,000.

The application transfers ₹1,000:

1. Debit ₹1,000 from Account A.
2. Credit ₹1,000 to Account B.

```mermaid
flowchart LR
    T["Transfer ₹1,000"] --> A["Debit Account A"]
    T --> B["Credit Account B"]
    A --> C{"Both steps succeed?"}
    B --> C
    C -- "Yes" --> D["Commit: ₹4,000 + ₹3,000"]
    C -- "No" --> E["Rollback: ₹5,000 + ₹2,000"]
```

| Property | Meaning |
| :--- | :--- |
| **Atomicity** | Both operations succeed, or the transaction rolls back to prevent a partial update |
| **Consistency** | Constraints and database rules remain valid before and after the transaction |
| **Isolation** | Concurrent transactions do not expose results in ways that violate the selected isolation level |
| **Durability** | A committed transaction remains recorded according to the database's durability guarantees |

### Transaction isolation

Isolation levels control how concurrent transactions observe data. Common concerns include dirty reads, non-repeatable reads, and phantom rows.

Stronger isolation is generally easier to reason about but may reduce concurrency or add locking and validation overhead. The chosen isolation level should match application requirements.

---

## 7. Consistency and the CAP trade-off

Distributed databases must continue operating across failures and network partitions.

```mermaid
flowchart TD
    P["Network partition"] --> CP["CP: consistency + partition tolerance"]
    P --> AP["AP: availability + partition tolerance"]
    CP --> Q1["May reject or delay operations"]
    AP --> Q2["May return stale or divergent results"]
```

| Guarantee | Meaning |
| :--- | :--- |
| **Consistency** | Reads observe the expected latest or accepted version of data |
| **Availability** | The system responds to requests |
| **Partition tolerance** | The system continues operating despite communication failures between nodes |

The CAP theorem is not a permanent database label. In practice, a system may provide different guarantees for different operations and regions.

Consistency can also be understood as:

- **Strong consistency:** A read sees the latest acknowledged write.
- **Eventually consistent:** A read may temporarily see an older value, but replicas converge when updates stop.
- **Session consistency:** Reads within a client session include that client's previous writes.

> [!TIP]
> In interviews, explain the trade-off for the required operation rather than simply saying "the database is strongly consistent" or "it is eventually consistent."

---

## 8. Scaling database architectures

### Vertical scaling

Vertical scaling adds CPU, memory, or faster storage to one database server.

**Advantages**
- Simple operations
- No application-level sharding
- Strong transactions remain easier to manage

**Limitations**
- Hardware limits
- Single-node cost
- The node can still become a failure domain

### Replication

Replication copies data between database nodes.

```mermaid
flowchart LR
    W["Application writes"] --> P["Primary"]
    P --> R1["Read replica 1"]
    P --> R2["Read replica 2"]
    R["Application reads"] --> R1
    R["Application reads"] --> R2
```

Replication improves read throughput and may provide failover. Replicas can lag behind the primary, so read-after-write behavior must be considered.

### Sharding

Sharding partitions rows or documents across multiple database nodes.

```mermaid
flowchart LR
    APP["Application"] --> RT["Shard router"]
    RT -->|"userId 1–999"| S1["Shard 1"]
    RT -->|"userId 1000–1999"| S2["Shard 2"]
    RT -->|"userId 2000–2999"| S3["Shard 3"]
```

A shard key should:

- Spread writes and storage evenly
- Match frequent query patterns
- Avoid highly skewed or "hot" values
- Be stable, rather than changing with frequently updated data

Poor sharding keys create hot shards, cross-shard queries, expensive migrations, and operational complexity.

### Partitioning

Partitioning splits a large table or dataset into partitions, often to improve management and query pruning.

Partitioning can be:

- **Horizontal:** Split rows, such as data by month or region.
- **Vertical:** Split columns or move less-frequently used columns to another structure.

---

## 9. When to use SQL vs. NoSQL

### Prefer SQL when

- Data has strong relationships.
- Transactions affect multiple records.
- Referential integrity and constraints are important.
- Queries require flexible joins and reporting.
- Read-after-write consistency is required.

### Prefer NoSQL when

- A specific access pattern is more important than general-purpose joins.
- Documents or records naturally have different fields.
- A key-value lookup can serve a high-throughput workload.
- The database must distribute large volumes of data across nodes.
- A graph or relationship traversal is the main operation.

### E-commerce example

| Requirement | Suitable choice | Reason |
| :--- | :--- | :--- |
| User accounts | SQL | Structured records and constraints |
| Orders and payments | SQL | Multiple updates require transaction guarantees |
| Shopping cart | Redis or a document store | Fast access and short-lived or nested data |
| Product catalog | Document store or SQL | Depends on attribute flexibility and query needs |
| Social recommendations | Graph database | Relationship-heavy queries |

These are design options, not mandatory rules. A relational database can store a catalog and a shopping cart, and a NoSQL database can use carefully defined schemas.

---

## 10. Polyglot persistence

**Polyglot persistence** means choosing the database model that best fits each application responsibility instead of forcing every workload into one database.

```mermaid
flowchart LR
    U["Users"] --> API["Application services"]

    API --> SQL["PostgreSQL"]
    API --> CACHE["Redis"]
    API --> DOC["MongoDB"]
    API --> GRAPH["Neo4j"]

    SQL -->|"accounts, orders, payments"| API
    CACHE -->|"sessions, carts, counters"| API
    DOC -->|"products, content"| API
    GRAPH -->|"relationships, recommendations"| API
```

### Benefits

- Uses an appropriate data model for each workload.
- Separates transactional data from caches or specialized data.
- Allows independent scaling for different access patterns.

### Trade-offs

- More operational systems to monitor and secure.
- Data duplication and synchronization.
- Distributed consistency and failure handling.
- More complex backups, migrations, and debugging.

---

## 11. Common interview questions

### Can NoSQL support ACID transactions?

Yes. Some NoSQL databases support ACID transactions for one document or within a supported scope. The exact guarantee depends on the database and transaction design.

### Can SQL databases scale horizontally?

Yes. Horizontal SQL architectures can use read replicas, sharding, distributed SQL, partitioning, or database-level routing. They often introduce additional consistency and operation complexity.

### Is MongoDB faster than PostgreSQL?

Not by default or universally. Performance depends on data modeling, indexes, query shape, workload, hardware, replication, and caching.

### Should I always denormalize NoSQL data?

No. Denormalization can reduce joins but creates duplicate data that must remain synchronized. Normalize or embed data according to read patterns and update frequency.

### Why would an application use SQL and NoSQL together?

To match different parts of the system to appropriate models. For example, PostgreSQL can manage payments while Redis caches sessions and a document database stores catalogs.

### Which is better: SQL or NoSQL?

There is no universal winner. Choose based on data relationships, consistency requirements, query patterns, scale, operational experience, and failure requirements.

> [!IMPORTANT]
> A strong system-design answer includes the access pattern and consistency requirement before choosing a database.
