# 31 — HLD: URL Shortener (bit.ly)

## 1. Requirements

**Functional:**
- POST `/shorten`: long URL → short URL.
- GET `/{shortCode}`: redirect to long URL.
- (Optional) custom alias, expiration, analytics.

**Non-functional:**
- 100M shortens/day.
- 10B redirects/day.
- < 50ms redirect latency.
- High availability (5 nines).

---

## 2. Estimates

- 100M writes/day → ~ 1.2k writes/sec avg, ~ 4k peak.
- 10B reads/day → ~ 115k reads/sec avg, ~ 350k peak.
- Storage: 100M/day × 500B/record × 365 = ~ 18 TB/year.
- 100:1 read/write ratio → cache aggressively.

---

## 3. API

```
POST /shorten { long_url, expires_at?, custom_alias? }  → { short_url }
GET  /{code}  → 301 redirect to long_url
```

---

## 4. Data model

```
urls(short_code VARCHAR(7) PRIMARY KEY, long_url TEXT, created_at, expires_at, user_id)
```

`short_code` indexed (it's the PK). Redis cache: `short_code → long_url` with long TTL.

---

## 5. Encoding

Short codes use base62 (a-zA-Z0-9). 7 chars = 62^7 ≈ 3.5 trillion — plenty for billions of URLs.

Two strategies:
- **Hash-based**: `hash(long_url)`, take first 7 chars of base62 encoding. Risk: collisions.
- **Counter-based**: monotonic counter → base62. No collisions.
- **ID range allocation**: each app server preallocates 1000 IDs from a central counter (Redis INCRBY 1000), assigns locally → no contention per request.

Pick counter-based. Pre-allocate ranges.

---

## 6. Architecture

```
Client → DNS (anycast) → CDN (cache 301 responses!) → LB
                                                       ↓
                                                 [API servers, stateless]
                                                       ↓
                                              [Redis cache: short → long]
                                                       ↓ miss
                                                 [DB: Postgres or Cassandra]
                                                       
                                              [Counter service for ID range allocation]
                                              
                                              [Async analytics: each redirect → Kafka → analytics DB]
```

---

## 7. Deep dives

### 7.1 Cache strategy

Cache hit rate target ≥ 99%.
- LRU eviction.
- Long TTL (24h+); URLs are immutable once created.
- Pre-warm cache on creation.

### 7.2 Sharding

For 18 TB/year scale:
- Shard by `short_code` hash. Each shard ~ 1 TB.
- Replicate shards 3× for availability.

For Cassandra: `partition_key = short_code`. Single partition per code → fast.

### 7.3 Custom aliases

User-supplied `short_code`. Validate uniqueness with `INSERT ... ON CONFLICT`. Reserve common bad words.

### 7.4 Analytics

Don't write to analytics DB on every redirect (would 10× the write load). Async via Kafka:
```
Redirect handler: log event to local buffer → flush to Kafka → analytics workers → Clickhouse
```

### 7.5 Expired URLs

Background job purges expired records. Or just lazily check at lookup.

---

## 8. Bottlenecks and scaling

- **DB write rate**: 4k peak; one Postgres handles. For 10× growth, shard.
- **Cache fan-out**: 350k peak reads; Redis cluster (~ 100k QPS per node) needs 4–6 nodes.
- **CDN**: caches the 301 response itself; for popular URLs the request never reaches our infrastructure.

---

## 9. Failure modes

- **Counter service down**: app servers have pre-allocated ranges; can keep generating for some time.
- **Cache cluster down**: every read goes to DB; latency spikes; throttle redirects gracefully.
- **DB primary fails**: failover to replica; brief unavailability for writes.

---

## 10. Trade-offs / alternatives

- Hash vs counter: counter wins (no collisions); but hash gives "deterministic" short codes (same long URL → same short).
- Postgres vs Cassandra: Postgres simpler, fine for moderate scale; Cassandra for write scale.
- 301 vs 302: 301 cacheable forever (browsers cache aggressively); 302 lets you change long URL later.

---

**Next:** [32-hld-twitter-feed](../32-hld-twitter-feed/)
