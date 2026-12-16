# Authentication & Authorization

> A practical system-design guide to verifying identities, protecting APIs, and deciding what each user or service may do.

Authentication is more than a login form. In a distributed system, it includes credential verification, session or token management, authorization, security controls, and the trade-offs involved in scaling those responsibilities.

## At a glance

| Question | Concept | Example |
| :--- | :--- | :--- |
| Who is making this request? | **Authentication** | Verify a password, passkey, or service identity |
| What may they do? | **Authorization** | Allow a doctor to view an assigned patient's record |
| How is identity carried between requests? | **Session or token** | Secure cookie or bearer access token |
| How is access granted to another application? | **Delegation** | OAuth 2.0 authorization |

### Contents

1. [Authentication vs. authorization](#1-authentication-vs-authorization)
2. [A typical login architecture](#2-a-typical-login-architecture)
3. [Authentication methods](#3-authentication-methods)
4. [Sessions vs. tokens](#4-sessions-vs-tokens)
5. [JWT essentials](#5-jwt-essentials)
6. [Access tokens and refresh tokens](#6-access-tokens-and-refresh-tokens)
7. [Authorization models](#7-authorization-models)
8. [OAuth 2.0 and OpenID Connect](#8-oauth-20-and-openid-connect)
9. [Security fundamentals](#9-security-fundamentals)
10. [Designing authentication for a large system](#10-designing-authentication-for-a-large-system)
11. [Common interview questions](#11-common-interview-questions)
12. [Further reading](#12-further-reading)

---

## 1. Authentication vs. authorization

**Authentication (AuthN)** verifies an identity: **“Who are you?”**

**Authorization (AuthZ)** decides whether that identity can perform an action: **“What are you allowed to do?”**

For example, a doctor and a receptionist may both sign in successfully. The doctor may update a patient's medical record, while the receptionist may manage appointments but cannot read clinical notes.

| | Authentication | Authorization |
| :--- | :--- | :--- |
| Purpose | Establish identity | Decide whether an action is permitted |
| Happens | Before protected access | After identity is established |
| Common inputs | Password, passkey, MFA, service credential | Roles, permissions, ownership, context |
| Typical failure | `401 Unauthorized` | `403 Forbidden` |

```mermaid
flowchart LR
    R["Request"] --> I{"Valid identity?"}
    I -- "No" --> E401["401: authenticate first"]
    I -- "Yes" --> P{"Allowed to perform action?"}
    P -- "No" --> E403["403: access denied"]
    P -- "Yes" --> OK["Serve the request"]
```

> **Remember:** A signed-in user is not automatically allowed to access every resource. Authentication and authorization are separate checks.

## 2. A typical login architecture

The authentication service verifies credentials and establishes a session or issues tokens. Protected services then validate the presented identity and enforce authorization for the requested resource.

```mermaid
sequenceDiagram
    autonumber
    participant C as Client
    participant G as API Gateway
    participant A as Auth Service
    participant U as User Database
    participant S as Protected Service

    C->>G: POST /auth/login (credentials)
    G->>A: Forward login request
    A->>U: Find account and password hash
    U-->>A: Account record
    A->>A: Verify password and account policy
    A-->>C: Session cookie or access + refresh tokens
    C->>G: Request + authenticated credential
    G->>G: Validate credential (where appropriate)
    G->>S: Forward identity context
    S->>S: Authorize action on requested resource
    S-->>C: Response or access denied
```

### Responsibilities by component

| Component | Responsibility |
| :--- | :--- |
| Client | Collect credentials and store/use the resulting session securely |
| API gateway | Apply edge controls and route requests; it is not the only authorization boundary |
| Authentication service | Register accounts, verify credentials, issue and renew sessions/tokens |
| User/identity store | Store account data and password hashes |
| Protected service | Enforce resource-specific permissions, such as ownership or assignment |
| Shared session/security store | Optionally hold sessions, refresh-token state, revocations, or rate-limit counters |

### Login request example

```http
POST /api/auth/login
Content-Type: application/json

{
  "email": "learner@example.com",
  "password": "<provided-by-user>"
}
```

The service should look up the account, verify the supplied password against its stored password hash, and apply account policies such as lockout or MFA requirements. It must **never** store a plain-text password.

Common password hashing choices include **Argon2id**, **bcrypt**, and **PBKDF2**, configured with a unique salt and a cost appropriate for the application. These are password-hashing functions, not general-purpose fast hashes such as SHA-256.

## 3. Authentication methods

### Passwords

The user proves knowledge of a secret. The server verifies the password using a password-hashing function. Passwords are simple to deploy but vulnerable to reuse, phishing, and guessing, so combine them with throttling and stronger factors where appropriate.

### Multi-factor authentication (MFA)

MFA combines factors from distinct categories:

| Factor | Examples |
| :--- | :--- |
| Something you know | Password or PIN |
| Something you have | Security key or authenticator device |
| Something you are | Fingerprint or face recognition |

A password plus an authenticator or security key is stronger than a password alone. A one-time code sent by email or SMS can be useful for verification, but it does not provide the same assurance as phishing-resistant methods such as passkeys or security keys.

### Passkeys and biometrics

Passkeys use public-key cryptography and are commonly unlocked locally with a device PIN or biometric. The biometric itself is generally checked by the device; it is not sent to the application server as the login credential.

### One-time codes

OTP codes may be generated by an authenticator app or delivered through a channel such as SMS or email. They should expire, be single-use, have bounded verification attempts, and be protected by rate limits.

### Federated sign-in

“Sign in with Google” or a company identity provider delegates identity verification to an external provider. Applications commonly use **OpenID Connect (OIDC)** for sign-in; OAuth 2.0 alone is an authorization framework, not an identity protocol.

## 4. Sessions vs. tokens

Both approaches let a client prove that it previously authenticated. Neither is automatically more secure or more scalable in every architecture.

### Server-side session

1. The server verifies credentials and creates a session record.
2. The client receives an unpredictable session ID, commonly in a cookie.
3. The client sends that cookie on later requests.
4. The server looks up the session and its associated identity.

```text
Browser ── session cookie ──> Application ── session lookup ──> Shared session store
```

**Advantages**
- Sessions can be revoked centrally and promptly.
- The browser can use `HttpOnly` cookies, keeping the session ID out of JavaScript.
- The server controls session lifetime and state.

**Trade-offs**
- Multiple application instances need a shared session store or a session-replication strategy.
- The store adds an operational dependency and lookup cost.
- Capacity and availability of the session store matter.

### Token-based access

After login, a server issues a credential that the client presents on later requests. A bearer access token is commonly sent as:

```http
Authorization: Bearer <access-token>
```

**Advantages**
- Services can validate signed tokens locally when they trust the issuer and signing keys.
- This can reduce per-request calls to a central authentication service.
- The approach works across different client types and service boundaries.

**Trade-offs**
- A stolen bearer token can be used until it expires or is otherwise rejected.
- Immediate revocation is more complex for self-contained tokens.
- Secure storage, expiration, refresh, key rotation, and claim validation still require careful design.

### Comparison

| Concern | Server-side session | Self-contained access token |
| :--- | :--- | :--- |
| Authentication state | Held by server/store | Carried in token claims |
| Validation | Session lookup | Signature and claim validation |
| Revocation | Usually straightforward | Often needs short expiry or additional state |
| Horizontal scale | Shared session infrastructure | Shared verification keys/configuration |
| Good fit | Browser applications and centrally managed sessions | APIs and distributed service validation |

> **Interview point:** “Stateless” token validation does not mean the whole system has no state. Refresh-token rotation, logout, account disablement, and permission changes may still require server-side state.

## 5. JWT essentials

A **JSON Web Token (JWT)** is a compact format for carrying claims. A signed JWT (JWS) commonly has three Base64URL-encoded parts:

```text
header.payload.signature
```

```mermaid
flowchart LR
    H["Header<br/>type + signing algorithm"] --> T["Signed JWT"]
    P["Payload<br/>claims"] --> T
    K["Signing key"] --> S["Signature"]
    H --> S
    P --> S
    S --> T
```

Example claims:

```json
{
  "iss": "https://identity.example.com",
  "sub": "user-123",
  "aud": "orders-api",
  "exp": 1797430900,
  "iat": 1797430000,
  "jti": "unique-token-id"
}
```

| Claim | Meaning |
| :--- | :--- |
| `iss` | Issuer that created the token |
| `sub` | Subject, commonly a user or service identifier |
| `aud` | Intended recipient |
| `exp` | Expiration time |
| `iat` | Issued-at time |
| `nbf` | Token must not be accepted before this time |
| `jti` | Unique token identifier, useful for tracking or revocation designs |

### Important JWT facts

- A signed JWT is **not encrypted**. Its payload can be decoded by anyone who has the token.
- The signature helps detect tampering; it does not make the claims confidential.
- Validate the signature, allowed algorithm, issuer, audience, expiry, and any application-required claims.
- Do not put passwords, signing secrets, or sensitive personal data in a normal signed JWT.
- Keep claims small and avoid putting permissions in a long-lived token if they must change immediately.

### HS256 vs. RS256

| | HS256 | RS256 |
| :--- | :--- | :--- |
| Key type | Symmetric shared secret | Asymmetric private/public key pair |
| Signing | Shared secret | Private key |
| Verification | Same shared secret | Public key |
| Typical consideration | Simple for a tightly controlled system | Public verification keys can be distributed to many services |

With asymmetric signing, protect the private signing key and publish or distribute only the verification keys. Key identifiers and planned key rotation help verifiers handle multiple valid keys safely.

## 6. Access tokens and refresh tokens

An **access token** is presented to protected APIs. It is usually short-lived and scoped to the intended audience and permissions.

A **refresh token** is used with the identity service to obtain a new access token. It is longer-lived and should be treated as a high-value secret.

```mermaid
sequenceDiagram
    autonumber
    participant C as Client
    participant A as Auth Service
    participant API as Resource API

    C->>A: Sign in
    A-->>C: Short-lived access token + refresh token
    C->>API: Request with access token
    API-->>C: Protected response
    Note over C,API: Access token expires
    C->>A: Refresh request
    A->>A: Validate refresh token and rotation state
    A-->>C: New access token + rotated refresh token
```

### Safer token lifecycle

1. Issue a short-lived access token after successful authentication.
2. Store refresh-token state server-side; store a **hash** of the refresh token rather than its raw value.
3. Rotate refresh tokens when they are used, invalidating the previous token.
4. Detect reuse of an already-rotated token and revoke the related token family or session.
5. Revoke sessions on logout, account disablement, or a security event where required.

### Client storage considerations

- For browser applications, prefer a design that limits JavaScript access to long-lived credentials, such as a backend-for-frontend (BFF) or appropriately configured `HttpOnly`, `Secure` cookies.
- Cookie-based authentication needs CSRF protections, including a suitable `SameSite` policy and, where needed, a CSRF token or origin checks.
- Avoid placing long-lived secrets in `localStorage` when they can be accessed by injected JavaScript.
- Native apps should use platform-provided secure storage.

## 7. Authorization models

Authorization can be enforced in a service, a policy engine, or both. The check should consider the actor, action, resource, and relevant context.

### RBAC — Role-Based Access Control

Permissions are grouped into roles, and users receive roles.

```text
User → Role → Permissions
Doctor → CLINICIAN → VIEW_ASSIGNED_RECORD, UPDATE_ASSIGNED_RECORD
```

RBAC is easy to understand and works well when job functions map cleanly to permissions. Too many narrowly defined roles can become difficult to manage.

### ABAC — Attribute-Based Access Control

Policies evaluate attributes of the user, resource, action, and environment.

Example: allow a clinician to read a record only if the clinician is assigned to the patient and belongs to the patient's care organization.

### ACL — Access Control List

An ACL attaches a list of users or groups and their allowed actions to a resource. It is common in document sharing and object-level permissions.

### Policy-based authorization

Policies express conditional rules, often combining roles and attributes. A policy decision point evaluates a request, while the service enforcing the decision remains responsible for protecting its resource.

| Model | Primary idea | Example |
| :--- | :--- | :--- |
| RBAC | Role grants permissions | `ADMIN` can manage users |
| ABAC | Attributes and context | User and record belong to same clinic |
| ACL | Permissions attached to a resource | Specific users can edit a document |
| Policy-based | Rules evaluated for each request | Allow read only during an active assignment |

Many systems combine models: roles provide baseline capabilities, while ownership, tenant, or assignment rules determine access to a specific record.

### Authorization in microservices

The gateway can validate a token and apply broad route-level rules. The service that owns the data must still check fine-grained rules, such as whether the current user owns the order being requested.

```mermaid
flowchart LR
    C["Client + credential"] --> G["Gateway<br/>Identity and coarse checks"]
    G --> S["Order Service"]
    S --> A{"May this user view<br/>this specific order?"}
    A -- "Yes" --> D[("Order data")]
    A -- "No" --> X["403 Forbidden"]
```

This is **defense in depth**: internal network location or gateway validation alone should not be treated as proof that an action is authorized.

## 8. OAuth 2.0 and OpenID Connect

**OAuth 2.0** is an authorization framework for delegated access. It lets a client obtain limited access to a resource without collecting the resource owner's password.

**OpenID Connect (OIDC)** builds an identity layer on OAuth 2.0. It defines an **ID Token** and standard identity claims so a client can verify who signed in.

| | OAuth 2.0 | OpenID Connect |
| :--- | :--- | :--- |
| Main purpose | Delegated authorization | User authentication / sign-in |
| Common token | Access token | ID token, plus OAuth tokens as needed |
| Example question | “Can this app read my calendar?” | “Which user signed in?” |

### Common flows

- **Authorization Code with PKCE:** Common for browser and mobile applications that sign a user in through an identity provider.
- **Client Credentials:** Machine-to-machine access where a service acts as itself rather than on behalf of a user.
- **Device Authorization:** Sign-in for devices with limited input, such as a TV.

Use the flow appropriate to the client and current OAuth security guidance. Do not use the legacy Resource Owner Password Credentials grant for new systems.

## 9. Security fundamentals

| Control | Why it matters |
| :--- | :--- |
| TLS everywhere | Protect credentials and tokens in transit |
| Argon2id, bcrypt, or PBKDF2 | Make offline password guessing more costly |
| Rate limits and progressive delays | Reduce password guessing and OTP abuse |
| MFA or passkeys | Reduce reliance on passwords alone |
| Short-lived access tokens | Limit the window of exposure if a token is stolen |
| Refresh-token rotation | Detect reuse and limit persistent token theft |
| Secure cookies and CSRF controls | Protect browser-based sessions |
| Least privilege | Limit what a compromised identity can do |
| Audit events | Support detection and investigation without logging secrets |
| Account recovery safeguards | Prevent recovery flows from bypassing authentication controls |

### Common threats and mitigations

- **Brute force / credential stuffing:** Apply account- and network-aware throttling, monitor suspicious patterns, and support MFA. Avoid permanent lockouts that attackers can abuse to deny service.
- **Token theft:** Use TLS, safe storage, short lifetimes, refresh rotation, and revocation where the risk requires it.
- **CSRF:** Protect cookie-authenticated state-changing requests with appropriate SameSite settings and CSRF/origin defenses.
- **XSS:** Use context-aware output encoding, a strong Content Security Policy, and safe DOM APIs. Preventing script injection also protects browser-accessible tokens.
- **Privilege escalation:** Validate resource ownership and tenant boundaries in the service that owns the resource; never trust client-supplied role claims without validation.

Never log passwords, raw access or refresh tokens, private keys, or sensitive request bodies. Log identifiers and security events in a way that supports investigation without exposing credentials.

## 10. Designing authentication for a large system

Consider a product with millions of registered users and multiple API services.

### Requirements

**Functional**
- Register, sign in, sign out, and recover an account.
- Support MFA and account status changes.
- Issue, renew, and revoke sessions or tokens.
- Enforce roles and resource-level permissions.
- Record security-relevant audit events.

**Non-functional**
- High availability and predictable login latency.
- Protection against credential abuse and token theft.
- Horizontal scaling without making every API request depend on one central service.
- Correct, timely handling of sensitive changes such as account disablement.

### High-level architecture

```mermaid
flowchart TD
    C["Web / Mobile / Service Clients"] --> EDGE["DNS / WAF / Load Balancer"]
    EDGE --> GW["API Gateway"]
    GW --> AUTH["Stateless Auth Service Instances"]
    AUTH --> UDB[("User and Credential Store")]
    AUTH --> SDB[("Session / Refresh Token Store")]
    AUTH --> KEYS["Signing Key Management"]
    GW --> API["Resource Services"]
    API --> KEYS
    API --> AUTHZ["Authorization Policy / Service Rules"]
    AUTH --> Q["Event Queue"]
    Q --> AUDIT["Audit and Notification Consumers"]
```

The diagram is one possible design, not a required component checklist. For example, a small system may combine services; a high-security system may use a managed identity provider.

### Design notes

1. **Scale authentication horizontally.** Keep service instances replaceable; persist sessions, refresh-token families, and other shared state in a suitable store.
2. **Do not call the auth service on every API request by default.** Services can validate short-lived signed access tokens locally, while the system uses explicit strategies for revocation and sensitive permission changes.
3. **Keep security-critical decisions synchronous.** Login verification, token validation, and authorization must complete before granting access. Use asynchronous events for audit processing, alerts, and analytics—not as a substitute for an access check.
4. **Protect the credential store.** Use unique password salts, appropriate password-hashing cost, access controls, backups, and monitoring.
5. **Use rate limits carefully.** Apply them at appropriate dimensions (for example, account and network) and avoid exposing whether an account exists.
6. **Plan key rotation and failure behavior.** Verifiers need a safe way to obtain current public keys, and the design should define what happens when the key or session store is unavailable.
7. **Separate authentication from authorization.** Token validation establishes a trusted identity; resource services still evaluate the current request against the resource.

### Example data model

| Table | Example fields |
| :--- | :--- |
| `users` | `id`, `email`, `password_hash`, `status`, `created_at` |
| `roles` | `id`, `name` |
| `permissions` | `id`, `permission_name` |
| `user_roles` | `user_id`, `role_id` |
| `role_permissions` | `role_id`, `permission_id` |
| `refresh_tokens` | `id`, `user_id`, `token_hash`, `family_id`, `expires_at`, `revoked_at` |

Index unique identity fields such as normalized email, and choose constraints and partitioning based on measured access patterns rather than scale estimates alone.

### The revocation trade-off

Suppose a user loses an administrator role while holding a token with an `ADMIN` claim. If services trust that claim until token expiry, the old permission may remain effective.

Possible strategies include:
- Keep access tokens short-lived.
- Check current permissions for high-risk actions.
- Include a user/session version and compare it with current state.
- Maintain revocation state for sessions or tokens that need immediate invalidation.
- Publish permission-change events to invalidate caches promptly.

Each strategy trades request latency and infrastructure dependencies against how quickly changes take effect. Make the required revocation window explicit.

## 11. Common interview questions

**Can a user be authenticated but not authorized?**

Yes. The identity can be valid while the requested action is disallowed; return `403` for an authenticated request that lacks permission.

**Is JWT encrypted?**

Not by default. A signed JWT can be decoded; signing provides integrity, not confidentiality.

**Why use JWTs in microservices?**

Services can validate signed claims locally, reducing the need for a central lookup on every request. This shifts complexity to expiration, key rotation, and revocation.

**Are JWTs always better than sessions?**

No. Sessions simplify centralized revocation. Tokens can simplify distributed verification. Choose based on client type, security needs, and operational requirements.

**Why have both access and refresh tokens?**

Short-lived access tokens limit exposure; refresh tokens allow a session to continue without asking the user to repeatedly enter credentials. Refresh tokens require stricter storage and rotation.

**Does the API gateway replace authorization in a service?**

No. The service that owns a resource should enforce fine-grained checks such as ownership, tenant, or assignment.

**What is the difference between OAuth 2.0 and OIDC?**

OAuth 2.0 is for delegated authorization. OIDC adds a standard identity layer for sign-in.

### Status code reminder

| Status | Meaning in this context |
| :--- | :--- |
| `401 Unauthorized` | Missing, invalid, or expired authentication credentials |
| `403 Forbidden` | Identity is known, but the action is not permitted |
| `429 Too Many Requests` | A request limit has been exceeded |

## 12. Further reading

- [OWASP Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html)
- [OWASP Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html)
- [JSON Web Token (RFC 7519)](https://www.rfc-editor.org/rfc/rfc7519)
- [OAuth 2.0 Security Best Current Practice (RFC 9700)](https://www.rfc-editor.org/rfc/rfc9700)

---

⬅️ [Back to the HLD roadmap](../README.md) · 📄 [API Gateway](./api-gateway.md) · 📄 [Networking](./networking.md) · 📄 [WebSockets](./websocket.md)
