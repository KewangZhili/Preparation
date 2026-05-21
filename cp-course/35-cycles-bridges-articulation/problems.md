# 35 — Bridges / Articulation Points — Problems

---

## P1 — Find all bridges

(See README.)

LeetCode 1192 — Critical Connections in a Network.

---

## P2 — Find all articulation points

(See README.)

---

## P3 — Eulerian path / circuit (Hierholzer)

**Problem.** Determine if undirected (or directed) graph has an Eulerian path, and find one.

**Conditions:**
- Undirected: connected; either 0 or 2 vertices of odd degree.
- Directed: connected; for each vertex, indegree == outdegree (circuit), or exactly one with out-in=1 and one with in-out=1 (path).

**Hierholzer's algorithm.** Iterative DFS that always advances along an unused edge:
```java
List<Integer> eulerPath(int n, List<Deque<Integer>> adj, int start) {
    Deque<Integer> st = new ArrayDeque<>();
    List<Integer> circuit = new ArrayList<>();
    st.push(start);
    while (!st.isEmpty()) {
        int u = st.peek();
        if (!adj.get(u).isEmpty()) {
            int v = adj.get(u).pollFirst();
            // for undirected: also remove the reverse edge
            st.push(v);
        } else {
            circuit.add(st.pop());
        }
    }
    Collections.reverse(circuit);
    return circuit;
}
```

---

## Practice

- LeetCode 1192
- CF Edu — "Bridges" course
- CF 700A, 757D
- CF 920E (Connected Components?) — DSU + complement

---

**Next:** [36-strongly-connected](../36-strongly-connected/)
