# 06 — DNS and CDNs

> Goal: how a hostname turns into bytes from a server. Why the CDN matters for any global service.

---

## 1. DNS — name → IP

When a client wants `api.example.com`:
1. Browser checks its cache.
2. OS / stub resolver checks its cache.
3. ISP's recursive resolver queries:
   - **Root servers** (`.`)
   - **TLD servers** (`com.`)
   - **Authoritative servers** for `example.com`
4. Returns IP, with a TTL.

Records:
- **A** — name → IPv4.
- **AAAA** — name → IPv6.
- **CNAME** — name → another name (alias).
- **MX** — mail exchanger.
- **TXT** — arbitrary text (SPF, DKIM, domain verification).
- **NS** — nameservers for a zone.

DNS uses UDP port 53 (TCP for large responses).

---

## 2. DNS-based routing

Critical at scale:
- **Round-robin DNS** — multiple A records; resolvers pick (sometimes random, sometimes ordered). Crude load balancing.
- **Weighted DNS** — biased response based on weights (Route 53, Cloudflare).
- **GeoDNS / latency-based** — return nearest IP based on resolver location.
- **Health checks** — drop unhealthy IPs.

DNS-based routing is *coarse* (resolver-level, with TTL caching). For finer control, use anycast or L7 load balancing.

**Anycast** — same IP advertised from multiple locations. Routers send packets to the nearest. Used by major CDNs and DNS providers (1.1.1.1, 8.8.8.8).

---

## 3. CDNs — content delivery networks

A CDN caches static content (and increasingly dynamic) at edge locations close to users. Two modes:

- **Pull**: client requests `cdn.example.com/image.jpg`; CDN edge fetches from origin if miss; caches.
- **Push**: origin uploads to CDN; CDN serves directly.

Most use pull (lazy). Push for predictable static (Netflix preloads popular videos to edges before peak hours).

---

## 4. Cache hit/miss

Edge caches static assets keyed by URL + headers (`Vary`).

Cache invalidation:
- **TTL-based**: expires after N seconds.
- **Versioned URLs**: `/static/v123/image.jpg` — change URL when content changes; old entries naturally expire.
- **Purge API**: explicit invalidation. Slow propagation (seconds to minutes).

For dynamic content, use **edge functions** (Cloudflare Workers, Fastly Compute) that run JS / WASM at the edge for personalization.

---

## 5. Why the CDN matters

A user in Tokyo hitting your origin in Virginia:
- Round-trip ~ 200 ms.
- Plus TLS handshake ~ 1 RTT additional.
- Plus content download time over WAN.

Same user hitting CDN edge in Tokyo:
- Round-trip < 10 ms.
- TLS to edge.
- Content from local cache.

For static content this is trivial; for global services it's mandatory.

---

## 6. CDN architecture

```
User → DNS (resolves to nearest edge IP via anycast) → Edge node
                                                          │
                                                          │ (cache miss)
                                                          ▼
                                                       Regional cache
                                                          │
                                                          ▼
                                                       Origin (your server)
```

Multiple cache layers; each adds size and reduces origin pressure.

---

## 7. CDN providers (rough comparison)

- **Cloudflare** — generous free tier, focus on security, edge compute.
- **Fastly** — programmable VCL config; popular with media.
- **Akamai** — enterprise, oldest, big footprint.
- **CloudFront (AWS)**, **Cloud CDN (GCP)** — bundled with cloud infra.

---

## 8. Aspects to know

- [x] DNS resolution path
- [x] DNS record types (A, AAAA, CNAME, MX, TXT, NS)
- [x] DNS-based routing (round-robin, GeoDNS, latency)
- [x] Anycast
- [x] CDN: pull vs push, cache hit/miss
- [x] Cache invalidation (TTL, versioned URLs, purge)
- [x] Edge functions
- [x] Why CDNs are mandatory at global scale

---

**Next:** [07-networking-load-balancing](../07-networking-load-balancing/)
