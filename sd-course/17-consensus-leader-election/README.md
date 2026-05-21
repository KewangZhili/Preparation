# 17 — Consensus and Leader Election

> Goal: how distributed systems agree. Paxos, Raft, gossip — recognize the keyword in problem statements.

---

## 1. The problem

A cluster of N nodes wants to:
- Agree on **who's the leader** (for primary-replica systems).
- Agree on the **order of log entries** (for replicated state machines).
- Agree on a **value** (commit a transaction across replicas).

**Impossibility**: with even one fault and an asynchronous network, deterministic consensus is impossible (FLP theorem). Real systems work around this with timeouts, randomization.

---

## 2. Paxos

Leslie Lamport's classic. Phases:
- **Prepare**: a proposer asks acceptors "can I propose with proposal number n?".
- **Promise**: acceptors promise not to accept proposals < n.
- **Accept**: proposer sends proposal value; acceptors accept if no higher prepare seen.

Variants: Multi-Paxos (for log replication), Fast Paxos.

Notoriously hard to implement correctly. The reason Raft exists.

---

## 3. Raft

Designed by Ongaro and Ousterhout (2014) to be understandable. The algorithm:

### 3.1 Roles

- **Leader** — handles all client writes; replicates log to followers.
- **Follower** — passive; redirects writes to leader.
- **Candidate** — election state.

### 3.2 Leader election

Each follower has an *election timeout* (random, ~150–300ms). If no heartbeat from leader within that, follower → candidate, requests votes from others. Majority → new leader.

Random timeouts prevent livelock from simultaneous candidates.

### 3.3 Log replication

Leader appends to its log; sends `AppendEntries` RPC to followers. Once replicated to majority, leader commits and notifies.

Followers' logs eventually match leader's prefix.

### 3.4 Safety

Raft guarantees:
- A leader is unique per term.
- Committed entries persist.
- Log entries committed in one term remain committed.

Used in: etcd, Consul, CockroachDB, TiKV (via TiKV's Raft impl).

---

## 4. Leader election in practice

Many systems delegate leader election to a coordination service:
- **ZooKeeper** — old, ubiquitous, ZAB protocol.
- **etcd** — Raft-based, used by Kubernetes.
- **Consul** — Raft-based.

Pattern: a service registers in coordination service; the one that wins a "lock" is the leader; others watch and take over on failure.

---

## 5. Gossip protocols

Eventual consistency for cluster membership and state. Each node periodically syncs with a few random peers; information propagates O(log n) rounds.

Used in: Cassandra (membership), DynamoDB (anti-entropy), Akka Cluster, BitTorrent.

Trade: simple, scalable, no leader; eventually consistent only.

---

## 6. Two-phase commit (2PC) — distributed transactions

For atomic commit across N nodes:
- **Phase 1 (Prepare)**: coordinator asks all participants "can you commit?".
- **Phase 2 (Commit)**: if all yes, coordinator says "commit". Else "abort".

Issue: if coordinator crashes between phases, participants are stuck (blocking protocol).

**Three-phase commit (3PC)** mitigates with extra phase, at cost of more messages.

In practice, 2PC is painful; many systems prefer **sagas** (compensating transactions). Module 18.

---

## 7. CAP and consensus

Consensus is a CP operation: during a partition, you can't make progress (you can't form a quorum).

Modern "AP" systems either:
- Avoid consensus per write (Cassandra, DynamoDB).
- Run consensus per-shard; whole system tolerates partition by serving local replicas.

---

## 8. Aspects to know

- [x] Paxos (recognize)
- [x] Raft (election, log replication, safety)
- [x] Coordination services (ZooKeeper, etcd, Consul)
- [x] Gossip protocol concept
- [x] 2PC, why it's blocking, why sagas often replace it
- [x] FLP impossibility (recognize)

---

**Next:** [18-distributed-transactions](../18-distributed-transactions/)
