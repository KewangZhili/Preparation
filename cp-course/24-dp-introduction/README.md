# 24 — DP — Introduction

> Goal: build the mental model. After this module, you can identify "this is a DP problem" and start formulating states/transitions even before coding.

DP is the single highest-leverage skill at 1500–2000. Most rated 1500–2000 problems are DP-flavored.

---

## 1. What DP is

**Dynamic Programming**: solving a problem by combining the solutions to overlapping subproblems.

Two ingredients:
- **Optimal substructure**: the optimal solution to the whole problem contains optimal solutions to subproblems.
- **Overlapping subproblems**: the same subproblem is encountered many times in the naive recursion.

When you have both, memoizing (caching subproblem solutions) turns exponential recursion into polynomial DP.

---

## 2. Two implementation styles

### 2.1 Top-down (memoized recursion)

Write the recursive function naturally; cache results in a memo:

```java
long[] memo;
long fib(int n) {
    if (n < 2) return n;
    if (memo[n] != -1) return memo[n];
    return memo[n] = fib(n - 1) + fib(n - 2);
}
```

Pros: clean, mirrors the problem. Cons: recursion overhead, stack depth.

### 2.2 Bottom-up (tabulation)

Iterate over states in some order such that dependencies are computed first:

```java
long[] dp = new long[n + 1];
dp[0] = 0; dp[1] = 1;
for (int i = 2; i <= n; i++) dp[i] = dp[i - 1] + dp[i - 2];
```

Pros: faster, no recursion. Cons: must figure out the iteration order.

Both are equivalent in time/space complexity. Use whichever is clearer for the problem.

---

## 3. The DP recipe — how to attack a DP problem

1. **Define the state.** What parameters describe a subproblem? Often `(i, j, ...)` where `i` is "I've processed up to position i".
2. **Define the value.** What does `dp[state]` mean? Usually "the min/max/count for this subproblem".
3. **Write the transitions.** From a state, what are the possible next states / where does this state get its value from?
4. **Identify the base case.** What's `dp[0]` or `dp[empty state]`?
5. **Determine the iteration order.** Bottom-up: dependencies first. Top-down: just memoize.
6. **Output.** Which state holds the final answer? Sometimes `dp[n]`, sometimes `max(dp[..])`, etc.

---

## 4. The classical examples

### 4.1 Fibonacci

```
state: i (an integer)
value: dp[i] = i-th Fibonacci number
transition: dp[i] = dp[i-1] + dp[i-2]
base: dp[0] = 0, dp[1] = 1
```

### 4.2 Climbing stairs

State: `i`. Value: ways to reach step `i`. Transition: `dp[i] = dp[i-1] + dp[i-2]`. Same as Fibonacci (offset by one).

### 4.3 House robber

State: `i`. Value: max sum from prefix `[0, i]` with no two adjacent picked. Transition: `dp[i] = max(dp[i-1], dp[i-2] + a[i])`.

### 4.4 Longest increasing subsequence (LIS)

State: `i`. Value: length of LIS ending at `i`. Transition: `dp[i] = 1 + max(dp[j] for j < i with a[j] < a[i])`. O(n²).

(There's an O(n log n) version with patience sorting.)

### 4.5 Coin change (min coins to make amount)

State: `(amount remaining)`. Value: min coins to make it. Transition: `dp[a] = 1 + min(dp[a - c] for c in coins if a-c >= 0)`. O(amount * |coins|).

### 4.6 0/1 knapsack

State: `(i, w)` = considering first `i` items, capacity left `w`. Value: max value. Transition: take or skip item `i`.

### 4.7 LCS — longest common subsequence of two strings

State: `(i, j)` = considering prefix `s[0..i]` and `t[0..j]`. Transition: if last chars match, `dp[i][j] = 1 + dp[i-1][j-1]`. Else `dp[i][j] = max(dp[i-1][j], dp[i][j-1])`.

### 4.8 Edit distance

State: `(i, j)`. Transition: insert/delete/replace each cost 1. Module [29](../29-dp-on-strings/).

---

## 5. Space optimization

Many 1D DPs only depend on the last 1 or 2 values:

```java
// fibonacci with O(1) space
long a = 0, b = 1;
for (int i = 0; i < n; i++) { long c = a + b; a = b; b = c; }
return a;
```

For 2D DPs depending only on the previous row, use two 1D arrays (or one + careful update direction).

---

## 6. State design — the hard part

The state must:
- Capture *enough* information to determine the next decision.
- Be *minimal* — extra dimensions blow up complexity.

Typical state dimensions:
- Position(s) in the input: `i`, `(i, j)`.
- Some accumulated quantity: budget left, last action, current sum mod K.
- A bitmask over a small set: subsets of items chosen.
- "Direction" or "phase": whose turn, current state of a finite automaton.

If you can't define a clean state, the problem might not be DP — or it requires a less obvious state formulation (digit DP, profile DP, etc.).

---

## 7. Complexity rules of thumb

For n ≤ 5000, O(n²) DPs are usually fine.
For n ≤ 200000, you need O(n log n) or O(n) — meaning either 1D DP or some clever data structure.
For n ≤ 22, bitmask DP fits.

Always check: number of states × time-per-state ≤ ~10⁸ in Java/Rust.

---

## 8. Practice mental model

Every DP problem is a graph (states are nodes, transitions are edges). DP is just **shortest path / topological sort on the implicit DAG of states**. Once you see it that way, the abstractions become natural.

---

## 9. Aspects to know

- [x] State / value / transition / base / iteration order
- [x] Top-down (memoized recursion) vs bottom-up
- [x] Space-optimized DP
- [x] Recognizing the standard patterns (LIS, LCS, knapsack, edit distance)
- [x] Reconstruction of the answer from `dp[]` (parent pointers)
- [x] When DP is wrong — non-overlapping subproblems → divide and conquer; greedy choice property → greedy

---

**Next:** [problems.md](./problems.md), then [25-dp-classical](../25-dp-classical/).
