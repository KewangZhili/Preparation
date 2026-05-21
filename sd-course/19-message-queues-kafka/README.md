# 19 — Message Queues, Kafka, RabbitMQ, SQS

> Goal: decouple services via async messaging; pick the right queue for the job.

---

## 1. Why a queue

Services calling each other directly (sync) cause:
- Tight coupling — caller must know callee location.
- Cascading failures — one slow service hangs everyone.
- Hard scaling — caller blocks while callee processes.

Async via queue:
- **Loose coupling** — producers don't know consumers.
- **Buffering** — handle bursts.
- **Independent scaling** — multiple consumers process queue in parallel.
- **Retry / dead letter** — failed messages get replayed or quarantined.

---

## 2. Two paradigms

### 2.1 Message queue (point-to-point)

Producer → queue → one consumer (out of many). Each message processed once (by one consumer).

Examples: RabbitMQ, AWS SQS, ActiveMQ.

Use for: task queues, work distribution. "Process this image", "send this email".

### 2.2 Pub/sub (publish-subscribe)

Producer → topic → all subscribers. Each subscriber gets a copy.

Examples: Kafka (with consumer groups), Google Pub/Sub, AWS SNS, NATS.

Use for: event broadcasting, fan-out. "User signed up — notify analytics, email, CRM, recommendation engine".

---

## 3. Kafka — the dominant choice for high-volume

Kafka is a **distributed, partitioned, replicated commit log**. Not just a queue; a log retained for days/weeks.

Key concepts:
- **Topic**: named stream of messages.
- **Partition**: each topic split into N partitions; each partition is an ordered log on a broker. Order preserved within partition; not across.
- **Producer**: writes to a topic. Picks partition by key (hash) or round-robin.
- **Consumer group**: a set of consumers; each partition assigned to one consumer in the group. Multiple groups → fan-out (each group gets all messages).
- **Offset**: per-consumer-group, per-partition position.

Properties:
- **Durable**: messages persisted, replicated across brokers (factor 3 typical).
- **Replayable**: consumers can rewind to any offset.
- **Throughput**: 1M+ msg/sec per broker on commodity hardware.
- **Ordered per partition**.

### 3.1 Sample architecture

```
Producer ──┐
Producer ──┤───→ [topic: orders, 12 partitions, 3 replicas each] ───→ Consumer group A (3 consumers)
Producer ──┘                                                      ───→ Consumer group B (1 consumer)
```

Group A: 4 partitions per consumer. Group B: 12 partitions for one consumer (slow).

### 3.2 At-least-once vs at-most-once vs exactly-once

Kafka supports all three (configurable). At-least-once is the default and most common — paired with idempotent processing.

---

## 4. RabbitMQ

Older, AMQP-based. Routing flexibility (exchanges, bindings, routing keys).

Use when:
- Need flexible routing (e.g. "dead letter on failure", "topic-based fanout").
- Need per-message acks (rather than per-batch).
- Lower throughput needs (~ 10–50k msg/sec).

For very high volume, Kafka usually wins.

---

## 5. SQS / Pub/Sub

Cloud managed:
- **AWS SQS**: simple queue; standard (at-least-once, possibly out-of-order) or FIFO (exactly-once-ish, ordered, lower throughput).
- **AWS SNS**: fan-out to multiple SQS queues / Lambda / HTTP.
- **Google Pub/Sub**: similar to SNS+SQS combined.

Pros: zero ops, autoscaling.
Cons: vendor lock-in, less flexibility than Kafka.

---

## 6. Patterns

### 6.1 Worker queue

Producers push tasks; many workers pull and process. Failed tasks → dead letter queue (DLQ) for inspection.

### 6.2 Event sourcing / Kafka as source of truth

Every state change → event in Kafka. Services derive state by consuming events.

### 6.3 CQRS (Command Query Responsibility Segregation)

Commands (writes) hit the write-side store; events propagate to read-side stores via Kafka. Read side is denormalized for query performance.

### 6.4 Backpressure

If consumers can't keep up, queue grows. Mitigations:
- Scale consumers.
- Drop low-priority messages.
- Slow producers (push backpressure upstream).

---

## 7. Operational concerns

- **Lag monitoring**: watch consumer lag; alert if growing.
- **Partition design**: pick a key that distributes evenly; avoid hot partitions.
- **Replication**: factor 3, across racks/AZs.
- **Retention**: time-based or size-based. Kafka often keeps weeks.
- **Schema evolution**: use Avro / Protobuf with a schema registry; backward compatibility.

---

## 8. Aspects to know

- [x] Queue vs pub/sub semantics
- [x] Kafka: topics, partitions, consumer groups
- [x] At-least-once / at-most-once / exactly-once
- [x] RabbitMQ vs Kafka
- [x] Cloud queues (SQS, SNS, Pub/Sub)
- [x] Patterns: worker queue, event sourcing, CQRS, backpressure
- [x] Outbox pattern (module 18)
- [x] Operational: lag, partitions, schema evolution

---

**Next:** [20-microservices-monolith](../20-microservices-monolith/)
