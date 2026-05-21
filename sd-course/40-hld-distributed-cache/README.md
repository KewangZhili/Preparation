# 40 — HLD: Distributed Cache (Redis Cluster style)

## 1. Requirements

- O(1) get/set on a key.
- Horizontal scale (TBs of data).
- High availability — survive node failure.
- Consistent hashing for minimal disruption on add/remove nodes.
- Optional persistence.

---

## 2. The cluster topology

```
[Coordinator / Cluster Manager]
       │
       ├── Shard 1: Master + Replica
       ├── Shard 2: Master + Replica
       ├── Shard 3: Master + Replica
       └── ... N shards
```

Each shard owns a range of hash slots (Redis: 16384 slots). Master serves writes; replicas serve reads / take over on failover.

---

## 3. Consistent hashing

(Module 16.) Hash keys onto a ring; assign slots to nodes. Adding / removing node moves only `1/N` of keys.

In Redis Cluster:
- Keys hashed → slot 0..16383.
- Slots distributed across masters.
- Resharding moves slots between masters online.

---

## 4. Client-side routing

The cluster doesn't have a single entry point. Clients:
- Get slot map at connection time.
- For each command, hash key → slot → master node → send directly.
- On `MOVED redirect` (resharding), refresh slot map.

This avoids a proxy bottleneck. Most Redis clients support cluster mode.

---

## 5. Replication

Each master has 1+ replicas. Asynchronous by default — reads from replicas may be stale.

On master failure:
- Cluster detects (gossip protocol).
- Promotes replica.
- Other masters update slot map.
- Failover takes seconds.

---

## 6. Persistence

- **RDB**: periodic snapshot (every N min). Fast load on restart.
- **AOF (Append-Only File)**: log every write op. Slower load; less data loss.

Many setups: RDB hourly + AOF (fsync every second).

---

## 7. Eviction

When memory full:
- **noeviction**: return error (default, but bad for caching).
- **allkeys-lru / allkeys-lfu**: evict any LRU/LFU key.
- **volatile-***: evict only keys with TTL set.

For caches, allkeys-lru.

---

## 8. Hot key problem

Single key receiving disproportionate traffic → one shard saturated.

Mitigations:
- **Replicate the key**: store the same value in N keys (`key:0`, `key:1`, ...); client picks random suffix on read.
- **Local cache layer**: app-server caches hot key locally for ms; absorbs reads.
- **Request coalescing**: only one outstanding request per hot key per server.

---

## 9. Multi-key operations

In Redis Cluster, `MGET / MSET` only work if all keys hash to the same slot. Use **hash tags**:
```
SET {user:42}:profile "..."
SET {user:42}:cart    "..."
MGET {user:42}:profile {user:42}:cart   # both in same slot
```

Hash tags `{...}` force specific keys to the same slot.

---

## 10. Architecture diagram

```
Application servers
       ↓ (Redis Cluster client)
   Master  ↔  Replica  (gossip with peers)
   Master  ↔  Replica
   Master  ↔  Replica
       ↑
   Cluster manager / Sentinel for failover
```

---

## 11. Bottlenecks

- Slot resharding during traffic peaks: do off-peak, slowly.
- Cross-DC replication is async: brief data loss possible.
- Single shard's CPU: ~ 100k QPS limit per master.

---

## 12. Failure modes

- **Master fails**: replica promoted; brief unavailability for that shard's writes.
- **Replica lags**: reads return stale; tolerable for caches.
- **Cluster split-brain**: unlikely with quorum-based promotion.

---

**Next:** [41-hld-notification-service](../41-hld-notification-service/)
