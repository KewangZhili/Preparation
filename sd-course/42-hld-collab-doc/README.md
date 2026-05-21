# 42 — HLD: Collaborative Document (Google Docs)

## 1. Requirements

**Functional:**
- Multi-user real-time editing of documents.
- Cursors of others visible.
- Persistent storage; offline edits sync later.
- Permissions: view / comment / edit.

**Non-functional:**
- 100M docs; 10M concurrent users.
- < 100ms remote-edit visibility.
- Conflict-free merges.

---

## 2. The hard problem: concurrent edits

User A and B both type at position 5 simultaneously. Both edits must be merged consistently.

Two main techniques:
- **OT (Operational Transformation)**: transform operations against each other to maintain intent. Used by Google Docs historically.
- **CRDT (Conflict-free Replicated Data Type)**: data structures that always merge cleanly without coordination. Used by Figma, Yjs, Automerge.

CRDTs are simpler; OT requires central server. Both used in production.

---

## 3. Architecture

```
Client A (CRDT lib)  ↔  WebSocket  ↔  Document server (per-doc)  ↔  Storage (Postgres / Spanner)
Client B (CRDT lib)  ↔                                               (snapshots + ops log)
                                              ↓
                                    Other doc-servers (via Redis pub/sub / Kafka)
                                              ↓
                                    Operational/Audit log → S3
```

---

## 4. Per-document affinity

Each open document has a primary server (consistent hash). All clients connecting to that doc are routed there.
- Reduces coordination across servers.
- Hot docs: shard within (multiple primary replicas with conflict resolution).

---

## 5. Persistence

- **Snapshot** every N edits or N seconds.
- **Op log** between snapshots.
- On reconnect: download last snapshot + op log to current.

Compaction: periodically discard old ops once snapshot covers them.

---

## 6. Offline edits

Client buffers ops while offline. On reconnect, sync:
- Send local ops.
- Receive remote ops since last sync.
- Apply transforms / CRDT merge.
- Resulting state matches everyone else's.

---

## 7. Cursor / presence

Each user broadcasts cursor position. Server fans out to other connected users via WebSocket.

Lightweight; not persisted.

---

## 8. Bottlenecks

- Per-document coordination: a viral doc with 1000+ concurrent editors hits the limit. Most docs have < 10 concurrent editors so it's fine.
- Snapshot generation cost.

---

## 9. Failure modes

- Doc server fails: another takes over (route via consistent hash); clients reconnect.
- Client offline mid-edit: buffer; sync on reconnect.

---

## 10. Trade-offs

- OT: efficient, complex.
- CRDT: simpler, slightly larger storage.

For most modern apps: CRDT (Yjs / Automerge libraries are mature).

---

**Next:** [43-lld-fundamentals](../43-lld-fundamentals/)
