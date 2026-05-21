# 07 — Load Balancing

> Goal: distribute traffic across servers. Choose L4 vs L7, the right algorithm, and the right architecture.

---

## 1. L4 vs L7 load balancers

**L4 (Transport layer)** — operates on TCP/UDP. Doesn't look at HTTP. Forwards packets/connections.
- Pros: fast (no parsing); preserves client IP via PROXY protocol.
- Cons: no HTTP awareness (can't route by URL or header).
- Examples: AWS NLB, HAProxy in TCP mode, GCP TCP Load Balancer, F5.

**L7 (Application layer)** — operates on HTTP. Routes by URL, headers, host.
- Pros: smart routing (path-based, header-based, A/B testing); SSL termination; rate limiting at edge.
- Cons: more CPU; client IP needs `X-Forwarded-For`.
- Examples: AWS ALB, NGINX, HAProxy in HTTP mode, Envoy, Traefik.

Modern microservices typically have:
- L4 LB at the edge (geographic distribution, DDoS).
- L7 LB / **service mesh** (Envoy, Istio) inside the data center for service-to-service.

---

## 2. Load balancing algorithms

| Algorithm | Description | Use |
|---|---|---|
| **Round robin** | Cycle through servers | Simple, default |
| **Weighted RR** | Bigger servers get more | Heterogeneous fleet |
| **Least connections** | Send to server with fewest active connections | Long-lived (websockets) |
| **Least time** | Combine connections + response time | Dynamic adjust |
| **IP hash** | Hash client IP → server | Sticky-ish; bad if NAT pools |
| **Consistent hash** | Hash request → ring of servers | Cache hit rate; minimal disruption on add/remove |
| **Random** | Random server | Surprisingly OK at scale |

For stateless services, simple RR or random is fine. For stateful sessions, sticky/consistent-hash. For caches, **consistent hashing** keeps hit rate when servers come and go.

---

## 3. Sticky sessions

Some apps need same-server affinity (in-memory session). Implementations:
- **Cookie-based**: LB injects a cookie identifying the chosen server.
- **IP-based**: hash client IP. Breaks if many users behind NAT.
- **Application-managed**: state in DB / Redis; servers are stateless.

Modern advice: make services stateless; use Redis for sessions; avoid sticky sessions.

---

## 4. Health checks

LB periodically pings each server (`GET /health`) and removes failing ones. Two layers:
- **Liveness**: is the process alive?
- **Readiness**: is it ready to serve (warm caches, DB connected, etc.)?

For Kubernetes, both are explicit probes. Misconfigured health checks cause cascading failures (one bad deploy → all marked unhealthy → no servers; or one slow downstream → all removed → none left).

---

## 5. Anycast load balancing

The LB IP is announced from multiple locations via BGP. Routers naturally route to the nearest. Used by Cloudflare, Google, AWS Global Accelerator.

Benefits:
- Geographic load distribution at the routing layer.
- DDoS dilution (attack hits the nearest edge, doesn't concentrate).
- Failover at IP level.

---

## 6. Architecture patterns

### 6.1 Internet → server (single region)

```
Internet → Public LB (L4 anycast) → L7 LB (NGINX / Envoy) → App pool
```

### 6.2 Multi-region

```
Internet → DNS routing (latency-based) → regional LB → app pool
                                              │
                                              └─→ failover to other region
```

Cross-region replication of state (DB) is the hard part. Module 16.

### 6.3 Service mesh (microservices internal)

Each service has a sidecar (Envoy). All inter-service traffic goes through sidecars, controlled centrally (Istio / Linkerd / Consul).

Benefits: uniform retries / timeouts / mTLS / tracing without baking into each service. Module 21.

---

## 7. Aspects to know

- [x] L4 vs L7 — when each
- [x] LB algorithms (RR, weighted, least-connections, consistent hash)
- [x] Sticky sessions (and why to avoid)
- [x] Health checks (liveness vs readiness)
- [x] Anycast LB
- [x] Multi-region failover
- [x] Service mesh / sidecar pattern

---

**Next:** [08-networking-websockets-grpc](../08-networking-websockets-grpc/)
