# 21 — API Design: REST, GraphQL, gRPC

> Goal: design APIs clients want to use. Versioning, pagination, idempotency, error shape.

---

## 1. REST

Resources represented as URLs; HTTP verbs as actions.

```
GET    /users               # list
GET    /users/:id           # one
POST   /users               # create
PUT    /users/:id           # replace
PATCH  /users/:id           # partial update
DELETE /users/:id           # delete
```

Conventions:
- Plural resource names.
- Nest sub-resources: `/users/:id/orders`.
- Filter / sort / paginate via query params: `/users?city=NYC&sort=-createdAt&limit=20&cursor=abc`.
- Use proper status codes.
- Consistent error shape:
```json
{ "error": { "code": "USER_NOT_FOUND", "message": "User 42 not found" } }
```

---

## 2. Pagination

### 2.1 Offset-based
`/users?limit=20&offset=100`

Pros: easy.
Cons: slow at high offsets; results shift if data changes.

### 2.2 Cursor-based (preferred)
`/users?limit=20&cursor=eyJpZCI6MTAwfQ==`

Cursor encodes the position (e.g., last ID). Stable, fast, works on huge data.

Return:
```json
{ "data": [...], "next_cursor": "...", "has_more": true }
```

---

## 3. Versioning

Three strategies:

### 3.1 URL path
`/v1/users`, `/v2/users`. Most explicit; some find ugly.

### 3.2 Header
`Accept: application/vnd.example.v2+json`. Cleaner URLs but less discoverable.

### 3.3 Query parameter
`/users?api_version=2`. Rare.

URL path is most common. Use for major (incompatible) changes only. Backward-compatible additions don't need new versions.

---

## 4. Idempotency

(Module 18.) Provide an `Idempotency-Key` header for non-idempotent endpoints (POST, PATCH). Server stores result by key; replays return cached.

```
POST /payments
Idempotency-Key: charge-abc123
{ "amount": 100, ... }
```

---

## 5. HATEOAS — links in responses

```json
{ "id": 42, "name": "Alice",
  "_links": { "orders": "/users/42/orders", "self": "/users/42" } }
```

Self-discoverable APIs. Underused; nice to have.

---

## 6. Authentication

- **API key** in header — simple; for server-to-server.
- **Bearer JWT** — modern; carries claims; expires.
- **OAuth 2.0** — for third-party access.

(Module 25 deeper.)

---

## 7. Error response shape

Consistent, machine-readable. RFC 7807 Problem Details:
```json
{
  "type": "https://example.com/errors/insufficient-funds",
  "title": "Insufficient funds",
  "status": 402,
  "detail": "Account 42 has balance $5; requested $100",
  "instance": "/payments/abc"
}
```

Or simpler:
```json
{ "error": { "code": "INSUFFICIENT_FUNDS", "message": "...", "details": { ... } } }
```

Pick one shape. Stick with it.

---

## 8. GraphQL

Client specifies what fields it wants in one query.

```graphql
query {
  user(id: 42) {
    name
    email
    orders(limit: 10) {
      id
      total
      items { product { name } }
    }
  }
}
```

Pros:
- No over-fetching.
- One request fetches nested data.
- Strongly typed schema.

Cons:
- Server complexity (resolvers, N+1 with DataLoader).
- Caching harder (every query different).
- Complex queries can DoS the server (depth/cost limiting needed).

Used for client-facing APIs in apps with rich data hierarchies (GitHub, Shopify Storefront).

---

## 9. gRPC

(Module 08.) Protocol Buffers + HTTP/2. Service-to-service.

Use when:
- Internal microservice communication.
- High volume, low latency.
- Type-safe with codegen across languages.

Don't use directly for browsers (need grpc-web).

---

## 10. Choosing

| Use | Pick |
|---|---|
| Browser-facing CRUD | REST + JSON |
| Browser-facing rich queries | GraphQL |
| Service-to-service internal | gRPC |
| Public API (developers integrate) | REST + JSON (GraphQL secondary) |
| Real-time | WebSocket / SSE |

---

## 11. API gotchas

- **Don't break clients**. Add new fields; don't remove or rename.
- **Tolerate extra fields** on input.
- **Document with OpenAPI / GraphQL schema**.
- **Rate limit** at the gateway.
- **Log + monitor** every endpoint's latency / error rate.
- **Use UUIDs**, not auto-incrementing IDs (avoid leaking record count).
- **Don't return secrets**. Sanitize responses.

---

## 12. Aspects to know

- [x] REST conventions
- [x] Pagination (offset vs cursor)
- [x] Versioning strategies
- [x] Idempotency keys
- [x] Auth (API key / JWT / OAuth2)
- [x] Error shape
- [x] GraphQL: pros, cons, when
- [x] gRPC: pros, cons, when
- [x] Common gotchas

---

**Next:** [22-event-driven](../22-event-driven/)
