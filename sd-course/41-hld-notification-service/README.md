# 41 — HLD: Notification Service

## 1. Requirements

**Functional:**
- Send notification via email, push (APNS/FCM), SMS, in-app.
- Per-user channel preferences.
- Templates (parameterized).
- Delivery status tracking.
- Throttling per user (don't spam).

**Non-functional:**
- 100M notifications/day.
- < 5s latency for transactional (e.g., 2FA code).
- Survive provider outages.

---

## 2. Architecture

```
Producer service → Kafka (topic: notifications)
                         ↓
                   Notification service (consumer)
                         ↓
                   Per-user preferences (DB lookup)
                         ↓
                   Channel routing
                  ┌───────┼─────────┬────────────┐
                  ▼       ▼         ▼            ▼
                Email    Push      SMS         In-app
              provider  (APNS/    (Twilio)    (push to
              (SES /    FCM)                  user's WS or
              SendGrid)                       store in DB)
                         ↓
                   Status tracking (per-message: sent / delivered / failed)
                         ↓
                   Retry queue for failures
```

---

## 3. Templates

Stored in DB; parameterized:
```
template_id: "welcome_email"
subject: "Welcome, {{name}}!"
body: "Hi {{name}}, ..."
```

When producer publishes notification: `{ template_id, params: {...}, channels: [email, push] }`.
Notification service renders.

---

## 4. Per-user preferences

Each user has settings: which channels for which event types. Lookup in DB / cache.

Example:
- Marketing: email opt-in only.
- Critical (2FA, security): all channels.
- Social (likes, follows): in-app only.

---

## 5. Throttling / batching

Don't spam:
- Aggregate similar notifications (e.g., "3 new likes" instead of 3 messages).
- Cap per-user-per-hour.
- Quiet hours (no push 11pm–7am local time).

For email digests: aggregate over a window (e.g., 1 hour), send a single summary.

---

## 6. Provider failover

If primary email provider down → switch to secondary.
- Retry queue with exponential backoff.
- Health-check providers periodically.
- Track per-provider success rates.

---

## 7. Idempotency

Each notification has an idempotency key. Don't deliver twice on retry.

---

## 8. Status tracking

Each delivery has a state machine:
```
queued → sending → sent → delivered (provider callback)
                       └─→ failed
```

Webhooks from providers update state. Stored in DB with TTL (e.g., 30 days).

---

## 9. Real-time vs batch

- **Real-time**: 2FA codes, password reset. Latency-critical. Synchronous-ish (publish + wait for ack).
- **Batch**: marketing campaigns. Throttled, prioritized lower.

Separate queues / consumers for each priority.

---

## 10. Bottlenecks

- Provider rate limits (SES: 10k/sec per region; SMS: per-country limits).
- Per-user throttle state — store in Redis with TTL.
- Hot users with many notifications: prioritize.

---

## 11. Failure modes

- Provider down: retry queue with exponential backoff, fall back to alt provider.
- DB down: queue notifications; replay when up.
- User opted out mid-flight: drop pending notifications matching their opt-out.

---

**Next:** [42-hld-collab-doc](../42-hld-collab-doc/)
