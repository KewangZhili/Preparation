# 11 — Graphs: Representation — Problems

This module is mostly setup. Most algorithm problems live in modules 31–37. Here we just confirm representation skills.

---

## P1 — Read a graph + print adjacency list

```java
int n = ni(), m = ni();
List<List<Integer>> adj = new ArrayList<>();
for (int i = 0; i < n; i++) adj.add(new ArrayList<>());
for (int i = 0; i < m; i++) {
    int u = ni() - 1, v = ni() - 1;
    adj.get(u).add(v);
    adj.get(v).add(u);
}
StringBuilder sb = new StringBuilder();
for (int u = 0; u < n; u++) {
    sb.append(u + 1).append(":");
    for (int v : adj.get(u)) sb.append(' ').append(v + 1);
    sb.append('\n');
}
System.out.print(sb);
```

```rust
let n: usize = sc.next();
let m: usize = sc.next();
let mut adj: Vec<Vec<usize>> = vec![Vec::new(); n];
for _ in 0..m {
    let u: usize = sc.next::<usize>() - 1;
    let v: usize = sc.next::<usize>() - 1;
    adj[u].push(v);
    adj[v].push(u);
}
```

---

## P2 — Count connected components (DFS)

(Real algorithm in [31-graph-traversal](../31-graph-traversal/), but it's a setup-test.)

```java
boolean[] vis = new boolean[n];
int comps = 0;
for (int i = 0; i < n; i++) {
    if (!vis[i]) {
        comps++;
        Deque<Integer> st = new ArrayDeque<>();
        st.push(i); vis[i] = true;
        while (!st.isEmpty()) {
            int u = st.pop();
            for (int v : adj.get(u)) if (!vis[v]) { vis[v] = true; st.push(v); }
        }
    }
}
```

---

## P3 — In/out degree of every node (directed)

```java
int[] in = new int[n], out = new int[n];
for (int i = 0; i < m; i++) {
    int u = ni() - 1, v = ni() - 1;
    out[u]++; in[v]++;
}
```

---

## Practice

- Confirm you can read adjacency list quickly. Once that's automatic, move to [31-graph-traversal](../31-graph-traversal/) for real graph problems.

---

**Next:** [12-dsu](../12-dsu/)
