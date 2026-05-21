# 56 — Roadmap and Mock Interviews

> Goal: a concrete plan to *prepare* for system design interviews.

---

## 1. Time budget

Assume you have 2–4 weeks of focused prep:

### Week 1 — Foundations
- Modules 01–08 (fundamentals + networking).
- Practice: 5 quick estimation problems (URL shortener, Twitter, image upload, etc.).
- Read Designing Data-Intensive Applications (DDIA), chapters 1–4 if not already.

### Week 2 — Storage + distributed building blocks
- Modules 09–19.
- Practice: design a database for an e-commerce site; design a Kafka pipeline.

### Week 3 — Service architecture + ops
- Modules 20–29.
- Practice: 3 mock HLDs (URL shortener, chat, ride-hailing). Time yourself 45 min each.

### Week 4 — Case studies + LLD
- HLD modules 30–42 (revisit as references).
- LLD modules 43–54.
- Practice: 5 mock interviews with a friend / Pramp / interviewing.io.

---

## 2. The mock interview format

For each:
1. Set a 45-min timer.
2. Pick a problem (URL shortener, Uber, Twitter, etc.).
3. Talk through clarification → estimation → API → data → architecture → deep dive → bottlenecks.
4. Record yourself or have a friend grade.
5. Review:
   - Did I clarify before designing?
   - Did I estimate scale numerically?
   - Did I draw clearly?
   - Did I discuss tradeoffs?
   - Did I cover failure modes?

After 5–10 mocks, the structure becomes muscle memory.

---

## 3. Common mistakes to avoid

- **Diving into design without clarifying** — interviewer wants to see questions.
- **Drawing too detailed too fast** — start high level; deepen on request.
- **Forgetting numbers** — estimate scale within first 5 minutes.
- **Talking too fast / nervously** — pace yourself; pauses are fine.
- **Inventing terminology** — say "I think this is called sharding; correct me if there's a better term".
- **No deep dive** — interviewer wants to see depth in at least one component.
- **Not handling failures** — what if cache fails? DB primary?
- **Ignoring the interviewer's hints** — when they redirect, follow.

---

## 4. The "10 case studies" you should know cold

If you can deliver these confidently in 45 min:
1. URL shortener (module 31).
2. Twitter feed (32).
3. Chat / WhatsApp (33).
4. Uber (34).
5. YouTube / Netflix (35).
6. Instagram feed (36).
7. Rate limiter (37).
8. Payment system (38).
9. Search autocomplete (39).
10. Distributed cache (40).

You're prepared for FAANG-level system design.

---

## 5. The "5 LLD problems" you should know cold

1. Parking lot (45).
2. Vending machine (47).
3. LRU / LFU cache (53).
4. Splitwise (49).
5. Logger (52).

These cover most patterns (state machine, strategy, factory, observer, decorator, doubly-linked-list-with-map).

---

## 6. Continuing learning

After this course:
- **Designing Data-Intensive Applications** (Martin Kleppmann) — the bible.
- **System Design Interview, Vol 1 & 2** (Alex Xu) — case-study heavy.
- **Site Reliability Engineering** (Google) — free online; ops perspective.
- **The Architecture of Open Source Applications** — case studies of real systems.
- Engineering blogs: Netflix Tech, AWS Architecture, Uber Engineering, Discord, Stripe.
- Conference talks: QCon, Strange Loop, Velocity. YouTube has tons free.

---

## 7. Production wisdom

System design isn't only an interview skill. It's the daily work of senior engineers.

In real life:
- Most decisions are reversible. Don't agonize.
- Most systems are smaller than you think. Don't over-engineer.
- Boring tech (Postgres, Redis, S3) wins. Don't pick the new shiny thing without reason.
- Operability > cleverness. Easy-to-debug beats elegant.

Internalize that mindset along with the patterns.

---

That's the end of the system design course. You now have:
- Networking foundations.
- Distributed systems primitives.
- Storage patterns for every data shape.
- Service architecture (microservices, APIs, events).
- Operations (deploy, observability, security).
- 12 HLD case studies.
- 10 LLD case studies.
- Decision checklists.

— Back to [README](../README.md).
