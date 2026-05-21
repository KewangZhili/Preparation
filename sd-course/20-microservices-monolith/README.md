# 20 — Monolith vs Microservices

> Goal: pick the right architecture for your team's size and the problem.

---

## 1. The honest tradeoff

| | Monolith | Microservices |
|---|---|---|
| Deploy unit | One | Many |
| Service boundaries | Code-level | Network |
| Scaling | All together | Per service |
| Tech stack | Usually one | Per service |
| Operational complexity | Low | High (LB, queues, observability, ...) |
| Team coupling | Tight | Loose (each service has owner) |

**Default**: start with a monolith. Split into microservices when team scales (10+ developers) and pain points emerge (deploy bottleneck, scaling per feature).

Premature microservices = distributed monolith with all the costs and none of the benefits.

---

## 2. When microservices win

- **Independent teams**: 5+ teams, each owning their domain.
- **Independent scaling**: feed-generation needs 100 servers; auth needs 2. Microservices lets you scale only what's hot.
- **Independent tech**: ML team wants Python; API team Java; data team Scala.
- **Failure isolation**: one slow service doesn't take down the rest.

---

## 3. When monolith wins

- **Small team** (< 10 developers).
- **Early product** (requirements shifting; refactoring across services is painful).
- **Tight coupling** (most features touch most code).
- **Performance** (in-process calls beat network round-trips).

Famous: Shopify ran a monolith to billions in revenue.

---

## 4. The "modular monolith" middle ground

Single deploy unit; clean module boundaries internally. Each module like a future microservice.

Benefits:
- Deploy simplicity.
- Refactor across boundaries easily.
- Can extract a module to a microservice later when needed.

Use Domain-Driven Design (DDD) bounded contexts to define modules.

---

## 5. Microservice patterns

### 5.1 API Gateway

Single entry point for clients. Routes to internal services. Handles auth, rate limiting, logging at the edge.

Examples: Kong, AWS API Gateway, Netflix Zuul, Apigee, NGINX.

### 5.2 Service Discovery

Services register themselves; others look up. Dynamic — instances come and go.

Tools: Consul, etcd, Kubernetes built-in, Eureka.

### 5.3 Service Mesh

(Module 07.) Sidecar proxies (Envoy) per service handle inter-service traffic — retries, mTLS, tracing, circuit breaking.

Tools: Istio, Linkerd, Consul Connect.

### 5.4 Database per service

Each service owns its DB. Cross-service queries go through APIs / events.

Trade: harder analytics; need ETL to a warehouse.

### 5.5 Backend for Frontend (BFF)

A dedicated API tier per client (web, mobile, partner). Aggregates calls to internal services.

Avoids exposing internal service shape to clients.

---

## 6. Microservice anti-patterns

- **Distributed monolith**: services that must deploy together. The worst of both worlds.
- **Chatty APIs**: a single user request fans out to 50 service calls. Latency adds up.
- **Synchronous chains**: A → B → C → D synchronously. Any failure cascades.
- **Shared DB**: two services reading/writing the same DB. They're coupled at the schema level.

---

## 7. Aspects to know

- [x] Monolith default; microservices when justified
- [x] Modular monolith as middle ground
- [x] DDD bounded contexts
- [x] API Gateway / Service Discovery / Service Mesh
- [x] Database per service
- [x] BFF pattern
- [x] Anti-patterns to recognize

---

**Next:** [21-api-design](../21-api-design/)
