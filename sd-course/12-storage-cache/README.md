# 12 — Caching Strategies

> Goal: design a cache layer that gives 90%+ hit rate without serving stale data.

---

## 1. Why cache

The cache hierarchy works:
- L1/L2/L3 CPU cache — ns.
- Redis (in-memory, network) — ms.
- Database (SSD) — 5–20 ms.
- Database (cold disk) — 50+ ms.

Each tier is ~100× slower than the previous. Caching saves orders of magnitude on hot reads.

---

## 2. Cache placement

### 2.1 Client-side cache

Browser cache, mobile app local DB. Best — no round trip. Hard to invalidate.

### 2.2 CDN cache

Edge cache for static or cacheable HTTP responses. Module 06.

### 2.3 Application cache

In-memory in your service (Caffeine, Guava). Fast but per-instance — wasted across instances.

### 2.4 Distributed cache

Redis / Memcached cluster. Shared across instances. The standard for service-side caching.

### 2.5 Database cache

Most DBs cache hot pages in RAM. You don't manage it; tune memory.

---

## 3. Caching patterns

### 3.1 Cache-aside (lazy load)

```
get(key):
    v = cache.get(key)
    if v == null:
        v = db.load(key)
        cache.set(key, v, TTL)
    return v
```

Most common. App is in control. Cache may have stale data after a write — invalidate on update.

### 3.2 Write-through

```
write(key, v):
    cache.set(key, v)
    db.write(key, v)
```

Cache always fresh. Slow write (two stores). If cache write fails, you have a problem.

### 3.3 Write-back / write-behind

```
write(key, v):
    cache.set(key, v)
    queue.async_write_db(key, v)
```

Fast writes. Risk of data loss on cache failure before flush. Used for high-write workloads where some loss tolerable.

### 3.4 Refresh-ahead

Cache predicts what will be needed and refreshes before TTL expires. Reduces tail latency on misses. Common in CDN edge logic.

---

## 4. Eviction policies

When the cache is full:
- **LRU** (Least Recently Used) — most common.
- **LFU** (Least Frequently Used) — better for skewed access.
- **FIFO** — simple, but doesn't track usage.
- **Random** — surprisingly OK; cheap.
- **TTL-based** — expire by age, not by usage.

Redis defaults to LRU/LFU configurable. Caffeine offers W-TinyLFU (modern, near-optimal hit rate).

---

## 5. Cache invalidation — the hard problem

"There are only two hard things in computer science: cache invalidation and naming things."

Strategies:

### 5.1 TTL only

Set TTL; tolerate staleness up to TTL. Simplest. Works for "users tolerate 5-minute-old data".

### 5.2 Write-through update

On every DB write, also update the cache. Keeps cache fresh.

### 5.3 Cache invalidation on write

On every DB write, *delete* the cache key. Next read repopulates.

### 5.4 Versioned keys

Include a version in the cache key: `user:42:v3`. Bump version → old keys ignored, naturally expire.

### 5.5 Event-driven invalidation

DB writes publish events; cache subscribers invalidate matching keys.

---

## 6. Cache stampede / thundering herd

When a popular cache entry expires, many requests simultaneously hit the DB. Mitigations:

- **Probabilistic refresh**: refresh slightly before expiry with low probability.
- **Lock + load**: only one caller computes; others wait.
- **Stale-while-revalidate**: serve stale; refresh in background.
- **Cache warming**: pre-populate hot keys after deploys.

---

## 7. Multi-tier caching

```
L1 (in-process Caffeine, ms-fresh) → L2 (Redis cluster, seconds-fresh) → DB
```

Reads hit L1 first; misses to L2; misses to DB. Each layer absorbs its share.

L1 is per-instance: stale across instances; small but very fast.
L2 is shared: consistent across, but network hop.

Used heavily in Netflix-scale services.

---

## 8. Cache size sizing (back-of-envelope)

```
hot_keys = total_keys × 20%   (80/20 rule)
hot_size = hot_keys × avg_value_size
```

If hot size fits in RAM at one Redis node (~ 100 GB), great. Else cluster.

Hit rate target: ≥ 90% at L1; ≥ 99% at L2.

---

## 9. Aspects to know

- [x] Cache placement tiers
- [x] Cache-aside, write-through, write-back, refresh-ahead
- [x] Eviction policies (LRU, LFU, W-TinyLFU)
- [x] Cache invalidation strategies (TTL, write-through, versioned, event-driven)
- [x] Cache stampede + mitigations
- [x] Multi-tier caching
- [x] Sizing the cache; hit-rate targets

---

**Next:** [13-storage-search-indexes](../13-storage-search-indexes/)
