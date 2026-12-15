# Phase 2 — WebSockets & Real-Time Communication

> Complete, human-readable, notes-level System Design guide covering **WebSockets**, **HTTP Upgrade Handshake**, **Real-Time Chat HLD**, **Polling vs. Long Polling vs. SSE vs. WebSocket**, **Scaling to 1M+ Concurrent Connections**, **Presence & Backpressure**, **Sticky Sessions**, **Security**, and **Heartbeats / Reconnection**.

---

## Table of Contents

1. [What Is WebSocket?](#1-what-is-websocket)
2. [Why Do We Need WebSocket? (HTTP Polling vs. Server Push)](#2-why-do-we-need-websocket-http-polling-vs-server-push)
3. [HTTP vs. WebSocket](#3-http-vs-websocket)
4. [WebSocket Connection Lifecycle](#4-websocket-connection-lifecycle)
5. [WebSocket Architecture — HLD (Real-Time Chat)](#5-websocket-architecture--hld-real-time-chat)
6. [How a Message Travels Cross-Server](#6-how-a-message-travels-cross-server)
7. [Polling vs. Long Polling vs. SSE vs. WebSocket](#7-polling-vs-long-polling-vs-sse-vs-websocket)
8. [Scaling WebSockets to 1M+ Users](#8-scaling-websockets-to-1m-users)
9. [Additional Production Concepts (Presence, Backpressure & LB Tuning)](#9-additional-production-concepts-presence-backpressure--lb-tuning)
10. [Sticky Sessions — Do We Need Them?](#10-sticky-sessions--do-we-need-them)
11. [WebSocket Security](#11-websocket-security)
12. [Heartbeat, Ping/Pong & Reconnection](#12-heartbeat-pingpong--reconnection)
13. [Quick Interview Revision](#13-quick-interview-revision)

---

## 1. What Is WebSocket?

**WebSocket** is a communication protocol that provides **persistent, full-duplex (bidirectional)** communication between a client and a server over a **single TCP connection**.

> **In simple words:**
> - The **client** can push messages to the server anytime.
> - The **server** can push messages to the client anytime—without waiting for a new request.
> - The connection stays open until either side closes it or the network drops.

### Common Real-World Applications
- Chat apps (WhatsApp, Slack, Discord)
- Live notifications & activity feeds
- Online multiplayer games
- Live stock/crypto price tickers
- Collaborative editors (Google Docs, Figma)
- Real-time monitoring dashboards & customer support chat

---

## 2. Why Do We Need WebSocket? *(HTTP Polling vs. Server Push)*

Imagine building a chat app where **User A** sends a message to **User B**.

### Traditional HTTP Polling Approach
1. User A sends the message to the server; the server saves it.
2. User B's app has no idea a message arrived—so B must ask the server every 2 seconds: *"Any new messages?"*
3. Most responses return empty (`[]`), wasting CPU, bandwidth, and battery while adding up to 2 seconds of delay.

### WebSocket Server-Push Approach
1. User A sends the message over an open WebSocket.
2. The server immediately **pushes** the message down User B's already-open WebSocket connection.
3. Zero wasted polling requests, instant delivery!

```mermaid
sequenceDiagram
    participant C1 as Client (HTTP Polling)
    participant S1 as Server
    participant C2 as Client (WebSocket)
    participant S2 as WS Server

    rect rgb(245, 245, 245)
        Note over C1,S1: Traditional Polling (Wasteful)
        C1->>S1: GET /messages (New?)
        S1-->>C1: 200 OK (Empty)
        C1->>S1: GET /messages (New?)
        S1-->>C1: 200 OK (Empty)
        C1->>S1: GET /messages (New?)
        S1-->>C1: 200 OK (Message!)
    end

    rect rgb(235, 248, 255)
        Note over C2,S2: WebSocket (Instant Server Push)
        C2->>S2: HTTP Upgrade -> 101 Switching Protocols
        S2-->>C2: Push Message 1 (Instant)
        S2-->>C2: Push Message 2 (Instant)
        C2->>S2: Send Reply Frame
    end
```

---

## 3. HTTP vs. WebSocket

| Feature | HTTP | WebSocket |
| :--- | :--- | :--- |
| **Communication Model** | Request → Response (client initiates) | **Full-duplex bidirectional** (either side sends anytime) |
| **Connection** | Short-lived semantics *(reused via Keep-Alive/HTTP2)* | **Persistent** long-lived channel |
| **Server Push** | Not native in standard request-response | **Native & instant** |
| **Protocol Scheme** | `http://` / `https://` | `ws://` / `wss://` |
| **Per-Message Overhead** | Full HTTP headers on every request | Tiny lightweight framing (`2–14 bytes` header) |
| **Best Used For** | CRUD REST APIs, static resources | Chat, gaming, live tickers, collaboration |

> [!IMPORTANT]
> **Interview Nuance:** HTTP does **not** necessarily open a new TCP connection for every request—**HTTP/1.1 Keep-Alive** and **HTTP/2** reuse TCP connections. The true difference is that WebSocket upgrades the connection into a **persistent, full-duplex messaging channel** without HTTP request-response semantics.

---

## 4. WebSocket Connection Lifecycle

A WebSocket connection **starts as a normal HTTP/1.1 request** and then upgrades protocols.

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server

    C->>S: 1. HTTP GET /chat (Upgrade: websocket)
    S-->>C: 2. HTTP 101 Switching Protocols
    Note over C,S: 3. Persistent Bidirectional WebSocket Frames
    C->>S: Frame: "Hello!"
    S-->>C: Frame: "Hi there!"
    C->>S: 4. Close Frame
    S-->>C: Close Ack (Connection Closed)
```

### Step 1 — Client Initiates HTTP Upgrade Handshake
```http
GET /chat HTTP/1.1
Host: example.com
Upgrade: websocket
Connection: Upgrade
Sec-WebSocket-Key: dGhlIHNhbXBsZSBub25jZQ==
Sec-WebSocket-Version: 13
```

### Step 2 — Server Accepts (`101 Switching Protocols`)
```http
HTTP/1.1 101 Switching Protocols
Upgrade: websocket
Connection: Upgrade
Sec-WebSocket-Accept: s3pPLMBiTxaQ9kYGzzhZRbK+xOo=
```

### Step 3 — Persistent Frame Exchange
Once `101` is returned, HTTP ends on that socket—both sides exchange lightweight binary/text **WebSocket frames** directly over the TCP connection.

### Step 4 — Close Handshake
Either side sends a Close control frame to shut down cleanly (or the connection drops unexpectedly due to timeouts, crashes, or network loss).

> [!NOTE]
> **Protocol Schemes:**
> - `ws://` — Unencrypted WebSocket *(avoid in production)*
> - `wss://` — WebSocket secured over **TLS** *(production standard)*

---

## 5. WebSocket Architecture — HLD *(Real-Time Chat)*

Designing a multi-server real-time chat system requires decoupling **connection state** from **cross-server message routing** and **durable storage**:

```mermaid
flowchart TD
    UA["User A"] --> LB["Load Balancer (L4 / L7)"]
    UB["User B"] --> LB
    UC["User C"] --> LB

    LB --> WS1["WS Server 1"]
    LB --> WS2["WS Server 2"]
    LB --> WS3["WS Server 3"]

    WS1 <--> AUTH["Auth Service"]
    WS2 <--> AUTH
    WS3 <--> AUTH

    WS1 <--> RP["Redis Pub/Sub / Message Broker"]
    WS2 <--> RP
    WS3 <--> RP

    WS1 --> DB[("Message Database")]
    WS2 --> DB
    WS3 --> DB
```

| Component | Core Responsibility |
| :--- | :--- |
| **Load Balancer** | Distributes incoming connection upgrades across WebSocket servers |
| **WebSocket Servers** | Hold active TCP/WebSocket connections in memory and push frames |
| **Auth Service** | Authenticates users during the initial handshake and checks permissions |
| **Redis Pub/Sub / Broker** | Routes messages across WebSocket server instances |
| **Message Database** | Persists durable chat history so offline users/reconnects don't lose messages |

---

## 6. How a Message Travels Cross-Server

Suppose **Alice** is connected to **WS Server 1** and **Bob** is connected to **WS Server 2**:

```mermaid
sequenceDiagram
    participant A as Alice
    participant S1 as WS Server 1
    participant DB as Message DB
    participant R as Redis Pub/Sub
    participant S2 as WS Server 2
    participant B as Bob

    A->>S1: 1. Send "Hello Bob" (WebSocket Frame)
    Note over S1: 2. Authenticate & Validate
    S1->>DB: 3. Persist Message (Durable History)
    S1->>R: 4. Publish Event (to Bob's channel)
    R-->>S2: 5. Deliver Event to Subscribed Server 2
    Note over S2: 6. Lookup Bob's local socket
    S2-->>B: 7. Push "Hello Bob" to Bob
```

> [!TIP]
> **Key Interview Insight:** For a **single** WebSocket server, Redis Pub/Sub isn't needed—all sockets live in one process. Redis Pub/Sub becomes essential as soon as users are spread across **multiple** WebSocket server instances.

---

## 7. Polling vs. Long Polling vs. SSE vs. WebSocket

### How Each Mechanism Works

| Mechanism | How It Works | Direction | Typical Use Cases |
| :--- | :--- | :---: | :--- |
| **Short Polling** | Client hits server on a fixed timer (`every 2s`) | Client → Server *(repeated)* | Simple non-urgent status checks |
| **Long Polling** | Server holds request open until new data or timeout; client immediately re-requests | Client → Server *(held)* | Legacy real-time fallbacks |
| **SSE *(Server-Sent Events)*** | Single persistent HTTP stream where server pushes text events | **Server → Client** *(1-way)* | Live dashboards, stock feeds, AI token streaming, notifications |
| **WebSocket** | Persistent full-duplex TCP frame channel | **Client ↔ Server** *(2-way)* | Chat apps, multiplayer games, collaborative editors |

```mermaid
flowchart LR
    subgraph SP ["Short Polling"]
        A1["Client"] -- "Poll every 2s" --> B1["Server"]
    end

    subgraph LP ["Long Polling"]
        A2["Client"] -- "Wait until data/timeout" --> B2["Server"]
    end

    subgraph SSE ["SSE (1-Way Stream)"]
        B3["Server"] -- "Continuous HTTP Event Stream" --> A3["Client"]
    end

    subgraph WS ["WebSocket (2-Way Full-Duplex)"]
        A4["Client"] <--> B4["Server"]
    end
```

### When Should You Choose SSE Over WebSocket?
If the client **only needs to receive real-time updates** from the server and sends occasional actions via standard REST APIs (for example: a **live stock dashboard**, **notifications**, or **LLM streaming responses**), **SSE** is simpler because it runs over plain HTTP without WebSocket upgrade complexity and includes built-in browser auto-reconnect.

### Quick Bonus: WebSocket vs. WebRTC vs. gRPC Streaming
- **WebSocket:** Best for **Client ↔ Server** real-time text/JSON/binary messaging (chat, feeds).
- **WebRTC:** Best for **Peer-to-Peer** ultra-low-latency audio/video/screen sharing over UDP.
- **gRPC Streaming:** Best for **Service-to-Service (internal)** high-performance HTTP/2 streaming.

---

## 8. Scaling WebSockets to 1M+ Users

> **Interviewer:** *"Your app has 1 million connected users. How do you scale WebSockets?"*

**First fundamental rule:** Standard HTTP scales around **Requests Per Second (RPS)** because requests end quickly. WebSockets scale around **Concurrent Open Connections**, because sockets stay open for minutes or hours!

### Problem 1: Connection Capacity Limit per Server
Suppose one WebSocket server is budgeted for **`50,000` concurrent connections** *(illustrative assumption—real capacity depends on RAM, CPU, message rate, and payload size)*.  
For **`500,000` concurrent users**:

$$N = \frac{500,000}{50,000} = 10 \text{ servers (minimum)}$$

For **`1,000,000` users** plus redundancy/failover headroom, you deploy **20–30+ WebSocket servers** behind a Load Balancer.

### Problem 2: Cross-Server Messaging
Alice is on `WS-1` and Bob is on `WS-3`. `WS-1` does **not** hold Bob's TCP socket in memory, so it cannot write directly to Bob.

**Solution:** Use **Redis Pub/Sub** (or a broker) so servers route messages across instances:

```mermaid
flowchart TD
    LB["Load Balancer"] --> WS1["WS-1 (Alice)"]
    LB --> WS2["WS-2"]
    LB --> WS3["WS-3 (Bob)"]
    WS1 -- "Publish to Bob's route" --> R["Redis Pub/Sub / Broker"]
    R -- "Deliver to WS-3" --> WS3
```

> [!WARNING]
> **Avoid Blind Broadcasting at Scale!**  
> Publishing every message to *every* WebSocket server wastes CPU and network bandwidth (`O(Servers)` fan-out). Partition channels by **user ID / room ID**, or route directly to the specific server holding the recipient's connection.

### Redis Pub/Sub Limitation (At-Most-Once Delivery)
**Redis Pub/Sub is fire-and-forget (at-most-once).** If a subscriber disconnects momentarily, published messages are **lost**.  
For guaranteed/durable messaging (like WhatsApp or financial alerts), combine:
- **Persistent DB** (write message before pushing)
- **Redis Streams or Kafka** (durable log + consumer offsets)
- **Client ACKs + sequence IDs** (detect and fetch missed messages on reconnect)

---

## 9. Additional Production Concepts *(Presence, Backpressure & LB Tuning)*

These three concepts frequently separate mid-level answers from **senior MNC interview answers**:

### A. Connection Registry & Presence Service
How does `WS-1` know *where* Bob is (or if Bob is offline)? Maintain a lightweight **Session/Presence Registry** in Redis:
```text
Key: session:user:bob  ->  Value: "ws-server-3"  (TTL: 60s, refreshed on heartbeat)
```
- If Bob is online on `ws-server-3`, route the message straight to `ws-server-3` (instead of broadcasting to all 30 servers).
- If the key is missing, Bob is **offline** → skip WebSocket push and trigger a **Mobile Push Notification (FCM/APNs)**!

### B. Backpressure & Slow Consumers
What if a server pushes `1,000 updates/sec` (e.g., live crypto prices), but a client on a slow 3G connection can only read `10/sec`?
- Outbound **send buffers** fill up in RAM and can **OOM-crash the WebSocket server**.
- **Mitigations:** Enforce per-socket bounded send queues; **drop/coalesce stale updates** (only send latest price) or **disconnect slow consumers** cleanly when buffer limits exceed thresholds.

### C. OS & Load Balancer Tuning
- **File Descriptors (`ulimit -n`):** Every TCP/WebSocket connection consumes a file descriptor. Linux defaults (`1,024`) must be raised (`100,000+`) on WebSocket nodes.
- **Load Balancer Idle Timeouts:** Reverse proxies/LBs (like Nginx or AWS ALB) often close idle connections after **60 seconds**. Either configure larger idle timeouts or send WebSocket **Ping/Pong heartbeats every 20–30s** to keep connections alive.

---

## 10. Sticky Sessions — Do We Need Them?

> **Interview Question:** *"Do WebSockets require sticky sessions at the Load Balancer?"*

- **During an active connection:** Once the TCP handshake upgrades to WebSocket, that connection stays pinned to the same backend server automatically (a Load Balancer cannot migrate a live TCP socket mid-stream).
- **On reconnect:** Sticky sessions help **if** your server keeps local in-memory state (like SockJS HTTP fallbacks or local session caches).
- **Crucial Caveat:** Sticky sessions **do NOT solve cross-server messaging**! Even with sticky sessions, Alice and Bob will still land on different servers, so you **still need Redis Pub/Sub / a broker** to route messages between them.

---

## 11. WebSocket Security

Production WebSocket endpoints require strict hardening because browsers automatically send cookies during the initial HTTP Upgrade handshake:

- **Always encrypt with `wss://`** (TLS) to prevent eavesdropping and tampering.
- **Authenticate on handshake:** Validate JWT/session token during `GET /chat` before returning `101 Switching Protocols`.
- **Validate the `Origin` header:** Prevent **Cross-Site WebSocket Hijacking (CSWSH)** where a malicious webpage opens a socket using the victim's cookies.
- **Authorize every action & channel:** Authentication proves *who* you are; verify *which* chat room/topic you are allowed to join or publish to.
- **Enforce message size & rate limits:** Reject oversized frames and throttle message spam per connection.
- **Handle token expiry & revocation:** Close or re-authenticate connections if a user's session is revoked.
- **Sanitize logs:** Never log raw JWTs, credentials, or private chat payloads.

---

## 12. Heartbeat, Ping/Pong & Reconnection

If a user's Wi-Fi drops silently without sending a TCP `FIN`, the server may keep a dead "zombie" socket open for minutes.

### Heartbeat Detection (`Ping` / `Pong`)

```mermaid
sequenceDiagram
    participant S as Server
    participant C as Client

    S->>C: Ping Frame (every 25s)
    C-->>S: Pong Frame
    Note over C: Wi-Fi Drops Silently!
    S->>C: Ping Frame
    Note over S: No Pong within timeout -> Close & Clean Up Socket
```

### Safe Client Reconnection Checklist
When a connection drops, the client must **not** reconnect instantly in a tight loop (if 500,000 clients drop during a server restart and reconnect at the exact same millisecond, they cause a **Thundering Herd / Reconnect Storm**):

1. **Exponential Backoff + Random Jitter:** Wait `1s → 2s → 4s → 8s (+ random ms)` before retrying.
2. **Re-authenticate:** Refresh JWT if expired during downtime.
3. **Restore Subscriptions:** Re-join active rooms/topics.
4. **Sync Missed Messages:** Query REST API (`GET /messages?after=lastMessageId`) to fill any gap from persistent storage.

> [!IMPORTANT]
> **Protocol Reality Check:** WebSocket is just a transport pipe—it does **not** automatically guarantee message delivery after a disconnect, global ordering across servers, or exactly-once processing. Always build **persistence, sequence IDs, and idempotent ACKs** at the application layer.

---

## 13. Quick Interview Revision

| Concept | Remember This |
| :--- | :--- |
| **WebSocket** | Full-duplex, persistent bidirectional frames over a single TCP connection |
| **Handshake** | Starts as HTTP `Upgrade: websocket` → Server replies `101 Switching Protocols` |
| **SSE vs. WebSocket** | Use **SSE** for 1-way server-to-client streams; **WebSocket** for 2-way interactive apps |
| **Scaling Metric** | Scale by **concurrent open connections**, RAM, and file descriptors—not just RPS |
| **Multi-Server Routing** | Use **Redis Pub/Sub** (or Kafka/Streams for durability) + **Presence Registry** |
| **Reliability** | Persist to DB + use **client ACKs + sync-on-reconnect** (Pub/Sub alone is at-most-once) |
| **Security** | Use `wss://`, check `Origin` (prevent CSWSH), auth on handshake, rate-limit frames |
| **Reconnect Storms** | Always reconnect with **exponential backoff + jitter** and **Ping/Pong** heartbeats |

---

⬅️ [Back to Complete HLD Roadmap](../README.md) · 📄 [Networking](./networking.md) · 📄 [API Gateway](./api-gateway.md) · 📄 [Rate Limiter](./rate-limiter.md)
