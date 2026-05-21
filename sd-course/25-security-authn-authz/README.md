# 25 — Security: AuthN, AuthZ, JWT, OAuth2, Secrets

> Goal: know the difference between authentication and authorization, and the standard primitives for each.

---

## 1. AuthN vs AuthZ

- **AuthN (Authentication)**: who are you? Verify identity.
- **AuthZ (Authorization)**: what can you do? Decide permissions.

```
Client → AuthN (login) → identity (token / session) → AuthZ check on each request → action
```

---

## 2. Password storage

NEVER store plaintext or simple hash (MD5, SHA-1). Always:
- Use a slow KDF: **bcrypt**, **scrypt**, **Argon2**.
- Per-user salt (built into bcrypt/scrypt/Argon2).
- Tune cost factor so hashing takes ~ 100ms.

```java
// bcrypt example
String hash = BCrypt.hashpw(password, BCrypt.gensalt(12));
boolean ok = BCrypt.checkpw(input, hash);
```

For new systems: Argon2 (most modern). bcrypt fine for legacy.

---

## 3. Sessions vs tokens

### 3.1 Server-side sessions

User logs in → server creates session ID → cookie. Server stores session data (in Redis, DB).

Pros: easy to revoke; session data stays server-side.
Cons: state on server (use Redis); cookie-based (CSRF concerns).

### 3.2 JWT (JSON Web Token)

Client gets a signed token containing claims (user ID, roles, expiry). Server validates signature; doesn't need to look up.

```
header.payload.signature
{"alg":"HS256"}.{"sub":"42","exp":1700000000,"role":"admin"}.<HMAC>
```

Pros: stateless; works across services without shared session store.
Cons: hard to revoke before expiry. Use short expirations (~15 min) + refresh tokens.

JWTs use either:
- **HS256**: shared secret. Simpler; only for trusted services.
- **RS256**: public/private key pair. Can be verified by anyone with the public key (good for cross-service).

---

## 4. OAuth 2.0 — for third-party access

When app A wants to access user's data on service B:
1. A redirects user to B's authorization server.
2. User logs in to B; consents to A's request.
3. B redirects back to A with authorization code.
4. A exchanges code for access token (server-to-server).
5. A uses access token to call B's API.

Grant types:
- **Authorization Code** (web apps with backend) — most common.
- **Authorization Code + PKCE** (mobile, SPA) — secure even without secret.
- **Client Credentials** (service-to-service).
- **Refresh Token** — get a new access token without re-login.

OpenID Connect (OIDC) sits on top of OAuth2 to add identity (the "who is logged in" use case).

---

## 5. Authorization models

### 5.1 RBAC (Role-Based)

Users have roles; roles have permissions.

```
Alice → role=admin → permissions=[read_all, write_all, delete_all]
Bob   → role=viewer → permissions=[read]
```

Simple; coarse-grained.

### 5.2 ABAC (Attribute-Based)

Permissions are functions of attributes (user, resource, env).

```
allow if user.department == resource.department AND time < 8pm
```

More flexible; more complex.

### 5.3 ReBAC (Relationship-Based) — Google Zanzibar

Permissions defined as relationships in a graph.

```
user:alice -> owner -> document:123
user:bob -> editor -> document:123
```

Used by Google internally. Open source: SpiceDB, OpenFGA.

---

## 6. Common attacks and defenses

| Attack | Defense |
|---|---|
| **SQL injection** | Parameterized queries; ORM |
| **XSS** | Output encoding; Content Security Policy; HttpOnly cookies |
| **CSRF** | SameSite cookies; CSRF tokens |
| **Replay** | Nonces / timestamps in JWT; short expiries |
| **MITM** | HTTPS everywhere; HSTS |
| **Brute force** | Rate limiting on login; account lockout |
| **Session fixation** | Regenerate session ID on login |
| **Open redirect** | Whitelist redirect URLs |

---

## 7. Secrets management

Never:
- Commit secrets to git.
- Log them.
- Hardcode in source.

Use:
- **AWS Secrets Manager / Parameter Store**, **GCP Secret Manager**, **Azure Key Vault**.
- **HashiCorp Vault** — multi-cloud.
- Kubernetes Secrets (encrypted at rest).
- Environment variables in CI/CD (with care).

Rotate keys regularly. Use short-lived credentials when possible (AWS IAM roles, GCP workload identity).

---

## 8. mTLS for service-to-service

Each service has a cert; both sides verify in TLS handshake. Service mesh (Istio, Linkerd) handles certificate provisioning + rotation automatically.

Used at scale internally; the gold standard for zero-trust networking.

---

## 9. Aspects to know

- [x] AuthN vs AuthZ
- [x] Password hashing (bcrypt / Argon2)
- [x] Sessions vs JWT
- [x] OAuth2 grant types and flow
- [x] OIDC for identity
- [x] RBAC / ABAC / ReBAC models
- [x] Common attacks and defenses
- [x] Secrets management
- [x] mTLS

---

**Next:** [26-rate-limiting-throttling](../26-rate-limiting-throttling/)
