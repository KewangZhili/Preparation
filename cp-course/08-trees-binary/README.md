# 08 — Binary Trees

> Goal: traversals (DFS preorder/inorder/postorder + BFS level-order), recursive computations on trees, iterative variants.

---

## 1. Representation

The "interview" form:
```java
class Node {
    int val;
    Node left, right;
    Node(int val) { this.val = val; }
}
```

In CP, trees usually come as **parent arrays** or **edge lists** — see [11-graphs-representation](../11-graphs-representation/). Strict binary-tree-by-class is mostly an interview thing.

For *competitive* binary trees, you'll get something like "node `i` has children `2i+1` and `2i+2`" (heap layout) or an explicit edge list rooted at vertex 1.

---

## 2. Traversals

### 2.1 DFS — recursive

```java
void preorder(Node n)  { if (n == null) return; visit(n); preorder(n.left); preorder(n.right); }
void inorder(Node n)   { if (n == null) return; inorder(n.left); visit(n); inorder(n.right); }
void postorder(Node n) { if (n == null) return; postorder(n.left); postorder(n.right); visit(n); }
```

Inorder of a BST yields sorted output.

### 2.2 DFS — iterative (using a stack)

For large trees, recursion may overflow. Iterative preorder:
```java
Deque<Node> st = new ArrayDeque<>();
st.push(root);
while (!st.isEmpty()) {
    Node n = st.pop();
    visit(n);
    if (n.right != null) st.push(n.right);
    if (n.left != null) st.push(n.left);
}
```

Iterative inorder (Morris-style is O(1) extra; standard stack version):
```java
Deque<Node> st = new ArrayDeque<>();
Node n = root;
while (n != null || !st.isEmpty()) {
    while (n != null) { st.push(n); n = n.left; }
    n = st.pop();
    visit(n);
    n = n.right;
}
```

### 2.3 BFS — level order

```java
Deque<Node> q = new ArrayDeque<>();
q.add(root);
while (!q.isEmpty()) {
    int sz = q.size();
    for (int i = 0; i < sz; i++) {
        Node n = q.poll();
        visit(n);
        if (n.left != null) q.add(n.left);
        if (n.right != null) q.add(n.right);
    }
    // here, all nodes of one level processed
}
```

The "process by level" pattern (with the inner `for sz`) is the canonical structure for level-aware problems.

---

## 3. Common recursive computations

### 3.1 Height / depth

```java
int height(Node n) {
    if (n == null) return 0;
    return 1 + Math.max(height(n.left), height(n.right));
}
```

### 3.2 Diameter (longest path between any two nodes)

```java
int best;
int depth(Node n) {
    if (n == null) return 0;
    int l = depth(n.left), r = depth(n.right);
    best = Math.max(best, l + r);
    return 1 + Math.max(l, r);
}
```

### 3.3 Lowest common ancestor (LCA) in a binary tree

```java
Node lca(Node n, Node a, Node b) {
    if (n == null || n == a || n == b) return n;
    Node L = lca(n.left, a, b), R = lca(n.right, a, b);
    if (L != null && R != null) return n;
    return L != null ? L : R;
}
```

### 3.4 Path-sum existence

```java
boolean hasPathSum(Node n, int target) {
    if (n == null) return false;
    if (n.left == null && n.right == null) return n.val == target;
    return hasPathSum(n.left, target - n.val) || hasPathSum(n.right, target - n.val);
}
```

### 3.5 Serialize / deserialize

Use preorder with `null` markers.

---

## 4. Trees as graphs (the CP form)

When the input is "n-1 edges of a tree":
```java
List<List<Integer>> adj = new ArrayList<>();
for (int i = 0; i < n; i++) adj.add(new ArrayList<>());
for (int i = 0; i < n - 1; i++) {
    int u = ni() - 1, v = ni() - 1;
    adj.get(u).add(v);
    adj.get(v).add(u);
}
```

Recursive DFS from a root; pass parent to avoid going back:
```java
void dfs(int u, int parent) {
    for (int v : adj.get(u)) {
        if (v == parent) continue;
        dfs(v, u);
    }
}
```

Iterative version with an explicit stack — needed for n ~ 10^5+ where recursion may overflow.

---

## 5. Aspects to know

- [x] Preorder / inorder / postorder, recursive + iterative
- [x] BFS / level-order
- [x] Height, depth, diameter
- [x] LCA in a binary tree (the classical recursion)
- [x] Path sum problems
- [x] Serialize / deserialize
- [x] Symmetric tree, mirror, invert
- [x] Build tree from preorder + inorder
- [x] Tree as a graph (parent-tracking DFS)
- [x] Iterative DFS with explicit stack (deep trees)

---

**Next:** [problems.md](./problems.md), then [09-bst](../09-bst/).
