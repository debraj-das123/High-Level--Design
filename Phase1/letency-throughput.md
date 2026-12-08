# Phase 1 — Latency vs. Throughput

> Clear, interview-ready notes on two of the most frequently confused performance metrics in **High-Level System Design (HLD)**: **Latency** and **Throughput**, how they interact under load, and how **Little's Law** connects them.

---

## Table of Contents

1. [What Is Latency?](#1-what-is-latency)
2. [What Is Throughput?](#2-what-is-throughput)
3. [Latency vs. Throughput](#3-latency-vs-throughput)
4. [Can Throughput and Latency Increase Together?](#4-can-throughput-and-latency-increase-together)
5. [Little's Law (Interview Essential)](#5-littles-law-interview-essential)
6. [Interview Q&A & Quick Revision](#6-interview-qa--quick-revision)

---

## 1. What Is Latency?

**Latency** is the time taken for a single operation or request to complete—from the moment a request is initiated until the corresponding response is received.

> **In simple words:** *How fast does one request get a response?*

### Example
A client sends:

```http
GET /api/products/101
```

If the client receives the response `150 ms` later:

- **Request Latency** = `150 ms`

### Common Causes of High Latency
- Slow or unindexed database queries
- Cross-region network round trips
- Excessive synchronous service-to-service calls
- Heavy CPU processing or serialization
- Lock contention & thread blocking
- Cache misses
- Queueing delays under high concurrency

### Request Latency Breakdown (Spring Boot Example)

```mermaid
flowchart LR
    C["Client"] -- "20 ms" --> GW["API Gateway (10 ms)"]
    GW --> S["Spring Boot Service (15 ms)"]
    S --> DB[("PostgreSQL (80 ms)")]
    DB --> S
    S -- "25 ms response" --> C
```

| Stage | Time Taken | % of Total |
| :--- | :---: | :---: |
| Client → Server Network | `20 ms` | `13.3%` |
| API Gateway Routing & Auth | `10 ms` | `6.7%` |
| Spring Boot App Processing | `15 ms` | `10.0%` |
| **PostgreSQL Query** | **`80 ms`** | **`53.3%`** |
| Response Network | `25 ms` | `16.7%` |
| **Total Request Latency** | **`150 ms`** | **`100%`** |

Here, the **database query (`80 ms`)** is the biggest bottleneck. Optimizing that single query from `80 ms` down to `15 ms` drops total latency from `150 ms` to **`85 ms`** (assuming everything else stays constant).

> [!TIP]
> Always profile and break down latency **stage by stage** before optimizing—fixing a `10 ms` gateway overhead won't save an `80 ms` slow SQL query.

---

## 2. What Is Throughput?

**Throughput** is the amount of work a system successfully processes **per unit of time**.

> **In simple words:** *How many requests can my system handle per second?*

### Common Throughput Units
- **RPS** — Requests per second
- **TPS** — Transactions per second
- **MPS** — Messages per second (e.g., Kafka)
- **OPS** — Operations per second (e.g., Redis)

### Example
If a payment service processes `5,000` transactions in `1 second`, its throughput is **`5,000 TPS`**.

Typical scale tiers for an API:
- `100 RPS` → Low traffic / early-stage app
- `1,000 RPS` → Moderate production traffic
- `10,000+ RPS` → High-throughput distributed system

> [!IMPORTANT]
> **Higher throughput does NOT automatically mean lower latency.**  
> A system can process `10,000 requests/sec` while each individual request still takes `2 seconds` to finish (e.g., via heavy parallelization or batching).

---

## 3. Latency vs. Throughput

| Dimension | Latency | Throughput |
| :--- | :--- | :--- |
| **Definition** | Time taken to complete one operation | Work completed per unit of time |
| **Units** | Milliseconds (`ms`), seconds (`s`) | `RPS`, `TPS`, `OPS`, messages/sec |
| **Focus** | **Responsiveness** (user experience) | **Capacity** (system scale) |
| **Goal** | Minimize (lower is better) | Maximize (higher is better) |
| **How to Improve** | Query tuning, caching, fewer network hops, CDN | Horizontal scaling, concurrency, connection pooling, async queues |

### Real-World Analogy: A Restaurant

- **Latency** = How long **one customer** waits from ordering until their meal arrives (`20 minutes`).
- **Throughput** = How many **total meals** the kitchen serves per hour (`500 meals/hour`).

A huge restaurant with 50 chefs can serve `500 meals/hour` (high throughput), yet each customer may still wait `20 minutes` for food to cook (moderate/high latency). Both metrics matter.

---

## 4. Can Throughput and Latency Increase Together?

**Yes—especially as a system approaches saturation.**

Consider a backend server under rising load:

| Load State | Throughput | Avg. Latency | What Is Happening? |
| :--- | :---: | :---: | :--- |
| **Normal Load** | `500 RPS` | `50 ms` | Threads & DB connections are readily available |
| **Near Saturation** | `2,000 RPS` | `700 ms` | Requests spend most of their time **waiting in queues** |

Throughput went up (`500 → 2,000 RPS`), **but responsiveness got 14x worse** (`50 ms → 700 ms`) due to queueing, CPU context switching, and database connection contention. Beyond the saturation point, throughput eventually collapses too.

```mermaid
flowchart LR
    T["Rising Traffic"] --> Q["Thread & DB Connection Queueing"]
    Q --> L["Latency Spikes (50 ms -> 700 ms)"]
    Q --> S["System Saturation"]
```

---

## 5. Little's Law (Interview Essential)

**Little's Law** defines the fundamental mathematical relationship between **concurrency**, **throughput**, and **latency** in any stable system:

$$L = \lambda W$$

Where:
- $L$ = Average number of requests currently inside the system (**concurrency**)
- $\lambda$ = Average arrival/completion rate (**throughput**)
- $W$ = Average time a request spends in the system (**latency**)

### Worked Example

Suppose an API processes **`200 requests/sec`** ($\lambda = 200$) and the average latency is **`0.5 seconds`** ($W = 0.5$):

$$L = 200 \times 0.5 = 100$$

On average, **`100` concurrent requests** are in flight inside the system at any given moment.

> [!NOTE]
> **Why interviewers love Little's Law:**  
> It lets you immediately estimate **thread pool sizes**, **DB connection pool limits**, and **queue depth** during capacity planning. If latency doubles (`0.5s → 1.0s`) at the same traffic (`200 RPS`), concurrency instantly doubles (`100 → 200` active threads/connections).

---

## 6. Interview Q&A & Quick Revision

> [!TIP]
> **Interview Q&A — How would you reduce latency in a high-traffic backend?**
>
> **Answer:**
> 1. **Measure first:** Profile latency distributions (**p50, p95, p99**, not just averages) to pinpoint the slowest stage.
> 2. **Optimize the database:** Add proper indexes, fix N+1 queries, and tune slow SQL.
> 3. **Add caching:** Serve hot reads from Redis/Memcached or a CDN to avoid repeated DB hits.
> 4. **Reduce network hops:** Batch calls, avoid chatty microservices, and use connection pooling (HikariCP / keep-alive).
> 5. **Go asynchronous:** Offload non-blocking work (emails, analytics, notifications) to Kafka or a message queue so the user gets an instant response.

### Why Percentiles (`p95` / `p99`) Matter More Than Averages
Averages hide painful outliers. If 95% of requests take `40 ms` and 5% take `3,000 ms`, the average looks fine (`~188 ms`), yet **1 in 20 users waits 3 full seconds**. Always track **p95** and **p99** tail latency in production!

### Quick Revision Summary
- **Latency** = time for 1 request (`ms`); optimize for **user speed**.
- **Throughput** = requests/unit time (`RPS`/`TPS`); optimize for **system capacity**.
- Near saturation, **throughput and latency can rise together** because of queueing.
- **Little's Law ($L = \lambda W$)** links concurrency, throughput, and latency for capacity planning.

---

⬅️ [Back to Complete HLD Roadmap](../README.md) · 📄 [System Design Fundamentals](./funndamental-system-design.md) · 📄 [Core NFRs](./core-component.md)
