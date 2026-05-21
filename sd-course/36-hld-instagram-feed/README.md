# 36 — HLD: Instagram Feed + Stories

## 1. Requirements

**Functional:**
- Post photos / videos.
- Follow users.
- Feed: chronological / ranked posts of followees.
- Stories (24h ephemeral content).
- Direct messages (we'll skip; module 33 covers chat).

**Non-functional:**
- 1B+ users; 500M DAU.
- Heavy media: 100B photos / videos.
- < 1s feed load.

---

## 2. Estimates

- DAU 500M, posts/day ~ 100M, story-views ~ 5B/day.
- Feed loads: ~ 5/user/day × 500M = 2.5B/day → ~ 30k QPS avg, ~ 100k peak.
- Photo: 200 KB; video: 5 MB. Storage: ~ 30 PB/year.

---

## 3. Architecture (similar shape to Twitter, with media-heavy emphasis)

Same as Twitter (module 32) for feed, with:
- Media upload directly to S3 via pre-signed URL.
- CDN heavily fronted (almost all reads).
- Image/video processing pipeline (resize, thumbnails, video transcoding).

For stories (24h TTL):
- Separate system: `stories(user_id, story_id, created_at, expires_at = +24h)`.
- TTL-driven cleanup.
- Per-user story timeline cache (Redis with TTL = 24h).

---

## 4. Feed ranking (vs purely chronological)

Modern Instagram uses ML ranking:
- Candidate generation: N most-recent posts from followees.
- Rank by predicted engagement (model scores each candidate).
- Mix in suggested content from non-followees.

This makes the feed less a pure chronological list and more a rec system. Latency budget: 200ms for ranking.

---

## 5. Media pipeline

Upload:
1. Client uploads to S3 via pre-signed URL.
2. Background job: generate thumbnails (multiple sizes), apply filters, transcode video.
3. Store derivatives in S3.
4. CDN warms.

For huge volume, per-region pipelines.

---

## 6. Bottlenecks

Same as Twitter (fan-out, hot users, cache size).

For media: bandwidth at CDN; storage growth in S3 / cold archive.

---

## 7. Trade-offs

- Chronological vs algorithmic: tradeoff of user satisfaction vs engagement metrics.
- Eventually consistent likes / view counts.

---

**Next:** [37-hld-rate-limiter](../37-hld-rate-limiter/)
