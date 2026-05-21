# 22 — Event-Driven Architecture, Event Sourcing, CQRS

> Goal: build systems where state is derived from a stream of events.

---

## 1. Event-driven basics

Services emit events when state changes. Other services react asynchronously via queue / pub-sub.

```
[ OrderService ] → publishes "OrderPlaced" → [ Kafka ]
                                              │  │  │
                              ┌───────────────┘  │  └────────┐
                              ▼                  ▼           ▼
                      [ EmailService ]   [ Inventory ]  [ Analytics ]
```

Benefits:
- Loose coupling; producers don't know consumers.
- Easy to add new consumers (new feature → new subscriber).
- Audit trail (events are durable).

Costs:
- Eventually consistent.
- Debugging is harder (event chains, retries).

---

## 2. Event sourcing

Instead of storing **current state**, store the **sequence of events** that produced it. State = fold(events).

```
events: [
  AccountCreated(id=1, owner="Alice"),
  Deposited(account=1, amount=100),
  Withdrawn(account=1, amount=30),
]
state = { 1: { owner: "Alice", balance: 70 } }
```

Properties:
- **Audit trail**: full history forever.
- **Time travel**: replay to any point.
- **Multiple projections**: build different views (e.g., "balance over time", "transaction count").

Costs:
- Storage of all events (compactible via snapshots).
- Schema evolution of events (events live forever; can't rename).
- Query model is rebuilt; not natural SQL.

Used in financial systems, audit-heavy domains.

---

## 3. CQRS — Command Query Responsibility Segregation

Separate **write** model from **read** model:
- Writes → **command** side → DB / event store.
- Reads → **query** side → denormalized read store (often Elasticsearch / cache / materialized view).

Events propagate from write side to read side.

```
[ Command ] → [ Write DB / Event Store ] → events → [ Read DB (denormalized) ] → [ Query ]
```

Use when:
- Reads and writes have very different shapes.
- Heavy read scaling needs (replicate read side).
- Combined with event sourcing for full picture.

---

## 4. Eventually consistent UX

In event-driven systems, the user's writes don't immediately appear in their reads. Mitigations:
- **Optimistic UI**: show the change immediately; reconcile if server rejects.
- **Read your writes**: route the user's reads to write side (or sticky session) for a window.
- **Webhooks / poll**: notify the client when their action is reflected.

---

## 5. Schema evolution of events

Events are immutable history. You can never change an old event. But fields are added.

Strategies:
- **Versioned events**: `OrderPlacedV1`, `OrderPlacedV2`. New consumers handle both.
- **Upcasters**: when reading an old event, transform to new schema.
- **Schema registry** (Confluent / similar): enforce backward compatibility.

Always design events with future flexibility in mind. Keep them small, focused, well-named.

---

## 6. Choreography vs orchestration

(Already covered in module 18.) Choreography = each service reacts to events. Orchestration = central coordinator.

For complex multi-step flows, prefer orchestration (Temporal / Step Functions). For simple fan-out, choreography is fine.

---

## 7. Aspects to know

- [x] Event-driven architecture pattern
- [x] Event sourcing: state from events
- [x] CQRS: write/read separation
- [x] Eventually consistent UX patterns
- [x] Event schema evolution
- [x] Choreography vs orchestration
- [x] When to use each (and when NOT — overhead is real)

---

**Next:** [23-serverless-edge](../23-serverless-edge/)
