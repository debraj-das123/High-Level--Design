# Database Indexing

> A practical guide to how database indexes work, when to use them, and how to reason about their trade-offs in system design.

Indexes make it possible to find rows without scanning an entire table. They can dramatically improve read performance, but they consume storage and add work to writes. Good indexing starts with the queries an application actually runs.

## Contents

1. [What is an index?](#1-what-is-an-index)
2. [How does an index work?](#2-how-does-an-index-work)
3. [Common index types](#3-common-index-types)
4. [Composite indexes and column order](#4-composite-indexes-and-column-order)
5. [Covering indexes](#5-covering-indexes)
6. [Index trade-offs](#6-index-trade-offs)
7. [When should you add an index?](#7-when-should-you-add-an-index)
8. [A system-design example](#8-a-system-design-example)
9. [How to check whether an index is used](#9-how-to-check-whether-an-index-is-used)
10. [Interview takeaways](#10-interview-takeaways)

---

## 1. What is an index?

Imagine a `users` table with one million rows. To find a user by email, the database could check each row:

```sql
SELECT *
FROM users
WHERE email = 'rahul@gmail.com';
```

Without a useful index, the database may perform a **full table scan**:

```mermaid
flowchart LR
    Q["Query: email = rahul@gmail.com"] --> R1["Check row 1"]
    R1 --> R2["Check row 2"]
    R2 --> R3["Check row 3"]
    R3 --> MORE["..."]
    MORE --> RN["Check row N"]
    RN --> MATCH["Matching row"]
```

If the matching row is near the end—or does not exist—the database may need to examine a large part of the table.

An index is an additional data structure, maintained by the database, that helps it locate rows more efficiently. For example:

```sql
CREATE INDEX idx_users_email
ON users (email);
```

The database can search the index for the email and use the matching entry to find the row:

```mermaid
flowchart LR
    Q["Query: email = rahul@gmail.com"] --> IDX["Email index"]
    IDX --> LOC["Matching key and row locator"]
    LOC --> ROW["Fetch matching user row"]
```

> **Interview definition:** A database index is an auxiliary data structure that helps the database find rows without scanning the whole table.

An index can help with filtering, joins, ordering, and uniqueness checks. Whether it is useful depends on the query, data distribution, and database query plan.

---

## 2. How does an index work?

Relational databases commonly use **B-Tree-family indexes** for general-purpose lookups. A balanced tree keeps keys ordered and lets the database narrow the search at each level.

Here is a simplified example of searching for `80`:

```mermaid
flowchart TD
    ROOT["50"] -->|"80 > 50"| RIGHT["70 | 80"]
    ROOT -->|"80 < 50"| LEFT["10 | 20 | 30 | 40"]
    RIGHT --> FOUND["Found: 80"]
```

The search follows the relevant branch rather than checking every key. Real database indexes are stored in pages and have more detail than this illustration.

### B-Tree and B+ Tree basics

In a typical B+ Tree index:

- **Internal pages** contain separator keys and pointers to child pages.
- **Leaf pages** contain indexed keys and row references (or the row data, depending on the database).
- **Leaf pages are ordered and linked**, which supports efficient range scans.
- The tree remains balanced, so searches have a predictable number of page visits.

High fan-out means each page can point to many child pages, keeping the tree relatively shallow and reducing disk-page reads.

### Simplified complexity

| Operation | Typical model |
| :--- | :--- |
| Full table scan | `O(N)` |
| B-Tree point lookup | `O(log N)` |
| B-Tree range lookup | `O(log N + K)` |

Here, `N` is the number of rows and `K` is the number of matching rows. These are simplified models—not performance guarantees. Caching, selectivity, page layout, row fetches, and the optimizer's plan all matter.

---

## 3. Common index types

### Primary-key index

A primary key uniquely identifies a row. Databases create an index to enforce primary-key uniqueness and support lookups by that key.

```sql
CREATE TABLE users (
    id BIGINT PRIMARY KEY,
    name VARCHAR(100),
    email VARCHAR(100)
);
```

The physical behavior differs by database:

- **MySQL InnoDB:** The primary key is the clustered index; table rows are organized by the primary key.
- **PostgreSQL:** A primary key is enforced by a unique B-Tree index, but the table is not automatically kept physically clustered by that index.

### Secondary index

A secondary index is an index on a non-primary-key column:

```sql
CREATE INDEX idx_users_email
ON users (email);
```

It can help queries such as:

```sql
SELECT *
FROM users
WHERE email = 'rahul@gmail.com';
```

### Unique index

A unique index prevents duplicate values and can also support lookups:

```sql
CREATE UNIQUE INDEX idx_users_unique_email
ON users (email);
```

The treatment of `NULL` values in unique indexes differs among database systems. Check the behavior of the specific database you use.

---

## 4. Composite indexes and column order

A **composite index** contains more than one column. It is useful when queries commonly filter or sort by a combination of fields.

Suppose an application often runs:

```sql
SELECT *
FROM orders
WHERE user_id = 101
  AND status = 'PAID';
```

An index can be created for that access pattern:

```sql
CREATE INDEX idx_orders_user_status
ON orders (user_id, status);
```

For a B-Tree index on `(user_id, status)`, the keys are ordered by `user_id` first, then by `status` within each `user_id`:

```mermaid
flowchart LR
    IDX["Index: (user_id, status)"] --> U101["user_id = 101"]
    IDX --> U102["user_id = 102"]
    IDX --> U103["user_id = 103"]
    U101 --> P1["PAID → matching orders"]
    U101 --> P2["PENDING → matching orders"]
```

### The leftmost-prefix rule

| Query predicate | Can this index help? |
| :--- | :--- |
| `WHERE user_id = 101` | Yes |
| `WHERE user_id = 101 AND status = 'PAID'` | Yes |
| `WHERE status = 'PAID'` | Generally not for an efficient lookup using the leading key |

The index is ordered first by `user_id`, so a search on `status` alone cannot directly narrow to one contiguous section in the same way. The optimizer may still choose other plans in some circumstances.

**Column order matters.** Choose it based on real query patterns, including filter predicates, sort order, and selectivity—not just the order columns happen to appear in the SQL statement.

---

## 5. Covering indexes

If a query needs only columns already present in an index, the database may answer it from the index without fetching the full table row. This is called a **covering index**; in PostgreSQL, the plan may show an **Index Only Scan**.

For example:

```sql
SELECT name, email
FROM users
WHERE email = 'rahul@gmail.com';
```

In PostgreSQL, an index can include `name` as a non-key column:

```sql
CREATE INDEX idx_users_email_covering
ON users (email)
INCLUDE (name);
```

An index-only scan can still require heap visibility checks, depending on PostgreSQL's visibility map and table activity. Covering indexes also make the index larger, so use them for measured, important query patterns.

---

## 6. Index trade-offs

Indexes are not free:

1. **Storage:** Each index takes additional disk space and memory when cached.
2. **Insert overhead:** New rows must be added to relevant indexes.
3. **Update overhead:** Changing an indexed value may require index maintenance.
4. **Delete overhead:** Deleted rows affect index entries and may require cleanup.
5. **Maintenance:** Depending on the database and workload, indexes may need vacuuming, rebuilding, or other maintenance.

For example, adding unnecessary indexes to an e-commerce database with millions of users, orders, and products can increase storage needs and slow writes.

> **Design principle:** Create indexes to serve important query patterns—not simply because a column exists.

---

## 7. When should you add an index?

Start by identifying common, latency-sensitive queries. Consider indexing columns that are frequently used in:

- `WHERE` predicates
- `JOIN` conditions
- `ORDER BY` clauses
- Uniqueness constraints

Then verify that the index helps the actual workload. A low-cardinality column—such as a boolean `is_active`—may not be selective enough for an index to help queries that return a large fraction of the table. A partial or composite index may still be useful for a narrower query.

| Column or query pattern | Index guidance | Why |
| :--- | :--- | :--- |
| `user_id` lookup | Often useful | Commonly used to find a user's records |
| `email` lookup | Often useful | Login lookup; may also need uniqueness |
| `order_id` lookup | Often useful | Direct order retrieval; often the primary key |
| `status` alone | Workload-dependent | Low cardinality can mean many matching rows |
| `created_at` range or sort | Workload-dependent | Useful for time filtering and ordering |
| Long `description` search | Consider full-text search | A normal B-Tree may not fit text-search semantics |

There is no universal rule based only on the column name. Table size, value distribution, query frequency, and write volume all matter.

---

## 8. A system-design example

Suppose a hospital application frequently fetches appointments for a doctor on a specific date:

```sql
SELECT *
FROM appointments
WHERE doctor_id = 101
  AND appointment_date = '2026-12-22';
```

A matching composite index could be:

```sql
CREATE INDEX idx_appointments_doctor_date
ON appointments (doctor_id, appointment_date);
```

This can reduce the rows examined for that access pattern, improving query latency and reducing database work under suitable workloads. The index should be confirmed against representative data and the actual query plan.

Indexing is one part of database performance. Depending on the bottleneck, a system may also need query optimization, caching, connection pooling, partitioning, or read replicas.

---

## 9. How to check whether an index is used

In PostgreSQL, inspect the plan with:

```sql
EXPLAIN ANALYZE
SELECT *
FROM users
WHERE email = 'rahul@gmail.com';
```

Common plan nodes include:

| Plan node | Meaning |
| :--- | :--- |
| `Seq Scan` | Reads the table sequentially |
| `Index Scan` | Uses an index to find rows, then may fetch table data |
| `Index Only Scan` | May return the requested values directly from the index |
| `Bitmap Index Scan` | Finds matching row locations, often followed by a bitmap heap scan |

Creating an index does **not** guarantee that the database will use it. The query optimizer chooses a plan based on statistics, estimated cost, and other factors. A sequential scan can be the right choice when a query returns many rows or the table is small.

---

## 10. Interview takeaways

- An index speeds up selected reads by adding a structure the database must maintain.
- B-Tree-family indexes are common for equality, ordering, and range queries.
- Composite index order matters; leftmost-prefix behavior is important.
- Indexes can improve reads but add storage and write/maintenance costs.
- Low selectivity can make an index less useful, but the query and data distribution determine the outcome.
- Use the execution plan to check the optimizer's choice; do not assume an index is being used.
- Design indexes from measured query patterns and verify them with representative workloads.
