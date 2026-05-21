# 43 — LLD Fundamentals

> Goal: how to approach an LLD interview. Identify entities, design classes, code key methods.

---

## 1. The format

LLD interview: 30–45 minutes. "Design a parking lot." "Design a tic-tac-toe."

Steps:
1. **Clarify** (5 min) — features, scale, edge cases.
2. **Identify entities** (5 min) — what classes / objects exist?
3. **Design class diagram** (10 min) — relationships, responsibilities.
4. **Code skeleton** (15 min) — class definitions, key method signatures, 1-2 method implementations.
5. **Discuss** (5 min) — extensibility, trade-offs, design patterns used.

---

## 2. The mental model

Think in **entities** (nouns) and **interactions** (verbs):
- "Parking lot has spots; vehicles park; tickets issued; rates charged."
  - Entities: ParkingLot, Spot, Vehicle, Ticket, Rate.
  - Interactions: Vehicle parks → ParkingLot finds Spot → Ticket issued.

For each entity: what data + behavior?
For each interaction: which class is responsible?

---

## 3. SOLID (preview — module 44)

Five guiding principles; module 44 covers in depth:
- **S**ingle responsibility — each class one reason to change.
- **O**pen/closed — extend, don't modify.
- **L**iskov substitution — subclasses usable where parents are.
- **I**nterface segregation — small focused interfaces.
- **D**ependency inversion — depend on abstractions.

---

## 4. Common patterns to recognize

- **Strategy** — swap algorithms (pricing strategies, search strategies).
- **Factory** — encapsulate creation (`VehicleFactory.create("car")`).
- **Singleton** — one instance (rate limiter, config).
- **Observer** — pub/sub between objects.
- **Decorator** — add behavior without subclassing.
- **State** — object behavior changes by state (vending machine).
- **Composite** — tree-like structure (folder/file).

Module 44 details these.

---

## 5. Concurrency

If the problem mentions multiple users / threads:
- Identify shared state.
- Use locks / atomics (module 18 of Java course).
- Mention thread safety.

---

## 6. Storage

LLD usually omits actual DB; "we'd store this in DB X" suffices. Focus on the in-memory class design.

---

## 7. The output format

Pseudo-Java is fine:
```java
class ParkingLot {
    private List<ParkingFloor> floors;
    public Ticket parkVehicle(Vehicle v) { ... }
    public Receipt unparkVehicle(Ticket t) { ... }
}
```

Don't get stuck on syntax. Show structure.

---

## 8. Things interviewers care about

- **Extensibility**: "what if we add a new vehicle type?"
- **Concurrency**: "two cars try to park at the same spot simultaneously".
- **Edge cases**: "lot is full", "ticket invalid", "user lost ticket".
- **Trade-offs**: "we used a HashMap for O(1) lookup; alternative TreeMap if we need sorted access."

---

## 9. Aspects to know

- [x] LLD interview structure
- [x] Entity / interaction identification
- [x] SOLID principles
- [x] Common design patterns
- [x] Concurrency mentions
- [x] Pseudo-code is fine — clarity over syntax

---

**Next:** [44-lld-solid-design-patterns](../44-lld-solid-design-patterns/)
