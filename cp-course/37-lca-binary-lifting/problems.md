# 37 — LCA — Problems

---

## P1 — LCA query

(See README.)

---

## P2 — Distance in tree (multiple queries)

```java
long dist(int u, int v) {
    int w = lca(u, v);
    return depth[u] + depth[v] - 2L * depth[w];
}
```

CF 519E — A and B and Lecture Rooms.

---

## P3 — Maximum edge on path between u and v

Precompute `maxUp[k][u]` along with binary lifting table.

CF 609E — Minimum spanning tree for each edge (combines MST + max-on-path).

---

## P4 — K-th ancestor

(See README's `kthAncestor`.)

LeetCode 1483.

---

## Practice

- LeetCode 236 (LCA in binary tree, simpler), 1483 (k-th ancestor — needs binary lifting)
- CF 519E
- CF 609E
- CF 1304E — 1-Trees and Queries
- CF 825G — Tree Queries

---

**Next:** [38-number-theory](../38-number-theory/)
