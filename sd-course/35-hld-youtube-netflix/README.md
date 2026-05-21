# 35 — HLD: YouTube / Netflix

## 1. Requirements

**Functional:**
- Upload video.
- Stream video at multiple qualities.
- Metadata: titles, comments, likes, views.
- Search and recommendations.
- Live streaming (YouTube Live, hard mode).

**Non-functional:**
- 2B users.
- 1B hours of video watched/day.
- < 500ms time-to-first-frame.
- Global geographic distribution.

---

## 2. Estimates

- 500h video uploaded per minute (YouTube). 720k hours/day.
- 1080p ~ 100 MB/min. 720k h × 60 min × 100 MB ≈ 4.3 PB/day uploaded.
- Watched: 1B hours/day × ~10 Mbps avg = ~10 PB/sec sustained globally? No — that's the *total*. Per region peak: tens of Tbps. **CDN absorbs almost all of this.**

---

## 3. API

```
POST /videos/upload-url   → returns pre-signed S3 URL
POST /videos              → metadata after upload
GET  /videos/:id/manifest → HLS / DASH manifest
GET  /search              → results
```

---

## 4. Architecture

```
Uploader → API → Pre-signed S3 URL → S3 (raw video)
                                          ↓ event
                                    Encoding service (Kafka job)
                                          ↓
                                    Multiple resolutions: 240p, 480p, 720p, 1080p, 4K
                                          ↓
                                    Stored in S3 (origin)
                                          ↓
                                    Pushed to CDN (Akamai, Cloudflare, custom Open Connect for Netflix)
                                          ↓
                                    Manifest service (HLS / DASH playlist)
                                          ↓
                                    User streams chunks from nearest CDN edge
```

Plus:
- Metadata DB (Postgres / Spanner): title, owner, description, view count.
- Search index: Elasticsearch.
- Recommendation engine: ML pipeline (Spark + TensorFlow).
- Comments / likes service.
- Analytics: Kafka → Druid.

---

## 5. Encoding pipeline

When a video uploads:
1. Stored in S3 raw.
2. Encoding job triggered (Kafka).
3. Workers (FFmpeg-based) transcode to all target resolutions + bitrate ladders.
4. Each variant chunked (~6s segments for HLS).
5. Chunks + manifest uploaded back to S3.
6. CDN warmed for popular regions (predictively for Netflix; lazily for YouTube).

Encoding: ~ realtime per worker × N workers. For 720k hours/day, need ~ 100k worker hours ≈ 4000 GPU/CPU machines running 24/7.

---

## 6. Streaming (HLS / DASH)

Adaptive bitrate streaming:
- Player downloads a manifest listing all variants.
- Picks based on bandwidth, screen size.
- Switches mid-stream as conditions change.

Each chunk is ~ 1 MB; player buffers a few chunks ahead.

CDN caches chunks. Hot videos hit CDN; cache miss to origin S3.

---

## 7. Netflix's Open Connect

Netflix runs its own CDN by placing **Open Connect Appliances (OCAs)** in ISP data centers. Each OCA caches popular Netflix content for that ISP's users — sub-50ms latency, no internet egress for the ISP.

Massive infrastructure, decisive cost advantage.

---

## 8. Recommendation engine

Offline:
- Collect viewing history (Kafka → S3 / Spark).
- Train ML models (collaborative filtering, deep learning).
- Compute candidate sets for each user → store in DB.

Online:
- User opens home page → fetch precomputed recommendations.
- Re-rank with real-time signals (recent watches).

Compound system: 100s of microservices, ML pipelines, A/B tests.

---

## 9. Search

Elasticsearch index of titles, descriptions, tags.
Autocomplete: prefix queries on title (n-gram tokenizer).

---

## 10. Comments / likes

Heavy write volume; eventual consistency tolerable.
- Cassandra: `comments(video_id, comment_id, user_id, text, ts)`.
- Likes: counter; sharded.

Counters at scale: increment local in-memory; flush every N seconds.

---

## 11. Bottlenecks

- **Origin bandwidth**: serve via CDN. CDN miss rate must be < 1%.
- **Encoding queue**: peak uploads cause backlog. Auto-scale workers.
- **DB write rate** for views: aggregate; periodic flush.
- **Comment hotspots**: a viral video gets million comments/hr. Shard by `video_id`.

---

## 12. Failure modes

- **CDN edge fails**: failover to next-nearest edge.
- **Encoding job fails**: retry; if persistent, mark video unplayable.
- **Origin S3 region fails**: serve from cross-region replica (Netflix replicates to multiple regions).

---

## 13. Trade-offs

- Strong consistency on like-count: too expensive. Allow eventually consistent; some race window.
- Per-region replicas vs single-region cheaper but slower.
- Live vs VOD: live is harder (no encoding-ahead; must transcode in real time at low latency).

---

**Next:** [36-hld-instagram-feed](../36-hld-instagram-feed/)
