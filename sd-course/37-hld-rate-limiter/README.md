# 37 — HLD: Distributed Rate Limiter

## 1. Requirements

- Limit per user / API key: e.g., 1000 requests/hour.
- Distributed across many app servers.
- Sub-millisecond decision (don't add latency).
- Strong fairness (no over-limit by much).
- Transparent to clients via 429 + headers.

---

## 2. Algorithms

(Module 26.) Token bucket is most common for general APIs.

---

## 3. Architecture

### 3.1 Centralized Redis

```
Each request → INCR redis:user:42:1m → check vs limit
```

Pros: simple, accurate.
Cons: Redis hop per request (~ 1ms); Redis is bottleneck at very high QPS.

For scale: Redis cluster sharded by user_id. Each user's counter on one shard.

### 3.2 Hybrid: local + central

Each app server keeps local counter; flushes to Redis every N seconds.

Pros: < 1ms decision (no network call most of the time).
Cons: small over-limit in the flush window.

For most APIs, ~ 10% over-limit is acceptable.

### 3.3 Edge rate limiting (CDN)

Cloudflare / Akamai / Fastly enforce at edge. Request never reaches your origin.

Cheapest at scale; less granular than per-user-with-app-state.

---

## 4. Token bucket (Redis Lua)

Atomically update tokens + last_refill:

```lua
local tokens = tonumber(redis.call("HGET", KEYS[1], "tokens"))
local last   = tonumber(redis.call("HGET", KEYS[1], "last"))
if tokens == nil then
  tokens = ARGV[1]; last = ARGV[2]
end
local now = tonumber(ARGV[2])
local rate = tonumber(ARGV[3])
local cap  = tonumber(ARGV[1])

tokens = math.min(cap, tokens + (now - last) * rate)

if tokens >= 1 then
  tokens = tokens - 1
  redis.call("HSET", KEYS[1], "tokens", tokens, "last", now)
  return 1
end

redis.call("HSET", KEYS[1], "tokens", tokens, "last", now)
return 0
```

Lua runs atomically in Redis. One round trip; no race conditions.

---

## 5. Sliding-window approximation

For `requests in last N seconds`, use two adjacent fixed windows. Memory O(1) per user.

(Module 26.)

---

## 6. Distributed challenges

- **Hot key**: a single API key with very high QPS hammers one shard. Mitigate: replicate the counter to multiple shards; sample one per request.
- **Clock skew**: across servers, slightly different timestamps. For minute-level limits, fine. For sub-second, problematic.
- **Network partition**: if Redis unreachable, fail open (let through) or closed (block)? Usually open for non-security limits.

---

## 7. Response shape

```
HTTP/1.1 429 Too Many Requests
Retry-After: 30
X-RateLimit-Limit: 1000
X-RateLimit-Remaining: 0
X-RateLimit-Reset: 1700000060
Content-Type: application/json

{ "error": "rate_limited", "message": "Try again in 30s" }
```

---

## 8. Tiered rate limits

Different tiers by user plan:
- Free: 100/hour.
- Pro: 10000/hour.
- Enterprise: custom.

Lookup tier from user record; apply different limit.

---

## 9. Per-endpoint limits

Different limits per route:
- `/login`: 5/min (anti-brute-force).
- `/search`: 100/min.
- `/upload`: 10/hour.

---

## 10. Bottlenecks

- Redis cluster size; shard hot keys.
- Lua script performance — keep simple.
- Network roundtrip — local-cache for hottest checks.

---

**Next:** [38-hld-payment-system](../38-hld-payment-system/)
