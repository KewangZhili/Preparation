# 14 — Blob / Object Storage (S3, GCS)

> Goal: store huge unstructured data (images, video, backups, ML models) cheaply and durably.

---

## 1. The model

Object stores: keyspace → blob. Each object has:
- A **key** (path-like string).
- A **body** (binary).
- **Metadata** (content-type, size, ETag, custom headers).
- **Storage class** (standard, infrequent access, archive).

S3 / GCS / Azure Blob Storage are the canonical implementations.

Properties:
- **Highly durable** (S3: 11 nines = 99.999999999%).
- **Highly available** (4–5 nines for serving).
- **Eventually consistent** historically; S3 is now strongly consistent for read-after-write since 2020.
- **Inexpensive** ($0.02/GB/mo for S3 standard).

Limitations:
- Per-object size limit (5 TB for S3).
- No filesystem semantics (no rename; rename = copy + delete).
- No partial updates (replace whole object).
- Latency: ~ 50–200 ms per request to fetch metadata or first bytes.

---

## 2. Use cases

- **User-generated content**: profile photos, video uploads, attachments.
- **Static website assets**: HTML, JS, CSS (often fronted by CDN).
- **Backups and snapshots**: DB dumps, log archives.
- **Data lake**: raw analytics data; processed by Spark / Athena.
- **ML model artifacts**: trained models, checkpoints.

---

## 3. Common patterns

### 3.1 Direct upload from client

```
Client → API server: "I want to upload an image"
API server: generates pre-signed S3 URL, returns it
Client: PUTs the file directly to S3 (bypassing your API)
Client → API server: "uploaded", here's the key
API server: stores key in DB
```

Saves your servers from being a bottleneck for large file uploads.

### 3.2 CDN in front

S3 → CloudFront / CDN → user. CDN caches popular objects at edge; origin pulls only on miss.

### 3.3 Lifecycle policies

Auto-transition objects:
- 30 days old → Standard-IA (Infrequent Access; cheaper).
- 90 days old → Glacier (archive; minutes to hours to retrieve).
- 7 years old → Delete.

Saves cost for "we keep everything but rarely look at old stuff".

---

## 4. Pricing

S3 charges:
- Storage per GB-month (varies by class).
- PUT/POST requests (a few cents per 10k requests).
- GET requests (cheap, fractional cents).
- Data transfer **out** to internet (significant — $0.05–$0.09 per GB).
- Data transfer between regions (significant).

Inside the same region, transfers are free. Design to keep traffic local.

For a video service serving 1 PB/month out: $50k–$90k/month *just in egress*. CDN + caching is mandatory.

---

## 5. Versioning, encryption, access

- **Versioning**: enable on bucket; every PUT creates a new version. Recover from accidental deletes.
- **Encryption**: at-rest (SSE-S3 / KMS / customer-managed), in-transit (TLS).
- **IAM policies / bucket policies**: control who can read/write.
- **Pre-signed URLs**: temporary access tokens for direct read/write.

For PII / regulated data, use KMS-managed keys + audit logging.

---

## 6. When NOT to use object store

- **Tiny objects with frequent updates** — too much overhead per op. Use a DB.
- **Filesystem semantics required** — use EFS/NFS or a real filesystem.
- **Sub-50ms reads of small data** — too slow. Cache or use Redis.

---

## 7. Aspects to know

- [x] Object store model (key → blob + metadata)
- [x] Durability vs availability numbers
- [x] Direct-from-client upload via pre-signed URLs
- [x] CDN integration
- [x] Lifecycle policies (storage classes)
- [x] Pricing dimensions (storage, requests, egress)
- [x] Versioning, encryption, access control
- [x] When NOT to use object stores

---

**Next:** [15-storage-data-warehouses](../15-storage-data-warehouses/)
