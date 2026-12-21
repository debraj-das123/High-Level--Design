# Phase 2 — Connection Pooling & Keep-Alive *(HTTP & TCP)*

> Clean, human-readable, notes-level System Design guide covering **Connection Pooling (HikariCP)**, **Pool Tuning & Exhaustion**, **Microservice Pool Sizing**, **HTTP Keep-Alive (Persistent Connections)**, **TCP Keepalive**, **Java HTTP Clients**, and **15 Interview Q&As**.

---

## Table of Contents

1. [Connection Pooling — Fundamentals](#1-connection-pooling--fundamentals)
2. [How Connection Pooling Works](#2-how-connection-pooling-works)
3. [Connection Pool Architecture](#3-connection-pool-architecture)
4. [Connection Pool Terminology](#4-connection-pool-terminology)
5. [Connection Pool Configuration](#5-connection-pool-configuration)
6. [Connection Pooling in Microservices](#6-connection-pooling-in-microservices)
7. [Keep-Alive Overview](#7-keep-alive-overview)
8. [HTTP Keep-Alive (Persistent Connections)](#8-http-keep-alive-persistent-connections)
9. [TCP Keepalive](#9-tcp-keepalive)
10. [HTTP Keep-Alive vs. TCP Keepalive](#10-http-keep-alive-vs-tcp-keepalive)
11. [Keep-Alive & Pooling in Java HTTP Clients](#11-keep-alive--pooling-in-java-http-clients)
12. [Pooling vs. Keep-Alive vs. Reconnection vs. Heartbeat](#12-pooling-vs-keep-alive-vs-reconnection-vs-heartbeat)
13. [End-to-End Architecture in System Design](#13-end-to-end-architecture-in-system-design)
14. [Production-Level Best Practices](#14-production-level-best-practices)
15. [Common Interview Questions & Answers](#15-common-interview-questions--answers)

---

## 1. Connection Pooling — Fundamentals

### 1.1 What Is a Connection?
A **connection** is a communication channel established between two systems to exchange data—for example:
- Spring Boot Application ↔ PostgreSQL Database
- API Gateway ↔ Inventory Service
- Java Application ↔ Redis

Opening a fresh connection isn't free—it often requires a **TCP 3-way handshake**, a **TLS handshake**, **authentication**, and **session setup**. Doing that on every single request burns CPU and adds noticeable latency.

### 1.2 What Is Connection Pooling?
**Connection Pooling** maintains a pre-opened collection of reusable connections so application threads can **borrow and return** existing connections instead of opening and closing a brand-new connection per request.

A connection pool manages: creation, allocation, reuse, release, idle retirement, max lifetime, health validation, and wait queues.

### 1.3 Why Do We Need Connection Pooling?

```mermaid
flowchart LR
    subgraph NoPool ["Without Pooling (1,000 Requests = 1,000 Handshakes)"]
        R1["Req 1"] --> O1["Open -> Query -> Close"]
        R2["Req 2"] --> O2["Open -> Query -> Close"]
    end

    subgraph WithPool ["With Connection Pool (Reuse Existing Connections)"]
        APP["Application Threads"] --> POOL["Connection Pool (C1..C5)"]
        POOL --> DB[("Database")]
    end
```

**Key Benefits:**
- Eliminates repeated TCP/TLS/DB handshake overhead
- Lowers database operation latency
- Protects the database by capping maximum concurrent connections
- Improves resource efficiency and overall throughput

> [!IMPORTANT]
> **Critical Reality Check:** Connection pooling does **not** make slow SQL queries faster—it only removes connection setup/teardown overhead. Unindexed tables and bad queries still need query optimization.

---

## 2. How Connection Pooling Works

```mermaid
sequenceDiagram
    participant T as App Thread
    participant P as Connection Pool (HikariCP)
    participant DB as PostgreSQL

    Note over P,DB: Startup: Pool pre-creates initial connections
    T->>P: 1. Request Connection
    P-->>T: 2. Lend Idle Connection (C1)
    T->>DB: 3. Execute SQL over C1
    DB-->>T: 4. Return Query Result
    T->>P: 5. connection.close() -> Returns C1 to Pool
```

1. On startup, the pool initializes connections per configuration.
2. When a request needs DB access, the thread borrows an idle connection from the pool.
3. After executing SQL, the thread releases the connection back to the pool so the next request can reuse it.

> [!NOTE]
> **Important Java / JDBC Detail:** When using a connection pool like HikariCP, calling `connection.close()` does **not** destroy the physical TCP/PostgreSQL socket—it simply **returns the connection to the pool**. Always use `try-with-resources` so borrowed connections are never leaked on exceptions!

```java
try (Connection conn = dataSource.getConnection();
     PreparedStatement ps = conn.prepareStatement("SELECT * FROM products WHERE id = ?")) {
    // Use connection safely; try-with-resources automatically returns it to the pool.
}
```

---

## 3. Connection Pool Architecture

```mermaid
flowchart TD
    U["Users"] --> LB["Load Balancer"]
    LB --> API["Spring Boot API"]
    API --> SVC["Service Layer"]
    SVC --> CP["Connection Pool (HikariCP)"]
    CP --> C1["Conn 1"]
    CP --> C2["Conn 2"]
    CP --> C3["Conn 3"]
    C1 --> PG[("PostgreSQL")]
    C2 --> PG
    C3 --> PG
```

The connection pool sits between your application's thread pool and PostgreSQL, acting as the gatekeeper for database connections.

---

## 4. Connection Pool Terminology

| Term | Meaning |
| :--- | :--- |
| **Pool** | Managed collection of reusable connections |
| **Active Connection** | Connection currently borrowed by an executing thread |
| **Idle Connection** | Open connection sitting ready for the next request |
| **Maximum Pool Size** | Hard ceiling on total connections managed by the pool |
| **Minimum Idle** | Target minimum number of idle connections kept warm |
| **Acquisition Timeout** | Max time a thread waits for a connection before throwing an error |
| **Max Lifetime** | Max age of a connection before graceful retirement/replacement |
| **Validation** | Quick check verifying a connection hasn't died silently |
| **Pool Exhaustion** | All connections are active and waiting requests hit timeout |

**Active vs. Idle Example:**  
If `Total = 10` (`6` active + `4` idle), the next request immediately borrows one of the `4` idle connections. If all `10` become active, the 11th request waits until one returns—or fails when `connection-timeout` expires.

---

## 5. Connection Pool Configuration

```yaml
spring:
  datasource:
    hikari:
      maximum-pool-size: 10     # Max total connections in this pool
      minimum-idle: 5           # Desired warm idle connections
      connection-timeout: 30000 # 30 seconds max wait to borrow a connection
      idle-timeout: 600000      # 10 minutes before retiring extra idle connections
      max-lifetime: 1800000     # 30 minutes max connection age before replacement
```

| Parameter | Purpose |
| :--- | :--- |
| **Maximum Pool Size** | Caps total connections this pool can open |
| **Minimum Idle** | Keeps warm connections ready to avoid cold-start spikes |
| **Connection Timeout** | Fails fast (`30,000 ms`) instead of hanging threads forever during exhaustion |
| **Idle Timeout** | Retires unused connections (`10 min`) when shrinking below max size |
| **Max Lifetime** | Proactively recycles connections (`30 min`) slightly **below** DB/firewall timeouts |
| **Validation & Leak Detection** | Verifies liveness and logs warnings if a thread holds a connection too long |

> [!WARNING]
> **Bigger Pool ≠ Better Performance!**  
> Setting `maximum-pool-size: 500` often **hurts** throughput: excessive connections consume DB RAM, trigger CPU context switching, increase lock contention, and can crash PostgreSQL. Keep pools sized tightly to DB CPU cores and disk I/O capacity.

---

## 6. Connection Pooling in Microservices

In a **Shop Inventory** microservices architecture, each service that owns a database maintains its **own** connection pool:

```mermaid
flowchart TD
    GW["API Gateway"] --> PS["Product Service"]
    GW --> IS["Inventory Service"]
    GW --> AS["Auth Service"]

    PS --> PP["Pool P (HikariCP)"] --> PDB[("Product DB")]
    IS --> PI["Pool I (HikariCP)"] --> IDB[("Inventory DB")]
    AS --> PA["Pool A (HikariCP)"] --> ADB[("Auth DB")]
```

> [!IMPORTANT]
> **Replica Multiplication Trap:**  
> If `Product Service` has `10` Kubernetes pods and each pod has `maximum-pool-size: 20`, `Product DB` faces **`10 × 20 = 200` simultaneous connections**! Always multiply `replicas × pool_size` against your database's `max_connections` limit (or add a DB proxy like **PgBouncer**).

---

## 7. Keep-Alive Overview

"Keep-Alive" appears in networking at **two distinct layers**. Interviewers test whether you know the difference:

1. **HTTP Persistent Connections (`HTTP Keep-Alive`)** — Application layer (connection **reuse**).
2. **TCP Keepalive** — Transport layer (idle connection **liveness probing**).

---

## 8. HTTP Keep-Alive *(Persistent Connections)*

### What Is HTTP Keep-Alive?
**HTTP Keep-Alive** allows multiple HTTP request-response cycles to reuse the **same underlying TCP connection**, eliminating repeated TCP + TLS handshakes.

```mermaid
sequenceDiagram
    participant C1 as Client (No Keep-Alive)
    participant S1 as Server 1
    participant C2 as Client (HTTP Keep-Alive)
    participant S2 as Server 2

    rect rgb(248, 244, 244)
        Note over C1,S1: New TCP Handshake Every Request
        C1->>S1: TCP Connect + Req 1
        S1-->>C1: Resp 1 + Close
        C1->>S1: New TCP Connect + Req 2
        S1-->>C1: Resp 2 + Close
    end

    rect rgb(235, 248, 255)
        Note over C2,S2: Reused Persistent TCP Connection
        C2->>S2: TCP Connect (Once)
        C2->>S2: HTTP Req 1
        S2-->>C2: HTTP Resp 1
        C2->>S2: HTTP Req 2
        S2-->>C2: HTTP Resp 2
        C2->>S2: HTTP Req 3
        S2-->>C2: HTTP Resp 3
    end
```

### Evolution Across HTTP Versions

| Version | Connection Behavior |
| :--- | :--- |
| **HTTP/1.0** | Non-persistent by default (closes after 1 request unless `Connection: keep-alive` is negotiated) |
| **HTTP/1.1** | **Persistent by default** (`Connection: keep-alive` header is mostly legacy) |
| **HTTP/2** | **Multiplexes** many concurrent streams over one TCP connection (does not use HTTP/1.x `Connection` header) |
| **HTTP/3** | Runs over **QUIC (UDP)** with native connection reuse and stream multiplexing |

---

## 9. TCP Keepalive

### What Is TCP Keepalive?
**TCP Keepalive** is an OS/transport-level mechanism that sends empty probe packets on an **idle** TCP connection to check whether the remote peer is still reachable.

```mermaid
sequenceDiagram
    participant A as Application A
    participant B as Application B

    Note over A,B: TCP Connection Established -> Goes Idle
    A->>B: TCP Keepalive Probe
    B-->>A: ACK (Peer is alive)
    Note over B: Peer crashes / NAT drops mapping
    A->>B: TCP Keepalive Probe (Retries...)
    Note over A: Repeated failures -> Mark socket DEAD
```

### Why It Matters & Where It Falls Short
- **Why needed:** Detects silent server crashes, unplugged network cables, or NAT/firewall idle table drops when no app traffic is flowing.
- **Limitations (Crucial for Interviews):** TCP Keepalive does **not** verify that the application process isn't deadlocked, does **not** confirm a request succeeded, does **not** guarantee message delivery, and does **not** auto-reconnect. You still need **application-level health checks/heartbeats** and retry logic.

---

## 10. HTTP Keep-Alive vs. TCP Keepalive

| Feature | HTTP Keep-Alive *(Persistent Connection)* | TCP Keepalive |
| :--- | :--- | :--- |
| **OSI Layer** | Application Layer (HTTP) | Transport Layer (TCP) |
| **Primary Purpose** | **Reuse** one TCP connection across multiple HTTP calls | **Probe** idle TCP sockets to detect dead peers |
| **Traffic Sent** | Actual HTTP requests & responses | Lightweight TCP probes during idle silence |
| **Reduces Setup Latency?** | ✅ Yes (avoids repeated TCP/TLS handshakes) | ❌ No |
| **Detects Dead Idle Peer?** | ❌ Not its core role | ✅ Yes |
| **Configured In** | HTTP client/server settings | OS kernel / socket options |

> [!TIP]
> **1-Sentence Interview Answer:** *HTTP Keep-Alive is about **reusing connections** for multiple requests; TCP Keepalive is about **probing idle connections** to detect unreachable peers.*

---

## 11. Keep-Alive & Pooling in Java HTTP Clients

When `Inventory Service` repeatedly calls `Product Service`, reusing an HTTP client (such as **Java `HttpClient`**, **Apache HttpClient**, **OkHttp**, or **Spring WebClient / RestClient**) enables internal connection pooling and HTTP/2 or Keep-Alive reuse:

```java
// Best Practice: Create ONCE as a singleton bean and reuse across requests!
HttpClient client = HttpClient.newBuilder()
        .version(HttpClient.Version.HTTP_2)
        .connectTimeout(Duration.ofSeconds(3))
        .build();

HttpRequest request = HttpRequest.newBuilder()
        .uri(URI.create("https://example.com/api/products"))
        .timeout(Duration.ofSeconds(5))
        .GET()
        .build();

HttpResponse<String> response = client.send(request, HttpResponse.BodyHandlers.ofString());
```

> [!WARNING]
> **Common Bug:** Never instantiate `HttpClient.newHttpClient()` inside a request handler method—doing so destroys connection reuse and leaks sockets under load!

---

## 12. Pooling vs. Keep-Alive vs. Reconnection vs. Heartbeat

| Concept | Core Responsibility |
| :--- | :--- |
| **Connection Pooling** | Manages, allocates, and reuses a **collection** of open connections |
| **HTTP Keep-Alive** | Keeps an individual HTTP connection open for **multiple sequential exchanges** |
| **TCP Keepalive** | OS-level probe checking if an idle TCP peer is still reachable |
| **Reconnection** | Opens a **brand-new** connection after a failure or timeout |
| **Heartbeat** | **Application-level** ping/pong (e.g., WebSocket, Kafka) confirming app liveness |

These mechanisms work together: a **Connection Pool** manages **persistent connections**, **TCP Keepalive** (or app **heartbeats**) detects dead idle sockets, and **reconnection** replaces broken ones.

---

## 13. End-to-End Architecture in System Design

```mermaid
flowchart TD
    C["Clients"] --> LB["Load Balancer"]
    LB --> GW["API Gateway"]
    GW --> INV["Inventory Service"]
    INV --> HP["HTTP Client Pool (Keep-Alive / HTTP2)"]
    INV --> HK["HikariCP DB Pool"]
    HP --> PROD["Product Service"]
    HK --> PG[("PostgreSQL")]
```

Combining **HTTP client pooling** between services + **HikariCP DB pooling** + **proper timeouts** + **bounded retries with backoff/jitter** reduces connection churn and latency—though it still complements (never replaces) good indexing, caching, and horizontal scaling.

---

## 14. Production-Level Best Practices

| Area | Production Checklist |
| :--- | :--- |
| **Database Pool (HikariCP)** | Size pools based on DB cores & `replicas × pool_size`; keep transactions short; **never** make external HTTP calls inside DB transactions; enable leak detection & acquisition timeouts; monitor active/idle/pending metrics |
| **HTTP Clients** | Reuse singleton HTTP client instances; set strict connect & read timeouts; prefer HTTP/2 multiplexing when supported; handle stale connections; retry only idempotent/safe errors with backoff + jitter |
| **TCP Keepalive** | Know OS defaults; tune only when justified (e.g., NAT/firewall drops); use **app-level heartbeats** for true application health checks |

---

## 15. Common Interview Questions & Answers

**Q1. What is Connection Pooling?**  
A technique that maintains pre-established reusable connections so threads borrow and return them instead of opening a new connection per operation.

**Q2. Why is Connection Pooling important?**  
It eliminates repeated TCP/TLS/DB handshake overhead, cuts latency, improves resource efficiency, and prevents overwhelming the database with unlimited concurrent connections.

**Q3. What is HikariCP?**  
A fast, lightweight JDBC connection pool used by default in Spring Boot to manage and reuse database connections.

**Q4. What happens when a Connection Pool is exhausted?**  
Incoming threads wait in a queue up to `connection-timeout`. If no connection frees up in time, the request fails with an acquisition timeout exception.

**Q5. Is a bigger connection pool always better?**  
No. Too many connections exhaust database memory, spike CPU context switching, increase lock contention, and degrade overall throughput.

**Q6. What is a connection leak?**  
When application code borrows a connection and fails to close/return it (e.g., missing `try-with-resources`), permanently shrinking available pool capacity until exhaustion.

**Q7. What is HTTP Keep-Alive?**  
Reusing a single underlying TCP connection for multiple sequential HTTP request-response cycles.

**Q8. What is TCP Keepalive?**  
Transport-layer probes sent on idle TCP connections to check whether the remote peer or network path is still alive.

**Q9. Does TCP Keepalive reconnect a broken connection?**  
No. It only helps detect dead connections; the application/client must open a new connection.

**Q10. Is HTTP Keep-Alive the same as TCP Keepalive?**  
No. HTTP Keep-Alive reuses connections for HTTP requests; TCP Keepalive probes idle sockets at the transport layer for reachability.

**Q11. Does HTTP/2 use `Connection: keep-alive`?**  
No. HTTP/2 natively uses persistent multiplexed connections and forbids the HTTP/1.x `Connection: keep-alive` header.

**Q12. Does Connection Pooling eliminate TCP handshakes?**  
It eliminates them for **reused** operations—handshakes still happen when the pool initially creates or replaces connections.

**Q13. Can Connection Pooling improve throughput?**  
Yes, by removing handshake overhead and controlling DB concurrency, though peak throughput still depends on query performance and DB hardware.

**Q14. How do you troubleshoot connection pool exhaustion?**  
Check pool metrics (active, idle, pending threads, wait time), inspect slow SQL queries, check for long-running transactions or external API calls held inside transactions, check leak detection logs, and verify `replicas × pool_size` vs. DB capacity.

**Q15. What is the difference between a Connection Pool and a Persistent Connection?**  
A **persistent connection** is a single connection kept open for reuse; a **connection pool** manages a collection of persistent connections and coordinates borrowing/returning across concurrent threads.

---

⬅️ [Back to Complete HLD Roadmap](../README.md) · 📄 [Networking](./networking.md) · 📄 [Proxy](./proxy.md) · 📄 [API Gateway](./api-gateway.md) · 📄 [Rate Limiter](./rate-limiter.md) · 📄 [WebSockets](./websocket.md)
