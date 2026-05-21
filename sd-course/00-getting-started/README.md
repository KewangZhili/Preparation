# 00 — Getting Started

> Goal: orient you to the course, the interview reality, and the way to *think* about system design.

---

## 1. What "system design" is

Two flavors:

- **HLD (High-Level Design)** — design a distributed system. Components, data flows, scale numbers, technology choices, tradeoffs. Examples: "design Twitter feed", "design Uber". 30–60 minute interview format.
- **LLD (Low-Level Design)** — design the *classes / objects / interactions* inside one component. Examples: "design a parking lot", "design an LRU cache". 30–45 minute interview format.

This course covers both, plus the networking + distributed-systems primitives they're built on.

---

## 2. The interview reality

In an HLD interview, you have ~45 minutes:
1. **Clarify requirements** (5 min). Functional + non-functional. Estimate scale.
2. **API contract** (5 min). What endpoints? Request/response shape?
3. **Data model** (5 min). Tables / schemas / objects.
4. **High-level architecture** (10 min). Boxes-and-arrows. LB → API server → DB → cache → queue.
5. **Deep dive** (15 min). Pick 1–2 components, explain replication, sharding, consistency.
6. **Bottlenecks + scaling** (5 min). Where does it break? How do you scale?

The interviewer wants to see *thinking*, not memorized solutions. Module 30 covers the template.

In LLD: you have ~30 minutes:
1. **Clarify requirements** (5 min). What features? What edge cases?
2. **Identify entities** (5 min). Classes, their responsibilities.
3. **Class diagram + interactions** (10 min). UML-ish.
4. **Code skeleton** (10 min). Class definitions, key methods.

---

## 3. The disposition you need

- **Tradeoffs everywhere.** Almost no answer is "the best". You're picking among options with different tradeoffs (consistency vs availability, latency vs throughput, cost vs scale).
- **Numbers > intuition.** "It'll handle 10k QPS" is a guess. "10⁵ users × 5 reads/sec average × 2× peak / 100 servers = 10k QPS per server, OK with our 50ms latency" is reasoning.
- **Component reuse.** A handful of building blocks recur: load balancer, web server pool, database (sharded? replicated?), cache (Redis), object store (S3), message queue (Kafka/SQS), search index (Elasticsearch), CDN. Most systems are recompositions.

---

## 4. The mental model

Every distributed system you'll design has roughly this shape:

```
[ Client ] → [ DNS ] → [ CDN ] → [ Load Balancer ] → [ App Servers (stateless) ]
                                                       │           │           │
                                                       ▼           ▼           ▼
                                              [ Cache ]   [ DB cluster ]  [ Queue ]
                                                                              │
                                                                              ▼
                                                                      [ Workers ]
                                                                              │
                                                                              ▼
                                                                      [ Other DBs / search / etc. ]
```

Then you parameterize:
- How big are app server, DB, cache?
- Sharding strategy?
- Replication strategy?
- Consistency model?
- Backup / failure mode?

This template handles 80% of HLD interviews. Module 30 makes it explicit.

---

## 5. How to use this course

The Foundations section (01–29) builds the vocabulary. Don't skip:
- **02 (latency / CAP / PACELC)** — every system design conversation references it.
- **03 (back-of-envelope)** — interviewers expect this.
- **04–08 (networking)** — everyone says they know this. Most don't.
- **09–15 (storage)** — pick the right storage = 50% of the interview.
- **16–19 (distributed building blocks)** — replication, consensus, queues.

Then HLD case studies (30–42) and LLD case studies (43–54). Each is a worked example.

---

## 6. Drawing tools

For this course, paper or whiteboard is fine. For real interviews on remote setups:
- **Excalidraw** (free, browser, simple).
- **Draw.io** / **diagrams.net** (more polish).
- **Miro** (collaborative).

Don't get fancy. Boxes, arrows, labels.

---

## 7. The mindset that gets you hired

- **Talk through your reasoning.** Silent thinking time is fine, but every minute of silence reduces signal.
- **Acknowledge the tradeoff.** "I'll start with X because of A, B, but if we needed C, I'd switch to Y" — this is what they want.
- **Numbers in passing.** "Maybe 10⁶ DAU, ~50 reads per user per day, that's 5 × 10⁷ reads/day = ~600 QPS average, ~3000 peak." Adds 40% to your signal.
- **Ask before assuming.** "Is consistency more important than availability for this read?" — drives the conversation.

---

## 8. Try this

Before continuing:
- Write down 3 system-design questions you've been asked or have heard about.
- For each, list 5 components you think it would have.
- Try to estimate one number (DAU, request rate, storage).

Then move to [01-fundamentals](../01-fundamentals/).
