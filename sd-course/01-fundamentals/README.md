# 01 — Fundamentals

> Goal: the vocabulary every system design conversation reuses.

---

## 1. Vertical vs horizontal scaling

- **Vertical (scale up)** — bigger machine. More cores, more RAM. Limited; eventually you can't buy a bigger box.
- **Horizontal (scale out)** — more machines. Stateless servers behind a load balancer scale almost linearly. The default for modern web services.

Most modern services are designed for horizontal scaling from day 1. The trick is *making them stateless*.

---

## 2. Stateless vs stateful

- **Stateless service**: any request can be handled by any server. State is held externally (DB, cache, queue). Easy to scale; just add more servers behind LB.
- **Stateful service**: a particular request must go to a specific server (e.g. session affinity, in-memory cache, persistent connection). Harder to scale; needs sharding or replication.

Goal: keep your app servers stateless. Move state to dedicated tier (DB, Redis, S3).

---

## 3. The standard tier diagram

```
Client → DNS → CDN (static) →
   Load Balancer →
      App Server pool (stateless) →
         Cache (Redis) ↔ DB (Postgres / DynamoDB) ↔ Queue (Kafka)
```

Read this top-to-bottom. Every box is independently scalable.

---

## 4. Read-heavy vs write-heavy

- **Read-heavy** (typical: social feeds, news, e-commerce browsing): cache aggressively, replicate the DB, use CDNs. The DB master is barely used.
- **Write-heavy** (analytics, IoT, message ingest): shard the DB, use append-only logs (Kafka), batch writes. Caches help less.

The ratio determines architecture. Always estimate it during requirement clarification.

---

## 5. Latency vs throughput

- **Latency**: time from request to response. Measured at percentiles (p50, p95, p99).
- **Throughput**: requests per second the system can handle.

These are *not* the same. A system can have low latency at low load but degrade past a saturation point. Always measure both.

`Little's Law`: `concurrency = throughput × average latency`. If you serve 1000 QPS with 50ms latency, ~50 in-flight requests. Know this number for capacity planning.

---

## 6. The CAP theorem (preview)

Module 02 goes deep. One-line: in a *distributed* system, when a network partition happens, you must choose between **Consistency** (all replicas agree, possibly stop serving) and **Availability** (keep serving even with stale data).

Most modern systems pick AP for serving traffic; some critical sub-systems pick CP.

---

## 7. The 8 fallacies of distributed computing

(L. Peter Deutsch / James Gosling, classic.) Programmers wrongly assume:

1. The network is reliable.
2. Latency is zero.
3. Bandwidth is infinite.
4. The network is secure.
5. Topology doesn't change.
6. There is one administrator.
7. Transport cost is zero.
8. The network is homogeneous.

Every assumption fails at scale. Architecture must handle each.

---

## 8. Common failure modes

- **Server crashes** — replace with another instance (immutable infra).
- **Network partition** — disconnects between regions / racks.
- **Slow downstream** — one slow service can cascade (use circuit breakers, module 27).
- **Disk failure** — RAID at storage level, replication at app level.
- **Bad deploy** — canary, blue-green, fast rollback (module 28).
- **Thundering herd** — cache expires, all clients hit DB simultaneously. Mitigate with jitter, lazy regeneration.
- **Hot key / hot shard** — one key gets disproportionate traffic. Replicate the hot key or apply request coalescing.

---

## 9. Aspects to know

- [x] Vertical vs horizontal scaling
- [x] Stateless vs stateful
- [x] The standard tier diagram
- [x] Read-heavy vs write-heavy classification
- [x] Latency vs throughput; Little's Law
- [x] CAP / PACELC overview
- [x] The 8 fallacies
- [x] Common failure modes (and your mitigation for each)

---

**Next:** [02-latency-throughput-cap-pacelc](../02-latency-throughput-cap-pacelc/)
