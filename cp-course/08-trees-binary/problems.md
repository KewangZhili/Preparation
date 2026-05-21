# 08 — Binary Trees — Problems

---

## P1 — Maximum depth / height

```java
int maxDepth(Node n) {
    if (n == null) return 0;
    return 1 + Math.max(maxDepth(n.left), maxDepth(n.right));
}
```

```rust
fn max_depth(adj: &[Vec<usize>], u: usize, p: i64) -> i32 {
    let mut best = 0;
    for &v in &adj[u] {
        if v as i64 == p { continue; }
        best = best.max(max_depth(adj, v, u as i64));
    }
    best + 1
}
```

(Rust version uses tree-as-graph form.)

---

## P2 — Diameter of binary tree

See README.

---

## P3 — Level-order traversal (return list of lists)

```java
List<List<Integer>> levelOrder(Node root) {
    List<List<Integer>> out = new ArrayList<>();
    if (root == null) return out;
    Deque<Node> q = new ArrayDeque<>();
    q.add(root);
    while (!q.isEmpty()) {
        int sz = q.size();
        List<Integer> level = new ArrayList<>();
        for (int i = 0; i < sz; i++) {
            Node n = q.poll();
            level.add(n.val);
            if (n.left != null) q.add(n.left);
            if (n.right != null) q.add(n.right);
        }
        out.add(level);
    }
    return out;
}
```

---

## P4 — Symmetric / mirror

```java
boolean isSymmetric(Node root) {
    return root == null || mirror(root.left, root.right);
}
boolean mirror(Node a, Node b) {
    if (a == null && b == null) return true;
    if (a == null || b == null) return false;
    return a.val == b.val && mirror(a.left, b.right) && mirror(a.right, b.left);
}
```

---

## P5 — Subtree size for every node (tree-as-graph)

```java
int[] sz;
void computeSz(int u, int p, List<List<Integer>> adj) {
    sz[u] = 1;
    for (int v : adj.get(u)) {
        if (v == p) continue;
        computeSz(v, u, adj);
        sz[u] += sz[v];
    }
}
```

```rust
fn compute_sz(u: usize, p: i64, adj: &[Vec<usize>], sz: &mut [i32]) {
    sz[u] = 1;
    for &v in &adj[u] {
        if v as i64 == p { continue; }
        compute_sz(v, u as i64, adj, sz);
        sz[u] += sz[v];
    }
}
```

This subtree-size computation is the foundation of many tree-DP problems (module [26](../26-dp-on-trees/)).

---

## P6 — Lowest common ancestor (binary tree, recursive)

(See README.)

---

## P7 — Build binary tree from preorder + inorder

**Approach.** First of preorder = root. Find it in inorder; left of that index is left subtree's inorder, right is right subtree's inorder. Recurse.

For O(n), pre-build a map `value → inorder index`.

```java
Node build(int[] pre, int[] in) {
    HashMap<Integer, Integer> idx = new HashMap<>();
    for (int i = 0; i < in.length; i++) idx.put(in[i], i);
    return helper(pre, 0, pre.length - 1, in, 0, in.length - 1, idx);
}
Node helper(int[] pre, int pl, int pr, int[] in, int il, int ir, HashMap<Integer, Integer> idx) {
    if (pl > pr) return null;
    int rootVal = pre[pl];
    Node root = new Node(rootVal);
    int mid = idx.get(rootVal);
    int leftSize = mid - il;
    root.left  = helper(pre, pl+1, pl+leftSize, in, il, mid-1, idx);
    root.right = helper(pre, pl+leftSize+1, pr, in, mid+1, ir, idx);
    return root;
}
```

---

## P8 — All paths from root to leaves

```java
List<List<Integer>> paths(Node root) {
    List<List<Integer>> out = new ArrayList<>();
    if (root != null) dfs(root, new ArrayList<>(), out);
    return out;
}
void dfs(Node n, List<Integer> cur, List<List<Integer>> out) {
    cur.add(n.val);
    if (n.left == null && n.right == null) out.add(new ArrayList<>(cur));
    else {
        if (n.left != null) dfs(n.left, cur, out);
        if (n.right != null) dfs(n.right, cur, out);
    }
    cur.remove(cur.size() - 1);
}
```

Backtracking pattern. See [21-recursion-backtracking](../21-recursion-backtracking/).

---

## Practice

- LeetCode 104, 110, 111, 226, 100, 101, 543 (diameter), 124 (max path sum), 105, 106, 437, 113, 297 (serialize)
- CF 580C — Kefa and Park (DFS on tree)
- CF 161D — Distance in Tree (tree DP / LCA)
- CF 13D — A pair of trees / various

---

**Next:** [09-bst](../09-bst/)
