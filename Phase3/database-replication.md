# Database Replication

> A system-design guide to copying data across database nodes for read scale, availability, and geographic reach—along with the consistency and failover trade-offs that come with it.

## Contents

1. [What is database replication?](#1-what-is-database-replication)
2. [Why replicate?](#2-why-replicate)
3. [Replication topologies](#3-replication-topologies)
4. [Synchronous and asynchronous replication](#4-synchronous-and-asynchronous-replication)
5. [Replication lag and read consistency](#5-replication-lag-and-read-consistency)
6. [How replication works](#6-how-replication-works)
7. [Failover and recovery](#7-failover-and-recovery)
8. [Replication vs. sharding](#8-replication-vs-sharding)
9. [E-commerce architecture example](#9-e-commerce-architecture-example)
10. [Interview takeaways](#10-interview-takeaways)

## 1. What is database replication?

**Database replication** keeps copies of data on multiple database nodes. A change made on one node is transmitted to other nodes and applied there.

In a common setup, one **primary** accepts writes and one or more **replicas** serve reads and provide recovery capacity:

```mermaid
flowchart LR
    APP["Application"] -->|Writes| PRIMARY["Primary database"]
    APP -->|Reads| ROUTER["Read router"]
    ROUTER --> REPLICA1["Read replica 1"]
    ROUTER --> REPLICA2["Read replica 2"]
    PRIMARY -->|Change stream| REPLICA1
    PRIMARY -->|Change stream| REPLICA2
```

Replication is a data-distribution mechanism, not a guarantee that every copy is instantly identical. How quickly replicas catch up depends on the database, network, workload, and replication configuration.

> **In one sentence:** Replication maintains multiple database copies so a system can distribute reads, tolerate some failures, or serve users closer to their region.

## 2. Why replicate?

| Goal | How replication helps | Important limitation |
| :--- | :--- | :--- |
| **Read scalability** | Distributes eligible reads across replicas. | A single-writer topology does not, by itself, increase write capacity. |
| **Availability** | An eligible replica may be promoted if the primary fails. | Promotion and routing must be configured; failover can take time. |
| **Geographic reach** | Regional replicas can serve reads closer to users. | Cross-region lag and consistency must be considered. |
| **Disaster recovery** | A copy in another failure domain can help restore service. | Replication can copy accidental deletes or corruption; it is not a backup. |

Replication reduces dependence on a single database node, but it does not eliminate all failure modes. The application, network, routing layer, and recovery process also need to be designed and tested.

## 3. Replication topologies

Topology describes **which nodes can accept writes and how data moves between them**. It is separate from whether replication waits for acknowledgements.

### 3.1 Single-leader (primary-replica)

One node is the write authority. Replicas receive its changes and may serve reads.

```mermaid
flowchart LR
    CLIENT["Clients"] --> APP["Application"]
    APP -->|Writes| PRIMARY["Primary"]
    APP -->|Eligible reads| R1["Replica 1"]
    APP -->|Eligible reads| R2["Replica 2"]
    PRIMARY -->|Replicate changes| R1
    PRIMARY -->|Replicate changes| R2
```

**Advantages**

- Straightforward write ownership and conflict avoidance.
- Read traffic can be spread across replicas.
- Replicas can provide candidates for failover.

**Trade-offs**

- The primary can bottleneck write throughput.
- Replica reads may be stale.
- Primary failure requires a safe promotion and connection-rerouting process.

This is a common starting point when an application needs more read capacity but can keep writes on one authoritative node.

### 3.2 Multi-leader (multi-primary)

Two or more leaders accept writes. Their changes are replicated between leaders, often across regions.

```mermaid
flowchart LR
    subgraph INDIA["India region"]
        APP_IN["Application"] --> DB_IN["Leader A"]
    end
    subgraph USA["US region"]
        APP_US["Application"] --> DB_US["Leader B"]
    end
    DB_IN <-->|Replicate changes| DB_US
```

Regional writes can reduce write latency and allow local writes during some network disruptions. However, independent leaders can update the same record before they exchange changes.

**Example conflict:** Two regions read stock `100`. One writes `80`, while the other writes `70`. A conflict policy must decide how to merge these concurrent updates; simply choosing the latest timestamp can lose a valid business operation.

Common strategies include:

- **Application-defined merge rules** based on domain semantics.
- **Version numbers** or conflict-free data types where suitable.
- **Last-write-wins (LWW)** when overwriting is acceptable and clock assumptions are understood.

Multi-leader replication is useful when local write availability or low regional write latency justifies the added complexity. It is not a safe default for data that needs globally serialized updates, such as inventory decrements, unless the design explicitly handles concurrency.

### 3.3 Leaderless replication

In a leaderless design, clients or a coordinator send reads and writes to multiple replicas; there is no single permanent write leader. Some systems use **quorums** to decide when an operation can complete.

```mermaid
flowchart TB
    CLIENT["Client or coordinator"]
    CLIENT --> NODE_A["Replica A"]
    CLIENT --> NODE_B["Replica B"]
    CLIENT --> NODE_C["Replica C"]
    NODE_A <-->|Repair or exchange| NODE_B
    NODE_B <-->|Repair or exchange| NODE_C
    NODE_C <-->|Repair or exchange| NODE_A
```

Let:

- `N` = number of replicas
- `W` = replicas that must acknowledge a write
- `R` = replicas queried for a read

A commonly used quorum condition is:

```text
R + W > N
```

For example, if `N = 3`, `R = 2`, and `W = 2`, read and write sets overlap in at least one replica. This overlap alone does **not** guarantee linearizable or strongly consistent reads: guarantees also depend on the database protocol, concurrent writes, versions, repair, and failure handling.

**Advantages**

- No single permanent leader for every operation.
- Can offer high availability and distributed write capacity.

**Trade-offs**

- Reads and writes may involve multiple replicas.
- Concurrent or stale values need reconciliation.
- Consistency behavior and operational tuning can be more complex.

Leaderless replication is associated with distributed databases such as Apache Cassandra and Dynamo-style systems. Exact behavior differs by product and configuration.

## 4. Synchronous and asynchronous replication

This describes **when a write is acknowledged relative to replica acknowledgements**. Either mode can have different guarantees depending on what the database considers an acknowledgement and how many replicas are required.

### Synchronous replication

The primary waits for the configured replica acknowledgement or acknowledgements before reporting the write as committed.

```mermaid
sequenceDiagram
    participant App as Application
    participant P as Primary
    participant R as Synchronous replica
    App->>P: Write transaction
    P->>R: Replicate transaction
    R-->>P: Acknowledge configured durability point
    P-->>App: Confirm commit
```

**Benefits:** stronger durability and consistency guarantees may be possible, depending on the commit policy.

**Costs:** additional write latency; a slow or unavailable required replica can reduce write availability.

Synchronous does not necessarily mean every replica has the write, nor that a replica has flushed it to durable storage. Check the specific database's acknowledgement and commit semantics.

### Asynchronous replication

The primary acknowledges the write without waiting for replica confirmation. Replicas apply changes later.

```mermaid
sequenceDiagram
    participant App as Application
    participant P as Primary
    participant R as Replica
    App->>P: Write transaction
    P-->>App: Confirm commit
    P-)R: Replicate change in background
    R->>R: Apply change
```

**Benefits:** lower write latency and less dependence on replica response time.

**Costs:** replicas can serve stale data, and an acknowledged write may be missing from a promoted replica if the primary fails before replication catches up.

| Concern | Synchronous (configured acknowledgements) | Asynchronous |
| :--- | :--- | :--- |
| Write response | Waits for required acknowledgement | Does not wait for replica acknowledgement |
| Write latency | Usually higher | Usually lower |
| Stale replica reads | Still possible on replicas not covered by the guarantee | More likely while replicas catch up |
| Failover data-loss risk | Reduced for writes covered by the commit policy | Recent writes may be missing |
| Availability during replica issues | May be reduced, depending on policy | Primary can often continue accepting writes |

Choose based on required consistency, durability, latency, and availability—not on a database label alone. For example, a product catalog may tolerate asynchronous replica reads, while inventory or payment workflows may need stricter write coordination.

## 5. Replication lag and read consistency

**Replication lag** is the delay between a change becoming committed on the source and becoming visible on a replica. It may be measured as elapsed time, unapplied log position, or another database-specific metric.

```mermaid
sequenceDiagram
    participant App as Application
    participant P as Primary
    participant R as Read replica
    App->>P: Update profile name to "Debraj"
    P-->>App: Write succeeds
    App->>R: Read profile
    R-->>App: Old name: "Rahul"
    P-)R: Replicate update
    R->>R: Apply update
    App->>R: Read profile again
    R-->>App: New name: "Debraj"
```

When a user reads from a lagging replica immediately after a write, they may see old data. This is a **read-after-write consistency** problem.

Possible mitigations:

1. Route a user's reads to the primary for a short period after a write.
2. Route consistency-sensitive reads to the primary.
3. Use session-aware or sticky routing when the database and application can support it.
4. Wait for a replica to reach a known replication position before reading, if supported.
5. Display an explicitly eventual or cached view where stale data is acceptable.

Do not assume `@Transactional(readOnly = true)` or a read-only query automatically chooses a replica. Routing behavior must be implemented and verified in the application or database proxy.

## 6. How replication works

Many databases capture changes in a transaction or change log, then transfer and apply those changes on replicas.

```mermaid
flowchart LR
    APP["Application write"] --> DB["Primary database"]
    DB --> LOG["Transaction or change log"]
    LOG --> TRANSFER["Replication transport"]
    TRANSFER --> APPLY["Replica applies changes"]
    APPLY --> REPLICA["Replica data"]
```

A simplified flow:

1. The primary executes a transaction.
2. The database records the change in its log.
3. Replication transfers log records or corresponding changes.
4. A replica receives and applies those changes.
5. The replica advances its applied position and becomes more current.

| Term | Meaning |
| :--- | :--- |
| **WAL** | Write-Ahead Log; PostgreSQL uses WAL for recovery and replication mechanisms. |
| **Binlog** | Binary Log; MySQL uses it to record changes for replication and recovery. |
| **Replication position** | A database-specific location in a log or change stream used to track progress. |
| **Promotion** | Changing a replica into a node that can accept writes as a leader. |
| **Failover** | Switching service to a replacement node after a failure. |

The exact log format, transfer protocol, and apply behavior vary across database products and replication modes.

## 7. Failover and recovery

If the primary fails, a replica may be promoted and application traffic redirected:

```mermaid
flowchart LR
    APP["Application"] --> ROUTER["Database endpoint or proxy"]
    ROUTER -->|Before failure| PRIMARY["Primary"]
    PRIMARY -->|Replication| R1["Replica 1"]
    PRIMARY -->|Replication| R2["Replica 2"]
    R1 -.->|Promoted after failure| NEW["New primary"]
    ROUTER -.->|Endpoint updated| NEW
```

Typical failover steps:

1. Detect and confirm the primary failure.
2. Select an eligible replica and determine whether it has the required data.
3. Promote it to the new primary.
4. Update the database endpoint, proxy, or service discovery record.
5. Reconnect clients and verify application health.
6. Rebuild or reconfigure replicas after the former primary is recovered.

Failover may be **automatic** or **manual**. Automatic failover reduces operator response time but must guard against false failure detection and split brain (two nodes both accepting writes as leaders).

> **Does replication guarantee zero data loss?** No. The result depends on acknowledgement guarantees, replication mode, replica state, promotion policy, and failure scenario. Asynchronous replication can lose recently acknowledged writes if they were not copied before failover.

Test failover and recovery procedures. Monitor replication lag, replica health, promotion status, and whether the application is connected to the intended write leader. Keep independent backups and test restores; replication can propagate accidental deletion, corruption, or malicious changes.

## 8. Replication vs. sharding

Replication makes **copies** of data. Sharding splits a dataset into **partitions** stored on different nodes.

| | Replication | Sharding |
| :--- | :--- | :--- |
| Data on each node | Usually a copy of the same data set (or shard) | A different partition of the data |
| Primary goal | Read scale, availability, and recovery options | Distribute data and write/storage load |
| Read scaling | Yes, for reads that tolerate replica semantics | Yes, by serving from the shard owning the data |
| Write scaling | Not usually in a single-leader topology | Can increase by distributing writes across shards |
| Main challenge | Lag, consistency, and failover | Partitioning key, routing, and cross-shard operations |

For example, if a service has 100 million users:

- **Replicated:** each replica may hold the same 100 million users.
- **Sharded:** each shard holds a different subset of users.

The approaches can be combined: shard the dataset, then replicate each shard for availability and read capacity.

```mermaid
flowchart TB
    ROUTER["Shard router"]
    ROUTER --> S1P["Shard 1 primary"]
    ROUTER --> S2P["Shard 2 primary"]
    S1P --> S1R["Shard 1 replica"]
    S2P --> S2R["Shard 2 replica"]
```

## 9. E-commerce architecture example

Consider a Spring Boot service backed by PostgreSQL. Product browsing generates many reads; creating orders and updating stock require writes.

```mermaid
flowchart LR
    CLIENT["Client"] --> GATEWAY["API gateway"]
    GATEWAY --> APP["Spring Boot application"]
    APP --> ROUTER["Data-source router"]
    ROUTER -->|Writes and consistency-critical reads| PRIMARY["PostgreSQL primary"]
    ROUTER -->|Eligible reads| R1["Read replica 1"]
    ROUTER -->|Eligible reads| R2["Read replica 2"]
    PRIMARY -->|WAL replication| R1
    PRIMARY -->|WAL replication| R2
```

**Possible routing policy**

| Operation | Typical destination | Reason |
| :--- | :--- | :--- |
| Create order | Primary | Writes must reach the write authority. |
| Update inventory | Primary or a consistency-controlled workflow | Avoid unsafe concurrent stock updates. |
| Browse product catalog | Read replica | Often read-heavy and may tolerate brief staleness. |
| Read immediately after a write | Primary, or a replica proven caught up | Avoid surprising stale reads. |

In Spring, an application can configure separate data sources and use transaction-aware routing (for example, with an `AbstractRoutingDataSource`). The routing policy must account for transaction boundaries and read-after-write behavior.

```java
@Transactional
public void createOrder(Order order) {
    orderRepository.save(order);
}

@Transactional(readOnly = true)
public List<Product> getProducts() {
    return productRepository.findAll();
}
```

These annotations express transaction intent; they do **not** by themselves configure replica routing. Verify actual connection selection, and route critical reads to the primary when required.

## 10. Interview takeaways

- Replication copies changes across database nodes; it does not imply instant consistency.
- Separate **topology** (single-leader, multi-leader, leaderless) from **acknowledgement policy** (synchronous or asynchronous).
- Read replicas can scale eligible reads, but the primary may remain the write bottleneck.
- Replication lag can cause stale reads and read-after-write surprises.
- Failover requires health detection, replica selection, promotion, routing, and recovery planning.
- Replication is not a backup: deletes and corruption can replicate too.
- Replication and sharding solve different problems and are often combined.
- Choose a design from consistency, availability, latency, durability, and operational requirements.
