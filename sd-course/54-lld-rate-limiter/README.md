# 54 — LLD: Rate Limiter (Token Bucket / Sliding Window)

## 1. Token Bucket

```java
class TokenBucketLimiter {
    final long capacity;
    final double refillRatePerMs;
    double tokens;
    long lastRefill;

    TokenBucketLimiter(long capacity, double tokensPerSec) {
        this.capacity = capacity;
        this.refillRatePerMs = tokensPerSec / 1000.0;
        this.tokens = capacity;
        this.lastRefill = System.currentTimeMillis();
    }

    public synchronized boolean tryAcquire() {
        long now = System.currentTimeMillis();
        long elapsed = now - lastRefill;
        tokens = Math.min(capacity, tokens + elapsed * refillRatePerMs);
        lastRefill = now;
        if (tokens >= 1) {
            tokens -= 1;
            return true;
        }
        return false;
    }
}
```

Per-user: `Map<UserId, TokenBucketLimiter>`. Each user gets their own bucket.

---

## 2. Sliding window log

Store timestamps of recent requests; on new request, count those in last N seconds.

```java
class SlidingWindowLogLimiter {
    final long windowMs;
    final long maxRequests;
    Deque<Long> log = new ArrayDeque<>();

    SlidingWindowLogLimiter(long windowMs, long maxRequests) {
        this.windowMs = windowMs;
        this.maxRequests = maxRequests;
    }

    public synchronized boolean tryAcquire() {
        long now = System.currentTimeMillis();
        while (!log.isEmpty() && log.peekFirst() <= now - windowMs) log.pollFirst();
        if (log.size() < maxRequests) {
            log.addLast(now);
            return true;
        }
        return false;
    }
}
```

Memory: O(maxRequests) per user. For 1000/min limit and 1M users: 1B timestamps. Won't fit in memory; use Redis sorted set with timestamp as score.

---

## 3. Sliding window counter (approximate, memory-efficient)

```java
class SlidingWindowCounter {
    final long windowMs;
    final long maxRequests;
    long currentWindowStart;
    long currentCount;
    long previousCount;

    public synchronized boolean tryAcquire() {
        long now = System.currentTimeMillis();
        long thisWindowStart = (now / windowMs) * windowMs;
        if (thisWindowStart != currentWindowStart) {
            previousCount = (thisWindowStart - currentWindowStart) == windowMs ? currentCount : 0;
            currentCount = 0;
            currentWindowStart = thisWindowStart;
        }
        long elapsedInCurrent = now - currentWindowStart;
        double weight = (windowMs - elapsedInCurrent) / (double) windowMs;
        double estimated = previousCount * weight + currentCount;
        if (estimated < maxRequests) {
            currentCount++;
            return true;
        }
        return false;
    }
}
```

O(1) memory; slightly approximate.

---

## 4. Distributed (Redis-backed)

Token bucket via Redis Lua (atomic):

(See module 37 for the Lua script.)

For each request:
- Lua script: read bucket state → compute tokens → if >= 1, decrement; return ok or fail.
- One round trip; atomic.

---

## 5. Composition

A real rate limiter:
- **In-memory check first** (cheap).
- If pass, **Redis check** (authoritative).
- Update both.

For low-traffic users: only in-memory; periodic flush.

---

## 6. Aspects to know

- Token bucket / leaky bucket / sliding window log / counter.
- Memory tradeoffs.
- Distributed (Redis Lua).
- Per-user / per-IP / per-API-key.

(Fully covered in module 26 of the SD course; this is the LLD-style class implementation.)

---

**Next:** [55-cap-and-decision-checklists](../55-cap-and-decision-checklists/)
