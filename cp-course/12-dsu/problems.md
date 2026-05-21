# 12 — DSU — Problems

---

## P1 — Number of connected components (offline)

**Problem.** N nodes, list of edges. Count components.

```java
DSU dsu = new DSU(n);
for (int[] e : edges) dsu.union(e[0], e[1]);
int comps = dsu.components;
```

```rust
let mut dsu = Dsu::new(n);
for &(u, v) in &edges { dsu.union(u, v); }
let comps = dsu.components;
```

---

## P2 — Detect cycle in undirected graph

```java
DSU dsu = new DSU(n);
boolean cycle = false;
for (int[] e : edges) {
    if (!dsu.union(e[0], e[1])) { cycle = true; break; }
}
```

---

## P3 — Kruskal's MST

```java
Arrays.sort(edges, (a, b) -> Integer.compare(a[2], b[2]));
DSU dsu = new DSU(n);
long total = 0;
int picked = 0;
for (int[] e : edges) {
    if (dsu.union(e[0], e[1])) {
        total += e[2];
        picked++;
        if (picked == n - 1) break;
    }
}
```

(Full coverage in [33-mst](../33-mst/).)

---

## P4 — Friend circles / number of provinces

**Problem.** N people; matrix `m[i][j] = 1` if friends. Count groups (transitive closure).

```java
int n = m.length;
DSU dsu = new DSU(n);
for (int i = 0; i < n; i++) for (int j = i + 1; j < n; j++)
    if (m[i][j] == 1) dsu.union(i, j);
return dsu.components;
```

---

## P5 — "Smallest available" — assign tasks to first free slot

**Problem.** Queries `(p)`: assign to the smallest free slot ≥ `p`. Output assigned slot.

```java
int[] nxt = new int[N + 2];
for (int i = 0; i < nxt.length; i++) nxt[i] = i;
int find(int x) {
    while (nxt[x] != x) { nxt[x] = nxt[nxt[x]]; x = nxt[x]; }
    return x;
}
int assign(int p) {
    int slot = find(p);
    nxt[slot] = slot + 1;
    return slot;
}
```

Used in CF 1209D / 686C-style problems.

---

## P6 — Offline connectivity queries with insertions

**Problem.** Queries: add edge / "are u, v connected?". DSU is exactly this (only add edges, no remove).

For *deletions*, use the offline / divide-and-conquer + DSU rollback technique. Heavy.

---

## Practice list

- LeetCode 547 (number of provinces), 200 (number of islands — DSU or DFS), 684 (redundant connection), 685, 721, 1319, 1135, 1584
- CF 25D (Roads not only in Berland), 87D (Density of subarrays — DSU + sparse), 92E (Chocolate — DSU on grid)
- CF 1167C (News Distribution)
- CF 1213G — Path Queries (offline DSU + sort edges + queries)
- CF 1213F — Unstable String

---

**Next:** [13-segment-trees](../13-segment-trees/)
