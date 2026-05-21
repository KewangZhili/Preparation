# 02 — Latency, Throughput, CAP, PACELC

> Goal: the formal model of distributed-system tradeoffs. Memorize the numbers and the theorem.

---

## 1. Latency targets — typical numbers

| Operation | Latency |
|---|---|
| L1 cache reference | ~ 0.5 ns |
| L2 cache reference | ~ 7 ns |
| Main memory reference | ~ 100 ns |
| Read 1 MB from RAM | ~ 250 µs |
| Read 1 MB from SSD | ~ 1 ms |
| Read 1 MB from disk | ~ 20 ms |
| Send packet, same DC | ~ 0.5 ms |
| Send packet, US east → west | ~ 70 ms RTT |
| Send packet, US ↔ Europe | ~ 100–150 ms RTT |
| Send packet, US ↔ Asia | ~ 200 ms RTT |
| TCP connection setup (3-way handshake) | ~ 1 RTT |
| TLS handshake | ~ 1–2 additional RTT |
| DB query (in-memory cache hit) | < 1 ms |
| DB query (disk hit) | 5–20 ms |
| DB query (network + complex query) | 50–500 ms |

These are approximations. Memorize the orders of magnitude.

---

## 2. Throughput

`requests/sec` for a service, or `MB/sec` for a network link.

Typical numbers:
- Single Redis instance: 100k–1M ops/sec.
- Single Postgres instance: 5k–50k QPS depending on query complexity.
- Single Kafka broker: 1M+ msg/sec.
- Modern NIC: 10–100 Gbps.

For capacity planning: estimate peak load = average × peak factor (usually 2–10×).

---

## 3. Latency percentiles

p50 = median; p95 = 95% of requests faster; p99 = 99%.

p99 matters: at scale, the *user* experiences the slow 1% (because they make many requests). Optimize p99, not just average.

```
average = sum / count
p99    = sort responses; take 99th percentile
```

A service with avg=100ms but p99=10s has *many* users with terrible experiences.

---

## 4. The CAP theorem

In a distributed system with multiple replicas and a possible **network partition**:
- **C** (Consistency): every read sees the latest write.
- **A** (Availability): every request gets a (non-error) response.
- **P** (Partition tolerance): the system continues despite network partitions.

CAP says: when a partition happens, you must choose **C or A**, not both.

In practice, networks *do* partition. So the choice is "what do I do when partitioned?":
- **CP system**: refuse some reads/writes during partition (e.g., classic SQL DBs with synchronous replication).
- **AP system**: serve possibly-stale data during partition (e.g., Cassandra, DynamoDB, eventually consistent).

CAP is often misquoted. The honest version: "during a partition, pick one; in steady state, you can have both".

---

## 5. PACELC — the better framing

Daniel Abadi's refinement: even *without* a partition, there's a tradeoff:
- **PA** vs **PC** during partition.
- **EL** (latency) vs **EC** (consistency) in normal operation.

So a system is one of:
- **PA/EL** — favor availability and latency. Cassandra, DynamoDB, Riak.
- **PA/EC** — available during partitions, but consistent in normal ops. (Rare.)
- **PC/EL** — strict during partition, but loose in normal ops.
- **PC/EC** — strict everywhere. Spanner, traditional 2PC SQL.

PACELC captures real tradeoffs better than CAP. Memorize.

---

## 6. Consistency levels

Not just "consistent or eventually consistent". A spectrum:

| Level | Guarantee |
|---|---|
| **Linearizability (strict / strong)** | Reads see the latest committed write. Equivalent to a single-machine DB. |
| **Sequential consistency** | All processes see operations in some single order, agreeing on it. Weaker than linearizable. |
| **Causal consistency** | Operations causally related are seen in order. |
| **Read-your-writes** | After you write, your subsequent reads see your write (others may not yet). |
| **Monotonic reads** | Successive reads don't go back in time. |
| **Eventual consistency** | If no new writes, eventually all replicas converge. |

You design *for* a consistency level. "Strong" is expensive; "eventual" is cheap. Pick what the user can tolerate per operation.

---

## 7. Aspects to know

- [x] Latency table (memorize orders of magnitude)
- [x] Throughput estimates per component
- [x] p50/p95/p99 — and why p99 matters
- [x] CAP theorem (and its honest framing)
- [x] PACELC — the better model
- [x] Consistency levels (linearizable → eventual)
- [x] Read-your-writes / monotonic reads as middle grounds

---

**Next:** [03-back-of-envelope](../03-back-of-envelope/)
