# 16 — Replication and Partitioning

> Goal: scale storage and reads. Survive failures. The two pillars of distributed databases.

---

## 1. Replication

Each piece of data is stored on multiple nodes. Used for:
- **Availability** — survive node failure.
- **Read scale** — distribute reads across replicas.
- **Latency** — read from a nearby replica.
- **Backup** — implicit copies.

### 1.1 Leader-follower (master-slave) replication

One node accepts writes (leader). Followers receive a stream of changes and apply them.

- **Synchronous replication**: leader waits for at least one follower to ACK before confirming write. Stronger durability; slower writes.
- **Asynchronous replication**: leader confirms immediately; followers catch up. Faster; possible data loss on leader failure.
- **Semi-synchronous**: at least one follower ACKs sync; rest async. Common compromise.

Followers serve reads (with some lag). Used in: Postgres, MySQL, MongoDB.

### 1.2 Multi-leader replication

Multiple nodes accept writes. Used for multi-region setups where each region writes locally.

Trade: **conflict resolution** is hard. Two writers update the same row → which wins?
- Last-Write-Wins (LWW) — simple; loses data.
- Application-specific merge.
- CRDTs — data structures designed to merge without conflict.

### 1.3 Leaderless replication

Any node accepts writes. Quorum-based reads/writes. Used in Cassandra, DynamoDB, Riak.

Tunable consistency:
- **N** = total replicas.
- **W** = writes that must succeed before considered written.
- **R** = reads that must succeed.
- If `W + R > N`, you have read-your-writes guarantee.

---

## 2. Replication lag and consistency

Async replication means: write to leader at T=0, follower applies at T=100ms.

Implications:
- "Read your own write" requires routing reads to leader (or sticky session) for a window.
- Cross-replica consistency is eventual.
- Monitoring **replication lag** is critical (alerts at > 1s typically).

---

## 3. Partitioning (sharding)

Split data across multiple nodes; each node holds a *subset*.

Strategies:

### 3.1 Range partitioning

`id 1..1000 → node A`, `1001..2000 → node B`, etc.

Pro: range queries efficient.
Con: hot range / hot key problem; manual rebalance.

### 3.2 Hash partitioning

`hash(key) mod N → node id`.

Pro: even distribution.
Con: range queries broadcast to all nodes; resharding on N change is painful.

### 3.3 Consistent hashing

Hash keys *and* nodes onto a ring. Each key → first node clockwise.

Adding/removing a node moves only `1/N` of keys (vs `N-1/N` for naive hash mod). Critical for caches and elastic clusters.

```
keys hashed to positions on a ring [0, 2^32)
    ┌─ K1 → next node clockwise → Node A
    │  K2 → ... → Node B
    │
   (ring with N nodes evenly placed; in practice with virtual nodes for evenness)
```

Used in: Memcached client libs, Cassandra, DynamoDB partitioning.

### 3.4 Key partitioning vs document partitioning (wide-column)

Cassandra/DynamoDB: `partition_key` decides node; `clustering_key` orders within partition. Queries within a partition are fast; across partitions slower.

---

## 4. Combining replication and partitioning

Real distributed DBs do both:
- Partition data into N shards.
- Each shard is replicated R times across nodes.
- Each replica is on a different physical node / rack / AZ.

Total nodes: N × R or distributed cleverly.

Cassandra default: 3 replicas per shard, across racks/AZs.

---

## 5. Resharding

Adding capacity:
- **Easy with consistent hashing**: only `1/N` keys move.
- **Hard with naive hash mod**: most keys move.
- **Range partitioning**: split the hot range; rebalance.

Resharding is an operational headache; design with growth in mind.

---

## 6. Aspects to know

- [x] Leader-follower vs multi-leader vs leaderless
- [x] Sync vs async replication; replication lag
- [x] Quorum (N, W, R) for leaderless
- [x] Range vs hash vs consistent hash partitioning
- [x] Combined: shards × replicas
- [x] Resharding strategies
- [x] Hot key problem and mitigations

---

**Next:** [17-consensus-leader-election](../17-consensus-leader-election/)
