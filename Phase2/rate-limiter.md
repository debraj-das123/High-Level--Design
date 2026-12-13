# Phase 2 — Rate Limiter: Algorithms, Architecture & Interview Guide

> Complete, human-readable System Design notes on **Rate Limiting**—covering why we limit traffic, the **5 core algorithms** (with math & examples), **distributed Redis & Lua architectures**, **race conditions**, and a **step-by-step MNC interview solution**.

---

## Table of Contents

1. [What Is a Rate Limiter?](#1-what-is-a-rate-limiter)
2. [What Does a Rate Limiter Control?](#2-what-does-a-rate-limiter-control)
3. [Distributed Rate Limiter Architecture](#3-distributed-rate-limiter-architecture)
4. [Overview of the 5 Core Algorithms](#4-overview-of-the-5-core-algorithms)
5. [Fixed Window Counter](#5-fixed-window-counter)
6. [Sliding Window Log](#6-sliding-window-log)
7. [Sliding Window Counter](#7-sliding-window-counter)
8. [Token Bucket](#8-token-bucket)
9. [Leaky Bucket](#9-leaky-bucket)
10. [Token Bucket vs. Leaky Bucket](#10-token-bucket-vs-leaky-bucket)
11. [5-Algorithm Master Comparison & Decision Guide](#11-5-algorithm-master-comparison--decision-guide)
12. [Distributed Challenges: Race Conditions, Bottlenecks & Failures](#12-distributed-challenges-race-conditions-bottlenecks--failures)
13. [Real Interview Example: Design a Distributed Rate Limiter](#13-real-interview-example-design-a-distributed-rate-limiter)

---

## 1. What Is a Rate Limiter?

A **Rate Limiter** is a system component that controls how many requests a client can send to a server within a specified time window.

> **In simple words:** A Rate Limiter decides whether an incoming request is **allowed** or **rejected (`HTTP 429 Too Many Requests`)** based on a configured traffic policy.

**Simple Policy Example (`5 requests / 10 seconds`):**
- Requests `1` to `5` → **Accepted (`200 OK`)**
- Request `6` → **Rejected (`429 Too Many Requests`)**

### Why Do We Need Rate Limiting?

Consider a **Shop Inventory** microservices application:

```mermaid
flowchart TD
    U["Users"] --> GW["API Gateway + Rate Limiter"]
    GW --> P["Product Service"]
    GW --> O["Order Service"]
    GW --> I["Inventory Service"]
    P --> DB[("Database")]
    O --> DB
    I --> DB
```

If one abusive client (or buggy script) sends **`50,000 requests/sec`** to `Product Service`, without a rate limiter:
- CPU spikes to 100%
- Database connection pools get exhausted
- Latency skyrockets for legitimate users
- Cascading failures can crash the entire application

A Rate Limiter blocks excessive traffic **at the edge** before it hits expensive backend compute and databases.

### Common Real-World Uses
- API Gateways & public REST APIs
- Login, password-reset, and OTP endpoints (prevent brute-force attacks)
- Payment & checkout APIs
- SaaS subscription tier quotas (Free vs. Pro vs. Enterprise)
- Search APIs & third-party API billing limits
- DDoS mitigation & bot protection

---

## 2. What Does a Rate Limiter Control?

Systems commonly layer **multiple rate-limiting dimensions** at the same time:

| Limit Type | Example Policy |
| :--- | :--- |
| **User-based** | `100 requests / minute / user` |
| **IP-based** | `20 login attempts / minute / IP` |
| **API-Key-based** | `10,000 requests / hour / API key` |
| **Endpoint-based** | `5 password-reset requests / minute` |
| **Tenant-based** | `50,000 requests / hour / organization` |
| **Global** | `100,000 requests / second` across the entire platform |

### Multi-Policy Evaluation Pipeline

```mermaid
flowchart LR
    R["Request Arrives"] --> IP["Check IP Limit"]
    IP --> USR["Check User Limit"]
    USR --> END["Check Endpoint Limit"]
    END --> GLB["Check Global Limit"]
    GLB -- "All Pass" --> OK["Allow Request"]
    GLB -- "Any Exceeded" --> REJ["Reject (HTTP 429)"]
```

If **any** mandatory policy is exceeded, the request is rejected immediately.

---

## 3. Distributed Rate Limiter Architecture

In production, traffic is served by **multiple stateless API Gateway instances**.

```mermaid
flowchart TD
    C["Client Requests"] --> LB["Load Balancer"]
    LB --> G1["Gateway 1"]
    LB --> G2["Gateway 2"]
    LB --> G3["Gateway 3"]
    G1 --> RL["Rate Limiter Middleware"]
    G2 --> RL
    G3 --> RL
    RL <--> RC[("Redis Cluster (Shared State)")]
    RL -- "Allowed" --> S["Backend Services (Product / Order / Inventory)"]
    RL -- "Exceeded" --> R429["HTTP 429 Too Many Requests"]
```

### Why Use Redis?
Suppose you have **3 API Gateway instances** and want a global limit of **`100 requests/minute`** per user.  
If each gateway tracks counters in local memory independently, a user distributed across all 3 gateways could send:

$$3 \times 100 = 300 \text{ requests/minute}$$

**Redis** provides fast, centralized, shared in-memory state across all gateway instances.

> [!IMPORTANT]
> Simply storing counters in Redis is **not enough**—rate-limit checks and increments must execute **atomically** (e.g., via Redis Lua scripts) to prevent race conditions under high concurrency.

---

## 4. Overview of the 5 Core Algorithms

1. **Fixed Window Counter** — Counts requests in fixed calendar intervals. Very simple and lightweight, but allows **boundary bursts**.
2. **Sliding Window Log** — Tracks exact request timestamps in a rolling window. Accurate, but memory-heavy.
3. **Sliding Window Counter** — Blends previous and current window counters with a weighted estimate. Great memory/accuracy balance.
4. **Token Bucket** — Tokens refill at a steady rate; requests consume tokens. Supports **controlled bursts** *(industry favorite for APIs)*.
5. **Leaky Bucket** — Queues incoming requests and processes them at a fixed rate. **Smooths** bursty traffic.

---

## 5. Fixed Window Counter

### 5.1 How It Works
Time is divided into fixed-size buckets (e.g., 1-minute windows: `12:00:00–12:00:59`, `12:01:00–12:01:59`). Each window maintains a counter.

**Limit = `5 requests / minute`:**
```text
Window 1 (12:00:00 - 12:00:59):  [1] [2] [3] [4] [5]  (6th -> REJECT)
Window 2 (12:01:00 - 12:01:59):  [1] [2] [3] [4] [5]  (6th -> REJECT)
```

| Time | Request # | Window Counter | Decision |
| :--- | :---: | :---: | :---: |
| `12:00:10` | 1 | `1` | ✅ Allow |
| `12:00:15` | 2 | `2` | ✅ Allow |
| `12:00:20` | 3 | `3` | ✅ Allow |
| `12:00:25` | 4 | `4` | ✅ Allow |
| `12:00:30` | 5 | `5` | ✅ Allow |
| `12:00:40` | 6 | `5` *(limit reached)* | ❌ Reject (`429`) |
| `12:01:00` | 7 | `1` *(new window)* | ✅ Allow |

### 5.2 The Biggest Problem: Boundary Burst

> [!WARNING]
> **Fixed Window Boundary Burst Problem:**  
> Suppose the limit is **`5 requests / minute`**. A user sends:
> - **5 requests** at `12:00:59.500` (end of Window 1)
> - **5 requests** at `12:01:00.500` (start of Window 2)
>
> **Result:** **10 requests pass within ~1 second**—double the intended limit!

```mermaid
flowchart LR
    W1["12:00:59.500 -> 5 Requests (Window 1 Allowed)"] --> B["1-Second Boundary"] --> W2["12:01:00.500 -> 5 Requests (Window 2 Allowed)"]
    B -. "10 requests in ~1 sec!" .-> WARN["Exceeds 5 req/min intention"]
```

### 5.3 Redis Implementation Idea
```text
Key   : rate:user:123:2026-12-13-12:00
Value : 5
TTL   : 60 seconds
```

> [!NOTE]
> `INCR` and `EXPIRE` must be executed atomically (e.g., inside a Lua script or `MULTI`/transaction)—if the app crashes between `INCR` and `EXPIRE`, the key could stay stuck forever without a TTL.

### 5.4 Pros, Cons & When to Use

| Pros | Cons | Best Used For |
| :--- | :--- | :--- |
| Extremely simple & fast | Suffers from boundary bursts | Coarse per-minute/hour API quotas |
| Tiny memory footprint (1 integer/user) | Does not smooth traffic spikes | Low-cost counters where edge bursts are acceptable |

---

## 6. Sliding Window Log

### 6.1 How It Works
Instead of fixed calendar minutes, **Sliding Window Log** tracks a **rolling lookback window** (`[now - windowSize, now]`) by storing the exact timestamp of every accepted request.

**Example (`Limit = 5 requests / 60 seconds`):**
- Stored timestamps: `12:00:10`, `12:00:20`, `12:00:25`, `12:00:40`, `12:00:55`
- At **`12:01:00`** (window `12:00:00 – 12:01:00`): `5` timestamps remain → Next request is **REJECTED**.
- At **`12:01:11`** (window `12:00:11 – 12:01:11`): `12:00:10` expires (`4` remain) → Next request is **ALLOWED**.

### 6.2 Algorithm Steps (Atomic Execution)
```text
1. now = current_timestamp
2. Remove all timestamps older than (now - window_size)
3. Count remaining timestamps in the log
4. If count < limit:
       Add `now` to the log -> ALLOW
   Else:
       REJECT (HTTP 429)
```

### 6.3 Worked Timeline (`Limit = 3 requests / 10 seconds`)
- `10:00:01` (Req 1) → ✅ **Allow** *(log: `[1]`)*
- `10:00:03` (Req 2) → ✅ **Allow** *(log: `[1, 3]`)*
- `10:00:05` (Req 3) → ✅ **Allow** *(log: `[1, 3, 5]`)*
- `10:00:06` (Req 4) → ❌ **Reject** *(window `09:59:56–10:00:06` has 3 requests)*
- `10:00:12` (Req 5) → ✅ **Allow** *(`10:00:01` expired; only `[3, 5]` remain)*

### 6.4 Redis Data Structure: Sorted Set (`ZSET`)
```text
Key: rate:user:123:products

Score (timestamp) | Member (unique request ID)
------------------+---------------------------
10001             | request-1
10003             | request-2
10005             | request-3
```
Old entries are pruned cleanly with `ZREMRANGEBYSCORE` inside a Redis Lua script.

### 6.5 Complexity, Pros & Cons
For $N$ requests allowed in the window:
- **Memory:** $O(N)$ per user/key
- **Insertion:** $O(\log N)$ in a Redis Sorted Set
- **Pruning:** Proportional to expired timestamps removed

| Pros | Cons | Best Used For |
| :--- | :--- | :--- |
| 100% accurate rolling-window enforcement | High memory usage (stores every request timestamp) | Strict security/login/OTP endpoints |
| Zero boundary burst issues | Higher write/cleanup overhead at huge scale | Moderate traffic requiring exact limits |

---

## 7. Sliding Window Counter

### 7.1 How It Works
**Sliding Window Counter** is a smart **hybrid** of Fixed Window and Sliding Window Log. It avoids storing individual timestamps by computing a **weighted sum** of the **previous window counter** and **current window counter**.

```text
|<------ Previous Window ------>|<------ Current Window ------->|
|            80 req             |            30 req             |
|-------------------------------|-------------------------------|
                                        ^
                                  Current Time (25% elapsed)
```

### 7.2 Formula

$$\text{EstimatedCount} = C_{\text{current}} + C_{\text{previous}} \times (1 - f)$$

Where:
- $C_{\text{current}}$ = Request count in the current fixed window
- $C_{\text{previous}}$ = Request count in the previous fixed window
- $f$ = Fraction of the current window that has already elapsed ($0 \le f \le 1$)

### 7.3 Worked Examples (`Limit = 100 requests / minute`)

**Example A (Allowed):**
- $C_{\text{previous}} = 80$, $C_{\text{current}} = 30$, elapsed = `25%` ($f = 0.25$)

$$\text{EstimatedCount} = 30 + 80 \times (1 - 0.25) = 30 + 60 = 90 < 100 \implies \textbf{ALLOW}$$

**Example B (Rejected):**
- $C_{\text{previous}} = 100$, $C_{\text{current}} = 50$, elapsed = `50%` ($f = 0.50$)

$$\text{EstimatedCount} = 50 + 100 \times (1 - 0.50) = 50 + 50 = 100 \implies \textbf{REJECT}$$

### 7.4 Why Is It an Approximation?
It assumes traffic in the previous window was **uniformly distributed**. If all 100 requests in the previous window arrived in its final 1 second, the weighted formula treats only $(1 - f)$ of them as overlapping—so it is a close approximation rather than mathematically exact like Sliding Window Log.

| Pros | Cons | Best Used For |
| :--- | :--- | :--- |
| Very low memory (just 2 counters/window) | Approximate (assumes uniform distribution) | High-volume API gateways (Cloudflare style) |
| Smooths out boundary burst spikes | Slightly more logic on window rollovers | Best balance of speed, memory & accuracy |

---

## 8. Token Bucket

> [!IMPORTANT]
> **Interview Favorite:** Token Bucket is the most widely used rate-limiting algorithm in real-world API Gateways (AWS API Gateway, Stripe, Spring Cloud Gateway, Envoy) because it enforces a sustained average rate while naturally allowing **short, controlled bursts**.

### 8.1 How It Works
Imagine a bucket holding up to $B$ tokens that continuously refills at rate $r$ tokens/sec:
- Each incoming request requires $q$ tokens (usually `1`, or more for heavy operations).
- If enough tokens exist → consume $q$ tokens and **ALLOW**.
- If not enough tokens exist → **REJECT** (or delay).

```mermaid
flowchart TD
    REF["Refill Rate: r tokens/sec"] --> B["Token Bucket (Max Capacity B)"]
    REQ["Incoming Request (Cost q tokens)"] --> CHK{"Available Tokens >= q?"}
    B --> CHK
    CHK -- "Yes" --> DEC["Consume q Tokens -> ALLOW"]
    CHK -- "No" --> REJ["REJECT (HTTP 429)"]
```

### 8.2 Key Parameters & Weighted Costs

| Parameter | Meaning |
| :---: | :--- |
| $B$ | **Bucket Capacity** (maximum burst size) |
| $r$ | **Refill Rate** (tokens added per second = sustained rate) |
| $T$ | **Current Tokens** currently inside the bucket |
| $q$ | **Request Cost** (tokens consumed per request) |

**Weighted Request Cost Example:**
- `GET /products` → `1 token`
- `POST /orders` → `3 tokens`
- `POST /report` → `10 tokens`

### 8.3 Mathematical Model (Lazy Refill)
Instead of running a background timer for millions of users, calculate refilled tokens **on demand** when a request arrives after elapsed time $\Delta t$:

$$T_{\text{new}} = \min(B,\; T + r \cdot \Delta t)$$

If $T_{\text{new}} \ge q$:

$$T_{\text{remaining}} = T_{\text{new}} - q \quad (\text{ALLOW})$$

Otherwise: **REJECT (`HTTP 429`)**.

### 8.4 Worked Example
**Config:** Capacity $B = 10$, Refill Rate $r = 2\text{ tokens/sec}$, Cost $q = 1$.
1. **Start:** Bucket is full ($T = 10$).
2. User sends **10 requests immediately** → all 10 succeed (`9, 8, ..., 0` tokens left).
3. **Request 11** arrives immediately → **REJECTED** ($T = 0$).
4. **After 1 second:** $2$ tokens refill → `2` more requests succeed.
5. **After 2 more seconds idle:** $4$ tokens accumulate (capped at max $B = 10$).

### 8.5 Burst vs. Sustained Rate
Suppose $B = 100$ and $r = 10\text{ tokens/sec}$:
- After idle time, a client can burst **100 requests instantaneously**.
- Once depleted, sustained traffic is strictly capped at **10 requests/sec**.
- **$B$ controls burst size; $r$ controls long-term average rate.**

| Pros | Cons | Best Used For |
| :--- | :--- | :--- |
| Supports controlled traffic bursts | Does not guarantee flat/smooth downstream output | Public API Gateways & SaaS quotas |
| Tiny state (only `tokens` + `last_refill` per key) | Needs atomic updates in distributed Redis | APIs with weighted request costs |

---

## 9. Leaky Bucket

### 9.1 How It Works
Imagine a bucket with a small hole at the bottom: water pours in at erratic speeds, but leaks out at a **constant, steady rate**.

In backend systems, **Leaky Bucket** is commonly implemented as a **bounded FIFO queue** drained by workers at a fixed processing rate:

```mermaid
flowchart LR
    IN["Bursty Requests (10, 20, 50/sec)"] --> Q{"Bounded Queue (Cap = 30)"}
    Q -- "Queue Full" --> REJ["Drop / Reject Request"]
    Q -- "Queued" --> W["Fixed-Rate Worker (10 req/sec)"]
    W --> API["Backend API (Steady Load)"]
```

### 9.2 Worked Example
**Config:** Processing rate = `10 req/sec`, Queue capacity = `30 requests`.
- A sudden burst of **`50` requests** arrives:
  - **`30`** enter the queue
  - **`20`** overflow and are **rejected**
  - The worker drains the queue steadily at **`10 req/sec`**

### 9.3 Conceptual Queue Algorithm
```text
On Request Arrival:
    if queue.size() < capacity:
        queue.enqueue(request)
    else:
        reject(429)

Background Worker / Scheduler:
    process 1 request every (1 / rate) seconds
```

| Pros | Cons | Best Used For |
| :--- | :--- | :--- |
| **Smooths** spiky traffic into a steady stream | Adds queueing wait latency | Traffic shaping & network packet policing |
| Protects fragile downstream services | Full queue drops requests; slow backend builds backlog | Background jobs, webhooks, async message queues |

---

## 10. Token Bucket vs. Leaky Bucket

| Feature | Token Bucket | Leaky Bucket |
| :--- | :--- | :--- |
| **Primary Goal** | Enforce average rate while allowing bursts | Smooth bursty input into a fixed output rate |
| **Mechanism** | Tokens refill periodically | Bounded FIFO queue drained at fixed rate |
| **Burst Handling** | Requests execute **immediately** if tokens exist | Bursts are **buffered** in a queue (adds wait latency) |
| **State Stored** | `tokens` + `last_refill` timestamp | Queue contents / water-level state |
| **Rejection Trigger** | Insufficient tokens | Queue is full |
| **Best Fit** | User-facing API rate limiting & quotas | Downstream traffic shaping & steady job processing |

> [!TIP]
> **Interview Answer — "Which one is better?"**  
> **Neither is universally better.** Choose **Token Bucket** for most API rate limiters because real users send bursty traffic and expect immediate responses. Choose **Leaky Bucket** when downstream systems (like legacy databases or third-party webhooks) require a strictly smooth, constant request rate.

---

## 11. 5-Algorithm Master Comparison & Decision Guide

| Algorithm | Accuracy | Memory / Key | Burst Behavior | Complexity |
| :--- | :---: | :---: | :--- | :---: |
| **Fixed Window** | Coarse | Very Low | Allows `2x` boundary bursts | Low |
| **Sliding Window Log** | Exact rolling count | High ($O(N)$) | Strictly enforces rolling cap | Medium–High |
| **Sliding Window Counter** | Approximate | Low | Smooths boundary bursts | Medium |
| **Token Bucket** | Rate + burst policy | Low | Supports controlled bursts up to $B$ | Medium |
| **Leaky Bucket** | Constant output rate | Queue-dependent | Buffers bursts, smooths output | Medium–High |

### Quick Decision Guide
- **Simple coarse quota & minimal overhead?** → **Fixed Window**
- **Strict exact rolling-window limit (e.g., login/OTP)?** → **Sliding Window Log**
- **High-scale gateway wanting low memory + good accuracy?** → **Sliding Window Counter**
- **Burst-tolerant public/SaaS APIs (most common choice)?** → **Token Bucket**
- **Smooth steady processing to protect downstream workers?** → **Leaky Bucket**

---

## 12. Distributed Challenges: Race Conditions, Bottlenecks & Failures

When scaling across multiple gateways (`Gateway A`, `Gateway B`, `Gateway C`), Redis solves shared state—but introduces **3 critical distributed systems challenges**.

### Challenge 1: Race Conditions (Read-Modify-Write)
Suppose `tokens = 1` in Redis. Two gateways read simultaneously:

```mermaid
sequenceDiagram
    participant GA as Gateway A
    participant GB as Gateway B
    participant R as Redis (tokens = 1)

    GA->>R: GET tokens -> 1
    GB->>R: GET tokens -> 1
    Note over GA,GB: Both see tokens = 1!
    GA->>R: SET tokens = 0 (ALLOW)
    GB->>R: SET tokens = 0 (ALLOW)
    Note over R: Bug: 2 requests consumed 1 token!
```

**Solution: Atomic Redis Lua Script**  
Redis executes Lua scripts **single-threaded and atomically**. No other command can interleave between reading and updating:

```mermaid
flowchart LR
    L1["1. Read State"] --> L2["2. Calculate Refill"] --> L3["3. Check Tokens >= q"] --> L4["4. Consume & Save"] --> L5["5. Return Decision"]
```

---

### Challenge 2: Redis Becomes a Bottleneck
At hundreds of thousands of RPS, hitting Redis on every request adds network hops and load.

**Production Mitigations:**
- **Redis Cluster Sharding** — Shard keys by `user_id` or `api_key` across nodes.
- **Token Leasing (Batching)** — Gateways fetch a small batch of tokens (e.g., `10` at a time) into local memory to cut Redis round trips.
- **Local Fallback Limits** — Coarse in-memory gateway limits to shed extreme DDoS spikes before hitting Redis.
- **Hierarchical Quotas** — Separate fast edge protection from fine-grained tenant quotas.

---

### Challenge 3: What Happens If Redis Fails?

```mermaid
flowchart TD
    RF["Redis Cluster Unavailable"] --> POL{"Failure Policy?"}
    POL -- "Fail Open" --> FO["Allow Traffic (Prioritize Availability, Risk Abuse)"]
    POL -- "Fail Closed" --> FC["Reject Traffic (Prioritize Security, Risk Outage)"]
    POL -- "Degraded Mode" --> DM["Enforce Local In-Memory Limits Until Redis Recovers"]
```

Choose the policy per endpoint risk:
- **Public product browsing** → **Fail Open** or **Degraded Local Limit** (never take down the store).
- **Payment / OTP / brute-force sensitive endpoints** → **Fail Closed** or strict **Degraded Local Limit**.

---

## 13. Real Interview Example: Design a Distributed Rate Limiter

> **Prompt:** *Design a distributed rate limiter allowing **`100 requests/minute`** per authenticated user across multiple API Gateways.*

### Step 1 — Requirements
- **Functional:** Limit per authenticated user (`userId`), configurable rules, reject excess with `HTTP 429`, support horizontal gateway scaling.
- **Non-Functional:** Ultra-low latency (`< 2–5 ms` overhead), high availability, distributed consistency, scalable.

### Step 2 — Choose Algorithm
- **Token Bucket** with:
  - Bucket Capacity $B = 100$ tokens
  - Refill Rate $r = \frac{100}{60} \approx 1.67\text{ tokens/sec}$
  - Cost $q = 1$ token per request
- Allows bursts up to `100` after idle periods while maintaining a sustained average of `100 req/min`. *(Use Sliding Window Log if strict exact rolling semantics are mandated.)*

### Step 3 — System Architecture

```mermaid
flowchart LR
    C["Client"] --> LB["Load Balancer"]
    LB --> GW["Spring Cloud Gateway + Rate Limiter"]
    GW <--> RC[("Redis Cluster (Lua Scripts)")]
    GW -- "Allowed" --> BE["Backend Microservice"]
    GW -- "Rejected" --> E429["HTTP 429 Too Many Requests"]
```

### Step 4 — Redis State Schema
```text
Key   : rate_limit:user:123
Value : { "tokens": 45, "last_refill": 1797169460 }
```

### Step 5 — Request Execution Workflow

```mermaid
flowchart TD
    A["Request Arrives"] --> B["Extract User ID"]
    B --> C["Load Rate-Limit Policy"]
    C --> D["Execute Atomic Token Bucket (Redis Lua)"]
    D --> E{"Tokens >= 1?"}
    E -- "Yes" --> F["Consume 1 Token -> Forward to Backend"]
    E -- "No" --> G["Reject -> HTTP 429 (+ Retry-After Header)"]
```

### Step 6 — Scaling & Production Hardening
- **Redis Cluster** sharded by user/key for horizontal throughput
- **Atomic Lua scripts** to eliminate distributed race conditions
- **Local gateway safeguards** to absorb extreme spikes
- **Observability** (track `429` rates, Redis p99 latency, hit/miss metrics)
- **Risk-based fail-open / fail-closed** fallback policies

---

⬅️ [Back to Complete HLD Roadmap](../README.md) · 📄 [Networking Fundamentals](./networking.md) · 📄 [Proxy & Reverse Proxy](./proxy.md)
