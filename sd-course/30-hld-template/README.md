# 30 — The HLD Interview Template

> The 6-step structure that fits a 45-minute HLD interview.

---

## 1. Step 1 — Clarify (5 min)

Ask:
- **Functional requirements**: what features?
- **Non-functional**: scale, latency, availability target.
- **Out of scope**: payments? mobile? admin tools?

For "design Twitter" you might end up with: tweets, follow, timeline, search, optional notifications. NOT: ads, video.

Write requirements on the board.

---

## 2. Step 2 — Estimate scale (5 min)

(Module 03.) Derive:
- DAU.
- QPS (writes, reads), peak.
- Storage / year.
- Bandwidth.

State assumptions out loud. Make them defensible.

---

## 3. Step 3 — API contract (5 min)

Top 3–5 endpoints. Don't go full OpenAPI; just:
```
POST /tweets (auth, content) → tweetId
GET  /timeline?cursor=...    → [tweets]
POST /follow (userId)
```

This anchors the rest of the design.

---

## 4. Step 4 — Data model (5 min)

Tables / entities. Often:
```
users(id, name, email)
tweets(id, user_id, content, created_at)
follows(follower_id, followee_id)
```

Add indexes: `tweets(user_id, created_at DESC)`, `follows(follower_id)`.

Decide DB type per table:
- Users: relational (Postgres).
- Tweets: large; could be NoSQL (Cassandra) for write scale.
- Cache: Redis.

---

## 5. Step 5 — High-level architecture (10 min)

Boxes-and-arrows on the whiteboard:
```
[Client] → [LB] → [API server pool]
                       ↓
                 [Cache (Redis)]
                       ↓
                 [DB (sharded)]
                       ↓
                 [Queue (Kafka)]
                       ↓
                 [Workers]
```

Walk through one user flow end-to-end.

---

## 6. Step 6 — Deep dive on 1–2 components (15 min)

Pick the most interesting / hardest:
- Sharding strategy for the DB.
- Feed generation (push / pull / hybrid).
- Cache invalidation.
- Hotspot handling.

Show tradeoffs. "If we need stronger consistency we'd switch from Cassandra to Postgres + replicas, at cost of write scalability."

---

## 7. Step 7 — Wrap up (5 min)

- Bottlenecks: where does it break?
- Scaling: how to handle 10× growth?
- Failure modes: what if cache fails? DB primary fails?
- Future improvements you'd add given more time.

---

## 8. The "show your numbers" rule

Throughout, drop numbers:
- "We have 200M DAU; ~115k QPS reads; cache hits at 90% means ~ 12k QPS to DB."
- "1 Postgres node ~ 5k QPS — we need 3 read replicas + sharding."
- "Tweet object ~1KB; 100M/day = 36 TB/year (plus images at ~ 200 TB)."

This signals seniority. Without numbers you're hand-waving.

---

## 9. Common patterns in HLD answers

Most HLD case studies use a similar shape:
- LB → API → Service tier → DB cluster.
- Cache layer (Redis).
- CDN for static.
- Object store (S3) for blobs.
- Queue (Kafka) for async work.
- Search (Elasticsearch) for text queries.
- Worker pool consuming queue.

Tweak the *parameters* per case (sharding, consistency, fan-out style).

---

## 10. Aspects to know

- [x] The 6-step template
- [x] Asking clarifying questions before designing
- [x] Quick estimation in section 2
- [x] API contract before data model
- [x] Drawing the architecture cleanly
- [x] Picking 1–2 deep dives wisely
- [x] Wrapping with bottlenecks + scaling story

---

**Next:** [31-hld-url-shortener](../31-hld-url-shortener/)
