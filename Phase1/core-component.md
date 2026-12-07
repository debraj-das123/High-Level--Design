# Phase 1 — Core Non-Functional Requirements (NFRs)

> Deep-dive notes on the four foundational quality attributes tested in almost every **High-Level System Design (HLD)** interview: **Availability**, **Reliability**, **Maintainability**, and **Fault Tolerance**.

These four concepts are closely connected, **but they are NOT the same**. Interviewers frequently ask you to differentiate them and explain how to implement each one in a real production architecture.

---

## Table of Contents

1. [Availability](#1-availability)
2. [Reliability](#2-reliability)
3. [Maintainability](#3-maintainability)
4. [Fault Tolerance](#4-fault-tolerance)
5. [Side-by-Side Comparison & Interview Revision](#5-side-by-side-comparison--interview-revision)

---

## 1. Availability

### What Is Availability?

**Availability** is the degree to which a system is operational and accessible to users when they need it.

> **In simple words:** *Is my system up and responding when a user tries to use it?*

**Example:** In the **Sendora** delivery application, availability measures how consistently the booking service stays operational when customers try to book deliveries throughout the day.

### Availability Formula & "The Nines"

$$\text{Availability} = \frac{\text{Uptime}}{\text{Uptime} + \text{Downtime}} \times 100$$

- **Uptime:** Total time the service is operational and reachable.
- **Downtime:** Total time the service is unavailable.

| Availability Target | Approximate Downtime / Year | Typical Use Case |
| :---: | :--- | :--- |
| **99%** *(Two 9s)* | `3.65 days` | Internal tools, non-critical apps |
| **99.9%** *(Three 9s)* | `8.76 hours` | Standard web applications, SaaS |
| **99.99%** *(Four 9s)* | `52.56 minutes` | E-commerce, fintech, high-traffic APIs |
| **99.999%** *(Five 9s)* | `5.26 minutes` | Banking cores, telecom, emergency systems |

*Note: These are theoretical annual downtime budgets assuming a 365-day year. Actual SLAs may define specific measurement windows and exclusions.*

### What Does 99.9% Availability Actually Mean?

It means the system is accessible 99.9% of the time within the defined measurement window—it does **not** mean the system can never fail. Outages can still happen due to:
- Server crashes or hardware faults
- Network partitions or DNS issues
- Database failures
- Bad deployments or misconfigurations

The engineering goal is to **minimize downtime and recover rapidly**.

---

### How to Improve Availability

#### 1. Redundancy
Run multiple instances behind a load balancer instead of relying on a single server. If one instance crashes, traffic routes seamlessly to healthy instances.

```mermaid
flowchart TD
    LB["Load Balancer"] --> A1["App Instance 1"]
    LB --> A2["App Instance 2"]
    LB --> A3["App Instance 3"]
```

#### 2. Eliminate Single Points of Failure (SPOFs)
A **Single Point of Failure (SPOF)** is any component whose failure brings down a critical part—or the entirety—of the system.

Common SPOFs to eliminate:
- A single application server
- A single database without replication or failover
- A single network gateway or load balancer

#### 3. Health Checks
Expose health endpoints so load balancers and orchestrators stop routing traffic to unhealthy instances.

```http
GET /actuator/health
```

> [!NOTE]
> A health check endpoint alone does not guarantee availability—it must be paired with automated traffic draining, alerting, and instance replacement.

#### 4. Failover
When a primary component fails, a standby component automatically or manually takes over.

```mermaid
flowchart LR
    P["Primary Database"] -- "Failure Detected" --> F{"Failover"}
    F -- "Promoted to Primary" --> S["Standby Replica"]
```

#### 5. Multi-AZ Deployment
Deploy services across **multiple Availability Zones (AZs)** so a power, cooling, or network outage in one data center does not take down the entire service. Be mindful of cross-zone latency, data replication, and shared dependencies.

---

> [!TIP]
> **Interview Q&A — Availability**
>
> **Q1: How would you design a highly available backend system?**  
> **A:** I would eliminate single points of failure by deploying multiple stateless instances behind a load balancer across multiple Availability Zones, configure health checks with automated recovery, set up database replication with automatic failover, monitor SLIs/SLOs, and audit shared downstream dependencies so none become hidden bottlenecks.
>
> **Q2: Does having multiple application servers guarantee high availability?**  
> **A:** **No.** If all servers share a single unavailable database, cache, or configuration service, the entire system still goes down. True availability depends on the **entire dependency chain**.

---

## 2. Reliability

### What Is Reliability?

**Reliability** is the probability that a system performs its intended function **correctly and consistently** without corrupting data or producing wrong outcomes over a specified period.

> **In simple words:** *Is my system doing the right thing accurately every single time?*

**Example:** In Sendora's payment service, when a user pays `₹500` for a delivery, reliability means:
- Processing the exact amount (`₹500`)
- Never charging the user twice
- Recording the transaction accurately in the database
- Preserving valid payment state transitions even if a crash occurs mid-flight

### Availability vs. Reliability

| Dimension | Core Question | Example Failure |
| :--- | :--- | :--- |
| **Availability** | Is the system operational and accessible? | Server returns `503 Service Unavailable` or times out |
| **Reliability** | Does the system perform correctly and consistently? | API returns `200 OK` 99.99% of the time, **but 2% of payments record the wrong state or double-charge** |

> [!IMPORTANT]
> A system can have **high availability** and still suffer from **poor reliability** if it responds quickly but produces incorrect results or loses data.

---

### Reliability Metrics: MTBF & MTTR

#### Mean Time Between Failures (MTBF)
Average operating time between failures for a repairable system *(higher is better)*:

$$\text{MTBF} = \frac{\text{Total Operating Time}}{\text{Number of Failures}}$$

#### Mean Time To Repair (MTTR)
Average time required to recover and restore a failed component *(lower is better)*:

$$\text{MTTR} = \frac{\text{Total Repair Time}}{\text{Number of Repairs}}$$

#### Connecting Reliability to Availability
For a repairable system under steady-state assumptions:

$$\text{Availability} \approx \frac{\text{MTBF}}{\text{MTBF} + \text{MTTR}}$$

**Worked Example:**  
A service runs for **990 hours**, experiences **1 outage**, and takes **10 hours** to repair:

$$\text{Availability} \approx \frac{990}{990 + 10} = 99\%$$

This shows why reducing **MTTR** (faster detection, automated rollbacks, fast failover) directly boosts availability even when failures still happen.

---

### How to Improve Reliability

- Strict **input validation** and schema/database constraints
- **ACID database transactions** for critical state updates
- **Idempotency** to prevent duplicate side effects on retries
- Comprehensive **automated testing** (unit, integration, chaos testing)
- Real-time **monitoring, alerting, and anomaly detection**
- **Safe deployment strategies** (canary, blue-green, automated rollbacks)
- **Bounded retries** and circuit breakers to prevent cascading failures
- Regular **data backups** and tested disaster recovery drills

### Backend Pattern: Idempotency in Payments

Suppose a customer clicks **Pay**, and the network times out before the response arrives. The client retries. Without idempotency, the user gets charged twice. With an **Idempotency Key**, the server recognizes the repeated logical operation and safely returns the original result:

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Payment Service
    participant DB as Database

    C->>S: POST /pay (Idempotency-Key: abc-123)
    S->>DB: Process & save charge (abc-123)
    Note over C,S: Network timeout before response reaches Client
    C->>S: Retry POST /pay (Idempotency-Key: abc-123)
    S->>DB: Lookup key abc-123 (Already processed!)
    S-->>C: Return original payment result (No duplicate charge)
```

> [!TIP]
> **Interview Q&A — Reliability**
>
> **Q: How would you design a reliable payment service?**  
> **A:** I would use durable transaction records, unique idempotency keys, ACID database transactions, explicit state machines (`PENDING -> SUCCESS / FAILED`), periodic reconciliation with the payment gateway, bounded retries, and monitoring—while never assuming a network timeout means the payment failed (since the outcome may simply be unknown).

---

## 3. Maintainability

### What Is Maintainability?

**Maintainability** is how easily engineers can understand, modify, test, debug, and extend a software system over time without breaking existing behavior.

> **In simple words:** *How safely and quickly can developers evolve this system as requirements change?*

**Anti-Pattern Example:** Imagine a Spring Boot service with a **20,000-line God class**. Every small feature touches unrelated code, a minor fix breaks other flows, and onboarding new engineers takes months. That system has **poor maintainability**.

### Why Maintainability Matters

Production software is never "finished." Teams continuously need to:
- Ship new features and modify business rules
- Fix bugs quickly under pressure
- Upgrade frameworks and security patches
- Optimize slow queries and evolve database schemas

Good maintainability lowers long-term engineering cost and outage risk.

---

### How to Improve Maintainability

#### 1. Separation of Concerns
Give each layer a clear, single responsibility:

```mermaid
flowchart LR
    C["Controller (HTTP / Validation)"] --> S["Service (Business Logic)"]
    S --> R["Repository (Persistence)"]
    R --> DB[("Database")]
```

#### 2. SOLID Principles
Apply **Single Responsibility**, **Open/Closed**, and **Dependency Inversion** so modules remain decoupled and extensible without rewriting core code.

#### 3. Clean Code Practices
- Meaningful naming and small, cohesive methods
- Zero duplicated business logic (DRY)
- Consistent error handling and clean abstractions

#### 4. Automated Testing
Strong **unit and integration tests** act as a safety net so engineers can refactor code confidently without fear of silent regressions.

#### 5. Living Documentation
Document architecture decisions (ADRs), API contracts (OpenAPI/Swagger), business rules, deployment steps, and runbooks.

#### 6. Modular Architecture
Organize code around cohesive domain boundaries:

```text
payment-service/
├── controller/   # REST endpoints & request validation
├── service/      # Core payment business logic
├── repository/   # Database access
├── domain/       # Entities & state models
├── dto/          # Request/Response contracts
└── config/       # Framework & integration configs
```

> [!NOTE]
> A well-structured **modular monolith** is often far more maintainable than poorly designed microservices, which add distributed networking, deployment, and debugging complexity.

---

> [!TIP]
> **Interview Q&A — Maintainability**
>
> **Q1: How would you improve maintainability in a large Java backend?**  
> **A:** Enforce clear module boundaries, apply separation of concerns and SOLID principles, eliminate duplicated logic, introduce comprehensive unit/integration tests, maintain strict API contracts, and document key architectural decisions.
>
> **Q2: Does microservices architecture automatically improve maintainability?**  
> **A:** **Only sometimes.** Microservices isolate team ownership and deployments, but they introduce distributed tracing, network failure handling, eventual consistency, and operational overhead. A clean modular monolith beats tangled microservices.

---

## 4. Fault Tolerance

### What Is Fault Tolerance?

**Fault Tolerance** is the ability of a system to continue operating—potentially in a degraded mode—even when one or more of its components fail.

> **In simple words:** *When something breaks, does the system keep working instead of crashing completely?*

**Example:** Sendora runs **3 application instances**. Instance 2 crashes due to an out-of-memory error. A fault-tolerant system keeps serving users seamlessly using Instances 1 and 3.

### Fault vs. Error vs. Failure

Interviewers love when you use precise terminology:

| Term | Definition | Concrete Example |
| :--- | :--- | :--- |
| **Fault** | The underlying root cause of a problem | A database network connection drops |
| **Error** | An invalid internal state triggered by a fault | The service enters an inconsistent transaction state |
| **Failure** | Externally observable inability to fulfill expected behavior | The customer cannot complete a delivery booking |

### Fault Tolerance & Failure Domains

```mermaid
flowchart TD
    LB["Load Balancer"] --> A1["App 1"]
    LB --> A2["App 2 (Crashed)"]
    LB --> A3["App 3"]
    A1 --> DB[("Highly Available DB (Primary + Standby)")]
    A3 --> DB
```

If `App 2` crashes, `App 1` and `App 3` absorb the traffic. However, if the **shared database** is a single point of failure and goes down, all three app instances fail together. True fault tolerance requires analyzing **every dependency and failure domain**.

---

### 7 Core Techniques for Fault Tolerance

| Technique | Purpose | Key Details |
| :--- | :--- | :--- |
| **1. Redundancy** | Eliminate single points of failure | Run multiple replicas across instances/AZs |
| **2. Failover** | Automatic recovery on crash | Promote a standby DB replica when primary dies |
| **3. Timeouts** | Stop threads from hanging forever | Always set bounded connect & read timeouts on external calls |
| **4. Bounded Retries** | Recover from transient glitches | Use **max retry limits + exponential backoff + jitter + idempotency** |
| **5. Circuit Breaker** | Prevent cascading failures | Fail fast when a downstream service is down so it can recover |
| **6. Graceful Degradation** | Keep core flows alive | If recommendations fail, still let users book deliveries |
| **7. Bulkhead Pattern** | Isolate failure blast radius | Separate thread pools/semaphores for Payments vs. Notifications |

#### Retry Warning
> [!WARNING]
> **Never use blind/infinite retries!** If a downstream service is overloaded, aggressive retries from thousands of clients create a **retry storm** that prevents recovery. Always combine **retry caps + exponential backoff + random jitter**.

#### Circuit Breaker States

```mermaid
stateDiagram-v2
    [*] --> Closed
    Closed --> Open : Failure threshold exceeded
    Open --> HalfOpen : Wait timeout expires
    HalfOpen --> Closed : Test requests succeed
    HalfOpen --> Open : Test request fails
```

| State | Behavior |
| :--- | :--- |
| **Closed** | Requests flow normally to the downstream service |
| **Open** | Calls fail fast immediately without hitting the struggling dependency |
| **Half-Open** | Allows a small number of test requests to check if the dependency has recovered |

#### Timeout Example (Conceptual)
```java
// Always configure bounded connect & read timeouts for external HTTP/RPC calls
// so slow dependencies cannot exhaust application thread pools.
```

---

> [!TIP]
> **Interview Q&A — Fault Tolerance**
>
> **Q: How would you make a Spring Boot microservice fault tolerant?**  
> **A:** Configure bounded timeouts, retries with exponential backoff and jitter, circuit breakers and bulkheads (e.g., via Resilience4j), health checks, and multi-instance redundancy. Ensure retryable endpoints are idempotent, degrade non-critical features gracefully, and monitor failure metrics and recovery behavior continuously.

---

## 5. Side-by-Side Comparison & Interview Revision

### Quick Comparison Table

| Concept | Core Question | Key Mechanisms |
| :--- | :--- | :--- |
| **Availability** | *Is the service up and reachable?* | Redundancy, Load Balancers, Health Checks, Failover, Multi-AZ |
| **Reliability** | *Does it work accurately without corrupting data?* | ACID Transactions, Idempotency, Validation, Testing, Reconciliation |
| **Maintainability** | *Can developers safely understand & evolve it?* | Clean Architecture, SOLID, Tests, Modularity, Documentation |
| **Fault Tolerance** | *Can it survive component failures?* | Timeouts, Bounded Retries, Circuit Breakers, Bulkheads, Graceful Degradation |

### All 4 Concepts Applied to One System (Hospital Management API)

- **Availability:** Doctors and patients can reach the portal anytime (`99.99%` uptime across multi-AZ instances).
- **Reliability:** Every appointment booking is recorded accurately with zero double-bookings.
- **Maintainability:** Developers can add a new telemedicine module without breaking appointment scheduling.
- **Fault Tolerance:** If one backend instance crashes—or the SMS notification service goes down—appointments still get booked smoothly.

> [!NOTE]
> **How They Relate:**  
> - **Fault tolerance** improves **availability**, though they are distinct concepts (a fault-tolerant system can run in degraded mode).  
> - **Maintainability** improves long-term **reliability** by reducing bugs during code changes, though clean code alone does not guarantee runtime data correctness.

---

⬅️ [Back to Complete HLD Roadmap](../README.md) · 📄 [Phase 1: System Design Fundamentals](./funndamental-system-design.md)
