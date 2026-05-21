# 05 — HTTP / HTTPS / TLS

> Goal: understand HTTP versions, TLS handshake, cookies, CORS, the headers that matter at scale.

---

## 1. HTTP versions

| Version | Year | Key features |
|---|---|---|
| HTTP/1.0 | 1996 | One request per connection |
| HTTP/1.1 | 1999 | Persistent connections, pipelining (broken in practice), chunked transfer, host header |
| HTTP/2  | 2015 | Binary, multiplexing on one TCP connection, header compression (HPACK), server push |
| HTTP/3  | 2022 | Built on QUIC (UDP), connection migration, faster handshake (0-RTT), no head-of-line blocking |

For services in 2024+, HTTP/2 is the default; HTTP/3 is rolling out at edge / CDN. HTTP/1.1 is still widespread internally.

**Head-of-line blocking** (HOL): in HTTP/1.1 over one TCP connection, request 2 must wait for request 1. HTTP/2 multiplexes — but TCP-level HOL still occurs (one lost packet stalls all streams). HTTP/3 (QUIC) fixes this at the protocol level.

---

## 2. HTTP request anatomy

```
GET /api/users/42 HTTP/1.1
Host: api.example.com
Authorization: Bearer eyJ...
Accept: application/json
User-Agent: Mozilla/5.0 ...
Content-Length: 0

(body)
```

Status codes:
- **2xx**: success. 200 OK, 201 Created, 204 No Content.
- **3xx**: redirect. 301 Moved Permanently, 302 Found, 304 Not Modified.
- **4xx**: client error. 400 Bad Request, 401 Unauthorized, 403 Forbidden, 404 Not Found, 409 Conflict, 429 Too Many Requests.
- **5xx**: server error. 500 Internal, 502 Bad Gateway, 503 Service Unavailable, 504 Gateway Timeout.

---

## 3. HTTPS = HTTP over TLS

TLS provides:
- **Confidentiality** (encryption).
- **Integrity** (tamper detection).
- **Authentication** of the server (via cert chain).

Modern TLS: 1.3. Older: 1.2 (acceptable), 1.0 / 1.1 (deprecated).

### 3.1 The TLS handshake (TLS 1.3)

```
Client → Server: ClientHello (supported ciphers, key share)
Server → Client: ServerHello (chosen cipher), Certificate, KeyExchange, Finished
Client → Server: Finished
Encrypted application data flows.
```

TLS 1.3 = 1 RTT (down from 2 in 1.2). With "0-RTT" resumption, can send data with the very first packet (with replay-attack risks).

### 3.2 Certificates and CAs

Server cert is signed by a Certificate Authority (CA) that's pre-trusted by the client (browsers ship a list).
Cert chain: server → intermediate CA → root CA. Browser verifies each link.

**Let's Encrypt** — free, automated CA. Most modern services use it via ACME.

**mTLS** (mutual TLS) — client also presents a cert. Used for service-to-service auth in microservices.

---

## 4. Cookies

`Set-Cookie: sessionId=abc123; Domain=example.com; Path=/; Secure; HttpOnly; SameSite=Strict; Max-Age=3600`

- **`Secure`** — only sent over HTTPS.
- **`HttpOnly`** — JavaScript can't access (defends against XSS).
- **`SameSite`** — `Strict` (only same-site); `Lax` (some cross-site for top-level GET); `None` (any; requires `Secure`).
- **`Domain` / `Path`** — scope.

---

## 5. CORS — Cross-Origin Resource Sharing

Browsers enforce **same-origin policy**: JS from `a.com` can't directly read responses from `b.com`. CORS lets `b.com` opt in.

Server sends:
```
Access-Control-Allow-Origin: https://a.com
Access-Control-Allow-Methods: GET, POST
Access-Control-Allow-Headers: Authorization, Content-Type
Access-Control-Allow-Credentials: true
```

For non-simple requests, the browser sends a **preflight `OPTIONS`** request first.

Most CORS bugs: forgetting `Access-Control-Allow-Origin` or returning `*` when credentials are involved (rejected by browser).

---

## 6. Caching at the HTTP layer

```
Cache-Control: max-age=3600, public, immutable
ETag: "abc123"
Expires: ...
```

- **`Cache-Control: max-age=N`** — cacheable for N seconds.
- **`ETag`** — opaque version identifier; client sends `If-None-Match: "abc123"`; server responds 304 if unchanged.
- **`Last-Modified` / `If-Modified-Since`** — older mechanism, same idea.

CDNs use these heavily.

---

## 7. Important headers at scale

- **`X-Forwarded-For` / `X-Real-IP`** — original client IP through proxies/LBs.
- **`Host`** — virtual host on shared servers.
- **`Connection: keep-alive`** — reuse connections.
- **`Content-Encoding: gzip / br`** — compressed bodies.
- **`Accept-Encoding`** — client capabilities.
- **`Accept-Language`** — internationalization.
- **`Authorization: Bearer ...`** — JWT.
- **`User-Agent`** — client identifier; widely abused.
- **`Strict-Transport-Security` (HSTS)** — force future HTTPS-only.

---

## 8. Aspects to know

- [x] HTTP versions and HOL blocking
- [x] Status codes
- [x] HTTPS / TLS handshake
- [x] Certificates, mTLS
- [x] Cookies (HttpOnly, SameSite, Secure)
- [x] CORS
- [x] HTTP caching headers
- [x] Important production headers

---

**Next:** [06-networking-dns-cdn](../06-networking-dns-cdn/)
