# 12 — Disjoint-Set Union (Union-Find)

> Goal: O(α(n)) ≈ O(1) per operation. Used for Kruskal's MST, connectivity queries, offline graph problems, dynamic equivalence.

---

## 1. The structure

DSU maintains a partition of `{0, 1, ..., n-1}` into disjoint sets. Two operations:
- **`find(x)`**: returns a *representative* of `x`'s set.
- **`union(a, b)`**: merges the sets containing `a` and `b`.

With **path compression** + **union by rank/size**, both operations are O(α(n)) amortized — practically O(1).

---

## 2. Java implementation

```java
class DSU {
    int[] parent, rank;
    int components;

    DSU(int n) {
        parent = new int[n];
        rank = new int[n];
        for (int i = 0; i < n; i++) parent[i] = i;
        components = n;
    }

    int find(int x) {
        while (parent[x] != x) {
            parent[x] = parent[parent[x]];   // path compression (halving)
            x = parent[x];
        }
        return x;
    }

    boolean union(int a, int b) {
        int ra = find(a), rb = find(b);
        if (ra == rb) return false;
        if (rank[ra] < rank[rb]) { int t = ra; ra = rb; rb = t; }
        parent[rb] = ra;
        if (rank[ra] == rank[rb]) rank[ra]++;
        components--;
        return true;
    }
}
```

Path-compression-by-halving (`parent[x] = parent[parent[x]]`) is iterative and slightly cleaner than the recursive form.

---

## 3. Rust implementation

```rust
struct Dsu {
    parent: Vec<i32>,
    rank: Vec<i32>,
    components: i32,
}

impl Dsu {
    fn new(n: usize) -> Self {
        Self { parent: (0..n as i32).collect(), rank: vec![0; n], components: n as i32 }
    }

    fn find(&mut self, mut x: usize) -> usize {
        while self.parent[x] as usize != x {
            self.parent[x] = self.parent[self.parent[x] as usize];
            x = self.parent[x] as usize;
        }
        x
    }

    fn union(&mut self, a: usize, b: usize) -> bool {
        let (mut ra, mut rb) = (self.find(a), self.find(b));
        if ra == rb { return false; }
        if self.rank[ra] < self.rank[rb] { std::mem::swap(&mut ra, &mut rb); }
        self.parent[rb] = ra as i32;
        if self.rank[ra] == self.rank[rb] { self.rank[ra] += 1; }
        self.components -= 1;
        true
    }
}
```

---

## 4. Variations

### 4.1 DSU with size

Replace `rank` with `size`:
```java
int[] size;
// in union: pick larger; size[ra] += size[rb]
int componentSize(int x) { return size[find(x)]; }
```

Used when problems ask for component sizes.

### 4.2 Weighted / DSU with offsets

Each node carries `weight[x]` = "offset to parent". Used for problems like "is `x - y == k`?" with chain queries.

```java
int[] weight;        // offset from x to parent[x]
int find(int x) {
    if (parent[x] == x) return x;
    int root = find(parent[x]);
    weight[x] += weight[parent[x]];
    parent[x] = root;
    return root;
}
boolean union(int a, int b, int diff) {  // claim: a - b = diff
    int ra = find(a), rb = find(b);
    if (ra == rb) return weight[a] - weight[b] == diff;
    parent[ra] = rb;
    weight[ra] = -weight[a] + diff + weight[b];
    return true;
}
```

(Used in CF 1131F-style problems and the famous "freopen" satellites problem.)

### 4.3 Rollback DSU

For offline / divide-and-conquer offline tasks. Don't path-compress; track a stack of "what to undo".

---

## 5. Common applications

- **Kruskal's MST** ([33-mst](../33-mst/)).
- **Number of connected components** offline.
- **Detect cycle in undirected graph**: process edges; if both endpoints already share root, a cycle exists.
- **Equivalence relation problems** ("group these things; how many groups?").
- **Offline connectivity queries**: process queries in order, use DSU to maintain components.
- **Manhattan/Chebyshev grid clustering**.
- **"Smallest available" trick**: a DSU where `find(x)` jumps to "the next available index ≥ x". Useful for "for each query, assign next free slot".

---

## 6. The "next available" trick

For problems like "queries set position p; later queries find smallest free position ≥ p":

```java
int[] nxt;       // initially nxt[i] = i; after using i, union(i, i+1)
int find(int x) {
    while (nxt[x] != x) { nxt[x] = nxt[nxt[x]]; x = nxt[x]; }
    return x;
}
```

`find(p)` returns the smallest free index ≥ `p`. To "use" it, set `nxt[p] = p + 1` (effectively).

---

## 7. Aspects to know

- [x] Find with path compression
- [x] Union by rank/size
- [x] Component count, component size
- [x] Cycle detection in undirected graph
- [x] Kruskal's MST
- [x] DSU with weights/offsets
- [x] DSU rollback
- [x] "Next available" idiom
- [x] Offline range-coloring / interval-merging via DSU

---

**Next:** [problems.md](./problems.md), then [13-segment-trees](../13-segment-trees/).
