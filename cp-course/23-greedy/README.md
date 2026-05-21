# 23 — Greedy

> Goal: recognize when a greedy strategy is correct. Avoid the trap of plausible-looking but incorrect greedy.

---

## 1. The greedy paradigm

A greedy algorithm makes a locally optimal choice at each step, hoping it leads to a globally optimal solution. **It often doesn't.** When it does, you have an O(n) or O(n log n) solution that beats DP.

The art of greedy: **proving correctness**.

---

## 2. When greedy works

Two characteristics suggest greedy:
1. **Greedy choice property**: there's a "first" local choice that's always part of *some* optimal solution.
2. **Optimal substructure**: optimal solution to the whole = local choice + optimal solution to the rest.

Common contexts:
- **Interval scheduling**: pick activities that finish first.
- **Huffman coding**: combine two least-frequent symbols.
- **Coin change with canonical denominations**: take largest denomination possible (only correct for specific coin systems).
- **Job scheduling with deadlines and penalties**: sort by deadline / profit.
- **MST (Kruskal / Prim)**: pick smallest edge that doesn't form a cycle / smallest edge crossing the cut.

---

## 3. The proof techniques

When you suspect greedy works, prove it by:

### 3.1 Exchange argument

Assume an optimal solution doesn't follow the greedy choice. Show you can swap one part to follow greedy without making the solution worse. Repeat until the greedy solution and the optimal coincide.

### 3.2 Greedy stays ahead

After each step, the greedy solution is at least as good as any other partial solution by some metric.

If you can't prove either, **don't trust your greedy.** Test against brute force on small inputs.

---

## 4. Classic problems

### 4.1 Activity selection / interval scheduling

**Problem.** Given intervals `(s_i, e_i)`, pick max number that don't overlap.

**Greedy.** Sort by end time; pick first; pick next that starts after the picked one's end; repeat.

```java
Arrays.sort(iv, (a, b) -> Integer.compare(a[1], b[1]));
int count = 0, lastEnd = Integer.MIN_VALUE;
for (int[] x : iv) {
    if (x[0] >= lastEnd) { count++; lastEnd = x[1]; }
}
```

**Proof (sketch):** The earliest-finishing interval frees up the most room for the rest. Exchange argument: any optimal solution that doesn't pick the earliest can be modified to pick it without reducing the count.

### 4.2 Coin change (canonical denominations)

**Problem.** Make change for `amount` using fewest coins from `denoms[]`.

**Greedy.** Always pick the largest coin ≤ remaining. Works for "canonical" denominations (e.g., USD: 1, 5, 10, 25, 100). **Doesn't work in general** — e.g., for `{1, 3, 4}`, greedy gives 4+1+1 = 3 coins for amount 6; optimal is 3+3 = 2 coins.

For arbitrary denominations, use DP.

### 4.3 Fractional knapsack

**Problem.** Items with weight and value. Capacity W. Take fractions of items. Maximize total value.

**Greedy.** Sort by value/weight ratio descending; take as much as possible of each.

(0/1 knapsack — can't take fractions — is DP, not greedy. Module [25](../25-dp-classical/).)

### 4.4 Huffman coding

Min-heap of character frequencies. Pop two smallest; combine; push. Repeat. The combine tree is the optimal prefix code.

### 4.5 Minimize sum of products / pairing

To pair `a[]` and `b[]` to minimize `sum(a[i] * b[π(i)])`: sort `a` ascending, `b` descending, pair element-wise.

To maximize: sort both ascending.

(Rearrangement inequality.)

### 4.6 Job sequencing with deadlines

**Problem.** N jobs, each with deadline `d_i` and profit `p_i`. Each takes 1 unit of time. Schedule subset before deadlines to maximize profit.

**Greedy.** Sort jobs by profit descending. For each job, schedule it in the latest available slot ≤ deadline. Use DSU "next available" trick (module [12](../12-dsu/)) for O(N α(N)).

---

## 5. Common greedy traps

- **Greedy on coin change** with non-canonical denominations.
- **Greedy on 0/1 knapsack** (always wrong; needs DP).
- **Greedy on TSP** (Travelling Salesman).
- **"Sort and pair" without proof.** Sort + greedy pairing only works in specific structures.
- **Picking the locally cheapest** when global structure (later constraints) matters — usually requires DP.

When in doubt: brute-force on tiny inputs (n ≤ 6) and compare.

---

## 6. Aspects to know

- [x] Activity selection (sort by end time)
- [x] Fractional knapsack (sort by value/weight)
- [x] Huffman coding (min-heap pairing)
- [x] Job scheduling with deadlines
- [x] Minimum platforms / car parking
- [x] Gas station problem
- [x] Jump game (greedy max-reach)
- [x] Minimum number of arrows (interval pierce)
- [x] Two-pointer-greedy combos
- [x] Exchange argument proof technique

---

**Next:** [problems.md](./problems.md), then [24-dp-introduction](../24-dp-introduction/).
