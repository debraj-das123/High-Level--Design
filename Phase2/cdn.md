# CDN — Content Delivery Network

> **CDN** is a geographically distributed group of caching servers that delivers content to users from a location close to them. It reduces latency, origin traffic, and bandwidth cost for static and cacheable content.

---

## Table of Contents

1. [What Is a CDN?](#1-what-is-a-cdn)
2. [Why CDNs Are Needed](#2-why-cdns-are-needed)
3. [CDN Architecture](#3-cdn-architecture)
4. [How a CDN Request Works](#4-how-a-cdn-request-works)
5. [Cache Hit and Cache Miss](#5-cache-hit-and-cache-miss)
6. [Push CDN vs Pull CDN](#6-push-cdn-vs-pull-cdn)
7. [Static and Dynamic Content](#7-static-and-dynamic-content)
8. [Cache Keys](#8-cache-keys)
9. [TTL and Cache Expiration](#9-ttl-and-cache-expiration)
10. [Cache Invalidation and Cache Busting](#10-cache-invalidation-and-cache-busting)
11. [Revalidation with ETag](#11-revalidation-with-etag)
12. [Origin Shield](#12-origin-shield)
13. [CDN Security](#13-cdn-security)
14. [CDN, Load Balancer, and Reverse Proxy](#14-cdn-load-balancer-and-reverse-proxy)
15. [Real-World Architecture](#15-real-world-architecture)
16. [Advantages and Disadvantages](#16-advantages-and-disadvantages)
17. [Popular CDN Providers](#17-popular-cdn-providers)
18. [Quick Interview Revision](#18-quick-interview-revision)

---

## 1. What Is a CDN?

A **Content Delivery Network (CDN)** is a network of edge servers distributed across multiple geographic regions.

The CDN stores cached copies of cacheable content and serves those copies to users from the nearest or otherwise optimal edge location.

```mermaid
flowchart LR
    U1["User - India"] --> E1["CDN Edge - Mumbai"]
    U2["User - Germany"] --> E2["CDN Edge - Frankfurt"]
    U3["User - Japan"] --> E3["CDN Edge - Tokyo"]
    E1 --> O["Origin Server"]
    E2 --> O
    E3 --> O
```

CDNs commonly deliver:

- Images
- CSS and JavaScript files
- Fonts
- Videos and audio
- Software downloads
- Public API responses, when explicitly cacheable

> [!NOTE]
> The edge server is a cache or delivery server, not necessarily the original source of the content. The origin server remains the system of record.

---

## 2. Why CDNs Are Needed

Consider an application whose origin server is in the USA.

Without a CDN, every user request travels over the internet to the USA. This increases latency, origin load, and data transfer cost.

| User Location | Request Path Without CDN | Result |
| :--- | :--- | :--- |
| India | India → USA origin | Higher network latency |
| Germany | Germany → USA origin | More round trips |
| Japan | Japan → USA origin | Higher bandwidth usage |
| Australia | Australia → USA origin | Origin overload risk |

A CDN reduces round trips by serving content from a nearby edge location.

```mermaid
flowchart LR
    U["User"] --> D["DNS"]
    D --> E["Nearby CDN Edge"]
    E -->|"Cache hit"| U
    E -->|"Cache miss"| O["Origin"]
    O --> E
```

### Benefits

- Lower latency for geographically distributed users
- Reduced load on application and origin servers
- Lower origin bandwidth consumption
- Improved availability during traffic spikes
- Built-in support for DDoS mitigation and web security
- Optimized delivery of large files and media

---

## 3. CDN Architecture

```mermaid
flowchart LR
    C["Client"] --> DNS["DNS"]
    DNS --> E["CDN Edge Server"]
    E -->|"Cache hit"| C
    E -->|"Cache miss"| S["CDN Shield or Regional Cache"]
    S -->|"Miss"| O["Origin Server"]
    O --> S
    S --> E
    E --> C
```

### Core Components

| Component | Responsibility |
| :--- | :--- |
| **Client** | Requests HTML, images, videos, scripts, and other resources |
| **DNS** | Resolves the CDN hostname to an appropriate edge or routing endpoint |
| **Edge Server** | Stores and serves cached content close to users |
| **Regional Cache / Origin Shield** | Optionally reduces repeated origin requests from many edges |
| **Origin Server** | Stores the authoritative copy of content, such as an application server or object store |

### Edge Server

An **edge server** is located in a point of presence (PoP) near end users. It:

1. Receives the request
2. Computes the cache key
3. Checks for a valid cached response
4. Serves the cached response on a hit
5. Fetches and caches the response on a miss

### Origin Server

The **origin server** is the source of truth. It may be:

- A web application
- An object storage service such as Amazon S3
- A file server
- A media transcoding service

---

## 4. How a CDN Request Works

```mermaid
sequenceDiagram
    participant U as User
    participant D as DNS
    participant E as CDN Edge
    participant O as Origin

    U->>D: Resolve cdn.example.com
    D-->>U: Return optimal edge IP
    U->>E: Request /images/logo.png
    alt Cache hit
        E-->>U: 200 OK + cached content
    else Cache miss
        E->>O: Fetch /images/logo.png
        O-->>E: 200 OK + content
        E->>E: Cache eligible response
        E-->>U: 200 OK + content
    end
```

The CDN uses routing information such as geographic proximity, network conditions, edge health, and load to select an edge.

---

## 5. Cache Hit and Cache Miss

### Cache Hit

A **cache hit** occurs when the requested content exists in the selected edge cache and the cached copy is still valid.

The origin is not contacted.

```text
User → CDN Edge → Cached Response → User
```

### Cache Miss

A **cache miss** occurs when:

- The content is not cached
- The cache entry expired
- The entry was invalidated
- The entry was evicted
- The cache key did not match

The CDN fetches the content from the origin or shield cache.

```text
User → CDN Edge → Origin → Cache Entry → User
```

> [!IMPORTANT]
> **Cache Hit Ratio** is the percentage of requests served from the cache:
>
> ```text
> Cache Hit Ratio = Cache Hits / Total Cache Requests
> ```

A higher hit ratio usually means lower latency and lower origin traffic.

---

## 6. Push CDN vs Pull CDN

There are two common cache-population strategies.

| Approach | How It Works | Best For | Main Trade-off |
| :--- | :--- | :--- | :--- |
| **Push CDN** | Content is uploaded to CDN storage before requests arrive | Predictable, large, or important downloads | Requires storage and distribution planning |
| **Pull CDN** | CDN fetches content on the first cache miss | Large libraries and demand-based traffic | First request may be slower |

### Push CDN

```mermaid
sequenceDiagram
    participant P as Publisher
    participant E as CDN Edge Nodes
    participant U as User

    P->>E: Upload new video and assets
    U->>E: Request video
    E-->>U: Serve from edge
```

Push CDNs are useful for:

- Large video launches
- Software releases
- Product launches
- Content known to receive immediate high demand

### Pull CDN

```mermaid
sequenceDiagram
    participant U as User
    participant E as CDN Edge
    participant O as Origin

    U->>E: Request logo.png
    E->>O: Fetch for the first request
    O-->>E: Return logo.png
    E-->>U: Return and cache logo.png
```

Pull CDNs are useful for:

- Websites with many assets
- User-generated content
- Demand-driven delivery
- Automatically caching frequently requested files

---

## 7. Static and Dynamic Content

### Static Content

Static content rarely changes and is ideal for caching.

Examples:

- Images
- Videos
- CSS
- JavaScript
- Fonts
- Downloadable documents

### Dynamic Content

Dynamic content depends on user identity or real-time application state.

Examples:

- Personal dashboards
- Account details
- Shopping carts
- Search results
- Private API responses

Dynamic content should only be cached when the cache key, authorization, privacy, and personalization rules are clearly defined.

> [!WARNING]
> Never cache private or authorization-dependent responses in a shared public cache unless the CDN is explicitly configured to isolate and protect them.

---

## 8. Cache Keys

A **cache key** identifies a cached response. It determines whether two requests receive the same cached resource.

A typical key includes the:

- Hostname
- Protocol
- Request path
- Selected query parameters
- Selected headers or cookies

```text
Example URL:
https://cdn.example.com/products?id=101

Possible cache key:
cdn.example.com + /products + id=101
```

### Cache Key Design

| Configuration | Result |
| :--- | :--- |
| Ignore all query parameters | `/products?id=101` and `/products?id=102` may share a response |
| Include relevant parameters | Each product ID has a separate cache entry |
| Include authorization header incorrectly | Risk of storing private responses under the wrong key |
| Include irrelevant cookies | Low cache hit ratio because every cookie combination creates a new key |

> [!IMPORTANT]
> Incorrect cache-key configuration can cause wrong content or cross-user data leakage. Public cache keys should exclude sensitive identity data unless the response is intentionally private.

---

## 9. TTL and Cache Expiration

**TTL (Time to Live)** defines how long a cached response may remain fresh.

Example HTTP header:

```http
Cache-Control: public, max-age=3600
```

This response may be considered fresh for 3600 seconds in a public cache.

### Choosing TTL

| Content Type | Typical TTL Strategy |
| :--- | :--- |
| Product images | Hours or days |
| Versioned JavaScript | Long TTL, because the filename changes |
| News homepage | Short TTL |
| Public API response | Short to medium TTL |
| Private response | Usually no-store or private caching |

Example:

```http
Cache-Control: private, no-store
```

This instructs browsers and caches not to store the private response as reusable cache data.

---

## 10. Cache Invalidation and Cache Busting

### Cache Invalidation

**Cache invalidation** removes or marks existing cached content as unusable before its TTL expires.

Common invalidation methods:

- Purge one URL
- Purge a directory or path pattern
- Purge a list of URLs
- Purge all cached content

```text
Purge: /images/product-101.jpg
```

Full purges are usually disruptive and may cause many simultaneous cache misses. Prefer targeted purges or versioned URLs.

### Cache Busting

**Cache busting** changes the resource URL when the content changes.

```text
Old: /images/product.jpg?v=1
New: /images/product.jpg?v=2
```

The preferred approach is a **content-hashed filename**:

```text
app.a81f23.js
app.b92f41.js
```

The old file can remain in the cache while the new URL is fetched independently.

| Concept | Purpose |
| :--- | :--- |
| **TTL** | Controls freshness duration |
| **Invalidation** | Removes or invalidates an existing cache entry |
| **Cache busting** | Changes the URL so a new cache entry is created |

---

## 11. Revalidation with ETag

After a cached response expires, the CDN may revalidate it with the origin instead of downloading the whole resource again.

### ETag

An **ETag** identifies a specific version of a resource.

```http
ETag: "abc123"
```

The CDN sends:

```http
If-None-Match: "abc123"
```

If the resource has not changed, the origin returns:

```http
304 Not Modified
```

The CDN reuses the cached body and updates freshness information.

### Last-Modified

The CDN can also use the `If-Modified-Since` header.

```http
If-Modified-Since: Wed, 16 Dec 2026 10:00:00 GMT
```

If the resource has not changed since that time, the origin may return `304 Not Modified`.

ETag and Last-Modified reduce origin bandwidth for unchanged resources.

---

## 12. Origin Shield

An origin shield is an optional intermediate CDN cache that sits between edge locations and the origin.

Without a shield, many edge locations can send separate cache-miss requests for the same popular object.

```mermaid
flowchart LR
    E1["Edge 1"] --> S["Origin Shield"]
    E2["Edge 2"] --> S
    E3["Edge 3"] --> S
    S -->|"Single miss"| O["Origin"]
```

### Benefits

- Fewer requests reach the origin
- Lower origin bandwidth usage
- Better cache efficiency
- Reduced risk of an origin cache stampede

An origin shield is helpful for large CDNs and popular content. It is an optional provider feature rather than a mandatory CDN component.

---

## 13. CDN Security

A CDN can provide several security capabilities.

### DDoS Protection

The CDN absorbs and distributes malicious traffic across edge locations, reducing direct pressure on the origin.

### Web Application Firewall

A WAF evaluates HTTP requests and blocks common threats such as:

- SQL injection
- Cross-site scripting
- Malicious user agents
- Known attack signatures

### Signed URLs

Signed URLs restrict access to private or paid content.

```text
https://cdn.example.com/premium/video.mp4
?expires=1797600000
&signature=xyz123
```

The CDN validates the signature and expiration before serving the object.

### Signed Cookies

Signed cookies are useful when a user needs access to many protected files or paths. The CDN validates the cookie before allowing access.

### Security Considerations

- Keep origin servers protected and restrict direct public access where possible
- Never expose origin credentials or signing secrets in client code
- Use HTTPS for browser, API, and CDN communication
- Add short expiration times for sensitive signed URLs
- Avoid publicly caching private or authorization-dependent responses

---

## 14. CDN, Load Balancer, and Reverse Proxy

| Feature | CDN | Load Balancer | Reverse Proxy |
| :--- | :--- | :--- | :--- |
| **Main purpose** | Deliver content with low latency | Distribute traffic across backend instances | Forward client requests and add proxy features |
| **Location** | Globally distributed edges | Usually in front of backend servers | In front of backend servers |
| **Caching** | Primary capability | Not normally a primary cache | Can cache responses |
| **Main benefit** | Lower latency and origin load | Scalability and availability | Backend abstraction and protection |
| **Example** | Cloudflare, CloudFront | AWS ALB, HAProxy | Nginx, Envoy |

These components can work together:

```mermaid
flowchart LR
    U["Users"] --> CDN["CDN"]
    CDN -->|"Static content"| U
    CDN -->|"Dynamic request"| LB["Load Balancer"]
    LB --> A["Application Instance 1"]
    LB --> B["Application Instance 2"]
```

---

## 15. Real-World Architecture

A video-streaming system can separate public API traffic from media delivery.

```mermaid
flowchart TB
    U["Users"] --> DNS["DNS"]
    DNS --> API["api.example.com"]
    DNS --> CDN["cdn.example.com"]

    API --> LB["API Load Balancer"]
    LB --> APP["Backend Application"]
    APP --> DB["Metadata Database"]
    APP --> AUTH["Authentication Service"]

    CDN --> EDGE["CDN Edge Servers"]
    EDGE -->|"Cache miss"| SHIELD["Origin Shield"]
    SHIELD -->|"Miss"| OBJ["Object Storage"]
```

### Request Flow

1. The user opens the application.
2. The frontend requests video metadata from `api.example.com`.
3. The backend validates the user and retrieves metadata from the database.
4. The frontend receives a CDN playback URL.
5. DNS directs the media request to an appropriate CDN edge.
6. The edge serves the segment on a cache hit.
7. On a miss, the CDN fetches the segment from the origin or shield.
8. The CDN caches eligible segments and delivers them to the user.

This separation keeps large video files out of application servers and avoids sending every media request through backend APIs.

---

## 16. Advantages and Disadvantages

### Advantages

- Lower latency
- Reduced origin load
- Better throughput for large media and downloads
- Improved traffic-spike handling
- DDoS and WAF capabilities
- Global availability

### Disadvantages

- Cache invalidation can be slow or disruptive
- Stale content is possible after origin updates
- Incorrect cache rules can expose or leak private content
- CDN traffic and security features may increase cost
- Provider configuration can be complex
- Cache misses may create temporary latency
- Dependency on an external provider

---

## 17. Popular CDN Providers

| Provider | Common Use |
| :--- | :--- |
| **Amazon CloudFront** | CDN integrated with AWS services |
| **Cloudflare** | CDN, DNS, DDoS protection, WAF, and edge features |
| **Akamai** | Enterprise CDN and edge security |
| **Google Cloud CDN** | CDN integrated with Google Cloud infrastructure |

Provider features and pricing change over time, so implementation decisions should be verified against the provider documentation.

---

## 18. Quick Interview Revision

- **CDN:** Geographically distributed cache and delivery network
- **Origin:** Authoritative source of content
- **Edge:** Server close to users that serves cached content
- **Cache hit:** Response is found and valid in the cache
- **Cache miss:** Response must be fetched from the origin or upstream cache
- **TTL:** Time for which a cached response is considered fresh
- **Cache key:** Identity used to locate a cached response
- **Invalidation:** Removes or marks cached content as unusable
- **Cache busting:** Changes the URL or filename to obtain new content
- **ETag:** Validator used to determine whether cached content changed
- **Origin shield:** Intermediate cache that reduces repeated origin requests
- **Push CDN:** Publisher uploads content in advance
- **Pull CDN:** CDN fetches content when a cache miss occurs
- **Signed URL:** Provides temporary, authenticated access to private CDN content

> [!TIP]
> For system design interviews, explain the CDN as:  
> **geographically distributed caching + intelligent routing + origin fallback + cache invalidation + optional security features**.
