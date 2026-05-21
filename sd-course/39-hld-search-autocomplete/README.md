# 39 — HLD: Search Autocomplete

## 1. Requirements

**Functional:**
- User types prefix → return top N suggestions.
- < 100ms response.
- Personalized + popular suggestions.
- Updated daily / hourly with new trending queries.

**Non-functional:**
- 1B+ queries/day.
- Sub-100ms p99.

---

## 2. Estimates

- DAU 500M; queries/day = 5/user × 500M = 2.5B → ~ 30k QPS avg, ~ 100k peak.
- Storage: ~ 10M unique queries × ~ 50 bytes = ~ 500 MB. Tiny.

---

## 3. Data model

A **trie** of queries with frequency:
```
root
├── 'a'
│   ├── 'p' → "apple" (count=1000)
│   └── 'c' → "act" (count=500)
└── 'b'
    └── 'a' → "banana" (count=2000)
```

Each node stores top K completions in its subtree (precomputed).

For each prefix typed, walk to that node, return its top K.

---

## 4. Architecture

```
Client (debounced typing) → API → Autocomplete service (in-memory trie)
                                       ↓
                                Cache (Redis: prefix → top K)
                                       ↓
                                Build pipeline: aggregate query logs (daily/hourly)
                                       ↓
                                Frequency table (Postgres / S3)
                                       ↓
                                Build optimized trie → push to autocomplete servers
```

---

## 5. Two storage approaches

### 5.1 In-memory trie

Each autocomplete server holds the full trie. < 1 GB usually fits.
- Sub-millisecond lookups.
- Many replicas for read scale.
- Rebuilt periodically from offline pipeline.

### 5.2 Redis-backed prefix cache

Precompute "for each prefix `P`, top K queries". Store as `prefix → list`. Redis lookup ~ 1ms.

For 10M queries × ~ 6 char avg = ~ 60M prefixes; with 10 entries each ≈ ~ 6 GB. Cluster.

The in-memory trie is faster; Redis approach scales horizontally without per-server tries.

---

## 6. Building the trie / prefix index

Daily batch:
1. Aggregate query logs from last N days (Kafka → S3).
2. Compute per-query frequency.
3. Build trie / prefix → top K mapping.
4. Push to autocomplete servers (rolling deploy).

Real-time updates: harder. Most production systems update top-K every hour or less; new trending terms surface within an hour.

---

## 7. Personalization

Combine:
- **Global**: top K suggestions overall.
- **Personalized**: based on user's history.

Often: 80% global + 20% personal, blended at query time.

For personalization, store per-user top queries; merge on the fly.

---

## 8. Optimization tricks

- **Edge caching**: top suggestions for popular prefixes cached at CDN edge. < 10ms globally.
- **Compressed trie** (radix tree, double-array trie): smaller memory.
- **Async ranking**: return cached suggestions immediately; refresh ranking in background.

---

## 9. Bottlenecks

- Memory per server (full trie). For language with many queries, shard by alphabet prefix.
- Write throughput on update: rebuilt in batch; pushed.

---

## 10. Failure modes

- **Stale data**: tolerable for autocomplete (a few hours).
- **Server crash**: instant failover to peer server; trie reloaded from disk / network.

---

**Next:** [40-hld-distributed-cache](../40-hld-distributed-cache/)
