<div align="center">

# High-Level System Design (HLD)

**A structured 10-Phase Roadmap, Architecture Notes & Diagrams for Mastering System Design**

![Phases](https://img.shields.io/badge/Roadmap-10%20Phases-blue?style=for-the-badge)
![Focus](https://img.shields.io/badge/Focus-MNC%20%26%20Big%20Tech%20Prep-success?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-In%20Progress-orange?style=for-the-badge)

*From foundational building blocks to distributed systems, production observability, and global-scale architectures.*

</div>

---

## Why This Repository?

Learning **High-Level System Design (HLD)** can feel overwhelming because topics are scattered everywhere.  
This repository organizes everything into a **clear, step-by-step 10-phase learning path** with architecture diagrams, concise notes, and hands-on practice designs—so anyone visiting can follow along from **Day 1** all the way to **MNC / Big Tech interviews**.

### How to Use This Roadmap
1. **Go Phase by Phase** — Start at Phase 1 and build up sequentially; each phase unlocks the next.
2. **Focus on *Why* & Trade-offs** — Every architectural choice (SQL vs. NoSQL, Sync vs. Async, Consistency vs. Availability) has pros, cons, and limits.
3. **Solve Every Practice Design** — Apply each phase using the [5-Step HLD Interview Framework](#how-to-approach-any-hld-problem-5-step-framework).

---

## Learning Path Overview

```mermaid
flowchart LR
    P1["1. Fundamentals"] --> P2["2. Networking & Backend"]
    P2 --> P3["3. Databases & Data"]
    P3 --> P4["4. Caching"]
    P4 --> P5["5. Queues & Events"]
    P5 --> P6["6. Distributed Systems"]
    P6 --> P7["7. Microservices"]
    P7 --> P8["8. Specialized Storage"]
    P8 --> P9["9. Observability & Prod"]
    P9 --> P10["10. Global Scale"]
```

| Phase | Topic Area | Level | Practice Project |
| :---: | :--- | :---: | :--- |
| **01** | [System Design Fundamentals](#phase-1--system-design-fundamentals) | `Foundation` | URL Shortener |
| **02** | [Networking & Backend Architecture](#phase-2--networking-and-backend-architecture) | `Core` | Multi-Service API Gateway |
| **03** | [Databases & Data Architecture](#phase-3--databases-and-data-architecture) | `Core` | E-Commerce Database |
| **04** | [Caching](#phase-4--caching) | `Core` | Million-User Product Catalog Cache |
| **05** | [Message Queues & Event-Driven Architecture](#phase-5--message-queues-and-event-driven-architecture) | `Intermediate` | Order Processing System |
| **06** | [Distributed Systems](#phase-6--distributed-systems) | `Advanced` | Distributed Payment Processing |
| **07** | [Microservices Architecture](#phase-7--microservices-architecture) | `Advanced` | Scalable Food Delivery Platform |
| **08** | [Storage & Specialized Systems](#phase-8--storage-and-specialized-systems) | `Advanced` | Google Drive / Image Sharing |
| **09** | [Observability, Security & Production](#phase-9--observability-security-and-production-architecture) | `Production` | Highly Available Backend |
| **10** | [Advanced System Design Topics](#phase-10--advanced-system-design-topics) | `Expert` | Global Multi-Region Systems |

---

## Complete 10-Phase HLD Roadmap

### Phase 1 — System Design Fundamentals
*Build your core mental model of what makes systems scalable, reliable, and maintainable.*  
📄 **Notes:** [System Design Fundamentals](./Phase1/funndamental-system-design.md)

- [x] What is System Design? ([Notes](./Phase1/funndamental-system-design.md#1-what-is-system-design))
- [x] HLD vs LLD ([Notes](./Phase1/funndamental-system-design.md#3-hld-vs-lld))
- [x] Functional and non-functional requirements ([Notes](./Phase1/funndamental-system-design.md#4-functional-requirements-fr))
- [x] Scalability ([Notes](./Phase1/funndamental-system-design.md#6-scalability))
- [x] Horizontal vs vertical scaling ([Notes](./Phase1/funndamental-system-design.md#a-vertical-scaling-scale-up))
- [ ] Availability
- [ ] Reliability
- [ ] Maintainability
- [ ] Fault tolerance
- [ ] Latency vs throughput
- [ ] CAP theorem
- [ ] ACID properties
- [ ] Consistency and availability trade-offs

> **Practice:** Design a simple **URL shortener** architecture.

---

### Phase 2 — Networking and Backend Architecture
*Understand how client requests travel across the internet, get routed, and stay secure.*

- [ ] HTTP / HTTPS
- [ ] TCP vs UDP
- [x] DNS ([Diagram](./fundamentals/DNS-flow.png))
- [ ] TLS
- [ ] REST APIs
- [x] API Gateway ([Diagram](./fundamentals/api-gatewaye.png))
- [ ] Reverse Proxy
- [x] Load Balancers (L4 vs L7) ([Diagram](./fundamentals/load-balancer.png))
- [ ] Connection pooling
- [ ] Keep-alive
- [ ] Rate limiting
- [ ] Authentication and authorization
- [ ] CDN
- [ ] WebSockets

> **Practice:** Design an **API gateway** for multiple backend services.

---

### Phase 3 — Databases and Data Architecture
*Master data modeling, indexing, replication, and scaling databases beyond a single node.*

- [ ] SQL vs NoSQL
- [ ] Database indexing
- [ ] Query optimization
- [ ] Transactions
- [ ] Isolation levels
- [ ] Replication
- [ ] Read replicas
- [ ] Sharding
- [ ] Partitioning
- [ ] Consistent hashing
- [ ] Database bottlenecks
- [ ] Connection pools
- [ ] Data modeling
- [ ] Denormalization

> **Practice:** Design the **database architecture of an e-commerce application**.

---

### Phase 4 — Caching
*Cut latency from hundreds of milliseconds to single-digit milliseconds and protect your database.*

- [x] Why caching is needed ([Diagram](./fundamentals/caching.png))
- [ ] Cache-aside
- [ ] Read-through
- [ ] Write-through
- [ ] Write-behind
- [ ] Cache invalidation
- [ ] TTL
- [ ] Cache eviction policies
- [ ] Redis architecture
- [x] Distributed caching ([Diagram](./fundamentals/distribute-cache.png))
- [ ] Cache stampede
- [ ] Hot keys
- [ ] Cache consistency

> **Practice:** Design **caching for a product catalog** with millions of users.

---

### Phase 5 — Message Queues and Event-Driven Architecture
*Decouple services, absorb traffic spikes, and process workloads reliably in the background.*

- [ ] Synchronous vs asynchronous communication
- [ ] Message queues
- [ ] Kafka architecture
- [ ] Topics and partitions
- [ ] Consumer groups
- [ ] Ordering guarantees
- [ ] At-least-once and at-most-once delivery
- [ ] Idempotency
- [ ] Retry mechanisms
- [ ] Dead-letter queues
- [ ] Event-driven architecture
- [ ] Outbox pattern
- [ ] Eventual consistency

> **Practice:** Design an **order processing system**.

---

### Phase 6 — Distributed Systems
> [!IMPORTANT]
> One of the most critical areas for **advanced backend engineering** and **senior MNC interviews**.

- [ ] Distributed systems fundamentals
- [ ] Distributed consensus
- [ ] Leader election
- [ ] Distributed locking
- [ ] Clock synchronization
- [ ] Network partitions
- [ ] CAP theorem in practical scenarios
- [ ] Consistency models
- [ ] Eventual consistency
- [ ] Quorum
- [ ] Failure detection
- [ ] Split brain
- [ ] Fault tolerance
- [ ] Retry and backoff
- [ ] Circuit breaker
- [ ] Bulkhead pattern
- [ ] Saga pattern
- [ ] Two-phase commit
- [ ] Service discovery

> **Practice:** Design a **distributed payment processing system**.

---

### Phase 7 — Microservices Architecture
*Learn how to decompose domains cleanly, manage inter-service calls, and deploy safely.*

- [ ] Monolith vs microservices
- [ ] Service decomposition
- [ ] Domain-driven design fundamentals
- [ ] API Gateway
- [ ] Service discovery
- [ ] Inter-service communication
- [ ] OpenFeign
- [ ] Resilience4j
- [ ] Centralized configuration
- [ ] Distributed tracing
- [ ] Service-to-service authentication
- [ ] Data ownership
- [ ] Microservice deployment strategies
- [ ] Monolith to microservices trade-offs

> **Practice:** Design a **scalable food delivery platform**.

---

### Phase 8 — Storage and Specialized Systems
*Go beyond traditional databases with blob storage, CDNs, search engines, and vector stores.*

- [ ] Object storage
- [ ] Blob storage
- [ ] File storage
- [ ] Block storage
- [ ] CDN architecture
- [ ] Search engines and inverted indexes
- [ ] Elasticsearch fundamentals
- [ ] Vector databases
- [ ] Data pipelines
- [ ] Cold and hot storage
- [ ] Data retention

> **Practice:** Design **Google Drive** or an **image-sharing platform**.

---

### Phase 9 — Observability, Security and Production Architecture
*Ensure systems are measurable, secure, resilient, and safe to deploy in production.*

- [ ] Metrics, logs and traces
- [ ] Prometheus
- [ ] Grafana
- [ ] OpenTelemetry
- [ ] Distributed tracing
- [ ] SLI, SLO, SLA
- [ ] Health checks
- [ ] Security architecture
- [ ] Secrets management
- [ ] Rate limiting
- [ ] Disaster recovery
- [ ] Backup and restore
- [ ] Multi-region architecture
- [ ] Blue-green deployment
- [ ] Canary deployment

> **Practice:** Design a **highly available production backend**.

---

### Phase 10 — Advanced System Design Topics
*Master these after completing Phases 1–9 to operate systems at global scale.*

- [ ] Multi-region systems
- [ ] Active-active architecture
- [ ] Active-passive architecture
- [ ] Global traffic routing
- [ ] Distributed rate limiting
- [ ] Exactly-once processing limitations
- [ ] Data replication lag
- [ ] Backpressure
- [ ] Stream processing
- [ ] Real-time systems
- [ ] High-throughput architecture
- [ ] Cost optimization
- [ ] Capacity planning

---

## How to Approach Any HLD Problem (5-Step Framework)

Use this repeatable **45-minute interview structure** for every practice problem:

| Step | Focus | Key Questions to Answer |
| :---: | :--- | :--- |
| **1** | **Clarify Requirements** | What are the core *Functional* features and *Non-Functional* targets (scale, latency, availability vs. consistency)? |
| **2** | **Back-of-the-Envelope Estimation** | What is the read/write QPS, peak traffic, 5-year storage size, and network bandwidth? |
| **3** | **High-Level Architecture & APIs** | What are the core APIs, data models, and end-to-end request flow (`Client → LB → Gateway → Services → DB/Cache`)? |
| **4** | **Deep Dive into Components** | How do we handle sharding, caching strategies, async queues, hot keys, idempotency, and concurrency? |
| **5** | **Bottlenecks & Trade-offs** | Where are the single points of failure (SPOFs), how do we monitor/failover, and *why* did we choose each trade-off? |

---

## Recommended Study Resources

| Resource | Author / Source | Best For |
| :--- | :--- | :--- |
| *Designing Data-Intensive Applications* | Martin Kleppmann | Deep understanding of storage, replication & distributed systems |
| *System Design Interview (Vol. 1 & 2)* | Alex Xu | Structured interview walkthroughs & architecture diagrams |
| [System Design Primer](https://github.com/donnemartin/system-design-primer) | Donne Martin | Open-source HLD concepts & flashcards |
| [ByteByteGo](https://bytebytego.com/) | Alex Xu & Team | Visual breakdowns of real-world architectures |
| [High Scalability](http://highscalability.com/) | Industry Case Studies | How real tech companies scale production systems |

---

<div align="center">

**If you are also preparing for System Design interviews, feel free to ⭐ star or fork this repository and learn along!**

</div>
