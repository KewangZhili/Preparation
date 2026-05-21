# 18 — Distributed Transactions, Sagas, Idempotency

> Goal: get atomicity-ish behavior across services without 2PC.

---

## 1. The problem

In a microservices world, a single user action ("place order") may write to multiple services / DBs:
- Charge payment service.
- Decrement inventory.
- Create order record.
- Notify shipping.

If step 2 fails, you need to undo step 1. Single-DB ACID doesn't help across services.

---

## 2. Two-phase commit (2PC)

(Module 17.) Coordinator asks all to prepare; on all-yes, says commit. Atomic across participants.

Issues:
- Blocking: if coordinator dies mid-phase, participants stuck.
- Tight coupling: all participants must be online simultaneously.
- Slow: 2 rounds of network calls.

Mostly avoided in modern microservices.

---

## 3. Saga pattern

A sequence of local transactions, each with a *compensating action* if a later step fails.

Two flavors:

### 3.1 Choreography

Each service emits events; others react. No central coordinator.

```
PlaceOrder service:
    create order (status: pending)
    publish event: OrderPlaced
PaymentService:
    on OrderPlaced → charge card
    publish: PaymentSucceeded or PaymentFailed
InventoryService:
    on PaymentSucceeded → reserve stock
    publish: InventoryReserved or InventoryFailed
PlaceOrder service:
    on all-success → status: confirmed
    on any-failure → status: cancelled, publish event for compensations
```

Pros: loose coupling.
Cons: hard to trace; flow is implicit.

### 3.2 Orchestration

A central "orchestrator" service explicitly drives the flow.

```
Orchestrator:
    1. Call PaymentService.charge(...)
    2. If ok, call InventoryService.reserve(...)
    3. If ok, call OrderService.confirm(...)
    On any failure:
        Call PaymentService.refund(...)
        Call InventoryService.release(...)
```

Pros: explicit flow, easy to monitor.
Cons: orchestrator is a coupling point.

Most production systems pick orchestration for clarity. Tools: Temporal, Zeebe, AWS Step Functions.

---

## 4. Idempotency

Network calls retry. The same call may execute twice. Make every operation **idempotent** so retries don't double-charge.

Techniques:
- **Idempotency key**: client supplies a unique key with each request (`Idempotency-Key: abc123`). Server stores result by key; replays return cached result.
- **Conditional updates**: `UPDATE row SET x = ? WHERE version = ? AND x != ?`.
- **Upsert with PK**: `INSERT ... ON CONFLICT (id) DO NOTHING`.

Stripe / payment APIs require idempotency keys for this reason. Always design write APIs to be idempotent.

---

## 5. Outbox pattern

The classic "dual write" problem: write to DB **and** publish event to Kafka, atomically. Both can fail mid-way.

Solution: write the event to an `outbox` table in the same DB transaction. A separate poller reads the outbox and publishes to Kafka, marking sent.

```
INSERT INTO orders ... ;
INSERT INTO outbox (event_type, payload) VALUES (...);
COMMIT;
```

```
[poller]: SELECT * FROM outbox WHERE sent = false;
          for each: publish to Kafka; mark sent
```

Atomic local transaction; eventual delivery to Kafka. Used at scale.

(Newer: CDC tools like Debezium read the WAL/binlog directly, avoiding the outbox table.)

---

## 6. Exactly-once semantics — the lie

"Exactly once" usually means "at-least-once + idempotent processing" or "at-most-once + retry on failure detected".

True exactly-once across services is achievable only with strict 2PC + idempotency.

Embrace at-least-once + idempotency; it's simpler and almost always good enough.

---

## 7. Aspects to know

- [x] 2PC and its limits
- [x] Saga: choreography vs orchestration
- [x] Compensating transactions
- [x] Idempotency keys
- [x] Outbox pattern (avoiding dual write)
- [x] Exactly-once is mostly a fiction — at-least-once + idempotent is the real pattern
- [x] Workflow engines (Temporal, Zeebe, Step Functions)

---

**Next:** [19-message-queues-kafka](../19-message-queues-kafka/)
