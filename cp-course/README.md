# Competitive Programming — Java + Rust

A from-scratch, no-frills, exhaustive course on **DSA and competitive programming**, taught in **Java and Rust** side by side. The structure mirrors the way you'd actually study to reach 1800+ on Codeforces:

1. First, learn the core data structures rigorously — what they are, how they're built, when to use them, and the standard problems for each.
2. Then learn the algorithms — from sorting and binary search up through dynamic programming, graphs, number theory, strings.
3. Then learn the *meta-skill* of competitive programming: the patterns, the contest tricks, the rating-aware problem selection.

Every concept folder contains:
- `README.md` — concept explanation, complexity, when to use it, common pitfalls.
- `problems.md` — a curated list of standard problems for that topic, with solutions in **both Java and Rust**.

Read folders in order. Within each folder, read `README.md` first, then `problems.md`. Type the solutions yourself — don't paste.

---

## Target outcome

After working through this course end-to-end, you should be able to:
- Solve Codeforces Div2 A/B/C consistently and Div2 D regularly. That puts you at ~1800.
- Read most Div2 E problems and at least see the technique even if you can't finish in contest time.
- Read enterprise-style Java/Rust competitive code without flinching.
- Produce templates and snippet libraries to use in real contests.

The course doesn't take you to GM. It does take you to the level where **you have all the standard tools and the practice habits** to get there with continued work.

---

## How to use this course

The numbering is the suggested order, but a few notes:

- Modules **00–06** are foundational. Do them all.
- Modules **07–15** are tree-shaped DS. You can interleave with algorithms once you've done at least 07 (heap), 08 (binary tree), 11 (graph rep), 12 (DSU).
- Modules **16–23** are algorithm patterns that you'll use everywhere. Crucial.
- Modules **24–30** are dynamic programming. Do them seriously — DP is the single biggest separator at 1500–2000.
- Modules **31–37** are graphs. Critical.
- Modules **38–46** are specialized topics. Cover at least number theory + bit manip + KMP/Z + binary-search-on-answer to be comfortable.
- Module **47** is patterns / tricks — refer back constantly.
- Module **48** is the actual day-by-day plan to hit 1800+.

Read [00-getting-started](./00-getting-started/) first.

---

## Course map

### Part I — Foundations

| # | Topic |
|---|---|
| [00](./00-getting-started/) | Getting started: setup, fast I/O, templates, debug |

### Part II — Linear data structures

| # | Topic |
|---|---|
| [01](./01-arrays/) | Arrays |
| [02](./02-strings/) | Strings |
| [03](./03-linked-lists/) | Linked lists |
| [04](./04-stacks-monotonic/) | Stacks and monotonic stacks |
| [05](./05-queues-deques/) | Queues, deques, monotonic deques |
| [06](./06-hash-maps-sets/) | Hash maps and hash sets |

### Part III — Tree-shaped & advanced data structures

| # | Topic |
|---|---|
| [07](./07-heaps-priority-queue/) | Heaps and priority queues |
| [08](./08-trees-binary/) | Binary trees |
| [09](./09-bst/) | Binary search trees |
| [10](./10-tries/) | Tries |
| [11](./11-graphs-representation/) | Graphs: representation |
| [12](./12-dsu/) | Disjoint-set union (Union-Find) |
| [13](./13-segment-trees/) | Segment trees (point update, range query, lazy) |
| [14](./14-fenwick-trees/) | Fenwick trees (BIT) |
| [15](./15-sparse-tables/) | Sparse tables (idempotent RMQ) |

### Part IV — Algorithm patterns

| # | Topic |
|---|---|
| [16](./16-sorting/) | Sorting (built-in + counting + radix + custom) |
| [17](./17-binary-search/) | Binary search |
| [18](./18-two-pointers/) | Two pointers |
| [19](./19-sliding-window/) | Sliding window |
| [20](./20-prefix-sums-difference/) | Prefix sums and difference arrays |
| [21](./21-recursion-backtracking/) | Recursion and backtracking |
| [22](./22-divide-and-conquer/) | Divide and conquer |
| [23](./23-greedy/) | Greedy |

### Part V — Dynamic programming

| # | Topic |
|---|---|
| [24](./24-dp-introduction/) | DP introduction |
| [25](./25-dp-classical/) | Classical 1D / 2D DP |
| [26](./26-dp-on-trees/) | DP on trees + rerooting |
| [27](./27-dp-bitmask/) | Bitmask DP |
| [28](./28-dp-digit/) | Digit DP |
| [29](./29-dp-on-strings/) | DP on strings (LCS / edit distance / etc.) |
| [30](./30-dp-optimizations/) | DP optimizations (knuth, divide-conquer, CHT, SOS) |

### Part VI — Graph algorithms

| # | Topic |
|---|---|
| [31](./31-graph-traversal/) | BFS / DFS / multi-source BFS / 0-1 BFS |
| [32](./32-shortest-paths/) | Dijkstra / Bellman-Ford / Floyd-Warshall |
| [33](./33-mst/) | Minimum spanning trees: Kruskal / Prim |
| [34](./34-topological-sort/) | Topological sort + DAG DP |
| [35](./35-cycles-bridges-articulation/) | Cycles, bridges, articulation points |
| [36](./36-strongly-connected/) | Strongly connected components (Kosaraju / Tarjan) |
| [37](./37-lca-binary-lifting/) | LCA via binary lifting |

### Part VII — Math, bits, strings, geometry, misc.

| # | Topic |
|---|---|
| [38](./38-number-theory/) | Number theory (sieve, gcd, primes, modular inverse, CRT) |
| [39](./39-combinatorics-modular/) | Combinatorics, factorials mod p, Lucas, derangements |
| [40](./40-bit-manipulation/) | Bit manipulation tricks |
| [41](./41-strings-z-kmp-hashing/) | Z-function, KMP, polynomial hashing |
| [42](./42-strings-suffix/) | Suffix array / suffix automaton (overview level) |
| [43](./43-geometry-basic/) | Computational geometry basics |
| [44](./44-game-theory/) | Game theory (Nim, Sprague-Grundy) |
| [45](./45-meet-in-middle/) | Meet in the middle |
| [46](./46-binary-search-on-answer/) | Binary search on the answer |

### Part VIII — Putting it together

| # | Topic |
|---|---|
| [47](./47-cp-patterns-tricks/) | Patterns, tricks, contest meta |
| [48](./48-roadmap-1800/) | Concrete week-by-week roadmap to 1800+ |

---

## Conventions

- All Java targets **JDK 21**, single-file (or per-problem) source. Use `BufferedReader` + `StringBuilder`, **never** `Scanner`/`println` per line in tight loops.
- All Rust targets **Rust 1.83+**, single-file. Use the buffered-token template from [00](./00-getting-started/).
- Every problem solution is given in both Java and Rust unless flagged otherwise.
- Complexities are stated explicitly. **Always know your complexity before writing code.**

---

## What this course assumes

- You've seen basic programming. The earlier Java and Rust courses (`/Users/hdeka/java-course/`, `/Users/hdeka/rust-course/`) cover the language.
- You're willing to type and submit problems. **Reading isn't enough.** Aim for ~5 problems per topic before moving on.

Start at [00 Getting Started](./00-getting-started/).
