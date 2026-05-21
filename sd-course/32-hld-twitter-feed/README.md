# 32 — HLD: Twitter / X Feed

## 1. Requirements

**Functional:**
- Post tweet (text + image / video).
- Follow / unfollow.
- Home timeline: chronological feed of followees' tweets.
- Profile timeline: a user's own tweets.
- Like, retweet (optional).

**Non-functional:**
- 200M DAU.
- < 200ms timeline load.
- High availability.

---

## 2. Estimates

(From module 03.)
- 100M tweets/day → ~ 1.2k writes/sec, peak ~ 4k.
- 10B timeline reads/day → ~ 115k reads/sec, peak ~ 350k.
- Tweet ~ 1 KB text + (10% × 200 KB image).
- Storage tweets/year: ~ 36 TB; images: ~ 70 TB; total ~ 100+ TB/year.
- Followers per user: avg 100; celebrity may have millions.

---

## 3. API

```
POST /tweets { content, media? }
GET  /timeline?cursor=...  → [tweets]
POST /follow/:userId
DELETE /follow/:userId
GET  /users/:id/tweets?cursor=...
```

---

## 4. Data model

```
users(id, name, ...)
tweets(id, user_id, content, media_url, created_at)
follows(follower_id, followee_id, created_at)   PK=(follower_id, followee_id)
```

Indexes: `tweets(user_id, created_at DESC)`, `follows(follower_id)`, `follows(followee_id)`.

For media: store in S3; URL in tweet record.

---

## 5. Architecture (high-level)

```
Client → CDN (static) → LB → API servers
                              ↓
                      Tweet service ─→ Tweet DB (Cassandra: partition by tweet_id, or by user_id)
                              ↓
                      Timeline service ─→ Timeline cache (Redis) ─→ User-specific feed
                              ↓
                      Fan-out worker (Kafka) ─→ pushes new tweets to followers' feeds
```

---

## 6. The big design decision: feed generation

### 6.1 Pull (fan-out on read)

When user reads timeline, query:
```sql
SELECT * FROM tweets
WHERE user_id IN (SELECT followee_id FROM follows WHERE follower_id = ?)
ORDER BY created_at DESC LIMIT 100
```

Pros: simple; no extra storage.
Cons: read-heavy; expensive at scale (joins / queries on every read).

### 6.2 Push (fan-out on write)

When user posts a tweet, write the tweet ID to each follower's per-user feed cache (Redis sorted set, score = timestamp).

```
User A posts tweet T:
  for each follower F of A:
    redis.zadd(feed:F, score=now, value=T_id)
```

When user reads timeline: just `ZREVRANGE feed:F 0 99`. O(1)-ish.

Pros: read fast.
Cons: write expensive (~ avg 100 follower writes per tweet); celebrities (1M followers) cause huge fan-out.

### 6.3 Hybrid (the real Twitter approach)

- **Push** for normal users (< 100k followers).
- **Pull** for celebrities — at read time, merge the user's pushed feed with celebrities' tweets.

This caps the fan-out cost while keeping reads fast.

---

## 7. Deep dive: feed cache

For each user F, maintain a Redis sorted set:
- Key: `feed:F`.
- Members: tweet IDs.
- Scores: tweet creation time.
- Capped at last 1000 tweets (older fall off).

On read, fetch top 100 IDs → fetch tweets in batch from tweet store (or another cache) → return.

Cache size: 200M users × 1000 tweets × 16 bytes ≈ 3 TB. Cluster Redis ~ 30 nodes.

---

## 8. Storage of tweets

- **Hot tweets** (last 30 days): cache.
- **Warm**: Cassandra by tweet ID, replicated.
- **Cold**: archived to S3 (rarely read).

---

## 9. Search / mentions / hashtags

- Index tweets in Elasticsearch (async via Kafka).
- Search query → ES → tweet IDs → fetch tweets.

---

## 10. Bottlenecks

- **Celebrity tweets**: 100M followers × write to each feed = unfeasible. Hybrid (pull at read) solves.
- **Hot feed reads**: cache aggressively (90%+ hit rate).
- **Image / video upload**: direct to S3 via pre-signed URL; metadata to DB.

---

## 11. Failure modes

- **Fan-out worker behind**: timeline lags by minutes for new tweets. Acceptable.
- **Cache loss**: regenerate from DB; expensive but recoverable.
- **DB shard failure**: replica takes over; some lost or delayed writes.

---

## 12. Trade-offs

- Eventually consistent timeline (a follow may not be reflected for seconds).
- Trending topics, recommendations: separate analytics pipeline (Spark + ML).

---

**Next:** [33-hld-chat-whatsapp](../33-hld-chat-whatsapp/)
