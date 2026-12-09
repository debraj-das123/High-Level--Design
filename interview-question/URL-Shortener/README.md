<div align="center">

# URL Shortener — High-Level System Design

**Design a scalable URL shortening service (like Bitly or TinyURL) that converts long URLs into compact short links and redirects users with ultra-low latency.**

![Level](https://img.shields.io/badge/Level-MNC%20%2F%20Big%20Tech%20Interview-blue?style=for-the-badge)
![Architecture](https://img.shields.io/badge/Architecture-Microservices%20%2B%20Event--Driven-success?style=for-the-badge)
![Stack](https://img.shields.io/badge/Stack-PostgreSQL%20%7C%20Redis%20%7C%20Kafka-orange?style=for-the-badge)

</div>

```text
Original URL : https://www.amazon.com/products/electronics/samsung-galaxy-s25-ultra/details?color=black
Short URL    : https://short.ly/aB92xK
```

When a user visits `https://short.ly/aB92xK`, the system resolves the short code and redirects them to the original destination URL.

---

## Table of Contents

1. [Interview Approach (8-Step Blueprint)](#1-interview-approach-8-step-blueprint)
2. [Requirements (FR & NFR)](#2-requirements-fr--nfr)
3. [High-Level Architecture Overview](#3-high-level-architecture-overview)
4. [URL Service — API Design](#4-url-service--api-design)
5. [Database Design (`url_db`)](#5-database-design-url_db)
6. [Redirect Service — API & Request Workflow](#6-redirect-service--api--request-workflow)
7. [Redis Caching Strategy](#7-redis-caching-strategy)
8. [Kafka & Asynchronous Click Analytics](#8-kafka--asynchronous-click-analytics)
9. [Synchronous vs. Asynchronous Communication](#9-synchronous-vs-asynchronous-communication)
10. [Database & Storage Architecture](#10-database--storage-architecture)
11. [Reliability Deep Dive: Transactional Outbox Pattern](#11-reliability-deep-dive-transactional-outbox-pattern)
12. [Complete Service Interaction Summary](#12-complete-service-interaction-summary)
13. [Final Interview-Ready Architecture & Decisions](#13-final-interview-ready-architecture--decisions)

---

## 1. Interview Approach (8-Step Blueprint)

| Step | Stage | Goal |
| :---: | :--- | :--- |
| **1** | **Requirements Gathering** | Clarify Functional & Non-Functional requirements; separate MVP from optional features |
| **2** | **Capacity Estimation** | Estimate URL creation rate, redirect QPS, storage growth, and read/write ratio |
| **3** | **API Design** | Define REST contracts for URL management, redirection, and internal lookup |
| **4** | **Database Design** | Design schema, indexes, and unique constraints for short codes |
| **5** | **Short Code Generation** | Pick a collision-resistant, compact code generation strategy |
| **6** | **High-Level Architecture** | Map out clients, gateways, microservices, caches, DBs, and queues |
| **7** | **Deep Dive** | Solve caching, concurrency, expiration, cache invalidation, and analytics |
| **8** | **Trade-offs & Resilience** | Address dual-write failures, cache misses, collisions, and abuse prevention |

---

## 2. Requirements (FR & NFR)

### Functional Requirements *(What the system must do)*
- **Shorten URL:** Create a unique short URL from a valid long URL (`http` / `https`).
- **Custom Alias *(Optional)*:** Allow users to specify a custom short code (e.g., `short.ly/myproduct`).
- **Expiration *(Optional)*:** Allow links to expire automatically at a defined timestamp.
- **Redirection:** Redirect visitors from the short URL to the original destination URL.
- **Management & Analytics *(Extended)*:** List, update, deactivate links, and track click events asynchronously.

### Non-Functional Requirements *(How well the system must perform)*

| Requirement | Target / Expectation |
| :--- | :--- |
| **High Availability** | The redirect path must remain operational (`99.99%+`) even if analytics or write paths degrade |
| **Low Latency** | Redirects must resolve in milliseconds (cache-first via Redis) |
| **Scalability** | Handle massive read-heavy redirect traffic and growing URL records |
| **Durability** | Persisted URL mappings must never be lost |
| **Reliability** | Prevent incorrect mappings, collisions, or broken redirects |
| **Consistency** | Newly created or deactivated mappings must reflect accurately |
| **Security** | Block malicious URLs, prevent abuse/spam, rate-limit traffic, and prevent easy enumeration |
| **Fault Tolerance** | Continue serving redirects even when downstream components (e.g., Analytics) fail |

---

## 3. High-Level Architecture Overview

```mermaid
flowchart TD
    C["Client / Browser"] --> DNS["DNS"]
    DNS --> CDN["CDN"]
    CDN --> LB["Load Balancer"]
    LB --> GW["API Gateway"]

    GW --> US["URL Service (Writes & Management)"]
    GW --> RS["Redirect Service (Read-Heavy)"]

    RS --> RD[("Redis Cache")]
    RD -- "Cache MISS (Sync REST)" --> US
    US --> PG[("PostgreSQL (url_db)")]

    US -- "Domain Events" --> K["Kafka"]
    RS -- "Click Events" --> K
    K --> AS["Analytics Service"]
    AS --> ADB[("Analytics DB")]
```

---

## 4. URL Service — API Design

**URL Service** owns URL creation, validation, custom aliases, updates, soft-deletes, expiration metadata, and internal lookup for the Redirect Service.

### Endpoints Summary

| # | Method | Endpoint | Purpose | Access |
| :---: | :---: | :--- | :--- | :---: |
| 1 | `POST` | `/api/v1/urls` | Create a new short URL | Public / Auth |
| 2 | `GET` | `/api/v1/urls` | List URLs owned by the authenticated user | Authenticated |
| 3 | `GET` | `/api/v1/urls/{code}` | Get URL metadata, status, and expiration | Authenticated |
| 4 | `PATCH` | `/api/v1/urls/{code}` | Update destination URL or expiration | Authenticated |
| 5 | `DELETE` | `/api/v1/urls/{code}` | Soft-delete / deactivate a short URL | Authenticated |
| 6 | `GET` | `/internal/v1/url-mappings/{code}` | Internal mapping lookup for Redirect Service | **Internal Only** |

---

### API 1 — Create Short URL
```http
POST /api/v1/urls
```

**Request:**
```json
{
  "originalUrl": "https://amazon.com/product/123",
  "customAlias": null,
  "expiresAt": "2027-01-01T00:00:00Z"
}
```

**Response (`201 Created`):**
```json
{
  "shortCode": "X7aB92",
  "shortUrl": "https://short.ly/X7aB92",
  "originalUrl": "https://amazon.com/product/123",
  "status": "ACTIVE"
}
```

**Execution Flow:**
1. Validate URL format and allowed scheme (`http` / `https`).
2. If `customAlias` is provided, validate its format and availability; otherwise generate a unique short code.
3. Insert the mapping into PostgreSQL (handling unique constraint collisions via retry).
4. Commit the transaction (alongside an outbox record if publishing a `UrlCreated` event).
5. Return the generated `shortUrl`.

---

### API 2 — List User URLs
```http
GET /api/v1/urls?page=0&size=20
```
- Returns paginated URLs owned by the authenticated user.

---

### API 3 — Get URL Details
```http
GET /api/v1/urls/X7aB92
```
- Returns mapping metadata, `expiresAt`, and `status`. Enforces ownership/authorization for private links.

---

### API 4 — Update URL
```http
PATCH /api/v1/urls/X7aB92
```

**Request:**
```json
{
  "originalUrl": "https://amazon.com/product/456"
}
```

**Execution Flow:**
1. Authenticate the user and verify ownership.
2. Update the record in PostgreSQL and commit.
3. **Invalidate the Redis cache key** (or publish a mapping-change event).
4. Return the updated URL details.

---

### API 5 — Deactivate (Delete) URL
```http
DELETE /api/v1/urls/X7aB92
```

**Execution Flow:**
1. Authenticate the user and verify ownership.
2. Mark the mapping `INACTIVE` (**soft delete** to preserve ownership and audit logs).
3. Commit the change and invalidate Redis immediately.

---

### API 6 — Internal URL Lookup *(Service-to-Service)*
```http
GET /internal/v1/url-mappings/X7aB92
```

**Response (`200 OK`):**
```json
{
  "shortCode": "X7aB92",
  "originalUrl": "https://amazon.com/product/123",
  "status": "ACTIVE",
  "expiresAt": "2027-01-01T00:00:00Z"
}
```

> [!IMPORTANT]
> This endpoint is strictly **private/internal** for the Redirect Service—authenticated via service-to-service credentials/mTLS and blocked from public ingress.  
> Returns `200 OK` when found, `404 Not Found` if missing, or inactive/expired metadata when applicable.

---

## 5. Database Design (`url_db`)

**URL Service** owns a dedicated PostgreSQL database (`url_db`) as the **authoritative source of truth**.

### Table: `urls`

| Column | Type | Description |
| :--- | :--- | :--- |
| `id` | `BIGINT` | Primary key |
| `short_code` | `VARCHAR(16)` | Unique short code or custom alias |
| `original_url` | `TEXT` | Original destination URL |
| `owner_id` | `UUID` | Owner ID (nullable for anonymous/guest links) |
| `created_at` | `TIMESTAMPTZ` | Creation timestamp |
| `updated_at` | `TIMESTAMPTZ` | Last modification timestamp |
| `expires_at` | `TIMESTAMPTZ` | Optional expiration timestamp |
| `status` | `VARCHAR(20)` | `ACTIVE` / `INACTIVE` |
| `is_custom_alias` | `BOOLEAN` | `true` if user-supplied, `false` if system-generated |

#### Sample Rows

| `id` | `short_code` | `original_url` | `status` |
| :---: | :--- | :--- | :---: |
| `101` | `X7aB92` | `https://amazon.com/product/123` | `ACTIVE` |
| `102` | `K9Lm21` | `https://youtube.com/watch?v=abc` | `ACTIVE` |
| `103` | `myproduct` | `https://example.com/item/5` | `ACTIVE` |

#### Critical Constraints & Indexes

```sql
PRIMARY KEY (id);
UNIQUE (short_code);
INDEX idx_urls_owner_id ON urls (owner_id);
```

> [!NOTE]
> **Why `UNIQUE (short_code)` is critical:**  
> Two concurrent requests might generate the exact same random code at the same millisecond. PostgreSQL's unique constraint guarantees data integrity—if a collision occurs, the application catches the constraint violation and retries with a new code.  
> *(If authentication lives in a separate Auth Service, `url_db` only stores `owner_id` without duplicating user profiles.)*

---

## 6. Redirect Service — API & Request Workflow

**Redirect Service** is a dedicated, read-optimized microservice whose single job is:  
**Resolve the short code as fast as possible and redirect the client.**

### Responsibilities
- Receive incoming short-link requests and extract `{shortCode}`
- Query **Redis** first (cache-aside pattern)
- On cache miss, query **URL Service** synchronously
- Validate `status` (`ACTIVE`) and `expiresAt`
- Return HTTP `302 Found` redirect (or `404` / `410 Gone`)
- Publish `ClickEvent` asynchronously to **Kafka**

### Public API

| Method | Endpoint | Purpose |
| :---: | :--- | :--- |
| `GET` | `/{shortCode}` | Resolve short code and redirect |
| `GET` | `/health` | Infrastructure health check |

```http
GET /X7aB92

HTTP/1.1 302 Found
Location: https://amazon.com/product/123
```

> [!TIP]
> Keep Redirect Service strictly focused on reads and redirects—never mix URL creation or user management logic into it so read and write workloads can scale independently.

### End-to-End Redirect Workflow

```mermaid
flowchart TD
    B["Browser: GET /X7aB92"] --> RS["Redirect Service"]
    RS --> R{"Redis GET url:X7aB92"}

    R -- "Cache HIT" --> V1["Validate status & expiresAt"]
    V1 --> R302A["Return HTTP 302 Redirect"]

    R -- "Cache MISS" --> US["Sync REST: URL Service"]
    US --> PG[("PostgreSQL (url_db)")]
    PG --> RET["Return Mapping"]
    RET --> SET["Populate Redis Cache"]
    SET --> R302B["Return HTTP 302 Redirect"]

    R302A -. "Async ClickEvent" .-> K["Kafka"]
    R302B -. "Async ClickEvent" .-> K
```

- **Code does not exist:** Return `404 Not Found`.
- **Link expired or deactivated:** Return `410 Gone` (or an appropriate error page).
- **Why synchronous on cache miss?** Redirect Service **must** know the destination `Location` header before it can respond to the browser.

---

## 7. Redis Caching Strategy

Redirect traffic is orders of magnitude higher than URL creation traffic (`100:1` or higher). **Redis** acts as a fast distributed cache (not a permanent database) to protect PostgreSQL and serve redirects in sub-millisecond lookups.

### Key-Value Design

- **Key:** `url:X7aB92`
- **Value:**
```json
{
  "originalUrl": "https://amazon.com/product/123",
  "status": "ACTIVE",
  "expiresAt": "2027-01-01T00:00:00Z"
}
```
- **TTL:** `10–60 minutes` (tuned based on traffic patterns and freshness requirements).

### Why Redis?
- Sub-millisecond in-memory reads
- Absorbs hot/viral link traffic spikes
- Dramatically reduces PostgreSQL read load
- Cleanly implements the **Cache-Aside** pattern

### Cache Invalidation on Update / Deactivation
When **URL Service** updates or deactivates a link:
1. Update the mapping in **PostgreSQL** and commit the transaction.
2. **Immediately invalidate** (delete/update) `url:{shortCode}` in Redis.
3. Optionally publish a `UrlUpdated` / `UrlDeactivated` event via Outbox/Kafka for downstream consumers.

> [!WARNING]
> **Never rely on TTL alone for link deactivation!**  
> If a malicious or sensitive link is deactivated, waiting 30–60 minutes for a cache TTL to expire means the system keeps redirecting users to the deactivated URL. Always perform explicit invalidation alongside short TTLs.

---

## 8. Kafka & Asynchronous Click Analytics

**Kafka** decouples non-blocking background work from the latency-sensitive redirect path.

```mermaid
flowchart LR
    RS["Redirect Service"] -- "Publish ClickEvent" --> K["Kafka"]
    K --> AS["Analytics Service"]
    AS --> ADB[("Analytics DB")]
```

### Sample `ClickEvent` Payload
```json
{
  "eventId": "c84d7a",
  "shortCode": "X7aB92",
  "clickedAt": "2026-12-09T10:30:00Z",
  "country": "IN",
  "deviceType": "MOBILE"
}
```

### Why Use Kafka Here?

| Benefit | Explanation |
| :--- | :--- |
| **Decoupling** | Redirect Service does not wait on analytics writes or schema changes |
| **Buffering** | Smoothly absorbs viral traffic bursts without overwhelming the Analytics DB |
| **Durability & Replay** | Events are persisted on disk and can be replayed if Analytics fails or bugs occur |
| **Scalability** | Partitions and consumer groups allow horizontal scaling of analytics consumers |
| **Fault Isolation** | If Analytics Service goes completely down, **user redirects still work 100%** |

### Optional Domain Events (from URL Service)
URL Service can also publish `UrlCreated`, `UrlUpdated`, and `UrlDeactivated` events for cache-invalidation consumers or future dedicated read replicas.

---

## 9. Synchronous vs. Asynchronous Communication

### When to Use Synchronous Communication (`REST`)
*Use when the caller **needs an immediate response** to proceed.*

| Communication Path | Why Synchronous? |
| :--- | :--- |
| `Client → URL Service` | User needs the generated short URL immediately |
| `Browser → Redirect Service` | Browser needs the `302` + `Location` header immediately |
| `Redirect Service → URL Service` | On cache miss, Redirect needs the destination before redirecting |
| `URL Service → PostgreSQL` | Must durably persist mapping before returning `201 Created` |

### When to Use Asynchronous Communication (`Kafka`)
*Use when processing can happen **eventually** in the background.*

| Communication Path | Why Asynchronous? |
| :--- | :--- |
| `Redirect Service → Analytics` | User redirect must never block on analytics reporting |
| `URL Service → Cache Invalidation Consumer` | Decoupled consumers can react to mapping changes independently |
| `Analytics Service → Aggregators` | Daily rollups and dashboards can update near-real-time |

> [!TIP]
> **Golden Rule:**  
> **Synchronous** for user-facing critical paths; **Asynchronous** for side effects, analytics, and decoupled workflows.

---

## 10. Database & Storage Architecture

This architecture uses **2 durable databases + 1 distributed cache**:

| Store | Owner | Role | Authoritative? |
| :--- | :--- | :--- | :---: |
| **PostgreSQL (`url_db`)** | URL Service | Stores core URL mappings & statuses | ✅ Yes |
| **Analytics DB** | Analytics Service | Stores raw click events & daily aggregates | ✅ Yes |
| **Redis** | Redirect Service | High-speed read cache for hot URLs | ❌ Cache Only |

*Note: Redirect Service does not need its own permanent database initially—it fetches cache misses from URL Service. At massive scale, you can introduce a dedicated read store synced via Kafka events.*

### Analytics DB Schema

#### Table: `click_events`
| Column | Type |
| :--- | :--- |
| `event_id` | `UUID` |
| `short_code` | `VARCHAR` |
| `clicked_at` | `TIMESTAMPTZ` |
| `country` | `VARCHAR` |
| `device_type` | `VARCHAR` |
| `referrer` | `TEXT` |

#### Table: `daily_url_statistics`
| Column | Type |
| :--- | :--- |
| `short_code` | `VARCHAR` |
| `date` | `DATE` |
| `click_count` | `BIGINT` |
| `unique_visitors` | `BIGINT` |

> [!NOTE]
> Calculating `unique_visitors` requires a privacy-conscious visitor identifier and deduplication strategy (e.g., HyperLogLog or hashed daily visitor tokens)—it is **not** simply `COUNT(*)` of raw click events.

---

## 11. Reliability Deep Dive: Transactional Outbox Pattern

### The Distributed Systems Problem
**Interviewer Question:** *"What happens if URL Service saves the URL to PostgreSQL, and then crashes before publishing `UrlCreated` to Kafka?"*

In a naive two-step flow (`1. Save to DB` → `2. Publish to Kafka`), a crash between steps leaves the database updated **without** the event ever reaching Kafka—causing silent data inconsistency.

### The Solution: Transactional Outbox Pattern

```mermaid
flowchart TD
    US["URL Service"] --> TX["Single PostgreSQL Transaction"]
    TX --> T1["Insert/Update urls table"]
    TX --> T2["Insert pending event into outbox table"]
    T2 --> OP["Outbox Publisher / Debezium CDC"]
    OP --> K["Kafka"]
    OP -. "Mark event PUBLISHED" .-> T2
```

1. Both the **URL mapping** and the **outbox event** are committed atomically inside the **same PostgreSQL ACID transaction**.
2. A background **Outbox Publisher** (or CDC tool like Debezium) reliably reads pending rows, publishes them to Kafka, and marks them as published.
3. Because Kafka guarantees **at-least-once** delivery, downstream consumers must be **idempotent** (using `eventId`) to handle possible duplicates safely.

---

## 12. Complete Service Interaction Summary

| Operation | Primary Service | Data Store / Broker | Communication |
| :--- | :--- | :--- | :---: |
| **Create Short URL** | URL Service | PostgreSQL | Synchronous REST |
| **Generate Short Code** | URL Service | PostgreSQL `UNIQUE` constraint | Local + DB retry |
| **Redirect (Cache Hit)** | Redirect Service | Redis | Synchronous HTTP |
| **Redirect (Cache Miss)** | Redirect → URL Service | PostgreSQL + Redis | Synchronous REST |
| **Click Analytics** | Redirect → Analytics Service | Kafka → Analytics DB | Asynchronous |
| **Update / Deactivate URL** | URL Service | PostgreSQL + Redis invalidation | Sync write + Optional event |

---

## 13. Final Interview-Ready Architecture & Decisions

```mermaid
flowchart TD
    C["Client / Browser"] --> DNS["DNS"]
    DNS --> CDN["CDN"]
    CDN --> LB["Load Balancer"]
    LB --> GW["API Gateway"]

    GW --> US["URL Service"]
    GW --> RS["Redirect Service"]

    RS --> RD[("Redis Cache")]
    RD -- "Cache MISS (Sync REST)" --> US
    US --> PG[("PostgreSQL (url_db)")]

    PG -- "Outbox / Domain Events" --> K["Kafka"]
    RS -- "Click Events" --> K
    K --> AS["Analytics Service"]
    AS --> ADB[("Analytics DB")]
```

### Final Architectural Decisions

| Component | Decision |
| :--- | :--- |
| **Microservices** | 2 core services (`URL Service`, `Redirect Service`) + `Analytics Service` consumer |
| **URL Service** | Owns writes, management APIs, and `url_db` |
| **Redirect Service** | Read-optimized service handling `/{shortCode}` redirects |
| **Primary DB** | PostgreSQL (`url_db`) with `UNIQUE (short_code)` constraint |
| **Analytics DB** | Separate durable store for click streams and daily aggregates |
| **Distributed Cache** | Redis using Cache-Aside + explicit invalidation on updates/deletes |
| **Event Broker** | Kafka for decoupled click analytics and domain events |
| **Sync vs. Async** | Synchronous REST for redirects & writes; Asynchronous Kafka for analytics |
| **Reliability** | Transactional Outbox Pattern + idempotent consumers |
| **Future Scaling** | Add a dedicated Redirect read-model store fed by Kafka if read scale demands |

---

⬅️ [Back to Complete HLD Roadmap](../../README.md)
