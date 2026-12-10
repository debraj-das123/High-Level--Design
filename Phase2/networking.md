# Phase 2 — Networking Fundamentals: HTTP, HTTPS, TCP, UDP & TLS

> Clear, interview-ready notes on how data travels safely and reliably across the internet—covering **HTTP/1.1–3**, **HTTPS**, **TCP vs. UDP**, **TLS 1.3 Handshake**, and how every layer fits together in **High-Level System Design (HLD)**.

---

## Table of Contents

1. [HTTP — Hypertext Transfer Protocol](#1-http--hypertext-transfer-protocol)
2. [HTTPS — HTTP Secure](#2-https--http-secure)
3. [TCP — Transmission Control Protocol](#3-tcp--transmission-control-protocol)
4. [UDP — User Datagram Protocol](#4-udp--user-datagram-protocol)
5. [TLS — Transport Layer Security](#5-tls--transport-layer-security)
6. [How HTTP, HTTPS, TCP, UDP & TLS Work Together](#6-how-http-https-tcp-udp--tls-work-together)
7. [Quick Interview Revision](#7-quick-interview-revision)

---

## 1. HTTP — Hypertext Transfer Protocol

### What Is HTTP?

**HTTP** is an application-layer protocol used for communication between clients (browsers, mobile apps, microservices) and servers. It defines how requests are formatted and how responses are returned.

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server

    C->>S: HTTP Request (GET /products/101)
    S-->>C: HTTP Response (200 OK + JSON)
```

#### Example Request & Response

**Request:**
```http
GET /products/101 HTTP/1.1
Host: example.com
```

**Response:**
```http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "id": 101,
  "name": "Laptop"
}
```

**Commonly used by:** Web browsers, REST APIs, Spring Boot microservices, and mobile applications.

---

### Anatomy of an HTTP Request

```http
GET /users/10 HTTP/1.1
Host: example.com
Authorization: Bearer <token>
Accept: application/json

{
  "name": "Debraj"
}
```

| Component | Meaning |
| :--- | :--- |
| **Method** | Action requested on the resource (`GET`, `POST`, etc.) |
| **URL / Path** | Target resource being accessed (`/users/10`) |
| **Headers** | Metadata (auth tokens, content types, caching rules) |
| **Body *(Optional)*** | Payload sent with requests such as `POST`, `PUT`, or `PATCH` |

---

### HTTP Methods & Idempotency

| Method | Purpose | Example | Usually Idempotent? |
| :--- | :--- | :--- | :---: |
| `GET` | Retrieve a resource | Get user profile | ✅ Yes |
| `POST` | Create / trigger a new resource | Create an order | ❌ Not inherently |
| `PUT` | Replace a full resource | Overwrite user record | ✅ Yes |
| `PATCH` | Partially update a resource | Change username | ⚠️ Depends on operation |
| `DELETE` | Delete a resource | Delete account | ✅ Yes |
| `HEAD` | Fetch headers without body | Check resource size/existence | ✅ Yes |
| `OPTIONS` | Discover supported options | CORS preflight checks | ✅ Yes |

> [!IMPORTANT]
> **Idempotency Insight:**  
> Repeating `PUT /users/10` (setting name to `"Alex"`) leaves the system in the same final state. Repeating `POST /orders` can create duplicate orders.  
> **In interviews:** HTTP method semantics alone do not magically stop duplicates—critical APIs (payments, orders) use **Idempotency Keys** to make retries safe.

---

### Essential HTTP Status Codes

| Code | Meaning | Category |
| :---: | :--- | :--- |
| `200` | OK | Success |
| `201` | Created | Success |
| `204` | No Content | Success |
| `301` | Permanent Redirect | Redirection |
| `302` | Temporary Redirect | Redirection |
| `304` | Not Modified | Redirection / Cache |
| `400` | Bad Request | Client Error |
| `401` | Unauthorized *(unauthenticated)* | Client Error |
| `403` | Forbidden *(insufficient permission)* | Client Error |
| `404` | Not Found | Client Error |
| `409` | Conflict | Client Error |
| `429` | Too Many Requests *(rate limited)* | Client Error |
| `500` | Internal Server Error | Server Error |
| `502` | Bad Gateway | Server Error |
| `503` | Service Unavailable | Server Error |
| `504` | Gateway Timeout | Server Error |

> [!TIP]
> **401 vs. 403 (Classic Interview Question):**  
> - **`401 Unauthorized`:** Missing or invalid authentication *(Who are you?)*  
> - **`403 Forbidden`:** The server knows who you are, **but you lack permission** for this action.

---

### Is HTTP Stateless?

**Yes.** At the protocol level, every HTTP request is independent—the server does not inherently remember previous requests.

However, applications preserve user context across requests using:
- Cookies & server-side sessions
- JWTs / OAuth tokens
- Databases & distributed caches (Redis)

---

### Evolution of HTTP Versions

| Version | Key Characteristics |
| :--- | :--- |
| **HTTP/1.0** | Typically opens a new connection per request (unless keep-alive is negotiated) |
| **HTTP/1.1** | Persistent connections (`Keep-Alive`) by default; text-based protocol |
| **HTTP/2** | Binary framing, multiplexed streams over one TCP connection, header compression (HPACK) |
| **HTTP/3** | Runs over **QUIC (UDP)** with built-in **TLS 1.3** |

> [!NOTE]
> **Head-of-Line (HoL) Blocking:**  
> HTTP/2 multiplexes multiple streams over a single TCP connection, so **one lost TCP packet stalls all streams** while TCP waits to reassemble an ordered byte stream.  
> **HTTP/3** solves cross-stream TCP HoL blocking by running independent streams over **QUIC (UDP)**.

---

## 2. HTTPS — HTTP Secure

### What Is HTTPS?

**HTTPS** is HTTP communication encrypted and authenticated by **TLS (Transport Layer Security)**.

It guarantees three core security properties:
1. **Confidentiality:** Encryption prevents eavesdroppers from reading payloads (e.g., passwords, tokens).
2. **Integrity:** Cryptographic checks detect tampering in transit.
3. **Authentication:** Digital certificates verify that you are talking to the legitimate server.

```text
HTTP  : Client -------- Plaintext HTTP --------> Server
HTTPS : Client ==== TLS-Protected HTTP ========> Server
```

### Why Do We Need HTTPS?

If a client sends:

```http
POST /login
{
  "username": "debraj",
  "password": "secret"
}
```

Over plain HTTP, anyone on the network path (public Wi-Fi, proxies, ISPs) can inspect the credentials. Over HTTPS, all HTTP headers and bodies are encrypted in transit.

### HTTP vs. HTTPS

| Feature | HTTP | HTTPS |
| :--- | :--- | :--- |
| **Encryption** | None (plaintext) | Encrypted via TLS |
| **Integrity** | No cryptographic tamper check | TLS integrity protection |
| **Server Authentication** | None | Certificate-based verification |
| **Default Port** | `80` | `443` |

> [!WARNING]
> **Common Misconception:** HTTPS proves you are talking securely to the authenticated domain—it does **not** guarantee the website itself is benevolent. Phishing or malicious sites can also have valid HTTPS certificates.

---

## 3. TCP — Transmission Control Protocol

**TCP** is a connection-oriented transport-layer protocol that delivers a **reliable, ordered byte stream** between two endpoints.

### Key Guarantees
- **Reliable delivery** (acknowledgments + automatic retransmission of lost packets)
- **Ordered delivery** (application reads bytes in exact order sent)
- **Error detection** (checksums)
- **Flow control** & **Congestion control**
- **Connection-oriented** (explicit handshake before data transfer)

### How TCP Handles Packet Loss

```mermaid
sequenceDiagram
    participant S as Sender
    participant R as Receiver

    S->>R: Packet 1
    S->>R: Packet 2
    S--xR: Packet 3 (Lost)
    S->>R: Packet 4
    Note over R: Buffers Packet 4, requests retransmission
    S->>R: Packet 3 (Retransmitted)
    Note over R: Delivers ordered stream 1-2-3-4 to app
```

The receiving application never sees an unexplained hole in the byte stream—TCP handles retransmission and reordering transparently.

---

### TCP Three-Way Handshake

Before transmitting application data, client and server establish a connection in **3 steps**:

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server

    C->>S: 1. SYN (Client sequence number)
    S-->>C: 2. SYN + ACK (Server seq + Ack client seq)
    C->>S: 3. ACK (Ack server seq)
    Note over C,S: TCP Connection Established
```

1. **SYN:** Client asks to open a connection and shares its initial sequence number.
2. **SYN-ACK:** Server acknowledges the client's SYN and sends its own sequence number.
3. **ACK:** Client acknowledges the server's sequence number.

**Why three steps?** Both sides must synchronize sequence numbers and confirm **bidirectional** reachability before sending data.

---

### Flow Control vs. Congestion Control

> [!IMPORTANT]
> **High-Frequency Interview Distinction:**
> - **Flow Control:** Protects the **receiver** from being overwhelmed. TCP uses the receiver's **advertised window** (`rwnd`) so the sender never sends faster than the receiver can consume.
> - **Congestion Control:** Protects the **network** from overload. TCP dynamically adjusts its sending rate (`cwnd`) using packet loss and latency signals.

---

## 4. UDP — User Datagram Protocol

**UDP** is a lightweight, connectionless transport-layer protocol that sends independent datagrams with minimal overhead.

### What UDP Does NOT Guarantee
- ❌ Delivery confirmation
- ❌ Packet ordering
- ❌ Automatic retransmission
- ❌ Duplicate suppression

```mermaid
sequenceDiagram
    participant S as Sender
    participant R as Receiver

    S->>R: Packet 1
    S--xR: Packet 2 (Lost - Not retransmitted)
    S->>R: Packet 3
    Note over R: App receives Packet 1 and Packet 3
```

### TCP vs. UDP — When to Use Which?

| Dimension | TCP | UDP |
| :--- | :--- | :--- |
| **Connection** | Connection-oriented (3-way handshake) | Connectionless |
| **Reliability** | Guaranteed, ordered delivery | Best-effort (no guarantees) |
| **Overhead & Latency** | Higher header + handshake + retransmission delay | Minimal header, ultra-low latency |
| **Use Cases** | REST APIs, databases, web pages, file transfers | Live video/audio calls, gaming, DNS, QUIC (HTTP/3) |

*Note: Applications using UDP can still implement custom reliability on top when needed—which is exactly what **QUIC** does for HTTP/3.*

---

## 5. TLS — Transport Layer Security

**TLS** is the cryptographic protocol that secures communication over a network—it is the foundation that turns HTTP into **HTTPS**.

### Why TLS Is Needed
TCP guarantees reliable delivery, **not privacy**. Without TLS, anyone inspecting packets along the network path can read or modify plain TCP traffic.

### Protocol Stacks Compared

```mermaid
flowchart TB
    subgraph S1 ["HTTP/1.1 or HTTP/2 over HTTPS"]
        direction TB
        H1["HTTP/1.1 or HTTP/2"] --> T1["TLS"]
        T1 --> TCP1["TCP"]
        TCP1 --> IP1["IP"]
    end

    subgraph S2 ["HTTP/3 over HTTPS"]
        direction TB
        H3["HTTP/3"] --> Q["QUIC (Built-in TLS 1.3)"]
        Q --> U["UDP"]
        U --> IP3["IP"]
    end
```

---

### Simplified TLS 1.3 Handshake

*(A useful interview mental model for how a secure session is negotiated)*

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server

    C->>S: 1. ClientHello (TLS versions, cipher suites, key share)
    S-->>C: 2. ServerHello + Certificate + Key Share
    Note over C: 3. Verify certificate & derive shared secret
    S-->>C: 4. Finished
    C->>S: 5. Finished
    Note over C,S: 6. Encrypted Application Data (HTTPS)
```

1. **ClientHello:** Client sends supported TLS versions, cipher suites, and key-share parameters.
2. **ServerHello:** Server picks parameters and sends its key-share info.
3. **Certificate Authentication:** Server presents its certificate chain; client validates trust, domain hostname, and expiration.
4. **Key Establishment:** Client and server derive a shared symmetric secret (e.g., via ephemeral Diffie-Hellman / ECDHE for **forward secrecy**).
5. **Finished Messages:** Both sides verify handshake integrity.
6. **Encrypted Communication:** All HTTP payloads flow encrypted.

---

### Asymmetric vs. Symmetric Encryption in TLS

| Aspect | Asymmetric Cryptography | Symmetric Cryptography |
| :--- | :--- | :--- |
| **Keys** | Public / Private key pair | Single shared secret key |
| **Role in TLS** | Server authentication & key exchange | Bulk encryption of HTTP traffic |
| **Performance** | Computationally expensive | Extremely fast |
| **Examples** | `RSA`, `ECDSA`, `ECDH` | `AES-GCM`, `ChaCha20-Poly1305` |

> [!TIP]
> **Interview Insight:** TLS does **not** encrypt all HTTP data with slow public-key (asymmetric) crypto. It uses asymmetric crypto **only during the handshake** to authenticate the server and agree on a shared secret, then switches to fast **symmetric encryption** for all application data.

---

## 6. How HTTP, HTTPS, TCP, UDP & TLS Work Together

When you open an HTTPS website in your browser, here is the complete end-to-end connection lifecycle:

```mermaid
flowchart TD
    B["Browser: https://example.com"] --> DNS["1. DNS Lookup -> Resolve IP Address"]
    DNS --> TCP["2. TCP 3-Way Handshake (SYN / SYN-ACK / ACK)"]
    TCP --> TLS["3. TLS Handshake (Verify Cert & Derive Session Key)"]
    TLS --> HTTP["4. Send Encrypted HTTP Request"]
    HTTP --> WS["5. Web Server Returns Encrypted HTTP Response"]
```

### 4 Golden Takeaways to Remember
1. **HTTP/1.1** commonly runs over **TCP**.
2. **HTTP/2** commonly runs over **TCP** (multiplexed, but still vulnerable to TCP head-of-line blocking).
3. **HTTP/3** runs over **QUIC**, which uses **UDP** and embeds **TLS 1.3** directly into connection setup.
4. **HTTPS** means **HTTP protected by TLS**—not strictly HTTP over TCP.

---

## 7. Quick Interview Revision

| Protocol | Layer | Core Responsibility |
| :--- | :--- | :--- |
| **HTTP** | Application | Request/response semantics, methods, status codes, headers |
| **TLS** | Security (above Transport) | Encryption, data integrity, certificate authentication |
| **HTTPS** | Application + Security | HTTP protected by TLS |
| **TCP** | Transport | Reliable, ordered byte stream, flow & congestion control |
| **UDP** | Transport | Fast, connectionless datagrams with minimal overhead |
| **QUIC** | Transport / Session | Multiplexed, reliable streams with built-in TLS 1.3 over UDP |

---

⬅️ [Back to Complete HLD Roadmap](../README.md)
