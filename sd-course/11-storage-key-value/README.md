# 11 — Key-Value Stores (Redis, DynamoDB, Memcached)

> Goal: O(1) get/set on a key. Used for caching, sessions, rate limit counters, queues.

---

## 1. Redis — the Swiss army knife

Redis stores keys mapped to typed values:
- **String** (any binary, up to 512MB)
- **List** (linked list of strings; LPUSH/RPUSH/LPOP/RPOP)
- **Hash** (map of fields → values)
- **Set** (unordered unique strings)
- **Sorted set / ZSET** (members with scores; ordered by score)
- **Stream** (append-only log)
- **Bitmap, HyperLogLog, Geo**

In-memory by default; can persist via snapshots (RDB) or write-ahead log (AOF).

Single-threaded for commands → simple, predictable. ~ 100k QPS per instance.

### 1.1 Common patterns

**Cache** (cache-aside):
```
GET key → if miss, load from DB, SET key with TTL
```

**Session store**:
```
SET session:abc123 "{userId: 42, ...}" EX 3600
```

**Rate limiter** (token bucket):
```
INCR user:42:requests
EXPIRE user:42:requests 60        # 60-second window
if INCR > limit, reject
```

**Leaderboard** (sorted set):
```
ZADD scores 100 "alice"
ZADD scores 95 "bob"
ZRANGE scores 0 9 REV WITHSCORES   # top 10
```

**Pub/Sub**:
```
SUBSCRIBE channel
PUBLISH channel "hello"
```

For durable queue, use Redis Streams or a dedicated queue (Kafka, RabbitMQ).

### 1.2 Redis Cluster

Sharding via 16384 hash slots. Keys hash to slots; slots assigned to nodes. Each shard has master + replicas.

Cluster handles:
- Automatic failover.
- Resharding (move slots between nodes).
- Multi-key operations *only* if keys hash to the same slot — use `{tag}` syntax to force.

For 1 TB+ working sets, Redis Cluster scales horizontally.

---

## 2. Memcached

Pure key → value cache. No persistence, no fancy data types. Multi-threaded; LRU eviction by default.

Use when:
- All you need is a cache (no Redis features).
- You want multi-threading per instance.

Most modern services pick Redis; Memcached is simpler but less versatile.

---

## 3. DynamoDB

AWS-managed wide-column-ish KV store.
- **Partition key + sort key** schema.
- Provisioned or on-demand throughput.
- Auto-sharding, multi-region replication.
- ACID-compatible single-key ops; multi-item transactions (limited).

Pricing per request and storage. Easy to scale; expensive at very high volume.

Used as primary store for many AWS-native apps (especially serverless).

---

## 4. Caching strategies (preview — module 12 deeper)

- **Cache-aside (lazy load)**: most common.
- **Write-through**: write to cache + DB simultaneously.
- **Write-back / write-behind**: write to cache; flush to DB later.

Each has consistency / durability tradeoffs.

---

## 5. Aspects to know

- [x] Redis data types
- [x] Cache, session, rate limit, leaderboard, pub/sub patterns
- [x] Redis Cluster (sharding, failover)
- [x] Memcached (simpler alternative)
- [x] DynamoDB (managed KV)
- [x] Persistence options (RDB / AOF)
- [x] Pipelining for performance

---

**Next:** [12-storage-cache](../12-storage-cache/)
