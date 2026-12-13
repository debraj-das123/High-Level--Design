# Phase 2 — API Gateway: Architecture, Patterns & Interview Guide

> Clean, human-readable, notes-level System Design guide covering **API Gateways**, **Core Responsibilities**, **Gateway vs. Reverse Proxy vs. Load Balancer**, **Service Discovery**, **BFF & Aggregation Patterns**, **Circuit Breakers**, **Retry Amplification**, **Security**, and **API Gateway vs. Service Mesh**.

---

## Table of Contents

1. [What Is an API Gateway?](#1-what-is-an-api-gateway)
2. [Why Do We Need an API Gateway?](#2-why-do-we-need-an-api-gateway)
3. [Interview-Level API Gateway Architecture](#3-interview-level-api-gateway-architecture)
4. [Core Responsibilities of an API Gateway](#4-core-responsibilities-of-an-api-gateway)
5. [API Gateway vs. Reverse Proxy vs. Load Balancer](#5-api-gateway-vs-reverse-proxy-vs-load-balancer)
6. [API Gateway vs. Service Discovery](#6-api-gateway-vs-service-discovery)
7. [Complete Request Lifecycle (9 Steps)](#7-complete-request-lifecycle-9-steps)
8. [API Gateway Architectural Patterns](#8-api-gateway-architectural-patterns)
9. [Failure Modes & High Availability](#9-failure-modes--high-availability)
10. [Circuit Breaker at the API Gateway](#10-circuit-breaker-at-the-api-gateway)
11. [Retry Strategy & Retry Amplification](#11-retry-strategy--retry-amplification)
12. [Bottlenecks & Horizontal Scalability](#12-bottlenecks--horizontal-scalability)
13. [Security Architecture (Defense in Depth)](#13-security-architecture-defense-in-depth)
14. [API Gateway vs. Service Mesh](#14-api-gateway-vs-service-mesh)
15. [Quick Interview Revision](#15-quick-interview-revision)

---

## 1. What Is an API Gateway?

An **API Gateway** is a centralized entry point through which clients access backend microservices in a distributed system. Instead of clients talking directly to dozens of individual services, they send all requests to one unified endpoint—and the gateway handles routing, security, throttling, logging, and transformations.

```mermaid
flowchart LR
    subgraph Without ["Without API Gateway"]
        F1["Frontend"] --> A1["Auth API"] --> D1[("Auth DB")]
        F1 --> P1["Product API"] --> D2[("Product DB")]
        F1 --> O1["Order API"] --> D3[("Order DB")]
    end

    subgraph With ["With API Gateway"]
        F2["Frontend"] --> GW["API Gateway (api.shop.com)"]
        GW --> A2["Auth API"] --> D4[("Auth DB")]
        GW --> P2["Product API"] --> D5[("Product DB")]
        GW --> O2["Order API"] --> D6[("Order DB")]
    end
```

### Problems Without an API Gateway
- Clients must hardcode and track multiple service URLs (`auth.shop.com`, `product.shop.com`, `order.shop.com`)
- Authentication, rate limiting, and logging get duplicated across every microservice
- Internal services are exposed directly to the public Internet
- Refactoring or splitting backend services breaks frontend clients

### Example Routing (`https://api.shop.com`)
- `/api/auth/**` → **Auth Service**
- `/api/products/**` → **Product Service**
- `/api/orders/**` → **Order Service**

> [!NOTE]
> **One logical gateway ≠ one physical server.** Production platforms deploy **multiple stateless gateway instances** behind a Load Balancer for high availability and scale.

---

## 2. Why Do We Need an API Gateway?

Imagine an e-commerce platform with **Auth**, **User**, **Shop**, **Product**, **Inventory**, **Order**, **Payment**, and **Notification** services. Without a gateway, clients must manage 8+ separate domains. With a gateway, clients call **one domain** (`api.shop.com`).

| Benefit | Explanation |
| :--- | :--- |
| **Centralized Routing** | Directs requests cleanly to the right internal service |
| **Security & Auth** | Centralizes JWT/OAuth validation and edge protection |
| **Rate Limiting** | Protects backend services from traffic spikes and abuse |
| **TLS Termination** | Offloads HTTPS decryption at the edge |
| **Load Balancing Integration** | Distributes requests across healthy service instances |
| **Observability** | Captures unified request logs, metrics, and distributed trace IDs |
| **Request Transformation** | Rewrites paths, normalizes headers, or adapts payloads |
| **Response Aggregation** | Combines multiple backend calls into a single client response |
| **Client Abstraction** | Hides internal service topology so backends evolve safely |

---

## 3. Interview-Level API Gateway Architecture

```mermaid
flowchart TD
    C["Clients (Web / Mobile / External API)"] --> EDGE["DNS / CDN / WAF"]
    EDGE --> LB["Load Balancer"]
    LB --> G1["Gateway 1"]
    LB --> G2["Gateway 2"]
    LB --> G3["Gateway 3"]

    G1 --> PIPE["Gateway Pipeline (Auth -> Rate Limiter -> Logging/Tracing -> Route Resolver)"]
    G2 --> PIPE
    G3 --> PIPE

    PIPE --> AUTH["Auth Service"] --> ADB[("Auth DB")]
    PIPE --> PROD["Product Service"] --> PDB[("Product DB")]
    PIPE --> ORD["Order Service"] --> ODB[("Order DB")]
```

> [!IMPORTANT]
> **Keep the Gateway Lightweight!**  
> The API Gateway is an infrastructure layer—**never** put domain business logic, heavy validations, or direct database queries inside it. Business rules and DB access belong strictly inside backend microservices.

---

## 4. Core Responsibilities of an API Gateway

### 4.1 Request Routing
Routes requests based on **path**, **HTTP method**, **hostname**, **headers**, **query parameters**, or **API version** (`/api/v1/products` vs. `/api/v2/products`).

```mermaid
flowchart LR
    R1["GET /api/products/101"] --> GW["API Gateway"]
    R2["POST /api/orders"] --> GW
    GW -- "/api/products/**" --> PS["Product Service"]
    GW -- "/api/orders/**" --> OS["Order Service"]
```

---

### 4.2 Authentication *(Who are you?)*
Validates tokens (such as **JWT** using a trusted public key locally—avoiding a network call to Auth Service on every single request):

```mermaid
flowchart LR
    REQ["Request + Bearer JWT"] --> EXT["Extract JWT"]
    EXT --> SIG["Verify Signature & Expiry"]
    SIG --> CLM["Validate Claims"]
    CLM -- "Valid" --> OK["Forward to Service"]
    CLM -- "Invalid / Expired" --> E401["Return HTTP 401"]
```

> [!TIP]
> **Zero-Trust Interview Point:** Backend services shouldn't blindly trust a request *just* because it came through the gateway. Sensitive services (like Payment or Order) should still verify internal identity/mTLS and enforce fine-grained authorization.

---

### 4.3 Authorization *(What are you allowed to do?)*
- **Coarse-grained checks at the gateway:** e.g., `CUSTOMER` role can call `GET /api/products` and `GET /api/orders`, while `DELETE /api/users/10` returns `403 Forbidden`.
- **Fine-grained checks inside services:** e.g., *"Does Customer A actually own Order #552?"* belongs inside **Order Service**.

---

### 4.4 Rate Limiting
Enforces tier-based traffic quotas (e.g., **Free User:** `100 req/min`, **Premium User:** `1,000 req/min`) backed by a shared **Redis cluster**:

```mermaid
flowchart LR
    R["Incoming Request"] --> ID["Identify User / API Key"]
    ID --> RL{"Redis Rate Limit Check"}
    RL -- "Within Quota" --> RT["Route to Service"]
    RL -- "Exceeded" --> E429["Return HTTP 429"]
```

---

### 4.5 TLS Termination
Decrypts public client HTTPS connections at the gateway edge, then communicates internally over HTTPS/mTLS (or HTTP only inside strictly isolated networks):

```mermaid
flowchart LR
    C["Client"] -- "HTTPS (Public TLS)" --> GW["API Gateway (TLS Termination)"]
    GW -- "mTLS / HTTPS (or Private HTTP)" --> BS["Backend Service"]
```

---

### 4.6 Request & Response Transformation
Rewrites external URLs or adjusts headers before forwarding:

```http
# Client requests:
GET /store/products/101

# Gateway rewrites internally to:
GET /internal/catalog/items/101
```

*(Avoid complex payload business transformations in the gateway—they create tight coupling and maintenance headaches.)*

---

## 5. API Gateway vs. Reverse Proxy vs. Load Balancer

> **Classic Interview Question:** *"What is the difference between a Reverse Proxy, Load Balancer, and API Gateway?"*

| Feature | Reverse Proxy | Load Balancer | API Gateway |
| :--- | :--- | :--- | :--- |
| **Main Purpose** | Proxy & protect backend servers | Distribute traffic across replicas | API entry point & policy enforcement |
| **Routing** | Host / path based | Instance / health based | API-aware (path, version, headers, JWT) |
| **Authentication** | Basic / optional | Usually minimal | Core capability (JWT, OAuth2, API keys) |
| **Rate Limiting** | Basic | Basic | Core capability (user/tenant/plan quotas) |
| **TLS Termination** | Yes | Yes | Yes |
| **Service Discovery** | Sometimes | Often integrated | Often integrated |
| **Transformation & Aggregation** | Minimal | No | Common |

```mermaid
flowchart LR
    subgraph RP ["Reverse Proxy (NGINX / HAProxy)"]
        C1["Client"] --> P["Reverse Proxy"] --> S1["Server A / B"]
    end

    subgraph LB ["Load Balancer"]
        C2["Client"] --> L["Load Balancer"] --> A1["App 1 / 2 / 3"]
    end

    subgraph GW ["API Gateway"]
        C3["Client"] --> G["API Gateway (Auth + Rate Limit + Route)"] --> M["Microservices"]
    end
```

> [!IMPORTANT]
> **Interview Takeaway:** An API Gateway typically incorporates reverse-proxy and load-balancing capabilities, but the roles are distinct: a **Reverse Proxy** forwards/protects, a **Load Balancer** distributes traffic, and an **API Gateway** governs API access and policies.

---

## 6. API Gateway vs. Service Discovery

When `Product Service` auto-scales across dynamic IPs (`10.0.0.10:8080`, `10.0.0.11:8080`, `10.0.0.12:8080`), how does the gateway know where healthy instances live? Through **Service Discovery** (e.g., Eureka, Consul, Kubernetes DNS):

```mermaid
flowchart TD
    GW["API Gateway"] --> SR["Service Registry (Eureka / Consul / K8s)"]
    SR --> P1["Product 1 (10.0.0.10:8080)"]
    SR --> P2["Product 2 (10.0.0.11:8080)"]
    SR --> P3["Product 3 (10.0.0.12:8080)"]
```

| API Gateway | Service Discovery |
| :--- | :--- |
| Public client-facing API entry point | Internal registry of live service instances |
| Enforces auth, rate limits, and routing policies | Tracks instance health and IP/port locations |
| Integrates with discovery to resolve destinations | Does **not** replace an API Gateway |

*They are complementary—they work together.*

---

## 7. Complete Request Lifecycle (9 Steps)

Trace a real request: `GET /api/products/101` with `Authorization: Bearer <JWT>`.

```mermaid
flowchart TD
    S1["1. Client Request -> Public Domain"] --> S2["2. Gateway Request Logging & Trace ID"]
    S2 --> S3["3. TLS Termination"]
    S3 --> S4["4. Authentication (Validate JWT)"]
    S4 --> S5["5. Rate Limiting (Check Quota)"]
    S5 --> S6["6. Route Matching (/api/products/**)"]
    S6 --> S7["7. Service Discovery + Load Balancing"]
    S7 --> S8["8. Product Service -> Product DB"]
    S8 --> S9["9. Gateway Response Filters -> Client"]
```

1. **Client Request:** Client calls `https://api.shop.com/api/products/101`.
2. **Request Logging:** Gateway assigns a correlation/trace ID and logs entry metadata.
3. **TLS Handling:** Decrypts incoming HTTPS traffic.
4. **Authentication:** Validates JWT signature, expiration, and claims.
5. **Rate Limiting:** Checks user/IP quota against Redis.
6. **Route Matching:** Matches `/api/products/**` to `Product Service`.
7. **Service Discovery & Load Balancing:** Resolves healthy `Product Service` instances and picks one.
8. **Backend Execution:** `Product Service` queries `Product DB` and returns the product JSON.
9. **Response Filters & Return:** Gateway adds response headers/metrics and returns `200 OK` to the client.

*(Note: Real gateways may reorder steps—for instance, matching the route first so route-specific auth or rate-limit rules apply.)*

---

## 8. API Gateway Architectural Patterns

### 8.1 Single Gateway Pattern
One logical entry point routes to all microservices.

```mermaid
flowchart TD
    C["Clients"] --> GW["Single API Gateway"]
    GW --> A["Auth Service"]
    GW --> P["Product Service"]
    GW --> O["Order Service"]
```

- **Pros:** Simple architecture, centralized policies, single integration point for clients.
- **Cons:** Config can grow complex; single logical dependency if not scaled properly (mitigate with multiple stateless replicas + health checks).

---

### 8.2 Backend for Frontend (BFF)
Different client platforms (Web vs. Mobile) get tailored gateways returning optimized payloads.

```mermaid
flowchart TD
    W["Web Client"] --> WBFF["Web BFF"]
    M["Mobile Client"] --> MBFF["Mobile BFF"]
    WBFF --> P["Product Service"]
    WBFF --> O["Order Service"]
    MBFF --> O
    MBFF --> U["User Service"]
```

For example, a mobile home screen may fetch one compact payload:
```json
{
  "user": {},
  "recentOrders": [],
  "notifications": []
}
```

| Pros | Cons |
| :--- | :--- |
| Tailored payloads per device (prevents over/under-fetching) | More services to build and operate |
| Fewer mobile network round trips | Potential duplication of orchestration logic |
| Web & mobile teams evolve APIs independently | Extra deployment complexity |

---

### 8.3 API Composition / Aggregation
Instead of the frontend firing 3 separate calls (`User`, `Order`, `Notification`), the Gateway or BFF aggregates them into **one client request**:

```mermaid
flowchart LR
    subgraph NoAgg ["Without Aggregation (3 Client Calls)"]
        F1["Frontend"] --> U1["User Service"]
        F1 --> O1["Order Service"]
        F1 --> N1["Notification Service"]
    end

    subgraph WithAgg ["With Gateway / BFF Aggregation (1 Client Call)"]
        F2["Frontend"] --> GW["API Gateway / BFF"]
        GW --> U2["User Service"]
        GW --> O2["Order Service"]
        GW --> N2["Notification Service"]
    end
```

- **Pros:** Fewer client round trips, simpler frontend code.
- **Downside:** Can increase tail latency, tightly couple schemas, and overload the gateway—use a dedicated backend orchestrator for complex workflows.

---

## 9. Failure Modes & High Availability

### What If the API Gateway Fails?
Even if every microservice is 100% healthy, a single down gateway blocks **all** public traffic.

**Solution:** Deploy **redundant stateless gateway replicas** across Availability Zones behind a Load Balancer:

```mermaid
flowchart TD
    C["Clients"] --> LB["Load Balancer"]
    LB --> G1["Gateway 1 (AZ-a)"]
    LB --> G2["Gateway 2 (AZ-b)"]
    LB --> G3["Gateway 3 (AZ-c)"]
    G1 --> MS["Microservices"]
    G2 --> MS
    G3 --> MS
```

- Run multiple replicas with autoscaling and rolling deployments
- Expose active health checks across multiple Availability Zones
- Keep gateways **stateless** (no critical state stored only in local memory)

### What If a Downstream Backend Service Fails?
The gateway must **never** hang indefinitely waiting on a dead service. Protect threads using:
- Connection & read **timeouts**
- **Circuit breakers**
- **Safe retries**
- **Fallback responses** (graceful degradation)

---

## 10. Circuit Breaker at the API Gateway

A **Circuit Breaker** stops the gateway from repeatedly hammering an unhealthy downstream service, preventing cascading failures.

```mermaid
stateDiagram-v2
    [*] --> Closed
    Closed --> Open : Failure threshold exceeded
    Open --> HalfOpen : Recovery timeout expires
    HalfOpen --> Closed : Probe requests succeed
    HalfOpen --> Open : Probe request fails
```

| State | Behavior |
| :--- | :--- |
| **Closed** | Normal operation—requests pass through to the service |
| **Open** | **Fail fast**—requests are blocked immediately (or return fallback) so the struggling service can recover |
| **Half-Open** | Sends a few limited probe requests to test whether the service is healthy again |

---

## 11. Retry Strategy & Retry Amplification

If `Order Service` is overloaded and returning temporary errors, **blindly retrying every failed request makes the outage worse**:

```mermaid
flowchart LR
    O["Order Service Overloaded"] --> R["Gateway Retries Every Failure"] --> M["Traffic Doubles / Triples"] --> W["Severe Cascading Outage"]
```

This is called the **Retry Amplification Problem**.

### Safe Retry Checklist
- Use **bounded retry limits** (e.g., max 2–3 attempts)
- Add **exponential backoff + random jitter**
- Pair with **circuit breakers**
- Retry **only transient errors** (`503`, timeouts)—never `400` or `401`
- **Never retry non-idempotent operations** (like `POST /payments`) without **idempotency keys**, or you risk charging a customer twice!

---

## 12. Bottlenecks & Horizontal Scalability

> **Interviewer:** *"Won't the API Gateway become a single bottleneck?"*

It *will* if under-provisioned, doing heavy synchronous work, or blocking on slow dependencies. Because routing and validation are mostly **stateless**, scale gateways horizontally behind a Load Balancer:

```mermaid
flowchart TD
    C["Clients"] --> LB["Load Balancer"]
    LB --> G1["Gateway 1"]
    LB --> G2["Gateway 2"]
    LB --> G3["Gateway 3"]
    G1 --> MS["Microservices"]
    G2 --> MS
    G3 --> MS
```

### 9 Gateway Scaling Best Practices
1. Run multiple stateless gateway instances behind a Load Balancer.
2. Autoscale based on CPU, RPS, and p95 latency.
3. Use efficient HTTP connection pooling.
4. Prefer **non-blocking / async I/O** (e.g., Netty / Spring Cloud Gateway / Envoy).
5. Avoid heavy payload transformations in the gateway.
6. Never execute synchronous database queries on every gateway request.
7. Cache routing configs and public JWT keys (JWKS) locally.
8. Architect distributed Redis rate limiting carefully.
9. Keep gateway business logic minimal.

> [!NOTE]
> Even when gateways are stateless, shared dependencies (**Redis**, **Auth providers**, **Service Registries**) can still introduce latency or availability bottlenecks.

---

## 13. Security Architecture (Defense in Depth)

The API Gateway is a critical security perimeter—**not** your *only* security layer.

```mermaid
flowchart LR
    NET(("Internet")) --> WAF["WAF (DDoS / SQLi / XSS)"]
    WAF --> GW["API Gateway (TLS / JWT / Rate Limit)"]
    GW --> INET["Authenticated Internal Network (mTLS)"]
    INET --> MS["Private Microservices"]
```

| Security Layer | Purpose |
| :--- | :--- |
| **TLS / HTTPS** | Encrypts client-to-gateway traffic in transit |
| **JWT Validation** | Verifies caller identity at the edge |
| **Rate Limiting** | Stops brute-force and abuse bursts |
| **WAF** | Blocks SQL injection, XSS, and common web exploits |
| **Input & Size Limits** | Rejects oversized or malformed payloads early |
| **Header Sanitization** | Strips/overwrites untrusted client identity headers |
| **Internal Service Auth** | Enforces mTLS / service tokens between internal microservices |
| **Authorization** | Enforces role and resource permissions |

> [!WARNING]
> Never expose backend microservices directly to the public Internet, never trust client-supplied identity headers (`X-User-Id`), and always lock down gateway admin endpoints.

---

## 14. API Gateway vs. Service Mesh

> **Senior Interview Question:** *"When do you use an API Gateway vs. a Service Mesh?"*

```mermaid
flowchart LR
    subgraph NS ["API Gateway (North-South Traffic)"]
        EC["External Client"] --> GW["API Gateway"] --> BS1["Backend Services"]
    end

    subgraph EW ["Service Mesh (East-West Traffic)"]
        SA["Service A"] <--> PA["Sidecar Proxy A"] <--> PB["Sidecar Proxy B"] <--> SB["Service B"]
    end
```

| Feature | API Gateway | Service Mesh |
| :--- | :--- | :--- |
| **Traffic Direction** | **North-South** (External Client ↔ Platform) | **East-West** (Service ↔ Service internally) |
| **Primary Role** | Public API entry point, auth, quotas, routing | Internal mTLS, service discovery, retries, canary splits |
| **Topology** | Centralized edge tier | Distributed sidecar proxies (e.g., Envoy + Istio) |
| **Coexistence** | Often paired together in production Kubernetes clusters | Handles internal mesh after traffic enters via gateway |

---

## 15. Quick Interview Revision

| Concept | Core Takeaway |
| :--- | :--- |
| **API Gateway** | Single logical entry point for routing, auth, rate limiting, TLS & observability |
| **Golden Rule** | Keep it **lightweight**—no business logic or direct DB calls |
| **BFF Pattern** | Separate tailored gateways for Web vs. Mobile clients |
| **Gateway + Discovery** | Gateway asks Service Registry (Eureka/Consul) where healthy instances live |
| **Resilience** | Prevent cascading failures with **timeouts, circuit breakers, and bounded retries + jitter** |
| **High Availability** | Run multiple stateless replicas behind a Load Balancer across AZs |
| **Gateway vs. Mesh** | API Gateway = **North-South** (client → backend); Service Mesh = **East-West** (service ↔ service) |

---

⬅️ [Back to Complete HLD Roadmap](../README.md) · 📄 [Networking](./networking.md) · 📄 [Proxy & Reverse Proxy](./proxy.md) · 📄 [Rate Limiter](./rate-limiter.md)
