# 38 — HLD: Payment System

## 1. Requirements

**Functional:**
- Process payments via cards, bank, wallet.
- Track transactions (success, failure, pending).
- Refunds, partial refunds.
- Reconciliation against payment processor.
- Anti-fraud.

**Non-functional:**
- **Strong consistency** (no double-charge, no lost payment).
- High availability.
- PCI-DSS compliance.

---

## 2. Estimates

- 100k payments/sec at peak (e-commerce flagship).
- Each payment: ~ 1 KB of metadata.
- Storage: 100k × 86400 × 365 × 1 KB ≈ 3 PB/year (overestimate; most volumes lower).

---

## 3. API

```
POST /charges  Idempotency-Key: ...
{
    amount, currency, source: card_token, customer
}
→ { id, status: succeeded|failed|pending }
```

---

## 4. Architecture

```
Client → API (Idempotency check) → Charge service
                                      ↓
                                  Vault (tokenize card; PCI scope)
                                      ↓
                                  Payment processor (Stripe / Braintree / direct bank)
                                      ↓
                                  Postgres (transactions table — ACID)
                                      ↓
                                  Kafka (events for fraud, ledger, analytics)
                                      ↓
                                  Ledger service (double-entry bookkeeping)
                                      ↓
                                  Reconciliation worker (compare vs processor every day)
```

---

## 5. Idempotency (critical)

Payments MUST be idempotent. Client supplies `Idempotency-Key`:
- First call: process, store result keyed by idempotency key.
- Retry: return cached result; no duplicate charge.

Module 18.

---

## 6. State machine

Transaction states:
- `created` → `pending` → `succeeded` / `failed` / `cancelled`.
- Possible reversal: `refunded` / `partially_refunded`.

Each state transition logged with timestamp + reason. Audit trail mandatory.

---

## 7. ACID requirement

Use Postgres (or similar) for the transactions table. Every charge wrapped in a transaction:

```sql
BEGIN;
INSERT INTO transactions (...) VALUES (...);
INSERT INTO ledger_entries (...) VALUES (...);
INSERT INTO outbox (event_type, payload) VALUES ('PaymentCreated', ...);
COMMIT;
```

Outbox publishes event after commit (module 18).

---

## 8. Double-entry ledger

Every transaction = balanced debit + credit:
```
Debit  cash account (+100)
Credit user account (+100)   total = 0
```

For each financial move, two entries that sum to zero. The ledger is the source of truth for "how much money is in account X".

---

## 9. Reconciliation

Daily / hourly job:
- Pull all transactions from payment processor's API.
- Compare to local ledger.
- Flag mismatches → manual review.

Some transactions may be in flight at boundary; handle states.

---

## 10. Anti-fraud

Real-time scoring:
- Velocity checks (too many txns from one card / IP in short window).
- Geo-mismatch (card issued in US, IP in Russia).
- ML-based fraud score.

If score > threshold → manual review or block.

---

## 11. Bottlenecks

- **Payment processor latency** (~ 500ms to 2s). Use async pattern: charge initiated, return `pending`, poll for final result.
- **DB write rate**: shard by customer_id.
- **PCI scope**: card data only in vault; tokenize and forget.

---

## 12. Failure modes

- **Processor down**: queue charge for retry; client sees `pending`. After timeout, return `failed`.
- **DB down**: refuse new charges; show user-friendly error. Charges NOT lost (replay from queue when DB up).
- **Network partition mid-charge**: idempotency key handles retries.

---

## 13. Trade-offs

- Synchronous (wait for processor) vs async (return pending). Most modern APIs are sync for cards (~ 1s), async for bank transfers.
- Strong consistency on ledger always.

---

**Next:** [39-hld-search-autocomplete](../39-hld-search-autocomplete/)
