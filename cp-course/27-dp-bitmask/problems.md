# 27 — Bitmask DP — Problems

---

## P1 — TSP

(See README.)

---

## P2 — Assignment

(See README.)

---

## P3 — Hamiltonian path counting

**Problem.** Directed graph; count Hamiltonian paths.

```java
long[][] dp = new long[1 << n][n];
for (int u = 0; u < n; u++) dp[1 << u][u] = 1;
for (int mask = 1; mask < (1 << n); mask++) {
    for (int u = 0; u < n; u++) {
        if ((mask & (1 << u)) == 0 || dp[mask][u] == 0) continue;
        for (int v : adj.get(u)) {
            if ((mask & (1 << v)) != 0) continue;
            dp[mask | (1 << v)][v] += dp[mask][u];
        }
    }
}
long total = 0;
int full = (1 << n) - 1;
for (int u = 0; u < n; u++) total += dp[full][u];
```

---

## P4 — Minimum AND-sum (subset partition)

**Problem.** Given some subsets of items, partition all items into a fixed number of subsets minimizing the sum of subset values.

Use the 3^n iterate-over-subsets trick.

---

## P5 — Compatible team partition

**Problem.** N people. Some pairs are compatible. Partition into K teams. Each team's members must all be pairwise compatible. Min teams (or count partitions).

This is **graph coloring** in disguise. Bitmask DP over subsets.

---

## P6 — Sum over subsets (SOS DP)

**Problem.** For each mask `m`, compute `sum(f[s] for s subset of m)`.

```java
for (int i = 0; i < n; i++)
    for (int mask = 0; mask < (1 << n); mask++)
        if ((mask & (1 << i)) != 0)
            f[mask] += f[mask ^ (1 << i)];
```

O(n · 2^n). Used for "number of pairs (a, b) with a OR b = ...", etc.

---

## Practice

- AtCoder Educational DP Contest O (Matching), U (Grouping)
- CF 11D — A Simple Task (count Hamiltonian cycles)
- CF 327E (XOR + bitmask)
- CF 16E — Fish (probability with bitmask)
- LeetCode 698, 943, 1125, 1349, 1601, 1655

---

**Next:** [28-dp-digit](../28-dp-digit/)
