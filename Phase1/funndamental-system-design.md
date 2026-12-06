# Phase 1 — System Design Fundamentals

> A clean, structured guide to the core foundations of **System Design & High-Level Architecture (HLD)**—built for learning, quick revision, and MNC / Big Tech interview preparation.

---

## Table of Contents

1. [What is System Design?](#1-what-is-system-design)
2. [What is High-Level Design (HLD)?](#2-what-is-high-level-design-hld)
3. [HLD vs. LLD](#3-hld-vs-lld)
4. [Functional Requirements (FR)](#4-functional-requirements-fr)
5. [Non-Functional Requirements (NFR)](#5-non-functional-requirements-nfr)
6. [Scalability](#6-scalability)
   - [Vertical Scaling (Scale Up)](#a-vertical-scaling-scale-up)
   - [Horizontal Scaling (Scale Out)](#b-horizontal-scaling-scale-out)
   - [Stateless vs. Stateful Architecture](#c-stateless-vs-stateful-architecture)
   - [Scalability Is Not Just Adding Servers](#d-scalability-is-not-just-adding-servers)

---

## 1. What is System Design?

**System Design** is the process of defining the architecture, components, interfaces, data flow, and technical decisions required to build a software system that satisfies its **functional** and **non-functional** requirements.

In simple words, System Design means deciding:
- **Components:** What services and building blocks will the system have?
- **Communication:** How will those components talk to each other?
- **Storage:** Where and how will data be stored?
- **Scale:** How will the system handle millions of users?
- **Resilience:** How will it stay reliable when parts of the system fail?
- **Quality:** How do we keep it secure, maintainable, and fast?

### Example: Design YouTube

Imagine you are asked to design **YouTube**. You need to decide:
- How users upload videos
- Where raw and processed videos are stored
- How videos are transcoded/processed into multiple resolutions
- How users stream videos smoothly without buffering
- How video delivery works globally (CDNs)
- How millions of concurrent viewers are handled
- How recommendations, comments, and metadata are stored and queried

These architectural decisions collectively form the **System Design**.

### Why Is System Design Important?

An application might work smoothly for **100 users** on a single server, yet completely collapse at **10 million users**. Good System Design helps us solve:
- Performance bottlenecks
- Scalability limits
- High availability & uptime
- Data consistency & durability
- Infrastructure cost optimization
- Security, reliability, and maintainability

> [!IMPORTANT]
> **Interview Definition**
>
> *System Design is the process of translating business requirements into a technical architecture by defining components, data models, communication patterns, and infrastructure while balancing scalability, performance, reliability, availability, security, and cost.*

---

## 2. What is High-Level Design (HLD)?

**High-Level Design (HLD)** describes the **overall macro-architecture** of a system and how its major components interact. It focuses on the big picture rather than code-level implementation details.

### What Do We Decide in HLD?

| Area | Key Architectural Decisions |
| :--- | :--- |
| **Architecture** | Monolith vs. Microservices |
| **Communication** | REST, gRPC, GraphQL, Kafka / Message Queues |
| **Database** | PostgreSQL, MySQL, MongoDB, Cassandra, etc. |
| **Caching** | Redis, Memcached, CDN edge caching |
| **Traffic Management** | Load Balancers (L4/L7), API Gateway, Reverse Proxy |
| **Storage** | Object Storage (S3), File / Block Storage |
| **Scalability** | Horizontal vs. Vertical scaling, Sharding |
| **Reliability** | Replication, Failover, Retries, Circuit Breakers |
| **Deployment** | Kubernetes, Docker, Cloud Infrastructure (AWS/GCP/Azure) |

### Example: Hospital Management System

Imagine designing a **Hospital Management API**. At the HLD level, the architecture looks like this:

```mermaid
flowchart TD
    C["Clients (Web / Mobile)"] --> GW["API Gateway"]
    GW --> AUTH["Auth Service"]
    GW --> USER["User Service"]
    GW --> APPT["Appointment Service"]

    AUTH --> DB1[("Auth DB")]
    USER --> DB2[("User DB")]
    APPT --> DB3[("Appointment DB")]

    APPT --> K["Kafka (Event Bus)"]
    K --> NOTIF["Notification Service"]
```

At the HLD level, you decide:
- Which services exist and what boundaries they own
- Which service owns which database
- How services communicate (sync REST/gRPC vs. async Kafka)
- Where authentication and rate limiting happen
- How notifications are delivered asynchronously
- How the system scales under peak traffic

> [!NOTE]
> At the HLD stage, you do **not** need to design individual classes, methods, or code-level design patterns yet—that belongs to Low-Level Design (LLD).

> [!TIP]
> **Interview Q&A — What is the primary objective of HLD?**
>
> **Answer:** The primary objective of HLD is to define the overall system architecture, identify major components, establish communication patterns, and determine infrastructure and data-storage decisions while satisfying business and quality requirements.

---

## 3. HLD vs. LLD

Understanding the boundary between **High-Level Design** and **Low-Level Design** helps you stay focused during system design interviews.

| Aspect | High-Level Design (HLD) | Low-Level Design (LLD) |
| :--- | :--- | :--- |
| **Scope** | Overall system architecture | Internal component & module design |
| **Focus** | Major services & infrastructure | Classes, objects, and functions |
| **Interactions** | Service-to-service communication | Method calls & object interactions |
| **Data** | Database technology & storage architecture | Detailed table schemas, relationships, constraints |
| **Core Goals** | Scalability, availability, fault tolerance | Encapsulation, abstraction, SOLID, design patterns |
| **Interfaces** | API boundaries & contracts | Classes, interfaces, method signatures |
| **Diagrams** | System architecture & data-flow diagrams | UML class & sequence diagrams |

### Example: Payment System

- **HLD Decisions:**
  - Separate `Payment Service` and `Order Service`
  - `PostgreSQL` for transactional consistency + `Kafka` for payment events
  - External Payment Gateway integration (Stripe/Razorpay)
  - Idempotency, retry, and reconciliation strategy

- **LLD Decisions:**
  - `PaymentController`, `PaymentService`, `PaymentRepository`
  - `PaymentStrategy` / `PaymentProcessor` interface (Strategy pattern for Card, UPI, Wallet)
  - `PaymentStatus` enum (`PENDING`, `SUCCESS`, `FAILED`, `REFUNDED`)
  - How refund entities are modeled and which methods validate state transitions

---

## 4. Functional Requirements (FR)

**Functional Requirements** define **what the system must do**—its core features, user flows, business rules, and observable behaviors.

### Example 1: Hospital Management System
- Users can register and log in
- Patients can book, reschedule, or cancel appointments
- Doctors can view their schedules and update medical records
- Receptionists can manage walk-in and online appointments
- Admins can manage users, roles, and departments
- Patients receive appointment reminders and notifications

### Example 2: Sendora *(Goods-Transport Application)*
- Customers can create delivery requests with pickup/drop-off locations
- Riders can view and accept nearby delivery requests
- Customers can track live delivery status
- The system calculates delivery fares dynamically
- Customers can pay for deliveries online
- Riders can confirm item pickup and final delivery

> [!TIP]
> **Interview Q&A — How do you identify functional requirements?**
>
> **Answer:** I identify the system's actors (users, admins, external systems), understand their business goals, and translate those goals into core use cases and observable behaviors. Then I clarify scope, permissions, edge cases, and expected outcomes with the interviewer/stakeholders.

---

## 5. Non-Functional Requirements (NFR)

**Non-Functional Requirements** define **how well the system must perform** and the quality attributes, constraints, and SLAs it must satisfy.

| Requirement | Meaning | Concrete Example |
| :--- | :--- | :--- |
| **Performance** | How quickly the system responds | API responds within `200 ms` (p95) under normal load |
| **Scalability** | How it handles growing demand | Supports growth from `10K` to `1M+` active users |
| **Availability** | How often the system is accessible | `99.99%` uptime (~52 minutes downtime/year) |
| **Reliability** | Performs accurately and consistently over time | Zero lost confirmed payments |
| **Security** | Protects data and operations | JWT auth, RBAC, TLS in transit, AES-256 at rest |
| **Maintainability** | Easy to modify, test, and debug | Modular services, clean boundaries, observability |
| **Consistency** | Data correctness across operations & nodes | Payment state is accurately reconciled across services |
| **Durability** | Committed data survives crashes or restarts | Persisted orders survive a primary database crash |

### Key Distinction: FR vs. NFR

- **Functional Requirement:** *"A customer can book a delivery."*
- **Non-Functional Requirement:** *"Delivery booking must respond within `300 ms` at peak load, and confirmed bookings must never be lost if an application instance crashes."*

Notice that a good NFR is **measurable, quantifiable, and testable**.

---

## 6. Scalability

**Scalability** is the ability of a system to handle increasing workload by adding resources or evolving its architecture while maintaining acceptable latency, throughput, and reliability.

### Why Do We Need Scalability?

| Stage | Users | Traffic | Architecture |
| :--- | :--- | :--- | :--- |
| **Early Launch** | 1,000 users | ~100 req/sec | 1 App Server + 1 PostgreSQL DB |
| **Rapid Growth** | 1,000,000+ users | 20,000+ req/sec | Heavy DB load, high concurrency, network saturation |

Your original single-server architecture will fail under growth—**scalability strategies** bridge this gap.

---

### A. Vertical Scaling (Scale Up)

**Vertical scaling** means upgrading the hardware resources (CPU, RAM, disk speed) of an **existing single server**.

*Example:* Upgrading a server from `4 vCPU / 8 GB RAM` → `16 vCPU / 64 GB RAM` with faster NVMe storage.

| Pros | Cons |
| :--- | :--- |
| Simple architecture (no distributed complexity) | Hard physical hardware ceiling |
| Easy to set up and manage initially | Cost grows disproportionately at high specs |
| No network/coordination overhead between nodes | Single server remains a Single Point of Failure (SPOF) |

---

### B. Horizontal Scaling (Scale Out)

**Horizontal scaling** means adding **more server instances** behind a load balancer to distribute incoming traffic across multiple machines.

```mermaid
flowchart TD
    C["Clients"] --> LB["Load Balancer"]
    LB --> S1["App Server 1"]
    LB --> S2["App Server 2"]
    LB --> S3["App Server 3"]
    S1 --> DB[("Shared Database / Cache")]
    S2 --> DB
    S3 --> DB
```

| Pros | Cons |
| :--- | :--- |
| Handles massive traffic and virtually unlimited growth | Requires load balancing and health checks |
| Better fault isolation (if 1 server dies, others survive) | Higher distributed-system complexity |
| Elastic auto-scaling (scale out/in based on traffic) | Requires externalizing shared state / sessions |
| Ideal for cloud-native and microservice architectures | Downstream database can still become a bottleneck |

---

### C. Stateless vs. Stateful Architecture

This distinction is critical for horizontal scaling:

- **Stateless Architecture:**
  - An application instance stores **no client session state** in local memory between requests.
  - *Example:* Spring Boot REST APIs using **JWT tokens** for authentication and **Redis / PostgreSQL** for shared state.
  - **Result:** Any healthy server can handle any request—making horizontal scaling effortless.

- **Stateful Architecture:**
  - The server instance retains session or connection state in local memory that affects subsequent requests (e.g., in-memory HTTP sessions, active WebSocket connections).
  - **Challenge:** Requires sticky sessions, session replication, or moving state to an external store like Redis.

---

### D. Scalability Is Not Just Adding Servers

Suppose you scale out to **10 application servers**, but all 10 talk to **one database** limited to `2,000 queries/sec`. Adding more app servers will **not** give you `20,000 queries/sec`—it will only overwhelm the database faster.

To truly scale, you must **find and eliminate the bottleneck**:
1. **Database Indexing** — Speed up frequent lookup queries.
2. **Query Optimization** — Eliminate N+1 queries and heavy full-table scans.
3. **Caching (Redis / Memcached)** — Serve hot reads from memory instead of hitting the DB.
4. **Read Replicas** — Offload read-heavy traffic away from the primary DB.
5. **Connection Pooling** — Reuse DB connections efficiently (e.g., HikariCP, PgBouncer).
6. **Partitioning / Sharding** — Split massive datasets across multiple database nodes.
7. **Asynchronous Processing** — Offload slow work (emails, video encoding, analytics) to Kafka/queues.
8. **Reduce Network Overhead** — Batch calls, use payloads efficiently, and leverage CDNs.

> [!TIP]
> **Interview Q&A — Can horizontal scaling always improve performance?**
>
> **Answer:** No. Horizontal scaling increases capacity and throughput when work can be distributed independently. However, shared bottlenecks (like a single primary database), lock contention, synchronization overhead, network latency, and distributed coordination costs can limit gains—or even degrade performance.

---

## Quick Revision Summary

- **System Design** balances **FRs** (what it does) and **NFRs** (how fast, reliable, and scalable it is).
- **HLD** defines services, databases, communication, and infrastructure; **LLD** defines classes, interfaces, and design patterns.
- **Scale Up (Vertical)** is simple but hits hardware limits and creates a SPOF; **Scale Out (Horizontal)** unlocks massive scale when services are **stateless** and downstream bottlenecks (like the DB) are addressed.

---

⬅️ [Back to Complete HLD Roadmap](../README.md)
