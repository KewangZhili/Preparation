# 26 — Rate Limiting, Throttling

> Goal: protect services from overload; enforce per-user / per-API quotas.

---

## 1. Why rate limit

- **Fairness**: one user can't monopolize.
- **Protection**: prevent runaway clients / DDoS / accidental DoS.
- **Cost**: bound resources used by free tier.

---

## 2. Algorithms

### 2.1 Token bucket

Imagine a bucket of capacity `C` filling at rate `R` tokens/sec. Each request consumes 1 token. If empty → reject.

Allows bursts up to `C`; sustained rate `R`.

```python
def allow(state):
    state.tokens = min(C, state.tokens + R * (now - state.last))
    state.last = now
    if state.tokens >= 1:
        state.tokens -= 1
        return True
    return False
```

Most common in practice. Used in Stripe / GCP / many.

### 2.2 Leaky bucket

Requests enter a queue; processed at fixed rate. Bursts queue up; if queue full, reject.

Smoothes traffic (no bursts pass through). Used in router QoS.

### 2.3 Fixed window counter

Count requests in the current 1-minute (or other) window; reject if over. Reset at window boundary.

Easy to implement (Redis `INCR` + `EXPIRE`). Suffers from burst at window boundary (twice the limit possible at the seam).

### 2.4 Sliding window log

Store every request timestamp; on new request, count how many fall in the past N seconds.

Most accurate. Memory cost = N requests per limit window per user.

### 2.5 Sliding window counter

Approximate sliding window using two adjacent fixed windows, weighted.

`count = (count_prev_window) * (1 - elapsed_in_current / window_size) + count_current_window`.

Memory-efficient compromise.

---

## 3. Implementation tiers

### 3.1 In-process

Per-server counter. Simple. Doesn't work across multiple servers (each server enforces independently → effective limit = N × per-server limit).

### 3.2 Centralized (Redis)

Each request increments a Redis counter. Atomic. Works across servers.

```
Redis: INCR user:42:requests:1m
       EXPIRE user:42:requests:1m 60
       if INCR > limit → reject
```

Cost: Redis hop per request (~ 1ms). For millions of QPS, becomes a bottleneck.

### 3.3 Distributed gossip / token bucket

Each server tracks a local token count; periodically syncs with peers. Less precise; lower latency. Used at very high scale.

### 3.4 Edge rate limiting

CDN (Cloudflare, Fastly) enforces at the edge — request never reaches your origin. Cheapest at scale.

---

## 4. What to limit by

- **User / API key**: most common.
- **IP**: for unauthenticated endpoints.
- **Path / method**: different limits per endpoint (login vs read).
- **Tier**: free user gets 100/day; paid 10000/day.

---

## 5. Limits to give

- **Per minute / hour / day** depending on the API's nature.
- **Burst limit** + **sustained limit** (token bucket gives both).
- **Concurrent requests** (separate from rate).

---

## 6. Response on limit

Return **HTTP 429 Too Many Requests**. Include:
```
Retry-After: 60
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 0
X-RateLimit-Reset: 1700000060
```

Clients can adapt (back off + retry).

---

## 7. Distributed challenges

- **Coordination overhead**: Redis hop per request.
- **Consistency**: under partition, do you fail open (let through) or closed (block)?
- **Hot key**: a single user with high traffic creates a hot Redis key.

Often: rate limit *approximately* with local counters, sync to central store; tolerate small over-limits.

---

## 8. Aspects to know

- [x] Token bucket / leaky bucket / fixed window / sliding window
- [x] In-process vs centralized vs edge
- [x] Limit by user / IP / path / tier
- [x] HTTP 429 + headers
- [x] Distributed challenges
- [x] Approximate rate limiting at scale

---

**Next:** [27-resilience-circuit-breaker](../27-resilience-circuit-breaker/)
