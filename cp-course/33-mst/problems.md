# 33 — MST — Problems

---

## P1 — MST weight (standard Kruskal)

(See README.)

---

## P2 — Connecting cities with min cost

LeetCode 1135. Direct Kruskal application.

---

## P3 — Min bottleneck path

**Problem.** Find a path between u and v minimizing the maximum edge weight.

**Approach.** Build MST. The path in MST between u and v is min-bottleneck.

---

## P4 — Min cost to connect points

LeetCode 1584. Build complete graph (with edge cost = Manhattan distance) and run Kruskal/Prim.

For huge graphs (10⁴ nodes → 10⁸ edges, too many), use specialized algorithms (Borůvka's or sweep-based MST). Below 1800, complete-graph Kruskal is usually fine.

---

## Practice

- LeetCode 1135, 1584
- CF 25D — Roads not only in Berland (DSU + MST-ish)
- CF 1095F — Make It Connected
- CF 25E — Test (string matching, off-topic)
- CF 1245D — Shichikuji and Power Grid (MST with virtual node trick)

---

**Next:** [34-topological-sort](../34-topological-sort/)
