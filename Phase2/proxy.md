# Phase 2 — Proxy, Forward Proxy & Reverse Proxy

> Clean, human-readable, interview-ready System Design notes covering **Proxy Servers**, **Forward vs. Reverse Proxies**, **Load Balancers**, **API Gateways**, **L4 vs. L7 Proxying**, **TLS Termination**, **High Availability**, and **Forwarded Headers**.

---

## Table of Contents

1. [Proxy Server](#1-proxy-server)
2. [Forward Proxy](#2-forward-proxy)
3. [Reverse Proxy](#3-reverse-proxy)
4. [Responsibilities of a Reverse Proxy](#4-responsibilities-of-a-reverse-proxy)
5. [Forward Proxy vs. Reverse Proxy](#5-forward-proxy-vs-reverse-proxy)
6. [Reverse Proxy vs. Load Balancer](#6-reverse-proxy-vs-load-balancer)
7. [Reverse Proxy vs. API Gateway](#7-reverse-proxy-vs-api-gateway)
8. [Layer 4 vs. Layer 7 Proxy](#8-layer-4-vs-layer-7-proxy)
9. [Reverse Proxy in a Scalable Backend Architecture](#9-reverse-proxy-in-a-scalable-backend-architecture)
10. [Proxy Failure & High Availability](#10-proxy-failure--high-availability)
11. [Client IP & Forwarded Headers](#11-client-ip--forwarded-headers)
12. [Reverse Proxy vs. Web Server](#12-reverse-proxy-vs-web-server)
13. [Popular Proxy Technologies](#13-popular-proxy-technologies)
14. [Quick Revision Summary](#14-quick-revision-summary)

---

## 1. Proxy Server

### What Is a Proxy?

A **Proxy Server** is an intermediary that receives requests from one system, forwards them to another system, and returns the response—acting as a middleman between a client and a destination server.

```mermaid
flowchart LR
    subgraph Direct ["Without a Proxy (Direct)"]
        C1["Client"] <--> S1["Destination Server"]
    end

    subgraph Proxied ["With a Proxy (Intermediary)"]
        C2["Client"] <--> P["Proxy Server"] <--> S2["Destination Server"]
    end
```

### Why Do We Need a Proxy?
- **Security & Privacy** — Mask IP addresses and hide internal infrastructure
- **Request Filtering & Access Control** — Allow, block, or inspect traffic by policy
- **Traffic Management & Routing** — Direct requests cleanly to the right destination
- **Caching** — Serve repeated requests faster and reduce upstream load
- **Load Balancing** — Distribute traffic across multiple backend instances

### Two Fundamental Proxy Types

```mermaid
flowchart LR
    subgraph FP ["1. Forward Proxy (Client-Side)"]
        CL1["Clients"] --> F["Forward Proxy"] --> NET1(("Internet")) --> ES["External Servers"]
    end

    subgraph RP ["2. Reverse Proxy (Server-Side)"]
        CL2["External Clients"] --> NET2(("Internet")) --> R["Reverse Proxy"] --> BS["Backend Servers"]
    end
```

1. **Forward Proxy** — Acts on behalf of **clients** (outbound traffic).
2. **Reverse Proxy** — Acts on behalf of **servers** (inbound traffic).

---

## 2. Forward Proxy

### Definition

A **Forward Proxy** is an intermediary positioned between **clients and the Internet** that forwards outbound client requests to external servers on their behalf.

```mermaid
flowchart TD
    C["Clients"] --> FP["Forward Proxy"]
    FP --> NET(("Internet"))
    NET --> WA["Website A"]
    NET --> WB["Website B"]
```

### How It Works *(Example: College Network)*

Suppose a student tries to access **YouTube** from a college network controlled by a Forward Proxy:

```mermaid
sequenceDiagram
    participant S as Student (Client)
    participant FP as Forward Proxy
    participant W as Website (YouTube)

    S->>FP: Request youtube.com
    Note over FP: Policy Check: Is destination allowed?
    FP->>W: Forward Request (Using Proxy IP)
    W-->>FP: Return Response
    FP-->>S: Relay Response to Student
```

1. The client sends the request to the Forward Proxy.
2. The proxy evaluates the request against organization rules.
3. If permitted, it forwards the request to the destination server.
4. The server sends the response back to the proxy, which relays it to the client.

### Real-World Example: 1,000-Employee Company
A company with **1,000 employees** configures a Forward Proxy so all outbound traffic passes through one control point to:
- Restrict access to prohibited websites
- Monitor outgoing network traffic
- Enforce centralized outbound security policies
- Hide employees' internal IP addresses from external sites
- Cache eligible external content

### Responsibilities of a Forward Proxy

| Responsibility | What It Does |
| :--- | :--- |
| **1. Access Control** | Evaluates policies (`Employee -> Proxy -> YouTube`: Allowed -> forward; Blocked -> reject) |
| **2. IP Address Masking** | Destination servers see the proxy's public IP instead of the client's IP *(unless forwarding headers reveal it)* |
| **3. Content Filtering** | Blocks prohibited websites or categories |
| **4. Caching** | Serves valid cached content directly without re-fetching over the Internet |
| **5. Traffic Monitoring** | Logs and audits outbound usage according to company policy |

### Advantages, Disadvantages & Use Cases

| Advantages | Disadvantages |
| :--- | :--- |
| Centralized outbound access control & security | Requires client or network proxy configuration |
| Masks client IP addresses | Introduces an extra network hop (latency) |
| Website/content filtering & usage monitoring | Can become a bottleneck or single failure point |
| Bandwidth savings via caching | HTTPS inspection requires custom trusted certificates |

**Common Use Cases:** Corporate networks, school/college networks, enterprise security, outbound filtering, privacy-oriented browsing, and controlled network environments.

---

## 3. Reverse Proxy

### Definition

A **Reverse Proxy** sits in front of **backend servers**, receiving incoming client requests and forwarding them to appropriate internal backend instances. Clients talk **only** to the Reverse Proxy—never directly to individual backend servers.

```mermaid
flowchart TD
    C["Clients"] --> RP["Reverse Proxy"]
    RP --> SA["Server A"]
    RP --> SB["Server B"]
    RP --> SC["Server C"]
```

### How It Works *(Example: Spring Boot Cluster)*

Suppose your Spring Boot app (`app.example.com`) runs across **3 backend instances** behind a Reverse Proxy:

```mermaid
sequenceDiagram
    participant C as Client
    participant DNS as DNS
    participant RP as Reverse Proxy
    participant B as Backend Instance (1/2/3)

    C->>DNS: Lookup app.example.com
    DNS-->>C: Public Reverse Proxy IP
    C->>RP: HTTPS Request
    Note over RP: Evaluate Routing & Policies
    RP->>B: Forward Request
    B-->>RP: Processed Response
    RP-->>C: HTTPS Response
```

1. Client sends a request to `app.example.com`.
2. DNS resolves the domain to the public-facing Reverse Proxy.
3. The Reverse Proxy evaluates routing and security policies.
4. It forwards the request to a healthy backend instance (`Instance 1`, `2`, or `3`).
5. The backend responds to the proxy, which returns the response to the client.

### Why Do We Need a Reverse Proxy?
If your application receives **`100,000 requests/sec`** across multiple backend servers, a Reverse Proxy lets you:
- Distribute traffic evenly
- Hide internal backend infrastructure
- Centralize TLS termination
- Route requests across microservices
- Cache responses & enforce security policies
- Improve scalability and availability

---

## 4. Responsibilities of a Reverse Proxy

### 4.1 Request Routing
Routes incoming requests based on **URL path**, **hostname**, **HTTP method**, or custom rules without exposing internal destinations:

```mermaid
flowchart LR
    R1["api.example.com/users"] --> RP["Reverse Proxy"]
    R2["api.example.com/orders"] --> RP
    RP -- "/users" --> US["User Service"]
    RP -- "/orders" --> OS["Order Service"]
```

---

### 4.2 Load Balancing
Distributes incoming requests across multiple backend instances (e.g., Round Robin: `Req 1 -> App 1`, `Req 2 -> App 2`, `Req 3 -> App 3`, `Req 4 -> App 1`), enabling horizontal scaling:

```mermaid
flowchart TD
    C["Clients"] --> RP["Reverse Proxy (Load Balancer)"]
    RP -- "Req 1, Req 4" --> A1["App 1"]
    RP -- "Req 2" --> A2["App 2"]
    RP -- "Req 3" --> A3["App 3"]
```

---

### 4.3 SSL / TLS Termination
Decrypts incoming client HTTPS traffic at the proxy layer and establishes a separate connection to the backend—offloading heavy TLS handshakes and certificate management from every application instance.

```mermaid
flowchart LR
    C["Client"] -- "HTTPS (Encrypted)" --> RP["Reverse Proxy (TLS Termination)"]
    RP -- "HTTP or Internal HTTPS" --> B["Backend Server"]
```

> [!WARNING]
> **Security Consideration:** Sending unencrypted HTTP from the proxy to the backend is only safe inside strictly isolated private networks. Across untrusted networks or zero-trust environments, keep traffic encrypted end-to-end (**mTLS**).

---

### 4.4 Backend Server Protection
Clients only see `api.example.com`—they never see internal IPs (`10.0.1.10`, `10.0.1.11`, `10.0.1.12`). Backend instances can be firewalled to accept traffic **only** from trusted proxy nodes, drastically reducing attack surface.

```mermaid
flowchart LR
    C["Public Client (Knows: api.example.com)"] --> RP["Reverse Proxy"]
    RP --> B1["10.0.1.10 (Private)"]
    RP --> B2["10.0.1.11 (Private)"]
    RP --> B3["10.0.1.12 (Private)"]
```

---

### 4.5 Caching
Caches eligible responses at the proxy layer to reduce backend load, cut latency, save bandwidth, and boost scalability *(while respecting HTTP cache headers, auth, and freshness)*.

```mermaid
flowchart TD
    C["Client"] --> RP["Reverse Proxy"]
    RP --> H{"Cache Hit?"}
    H -- "YES" --> CR["Return Cached Response"]
    H -- "NO" --> B["Fetch from Backend Server"]
```

---

### 4.6 Compression
Compresses outgoing responses using **Gzip** or **Brotli** to shrink payload sizes and speed up network transfers.

```mermaid
flowchart LR
    B["Backend (Uncompressed Payload)"] --> RP["Reverse Proxy (Gzip / Brotli)"] --> C["Client (Smaller Fast Transfer)"]
```

---

### 4.7 Security Filtering
Can enforce IP allowlists/denylists, request-size limits, connection limits, rate limits, and Web Application Firewall (WAF) rules.

```mermaid
flowchart LR
    C["Incoming Requests"] --> RP{"Reverse Proxy (Rate Limit / WAF / IP Filter)"}
    RP -- "Allowed" --> B["Backend Servers"]
    RP -- "Blocked (403 / 429)" --> X["Rejected at Edge"]
```

> [!NOTE]
> A Reverse Proxy does **not** automatically guarantee full application security—protection depends on proper configuration alongside application-level auth and network firewalls.

---

## 5. Forward Proxy vs. Reverse Proxy

| Feature | Forward Proxy | Reverse Proxy |
| :--- | :--- | :--- |
| **Represents** | Clients | Backend servers |
| **Positioned** | In front of clients (outbound path) | In front of backend servers (inbound path) |
| **Primary Purpose** | Control outgoing client requests | Manage & protect incoming server traffic |
| **Hides** | Client IP from external destinations | Backend infrastructure & private IPs |
| **Traffic Direction** | Outbound client traffic | Inbound application traffic |
| **Typical Use** | Corporate / school Internet access | Production web & API infrastructure |
| **Common Tech** | Squid | Nginx, HAProxy |

> [!TIP]
> **Interview Answer:**  
> *A **Forward Proxy** acts on behalf of clients and manages outgoing requests to external servers (access control, filtering, IP masking). A **Reverse Proxy** acts on behalf of backend servers and receives incoming client requests to provide routing, TLS termination, caching, and load balancing.*

---

## 6. Reverse Proxy vs. Load Balancer

A **Load Balancer**'s primary responsibility is **distributing traffic** across multiple healthy backend destinations.

```mermaid
flowchart TD
    C["Clients"] --> LB["Load Balancer"]
    LB --> A["Server A"]
    LB --> B["Server B"]
    LB --> D["Server C"]
```

| Dimension | Reverse Proxy | Load Balancer |
| :--- | :--- | :--- |
| **Core Role** | Intermediary representing backend servers | Component focused on distributing traffic |
| **Backend Count** | Can work with a **single** backend | Typically requires **multiple** backends |
| **Capabilities** | Routing, TLS termination, caching, filtering, and optionally load balancing | Traffic distribution algorithms and backend health checks |
| **Load Balancing** | Can perform it | **Core responsibility** |

> [!IMPORTANT]
> A Reverse Proxy can function as a Load Balancer, and a Load Balancer can be built using Reverse Proxy technology—they are **not** mutually exclusive.

---

## 7. Reverse Proxy vs. API Gateway

An **API Gateway** is an API-focused entry point that commonly builds on reverse-proxy capabilities to govern microservice APIs.

```mermaid
flowchart TD
    C["Client"] --> GW["API Gateway"]
    GW --> AUTH["Auth Service"]
    GW --> ORD["Order Service"]
    GW --> PAY["Payment Service"]
```

| Feature | Reverse Proxy | API Gateway |
| :--- | :--- | :--- |
| **Primary Focus** | General intermediary for backend traffic | API-focused management & governance layer |
| **Core Tasks** | Request forwarding, routing, LB, TLS, caching | API routing, auth/authorization, rate limits, quotas |
| **API Extras** | Minimal | API versioning, request/response transformation |

> [!IMPORTANT]
> **Key Takeaway:** An API Gateway is **not** just another name for a Reverse Proxy—it adds API-specific governance (auth policies, quotas, versioning, transformation), though the two overlap significantly.

---

## 8. Layer 4 vs. Layer 7 Proxy

| Feature | Layer 4 Proxy (Transport Layer) | Layer 7 Proxy (Application Layer) |
| :--- | :--- | :--- |
| **Inspects** | Source/destination IP, TCP/UDP ports | URL paths, hostnames, headers, cookies, HTTP methods |
| **HTTP Awareness** | None (forwards raw transport connections) | Full application-layer inspection |
| **Performance & Flexibility** | Ultra-fast connection-level forwarding | Slightly more overhead, highly flexible routing |

```mermaid
flowchart LR
    subgraph L4 ["Layer 4 Proxy (Transport)"]
        C1["Client IP + Port"] --> P4["L4 Proxy"] --> B1["Backend Instance"]
    end

    subgraph L7 ["Layer 7 Proxy (Application)"]
        C2["GET /api/users"] --> P7["L7 Proxy"] --> B2["User Service"]
    end
```

---

## 9. Reverse Proxy in a Scalable Backend Architecture

```mermaid
flowchart TD
    NET(("Internet")) --> DNS["DNS"]
    DNS --> RP["Reverse Proxy (Nginx / HAProxy)"]
    RP --> LB["Load Balancing"]
    LB --> SB1["Spring Boot Instance 1"]
    LB --> SB2["Spring Boot Instance 2"]
    LB --> SB3["Spring Boot Instance 3"]
    SB1 --> DB[("Database")]
    SB2 --> DB
    SB3 --> DB
```

### Benefits in Production
- **Horizontal Scaling:** Add or replace application instances without changing public endpoints.
- **Backend Abstraction:** Clients never know individual backend IPs.
- **Centralized TLS & Routing:** Clean traffic distribution and SSL management.
- **Better Isolation:** Infrastructure stays protected behind a single controlled tier.

---

## 10. Proxy Failure & High Availability

If your entire system depends on **one** Reverse Proxy instance, that proxy becomes a **Single Point of Failure (SPOF)**.

A highly available production setup uses **redundant proxy nodes** behind a resilient public entry point:

```mermaid
flowchart TD
    C["Clients"] --> ENTRY["Public Entry Point (DNS / Cloud LB)"]
    ENTRY --> P1["Proxy 1"]
    ENTRY --> P2["Proxy 2"]
    P1 --> BC["Backend Cluster"]
    P2 --> BC
```

### High Availability Checklist
- Deploy **multiple proxy instances** across failure domains
- Configure active **health checks** & automated **failover**
- Use redundant network paths + **monitoring and alerting**

---

## 11. Client IP & Forwarded Headers

Because the Reverse Proxy initiates the backend connection, the backend sees the **proxy's IP** (`10.0.0.5`) as the network peer rather than the real client IP (`203.0.113.10`).

```mermaid
flowchart LR
    C["Client IP: 203.0.113.10"] --> RP["Reverse Proxy: 10.0.0.5"]
    RP -- "X-Forwarded-For: 203.0.113.10" --> B["Backend (Network peer: 10.0.0.5)"]
```

Standard headers pass original client details safely:
- `X-Forwarded-For` — Original client IP address
- `X-Forwarded-Proto` — Original protocol (`https` / `http`)
- `X-Forwarded-Host` — Original requested host
- `Forwarded` — Standardized RFC 7239 forwarding header

> [!WARNING]
> **Security Rule:** Never blindly trust client-supplied forwarding headers (clients can spoof `X-Forwarded-For` to bypass rate limits). Configure trusted proxy boundaries and sanitize/overwrite incoming headers at the edge.

---

## 12. Reverse Proxy vs. Web Server

- **Web Server:** Primarily serves static/HTTP content and may forward dynamic requests to app servers.
- **Reverse Proxy:** Primarily receives incoming requests and routes/forwards them to backend systems.

Modern tools like **Nginx** combine both roles in one piece of software:

```mermaid
flowchart LR
    C["Client"] --> N["Nginx"]
    N -- "Static Content (Web Server)" --> S["HTML / CSS / JS"]
    N -- "Dynamic API (Reverse Proxy + LB + TLS + Cache)" --> B["Backend Servers"]
```

---

## 13. Popular Proxy Technologies

| Technology | Primary Role & Common Usage |
| :--- | :--- |
| **Nginx** | Web server, reverse proxy, response caching, TLS termination, L7 load balancing |
| **HAProxy** | High-performance L4/L7 proxying and load balancing |
| **Apache HTTP Server** | Web server and reverse proxy |
| **Traefik** | Cloud-native reverse proxy with dynamic service discovery (Docker/Kubernetes) |
| **Envoy** | Modern cloud-native edge & service-mesh proxy |
| **Squid** | **Forward Proxy** and outbound web caching |

---

## 14. Quick Revision Summary

| Concept | Core Idea to Remember |
| :--- | :--- |
| **Proxy Server** | Middleman forwarding requests and relaying responses |
| **Forward Proxy** | Client-side intermediary for **outbound** traffic (filtering, IP masking, caching) |
| **Reverse Proxy** | Server-side intermediary for **inbound** traffic (routing, TLS, LB, caching, protection) |
| **Load Balancer** | Distributes incoming load across multiple healthy backend instances |
| **API Gateway** | API governance layer (auth, rate limiting, quotas, versioning, transformation) |
| **L4 vs. L7 Proxy** | L4 routes by **IP + Port**; L7 inspects **HTTP paths, headers, hostnames** |
| **Proxy HA** | Run **multiple redundant proxies** so the proxy itself isn't a SPOF |
| **`X-Forwarded-For`** | Preserves real client IP behind a proxy (must be sanitized from untrusted clients) |

---

⬅️ [Back to Complete HLD Roadmap](../README.md) · 📄 [Phase 2: Networking Fundamentals](./networking.md)
