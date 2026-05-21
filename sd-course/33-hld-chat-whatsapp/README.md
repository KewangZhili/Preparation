# 33 — HLD: Chat / WhatsApp

## 1. Requirements

**Functional:**
- 1:1 messaging.
- Group chat (~ 250 members typical).
- Sent / delivered / read receipts.
- Online presence.
- Push notifications when offline.
- (Bonus) Voice / video, end-to-end encryption.

**Non-functional:**
- 2B+ users globally.
- 100B messages/day.
- < 500ms delivery to online users.
- Persistent (no message loss).

---

## 2. Estimates

- 100B messages/day → ~ 1.2M msg/sec avg, ~ 5M peak.
- Storage per message: ~ 200 B (incl metadata); 100B/day × 200 = 20 TB/day text-only.
- Concurrent online users: ~ 500M peak. Each holds a WebSocket.

---

## 3. API (rough)

```
WebSocket connection: persistent
   client → server: { type: "send", to: userId, body: "..." }
   server → client: { type: "incoming", from: userId, body: "..." }
   server → client: { type: "delivered", msgId, at: ... }
   server → client: { type: "read", msgId, at: ... }
```

REST for non-realtime: get message history, manage contacts.

---

## 4. Data model

```
users(id, name, phone, last_seen_at)
messages(id, conv_id, sender_id, body, sent_at, delivered_at?, read_at?)
conversations(id, type=1to1|group, participants[])
```

`messages` is the huge table. Partition by `conv_id`; cluster by `sent_at`.

---

## 5. Architecture

```
Client (mobile / web) ↔ WebSocket gateway pool (stateful — connection per user)
                                  ↓
                         [Routing service] — looks up which gateway holds receiver's connection
                                  ↓
                         [Message DB (Cassandra)]
                                  ↓
                         [Push notification service for offline users]
```

Plus:
- Redis pub/sub for inter-gateway messaging.
- Kafka for analytics + audit.
- Object store (S3) for media (images, videos in messages).

---

## 6. The connection layer (WebSockets)

Each user holds 1 WebSocket connection to a gateway. Gateways are stateful (connection per user).

Connection state stored in Redis: `user:42 → gateway:7`. When gateway-3 wants to send to user-42, it looks up the gateway, sends via Redis pub/sub or RPC.

For 500M concurrent: ~ 500k connections per gateway × 1000 gateways. Or larger gateways with optimized C++/Rust connection servers.

---

## 7. Message flow

User A sends to User B (online):
1. A's WebSocket sends `{to: B, body: ...}`.
2. Gateway (G_A) writes to Cassandra (durable).
3. G_A looks up B's gateway: G_B.
4. G_A → G_B via pub/sub: "deliver this msg to B".
5. G_B sends WebSocket frame to B's connection.
6. B's client ACKs receipt → writes `delivered_at` to message.
7. When B opens chat → reads in client → ACKs → writes `read_at`.

If B is offline:
- Step 3: B has no active gateway.
- Push notification service fires (APNS, FCM).
- B's app wakes, fetches new messages.

---

## 8. Group chat

Same pattern, but step 3 fans out to N members.

For groups with 1000+ members: pre-compute member list; push to each via routing service.

---

## 9. Storage and pagination

`messages` table: ~ 7 PB/year of text. Use Cassandra / Bigtable, sharded by `conv_id`.

Read: `SELECT * FROM messages WHERE conv_id = ? ORDER BY sent_at DESC LIMIT 50` → very fast (single partition).

For history scroll-back: cursor-based pagination on `(sent_at, msg_id)`.

---

## 10. Presence

Naive: when WebSocket connects, mark user online; when disconnects, offline.

Hard part: "last seen" granular. Heartbeat every 30s; gateway updates Redis: `last_seen:42 = now`. On disconnect, mark `last_seen` = now.

For "is friend online" UI: pull every N seconds, or push on state change via pub/sub.

---

## 11. End-to-end encryption (sketch)

Each user has a key pair. Messages encrypted client-to-client; server stores ciphertext only.

WhatsApp uses Signal protocol (Double Ratchet) for forward secrecy. Server can't decrypt; can't search content.

---

## 12. Push notifications

For offline users:
- iOS: APNS.
- Android: Firebase Cloud Messaging (FCM).
- Service connects to providers; sends notification with msg preview.

---

## 13. Bottlenecks

- **Connections per gateway**: tune kernel limits, use efficient async stacks.
- **Fan-out for large groups**: limit group sizes; or use smarter fan-out.
- **DB write rate**: 1M+ writes/sec. Cassandra scales out; partition keys must distribute.
- **Push notification provider rate limits**: bulk APIs; backoff.

---

## 14. Failure modes

- **Gateway dies**: clients reconnect; routing entries expire (TTL). Re-register.
- **DB partition failure**: replica takes over; brief unavailability.
- **Network partition**: client buffers messages; sync on reconnect.

---

## 15. Trade-offs

- Strong vs eventual consistency: strong for "delivered" receipts; eventual for "last seen".
- Latency: WebSocket gives ms-level delivery; sub-second target.
- Cost: persistent connections aren't free; trade with HTTP polling for low-traffic users? Usually no.

---

**Next:** [34-hld-uber-cab](../34-hld-uber-cab/)
