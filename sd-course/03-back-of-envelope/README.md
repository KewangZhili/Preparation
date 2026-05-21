# 03 — Back-of-Envelope Estimation

> Goal: derive realistic numbers for any system in 5 minutes. The single biggest signal in HLD interviews.

---

## 1. The constants you should know

- **1 day = 86 400 ≈ 10⁵ seconds.**
- 1 month ≈ 2.5 × 10⁶ s.
- 1 year ≈ 3 × 10⁷ s.

- **1 KB = 10³ B; 1 MB = 10⁶; 1 GB = 10⁹; 1 TB = 10¹².**

- **Single byte multipliers**:
  - 1 char = 1 B
  - 1 int = 4 B
  - 1 long = 8 B
  - 1 short tweet ≈ 100 B
  - 1 small image ≈ 200 KB
  - 1 audio clip ≈ 1 MB
  - 1 720p min of video ≈ 50 MB; 1080p ≈ 100 MB; 4K ≈ 400 MB

- **Network bandwidth**:
  - Home: 100 Mbps
  - Modern data center: 10–100 Gbps per server
  - WAN: 100 Mbps – 1 Gbps per link

- **Storage costs (rough, 2024)**:
  - SSD: $0.10/GB/month (cloud)
  - Object store (S3): $0.023/GB/month
  - Compute (small instance): $50–100/month
  - 1 large compute instance: $500/month

---

## 2. The standard estimation flow

For any system, derive in this order:

1. **Daily Active Users (DAU)** — what's plausible? 1 million? 100 million?
2. **Operations per user per day** — reads, writes.
3. **Operations per second** — average and peak.
4. **Storage per operation** — bytes per write.
5. **Total storage** = DAU × ops/day × bytes/op × retention.
6. **Bandwidth** = ops/sec × bytes/op.
7. **Memory for caching** = hot fraction × total data.

Then size the system from these numbers.

---

## 3. Worked example — Twitter / X

**Requirements (assumed):**
- 200M DAU.
- Each user writes 0.5 tweets/day on average → 100M tweets/day.
- Each user reads 50 timelines/day → 10B reads/day.
- Tweet size: 280 chars + metadata ≈ 1 KB (text) or 50 KB if image attached (10% have images).

**Compute:**
- Writes/sec average = 100M / 86400 ≈ **1.2k QPS**.
- Writes/sec peak (3×) ≈ **3.6k QPS**.
- Reads/sec average = 10B / 86400 ≈ **115k QPS**.
- Reads/sec peak (3×) ≈ **350k QPS**.

**Storage/year:**
- Tweets: 100M/day × 1 KB × 365 = ~36 TB/year (text only).
- Images: 100M × 10% × 50 KB × 365 = ~180 TB/year.
- Total ~ 200 TB/year, growing.

**Bandwidth:**
- Read bandwidth peak = 350k QPS × 1 KB ≈ **350 MB/sec** = **2.8 Gbps**.

**Cache:**
- 20% of users (40M) account for 80% of reads. Cache their timelines (~50 MB each? heavy estimate). Probably ~ 1 TB hot cache.

These are *rough but defensible*. The interviewer wants to see you connect numbers to architectural choices.

---

## 4. Mental shortcuts

- **DAU × hourly factor → QPS**: `DAU × queries_per_user / 86400 × peak_factor`. Peak factor ≈ 3 (US business hours) or 2 (evenly spread).
- **Storage doubling rule**: most services grow ~2× year-over-year. Plan for 2 years.
- **80/20 rule for hotness**: 20% of data accounts for 80% of accesses. Cache the 20%.
- **Network in DC ≈ free; cross-DC expensive**: design to keep traffic local.
- **A 1-MB hot working set fits in L3 cache; a 100-MB working set spills to RAM; a 100-GB working set spills to SSD.** This drives caching tier choice.

---

## 5. Common mistakes

- **Forgetting peak factor.** Average rate ≠ peak rate. Always × 3 (or more for spikes).
- **Confusing bits and bytes.** 100 Mbps = 12 MB/sec.
- **Not estimating hot vs cold.** Total storage TB; cache GB.
- **Pricing without scale.** "$10k/month" tells the interviewer you've thought it through.
- **Round wildly.** 1 day = 10⁵ s, not 86400. The 14% off doesn't matter; clarity does.

---

## 6. Practice

Estimate the following from scratch (5 min each):
1. URL shortener: writes/day, reads/day, storage/year.
2. WhatsApp messages: messages/sec peak, daily storage (assume 50% have media).
3. YouTube view: bandwidth needed, storage for 1 year of new uploads.
4. Uber ride: ride volume, GPS samples/sec, real-time location data flow.

Compare answers to module 30+ HLD case studies. You'll see them again.

---

## 7. Aspects to know

- [x] Memorized constants (1 day = 10⁵ s, etc.)
- [x] DAU → QPS derivation
- [x] Storage = DAU × ops/day × bytes/op × retention
- [x] Bandwidth = QPS × bytes/op
- [x] Hot cache sizing (80/20)
- [x] Peak factors
- [x] Mental conversion bits ↔ bytes ↔ Mbps ↔ MB/sec

---

**Next:** [04-networking-osi-tcp-udp](../04-networking-osi-tcp-udp/)
