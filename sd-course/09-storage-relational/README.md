# 09 — Relational Databases (Postgres / MySQL)

> Goal: design schemas, write efficient queries, read EXPLAIN, decide indexing.

---

## 1. ACID

- **Atomicity**: all-or-nothing transactions.
- **Consistency**: invariants (constraints) hold before and after.
- **Isolation**: concurrent transactions don't see each other's intermediate states.
- **Durability**: committed data survives crashes.

These are guaranteed by relational DBs (Postgres, MySQL, etc.). Costs throughput compared to NoSQL.

---

## 2. Isolation levels

In SQL standard:

| Level | Reads can see |
|---|---|
| **Read uncommitted** | Uncommitted writes (dirty reads) |
| **Read committed** | Only committed; but next read may see different value (non-repeatable read) |
| **Repeatable read** | Same row reads same; but new rows may appear (phantom reads) |
| **Serializable** | As if transactions ran one-by-one |

Postgres default is **read committed**. MySQL default is **repeatable read**.

Most apps work fine on read-committed. Higher levels reduce concurrency.

---

## 3. Schema design — normalization

Normal forms (1NF–5NF). In practice, target **3NF**:
- 1NF: no repeating groups; atomic columns.
- 2NF: every non-key column depends on the *whole* primary key.
- 3NF: no transitive dependencies — non-key cols depend only on key.

Then **denormalize** strategically for performance (duplicate fields, materialized aggregates) when JOINs become a bottleneck.

---

## 4. Indexes

A B-tree index on column `c`:
- Speeds up `WHERE c = ?`, `WHERE c < ?`, `ORDER BY c`.
- O(log n) lookup vs O(n) full scan.
- Costs: write amplification, storage.

Composite index `(a, b, c)`:
- Useful for queries on `a`, `(a, b)`, `(a, b, c)`.
- Useless for queries only on `b` or `c`.

Other index types:
- **Hash**: O(1) for equality only; not for range. Postgres has hash indexes; rarely best.
- **GIN/GiST** (Postgres): for full-text search, geometry, arrays.
- **Bitmap**: for low-cardinality columns; common in analytic DBs.

Index every foreign key. Index columns in `WHERE` of frequent queries. Don't over-index — write performance.

---

## 5. EXPLAIN — read the query plan

```sql
EXPLAIN ANALYZE SELECT * FROM orders WHERE user_id = 42;
```

Look for:
- **Seq Scan** (full table scan) — usually bad on large tables.
- **Index Scan** — using index, good.
- **Bitmap Heap Scan** — using bitmap index, good for combined predicates.
- **Hash Join** vs **Merge Join** vs **Nested Loop** — which join method.

Lots of seq scans on big tables → add indexes or fix predicates.

---

## 6. Common patterns

### 6.1 Pagination

`LIMIT N OFFSET M` is correct but slow at high offset (must skip M rows). Better: cursor-based — `WHERE id > $last_seen ORDER BY id LIMIT N`.

### 6.2 Soft delete

Add `deleted_at TIMESTAMP NULL` column. Queries filter `WHERE deleted_at IS NULL`. Index on it for selectivity.

### 6.3 Audit log / event sourcing

Append-only `events` table; `state` derived. Trade: more storage; full history. Module 22.

### 6.4 Read replicas

Master + read replicas. Writes to master; reads to any. Replicas are async → reads may be stale.

For "read your writes", route the user's reads to master for a short window after their write.

---

## 7. Schema migration

Production DB schema changes: use a migration tool (Flyway, Liquibase, db-migrate, sqlx-cli).

Rules:
- **Backward-compatible** changes only during deploys (add column nullable; don't drop until all clients updated).
- **Big changes** done online (add column, backfill, swap, drop) — hours/days, not seconds.

---

## 8. Database connection pooling

Each DB connection costs server memory. Don't open one per request.

Use a connection pool (HikariCP for JVM, sqlx pool for Rust, pgbouncer in front of Postgres). Tune `max_connections` per app instance × instances ≤ DB's max connections.

---

## 9. When to NOT use a relational DB

- Massive scale (10⁹+ rows, 100k+ writes/sec) without easy sharding → consider NoSQL or NewSQL (Cockroach, Spanner, TiDB).
- Schema changes constantly → document store (MongoDB).
- Time-series at huge scale → InfluxDB, TimescaleDB.
- Graph traversal → Neo4j.

For 90% of apps, Postgres handles it.

---

## 10. Aspects to know

- [x] ACID
- [x] Isolation levels
- [x] Normalization (and when to denormalize)
- [x] Indexes (B-tree, hash, GIN; composite key order)
- [x] EXPLAIN ANALYZE
- [x] Cursor pagination
- [x] Read replicas; replication lag
- [x] Connection pooling
- [x] Schema migrations
- [x] When NoSQL beats SQL

---

**Next:** [10-storage-nosql](../10-storage-nosql/)
