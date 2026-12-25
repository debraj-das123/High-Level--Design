# Distributed Database

These topics are closely connected:
1. Database Sharding – How do we distribute a large database across multiple servers?
2. Database Partitioning – How do we divide a large dataset into smaller parts?
3. Consistent Hashing – How do we distribute data across servers and minimize redistribution when servers change?
4. Database Consistency – How do we ensure that distributed database nodes return correct and consistent data?
We'll study each concept from beginner level to HLD interview level, with architecture diagrams, examples, trade-offs and interview questions.

First, understand this overall picture:

*dev.to*

```mermaid
flowchart TD
    App[Application] --> Router[Database Router]
    Router --> Server1[(Database Server 1<br/>0-33M users)]
    Router --> Server2[(Database Server 2<br/>33-66M users)]
    Router --> Server3[(Database Server 3<br/>66-100M users)]
```

## 1. What is a Distributed Database?

A distributed database is a database system in which data is stored across multiple interconnected machines or database servers.

Instead of storing all application data on one server, we distribute the data across multiple servers.

Example:

Suppose you're building an e-commerce application with 100 million users.

Initially:
```text
             Application
                  |
                  v
             Database
             100M Users
```

Problems:
- Database storage grows.
- Queries become expensive.
- CPU and memory usage increase.
- A single server can become a bottleneck.
- Scaling becomes difficult.

We can distribute the data:
```text
              Application
                   |
             Database Router
                   |
          +--------+--------+
          |        |        |
          v        v        v
       Server 1 Server 2 Server 3
       0-33M    33-66M   66-100M
```

Now each server stores only a portion of the total data.

This is the basic idea behind distributed database architecture.

Main objectives:
- Horizontal scalability.
- High availability.
- Fault tolerance.
- Better performance.
- Geographic distribution.
- Managing large datasets.

## 2. Database Partitioning
Let's start with partitioning because it is the foundation of sharding.

Database Partitioning means dividing a large database table into smaller, manageable pieces called partitions.

Suppose you have a table:

**users**

| User ID | Name | Country |
| --- | --- | --- |
| 1 | Rahul | India |
| 2 | Alex | USA |
| 3 | John | Germany |
| 4 | David | India |
| 5 | Peter | USA |
| 6 | Sam | Germany |

Imagine this table has 100 million records.

Instead of managing everything as one large table, we can divide it into partitions.
### 2.1 Types of Database Partitioning
There are three important types.

#### A. Horizontal Partitioning
Horizontal partitioning divides a table into smaller tables containing different rows.

Each partition has the same columns but different records.

Example:

*blog.bytebytego.com*


```text
Original Users Table
       100M Rows
           |
     Partitioning
           |
     +-----+-----+
     |     |     |
     v     v     v
    P1    P2    P3
   33M   33M   34M
```

Each partition contains a different subset of users.

When do we use it?
- Large user tables.
- Orders tables.
- Transaction tables.
- Log tables.
#### B. Vertical Partitioning
Vertical partitioning divides a table based on columns.

Suppose you have a users table:

| ID | Name | Email | Password | Profile Image | Address |
| --- | --- | --- | --- | --- | --- |

Some columns are frequently accessed, while others are rarely accessed.

We can separate them:

*medium.com*


```text
Users Table
     |
     +---------------------+
     |                     |
     v                     v
User Basic Table      User Details Table
----------------      ------------------
ID                    ID
Name                  Profile Image
Email                 Address
Password
```

The user ID connects both tables.

When do we use it?
- Separating frequently accessed and rarely accessed columns.
- Large text or blob fields.
- Improving access patterns.
- Separating sensitive information.
Important: Vertical partitioning is not the same as database normalization, although both may involve splitting columns into different tables.

#### C. Range Partitioning
In range partitioning, we divide records according to a range of values.

Example: An orders table.
```text
Orders Table
     |
     +-----------------------+
     |           |           |
     v           v           v
 Partition 1  Partition 2  Partition 3

 2024 Orders   2025 Orders   2026 Orders
```

For example:

| Partition | Condition |
| --- | --- |
| P1 | Order date in 2024 |
| P2 | Order date in 2025 |
| P3 | Order date in 2026 |

This is useful for:
- Time-series data.
- Historical orders.
- Logs.
- Analytics.
#### D. List Partitioning
Records are divided according to specific values.

Example:
Partition 1: India
Partition 2: USA
Partition 3: Germany


A record is assigned according to its country.
#### E. Hash Partitioning
A hash function is applied to a partition key to decide which partition receives a record.

For example:
```java
int partition = userId.hashCode() % 4;
```

This distributes records based on the hash value.

We'll explore hashing in detail later.
### Partitioning quick comparison

| Type | Based on | Example |
| --- | --- | --- |
| Horizontal | Rows | Different user IDs |
| Vertical | Columns | Basic vs profile data |
| Range | Value ranges | Orders by year |
| List | Specific values | Country |
| Hash | Hash function | User ID hash |

## 3. Database Sharding
Now comes one of the most important HLD concepts.

Database Sharding is a technique of horizontally distributing a database's data across multiple independent database servers called shards.

Each shard stores a subset of the complete dataset.

Think of it this way:
- Partitioning divides data into smaller parts.
- Sharding distributes those parts across different database servers.

### Example: E-commerce application
Suppose you have 100 million users.

A single database server is struggling to handle all the requests.

We decide to create four shards.
*designgurus.substack.com*


```text
              Client
                |
                v
          Spring Boot API
                |
                v
          Shard Router
                |
       +--------+--------+
       |        |        |
       v        v        v
    Shard 1  Shard 2  Shard 3  Shard 4
    1-25M    25-50M   50-75M   75-100M
```

For example:

| Shard | User IDs |
| --- | --- |
| Shard 1 | 1–25 million |
| Shard 2 | 25–50 million |
| Shard 3 | 50–75 million |
| Shard 4 | 75–100 million |

Now, when a user requests their profile, the application determines which shard contains that user's data.
How does the application find the correct shard?
We use something called a Shard Key.

A shard key is the field used to determine where a record should be stored.

Examples:
- userId
- customerId
- orderId
- tenantId
- regionId
Let's take userId as our shard key.

Suppose:
User ID = 105


The application calculates the appropriate shard and sends the query there.
```text
GET /users/105
       |
       v
   Shard Router
       |
       v
   Shard 2
       |
       v
  Return User Data
```

The router avoids querying every database server.
### 3.1 Types of Sharding Strategies
There are four important strategies.

#### A. Range-Based Sharding
Data is distributed according to ranges of shard-key values.

Example:

```text
Shard 1: User ID 1 - 1000
Shard 2: User ID 1001 - 2000
Shard 3: User ID 2001 - 3000
```

*pradyumnachippigiri.dev*


Advantages:
- Simple to implement.
- Range queries are easier.
- Data retrieval by range can be efficient.
Disadvantages:
- Uneven distribution is possible.
- Hotspots can occur.
- One shard might receive much more traffic than others.

Example of a hotspot:

Suppose most new users have IDs between 9000 and 10000.

The shard containing that range may receive excessive traffic.
#### B. Hash-Based Sharding
Here, we use a hash function to determine the shard.

Formula:
\[
Shard = hash(shardKey) \bmod N
\]

Where:
- hash() = Hash function.
- shardKey = User ID.
- N = Number of shards.
Example:

```text
User ID = 105
Number of Shards = 4

hash(105) = 105

105 % 4 = 1
```

Therefore, the user goes to Shard 1 if we use zero-based shard numbering.

*blog.bytebytego.com*


Advantages:
- Generally distributes data more evenly when the hash function and key distribution are appropriate.
- Reduces sequential range hotspots.
- Simple routing.
Disadvantages:
- Range queries become difficult.
- Adding or removing shards can require significant data redistribution with simple modulo hashing.
- Choosing a poor shard key can still cause hotspots.
#### C. Directory-Based Sharding
In this approach, we maintain a lookup service or mapping table that tells us which shard contains a particular record.

Example:
```text
       Shard Lookup Service
               |
        +------+------+
        |             |
        v             v
    User 101       User 205
    Shard 1        Shard 3
```

A mapping table might look like this:

| User ID | Shard |
| --- | --- |
| 101 | Shard 1 |
| 205 | Shard 3 |
| 305 | Shard 2 |

When a request arrives, the router checks the mapping and finds the correct shard.

Advantages:
- Flexible data placement.
- Easy to move selected users between shards.
- Doesn't require a fixed mathematical mapping.
Disadvantages:
- Lookup service becomes important infrastructure.
- Mapping needs to remain consistent.
- Lookup can add latency.
#### D. Geographic Sharding
Data is distributed according to geographical regions.

Example:
```text
India Users   -> India Database
USA Users     -> USA Database
Germany Users -> Germany Database
```

*docs.yugabyte.com*


Advantages:
- Lower regional latency.
- Supports data residency requirements.
- Regional isolation.
Disadvantages:
- Cross-region queries become difficult.
- Data synchronization becomes more complicated.
- Users moving between regions need careful handling.
### 3.2 What is a Hot Shard?
A hot shard is a database shard that receives significantly more traffic or workload than other shards.

Example:
```text
Shard 1: 20% traffic
Shard 2: 25% traffic
Shard 3: 50% traffic  <-- Hot shard
Shard 4: 5% traffic
```

Why does this happen?
- Poor shard key selection.
- Uneven data distribution.
- Some users generate excessive traffic.
- Popular products or tenants create concentrated workloads.
Solutions:
- Choose a better shard key.
- Use hashing.
- Introduce more granular partitions.
- Split hot shards.
- Cache frequently accessed data.
- Isolate exceptionally large tenants.
## 4. Consistent Hashing
Bro, this is a very important distributed systems interview topic.

Before understanding consistent hashing, let's understand the problem with normal hash-based sharding.
### 4.1 Problem with Normal Hashing
Suppose we have four database servers.

We use:
\[
Shard = hash(userId) \bmod N
\]

Initially:
```text
N = 4
```

Now suppose a user has:
User ID = 105


For simplicity:
\[
105 \bmod 4 = 1
\]

The user is stored in Shard 1.

Now our application grows.

We add another database server.
N = 5


Now:
\[
105 \bmod 5 = 0
\]

The user should now be stored in Shard 0.

But the same problem occurs with many other users.

Adding one server can change the destination of a large proportion of keys.

This creates massive data redistribution.

That is the problem consistent hashing helps solve.
### 4.2 What is Consistent Hashing?
Consistent Hashing is a hashing technique that distributes keys across multiple nodes while minimizing the number of keys that need to move when nodes are added or removed.

It is commonly used in distributed systems for:
- Database sharding.
- Distributed caching.
- Load distribution.
- Distributed storage systems.
How does it work?
Consistent hashing uses a concept called a Hash Ring.

Imagine a circular ring containing hash values.

Both database servers and data keys are mapped onto this ring using a hash function.
*msezer.dev*


Suppose we have three database nodes:
```text
Node A
Node B
Node C
```

Each node gets a position on the hash ring.

Now suppose a user key is hashed.

The system follows this rule:

Move clockwise from the key's position until you reach the first database node. That node owns the key.

Example:
```text
User Key = 105

Hash(105) = 250

Clockwise search:

250 -----> Node B

Therefore:
User 105 is stored in Node B.
```

#### Step-by-step example
Step 1: Create a hash ring.
```text
       Node A
          |
          |
Node C -- RING -- Node B
```

Step 2: Place data keys on the ring.
```text
Key 101
Key 102
Key 103
Key 104
```

Step 3: Assign each key to the next node clockwise.

Each key belongs to the first node encountered in the clockwise direction.

Step 4: Add a new database node.

Suppose Node D is added.
*designgurus.substack.com*


Only the keys in the affected section of the ring need to move to the newly added node.

The majority of the other keys remain assigned to their existing nodes.

This is the biggest advantage of consistent hashing.
### 4.3 What are Virtual Nodes?
Now comes an important interview question.

Suppose we have three physical database servers.

If each server has only one position on the hash ring, the distribution may be uneven.

To solve this, we use Virtual Nodes (VNodes).

Instead of assigning one position to each physical server, we assign multiple positions.

Example:
```text
Physical Node A:
  A1, A2, A3, A4

Physical Node B:
  B1, B2, B3, B4

Physical Node C:
  C1, C2, C3, C4
```

*medium.com*


All virtual nodes belonging to one physical server point to that server.

Advantages of Virtual Nodes:
1. Better distribution of keys.
2. More balanced workload.
3. Easier addition of new servers.
4. Better load balancing.
5. More flexibility when servers have different capacities.
### Normal Hashing vs Consistent Hashing

| Feature | Normal Modulo Hashing | Consistent Hashing |
| --- | --- | --- |
| Mapping | hash(key) % N | Hash ring |
| Adding node | Many keys may move | Usually fewer keys move |
| Removing node | Many keys may move | Only affected keys move |
| Load distribution | Depends on hash/key distribution | Improved using virtual nodes |
| Complexity | Simple | More complex |

**Interview question: Why is consistent hashing important in distributed databases?**

Answer:

Consistent hashing minimizes data redistribution when database nodes are added or removed. It improves scalability and makes the distributed system easier to expand without remapping almost every key.

One important detail: Consistent hashing reduces the amount of data that needs reassignment, but it does not automatically migrate data, guarantee perfect balance, or solve replication and consistency problems. Those need separate mechanisms.
## 5. Database Consistency in Distributed Systems
Now let's discuss consistency.

This is one of the most important distributed system concepts.

Database Consistency means ensuring that database operations behave according to the defined correctness and consistency guarantees of the system.

In a distributed database, data may exist on multiple nodes.

The challenge is ensuring that clients observe data according to the consistency model promised by the system.
### Example
Suppose we have two database replicas:
```text
Primary DB
Balance = ₹10,000

Replica DB
Balance = ₹10,000
```

A user withdraws ₹2,000.

```text
Primary:
Balance = ₹8,000
```

But replication has not completed.

```text
Replica:
Balance = ₹10,000
```

Now, if a user reads from the replica, they see an old balance.

This creates a consistency problem.
### 5.1 Strong Consistency
Strong consistency is a broad term commonly used to describe systems where reads observe sufficiently recent committed writes according to the system's guarantees.

A particularly strong model is Linearizability.

With linearizability, each operation appears to take effect atomically at some point between its invocation and completion, respecting real-time ordering.

Example:
```text
Initial Balance = ₹10,000

Withdraw ₹2,000

Write Success

Next Read = ₹8,000
```

The next read must reflect the completed withdrawal.

Where is it useful?
- Financial balances.
- Inventory reservation.
- Account ownership.
- Critical transaction processing.
### 5.2 Eventual Consistency
In eventual consistency, if no new updates occur and the system continues operating and synchronizing, replicas will eventually converge to the same value.

Example:
Initially:
```text
Primary = 100
Replica = 100

Update:

Primary = 80
Replica = 100

After replication:

Primary = 80
Replica = 80
```

*hackernoon.com*


Where is it useful?
- Social media likes.
- View counts.
- Product reviews.
- News feeds.
- Analytics dashboards.
### 5.3 Read-Your-Writes Consistency
This guarantees that after a client successfully writes data, subsequent reads by that same client will reflect that write.

Example:
1. User changes profile name to Debraj.
2. Update succeeds.
3. User opens the profile.
4. User sees Debraj, not the previous name.
One implementation is to route that user's subsequent reads to the primary until the replica catches up.
### 5.4 Monotonic Read Consistency
This guarantees that once a client has observed a particular version of data, subsequent reads by that client will not return an older version.

Example:
```text
First Read: Version 5
Second Read: Version 5
Third Read: Version 6
```

Valid.

But this is not valid:
```text
First Read: Version 6
Second Read: Version 4
```

The client has moved backwards.
### 5.5 Consistent Prefix Reads
This guarantees that clients see updates in a causally meaningful order.

Example:

A user sends a message, then another user replies.

A client shouldn't see the reply without seeing the original message if the system promises consistent prefix visibility.
### Consistency models comparison

| Model | Main guarantee |
| --- | --- |
| Strong / Linearizable | Operations respect real-time ordering |
| Eventual | Replicas eventually converge |
| Read-your-writes | Client sees its own completed writes |
| Monotonic reads | Client doesn't move backwards |
| Consistent prefix | Updates are observed in causal order |
Important interview distinction: Eventual consistency, linearizability and read-your-writes are consistency models or guarantees. ACID consistency is a different concept referring to database constraints and valid state transitions.