# 27 — Resilience: Retries, Circuit Breakers, Bulkheads, Timeouts

> Goal: fail gracefully when downstreams misbehave.

---

## 1. Timeouts

Always set timeouts on every external call (DB, HTTP, gRPC, queue).

Default behavior in many libs: infinite. A slow downstream can pile up requests until your service runs out of threads.

Timeout values:
- Per-call timeout: should be < your service's request timeout - some buffer.
- Total request timeout: client-facing, often 5–10s.

For chained calls A → B → C, timeouts must shrink: if A's user-facing budget is 3s, A→B should be 2s, B→C 1s.

---

## 2. Retries with backoff

Network calls fail. Most failures are transient. Retry — but with discipline:
- **Exponential backoff**: 100ms, 200ms, 400ms, 800ms.
- **Jitter**: add randomness so retries don't synchronize and create thundering herd.
- **Max attempts**: 3–5.
- **Idempotency required**: retried call may execute twice on success. (Module 18.)

```java
for (int attempt = 0; attempt < 5; attempt++) {
    try { return call(); }
    catch (RetryableException e) {
        long wait = (long)(Math.pow(2, attempt) * 100 + Math.random() * 100);
        Thread.sleep(wait);
    }
}
```

Don't retry 4xx errors (client error). Retry 5xx, network failures, timeouts.

---

## 3. Circuit breakers

After many failures to a downstream, "open the circuit" — fast-fail without calling. Periodically test recovery.

States:
- **Closed**: normal; requests flow.
- **Open**: failing; immediately reject (fast-fail).
- **Half-open**: a few test requests; if succeed → closed; if fail → back to open.

Why: if a downstream is down, hammering it with retries makes it worse and keeps your threads tied up.

Tools:
- **Resilience4j** (Java) — module-level annotations.
- **Hystrix** (Netflix, deprecated).
- **Polly** (.NET).
- Service mesh (Istio, Linkerd) — declarative, per-service.

Configuration:
- **Failure threshold**: 50% of last 100 requests fail → open.
- **Open duration**: 30s before trying half-open.
- **Half-open trial calls**: 5.

---

## 4. Bulkheads

Isolate failures: limit concurrent calls to one downstream so it doesn't tie up all your threads.

Implementation: a bounded thread pool / semaphore per downstream.

```
Thread pool A (size 50) → service X
Thread pool B (size 50) → service Y
```

If X is slow, Pool A fills up; Pool B keeps serving.

---

## 5. Backpressure

When downstream is slower than upstream, pressure must propagate. Options:
- **Queue with bounded size**: drops when full.
- **Reject upstream requests**: 503 Service Unavailable.
- **Slow down upstream**: explicit signaling (TCP-style flow control).

Without backpressure, queues grow indefinitely and the system collapses.

---

## 6. Graceful degradation

When a non-critical downstream is broken, *degrade* rather than fail entirely:
- "Recommendations failed → show generic ones".
- "Profile picture failed → show default avatar".
- "Real-time score → show last known".

Always have a fallback for non-critical paths.

---

## 7. Idempotency + retries (recap)

You CAN'T have safe retries without idempotency. Module 18.

For non-idempotent ops (create payment), use idempotency keys.

---

## 8. Failure injection / chaos engineering

Deliberately inject failures to test resilience:
- Kill a random pod (Chaos Monkey).
- Inject latency.
- Drop packets.
- Break a downstream.

If your system can't survive these, you'll learn it from production rather than chaos. Tools: Litmus, Gremlin, Chaos Mesh.

---

## 9. Aspects to know

- [x] Timeouts at every external call
- [x] Retries with exponential backoff + jitter
- [x] Circuit breakers (closed/open/half-open)
- [x] Bulkheads (per-downstream thread pools)
- [x] Backpressure
- [x] Graceful degradation
- [x] Idempotency for retry safety
- [x] Chaos engineering

---

**Next:** [28-deployment-ci-cd](../28-deployment-ci-cd/)
