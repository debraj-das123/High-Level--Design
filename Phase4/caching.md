# Caching Fundamentals

> A practical guide to caching, Redis, and cache architecture in scalable backend systems.

## Table of Contents

- [1. What Is Caching?](#1-what-is-caching)
- [2. Why Do We Need Caching?](#2-why-do-we-need-caching)
- [3. How Does Caching Work?](#3-how-does-caching-work)
- [4. Caching Architecture](#4-caching-architecture)
- [5. What Is Redis?](#5-what-is-redis)
- [6. In-Memory Caching vs. Distributed Caching](#6-in-memory-caching-vs-distributed-caching)
- [7. How Does Caching Help Build Scalable Systems?](#7-how-does-caching-help-build-scalable-systems)
- [8. Where Is Caching Used in Real-World Applications?](#8-where-is-caching-used-in-real-world-applications)

---

## 1. What Is Caching?

Caching is a technique of storing frequently accessed data in a faster storage layer, usually memory, so that future requests can retrieve that data quickly without repeatedly accessing the original data source.

Let's understand with a real-world example.

Imagine you're building an e-commerce application.

Your application has:

- Spring Boot backend
- PostgreSQL database
- 100,000 users

Suppose 10,000 users request the same product information.

Without caching, the backend repeatedly queries PostgreSQL to retrieve the same product information.

This creates unnecessary database operations.

With caching, the application retrieves the product information once, stores it in a faster storage layer, and reuses it for subsequent requests.

The main purpose of caching is to reduce data retrieval time and avoid unnecessary repeated operations.

## 2. Why Do We Need Caching?

There are five major reasons.

### 1. Reduce latency

Latency means the time taken to process a request and return a response.

Memory-based caching is generally much faster than retrieving data from a database over a network.

### 2. Reduce database load

Without caching, every request may reach the database.

With caching, repeated read requests can be served without querying the database.

### 3. Improve application performance

Less database communication generally means faster responses and more efficient request processing.

### 4. Improve scalability

When application traffic increases, caching helps reduce the additional workload placed on the database.

### 5. Reduce infrastructure costs

Reducing repeated database operations can delay or reduce the need for expensive database scaling.

## 3. How Does Caching Work?

Let's understand through a simple architecture.

*dev.to*

Suppose a user requests:

```http
GET /products/101
```

The request flow:

1. Client sends a request to the Spring Boot backend.
2. Backend checks whether product 101 exists in the cache.
3. If the product exists, the backend retrieves it from the cache.
4. If the product doesn't exist, the backend queries PostgreSQL.
5. Backend receives the product information from PostgreSQL.
6. Backend stores that information in the cache.
7. Backend returns the response to the client.

The next request for product 101 can be served directly from the cache.

```mermaid
flowchart LR
    Client["Client"] -->|"GET /products/101"| App["Spring Boot backend"]
    App -->|"Cache lookup"| Cache["Cache"]
    Cache -->|"Cache hit: product data"| App
    App -->|"Cache miss: query product"| DB[("PostgreSQL")]
    DB -->|"Product data"| App
    App -->|"Store product after miss"| Cache
    App -->|"Response"| Client
```

There are two fundamental terms:

- **Cache Hit:** Requested data is available in the cache.
- **Cache Miss:** Requested data is not available in the cache, so the application must retrieve it from another source.

## 4. Caching Architecture

Now let's understand where caching fits into a real-world backend architecture.

*dev.to*

Consider this architecture:

| Component | Responsibility |
| :--- | :--- |
| Client | Sends API requests |
| Load Balancer | Distributes incoming requests |
| Spring Boot instances | Processes business logic |
| Redis | Stores frequently accessed data |
| PostgreSQL | Stores permanent application data |

```mermaid
flowchart LR
    Client["Client"] -->|"HTTP request"| LB["Load Balancer"]
    LB --> App1["Spring Boot instance"]
    LB --> App2["Spring Boot instance"]
    App1 -->|"Read / write"| Redis[("Redis cache")]
    App2 -->|"Read / write"| Redis
    App1 -->|"Cache miss: read data"| DB[("PostgreSQL")]
    App2 -->|"Cache miss: read data"| DB
    DB -->|"Query result"| App1
    DB -->|"Query result"| App2
    App1 -->|"Cache fill"| Redis
    App2 -->|"Cache fill"| Redis
```

How do these components interact?

1. Client sends an HTTP request.
2. Load balancer forwards it to a backend instance.
3. Backend checks Redis for the requested data.
4. If available, Redis returns the data.
5. Otherwise, backend retrieves the data from PostgreSQL.
6. Backend can store the retrieved result in Redis.
7. Backend returns the response.

> **Important architectural concept**
>
> Redis and PostgreSQL have different responsibilities.
>
> - PostgreSQL is generally the primary source of truth.
> - Redis is generally a temporary, fast-access storage layer.
>
> We don't normally replace PostgreSQL with Redis just because Redis is faster.

## 5. What Is Redis?

### Redis

An in-memory data store commonly used as a distributed caching solution.

*Redis official website*

Redis stores data primarily in RAM (Random Access Memory).

### Why RAM?

Because accessing data in memory is generally much faster than retrieving it from disk-based database storage.

For example, suppose PostgreSQL contains:

```json
{
  "id": 101,
  "name": "Laptop",
  "price": 60000
}
```

We can store the same information in Redis:

**Key:** `product:101`

**Value:**

```json
{
  "id": 101,
  "name": "Laptop",
  "price": 60000
}
```

When Spring Boot needs product 101, it can retrieve the value using the Redis key.

### Why do backend engineers use Redis?

- Very fast data access.
- Stores data in memory.
- Supports key-value operations.
- Supports multiple data structures.
- Supports data expiration.
- Can be shared across multiple backend instances.
- Supports persistence and replication options.

> **Important:** Redis is not the same thing as PostgreSQL. PostgreSQL is a relational database, whereas Redis is an in-memory data store with different capabilities and use cases.

## 6. In-Memory Caching vs. Distributed Caching

This is an important architectural distinction.

### A. In-memory caching

Data is stored inside the memory of an individual application instance.

*medium.com*

**Example:**

```text
Spring Boot Instance 1
       |
       └── Local Memory Cache
```

**Advantages:**

- Extremely fast access.
- No additional network communication with an external cache.
- Simple to implement.

**Limitation:**

If you have three Spring Boot instances, each instance maintains its own independent cache.

### B. Distributed caching

Data is stored in an external cache system shared by multiple application instances.

*interviewcrafted.com*

**Example:**

```text
Spring Boot 1 ──┐
Spring Boot 2 ──┼── Redis ─── PostgreSQL
Spring Boot 3 ──┘
```

```mermaid
flowchart LR
    App1["Spring Boot 1"] --> Redis[("Shared Redis cache")]
    App2["Spring Boot 2"] --> Redis
    App3["Spring Boot 3"] --> Redis
    Redis -->|"Cache miss"| DB[("PostgreSQL")]
```

**Advantages:**

- Multiple backend instances share the same cache.
- Centralized cache management.
- Suitable for horizontally scaled applications.

This is why Redis is widely used in distributed backend architectures.

## 7. How Does Caching Help Build Scalable Systems?

Let's understand with two scenarios.

### Scenario A — Without caching

**10,000** — *Illustrative requests for the same product*

```mermaid
flowchart LR
    Requests["10,000 incoming requests"] --> App["Spring Boot backend"]
    App --> DB[("PostgreSQL")]
    DB --> Queries["10,000 repeated database queries"]
```

Potentially high database workload and increased latency.

### Scenario B — With caching

**1** — *Illustrative initial database query, assuming one cache fill and no expiration or eviction*

```mermaid
flowchart LR
    Requests["10,000 incoming requests"] --> App["Spring Boot backend"]
    App -->|"Cache lookup"| Redis[("Redis Cache")]
    Redis -->|"Repeated requests served from cache"| App
    App -->|"Cache miss: initial query to populate cache"| DB[("PostgreSQL")]
    DB -->|"Much less repeated database workload"| App
    App -->|"Store result in cache"| Redis
    App --> Responses["Responses"]
```

This is a simplified example, assuming requests are for the same data and the cache remains available.

The important point is:

> Caching allows an application to handle more read requests without proportionally increasing database workload.

However, caching does not eliminate the need for database scaling. Write operations, unique reads, cache misses, and other workloads still need database resources.

## 8. Where Is Caching Used in Real-World Applications?

| Application | Cached data |
| :--- | :--- |
| Amazon | Product information |
| Instagram | User profiles and feeds |
| Netflix | Frequently accessed content metadata |
| Uber | Location-related data |
| Banking applications | Public information and configuration |
| Food delivery | Restaurant details and menus |
