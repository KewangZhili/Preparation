# 28 — Digit DP

> Goal: count numbers in `[L, R]` with some digit-based property in O(digits · states).

---

## 1. The pattern

Count numbers in `[L, R]` satisfying property P:
- `count(R) - count(L - 1)` where `count(N)` = numbers in `[0, N]` with P.
- `count(N)` is computed via DP over digits of N.

The state typically tracks:
- `pos` — current digit position (left to right).
- `tight` — whether the number being built is still bounded by N's prefix (i.e., we've matched N's prefix exactly).
- Other property-specific state — sum of digits so far, parity, last digit, etc.

---

## 2. The skeleton

```java
String S;
long[][] memo;       // memo[pos][state] when not tight
long count(long N) {
    if (N < 0) return 0;
    S = Long.toString(N);
    memo = new long[S.length()][/* state size */];
    for (long[] r : memo) Arrays.fill(r, -1);
    return rec(0, /* initial state */, true);
}

long rec(int pos, int state, boolean tight) {
    if (pos == S.length()) return /* check final state */;
    if (!tight && memo[pos][state] != -1) return memo[pos][state];
    int maxDigit = tight ? (S.charAt(pos) - '0') : 9;
    long result = 0;
    for (int d = 0; d <= maxDigit; d++) {
        int newState = update(state, d);
        boolean newTight = tight && d == maxDigit;
        result += rec(pos + 1, newState, newTight);
    }
    if (!tight) memo[pos][state] = result;
    return result;
}
```

Three crucial points:
1. **`tight`** controls the upper bound on the next digit.
2. **Memo only when `!tight`** — when tight, the answer depends on the specific N; can't reuse.
3. The inner loop iterates `0..=maxDigit`.

Some problems also need a `started` flag (have we placed a non-zero digit yet? — to skip leading zeros).

---

## 3. Classic example: count numbers ≤ N with no consecutive equal digits

State: `(pos, lastDigit, tight, started)`.

```java
String S;
Long[][][][] memo;       // memo[pos][lastDigit][tight][started]
long count(long N) {
    S = Long.toString(N);
    int len = S.length();
    memo = new Long[len][11][2][2];
    return rec(0, 10, 1, 0) - 1;     // -1 to exclude 0 (or treat differently)
}
long rec(int pos, int last, int tight, int started) {
    if (pos == S.length()) return 1;
    if (memo[pos][last][tight][started] != null) return memo[pos][last][tight][started];
    int maxD = (tight == 1) ? S.charAt(pos) - '0' : 9;
    long total = 0;
    for (int d = 0; d <= maxD; d++) {
        if (started == 1 && d == last) continue;
        int newLast = (started == 0 && d == 0) ? 10 : d;
        int newStarted = (started == 1 || d > 0) ? 1 : 0;
        int newTight = (tight == 1 && d == maxD) ? 1 : 0;
        total += rec(pos + 1, newLast, newTight, newStarted);
    }
    return memo[pos][last][tight][started] = total;
}
```

---

## 4. The "sum of digits" example

Count numbers in `[0, N]` with digit-sum equal to `K`.

State: `(pos, sumSoFar, tight)`.

---

## 5. Common gotchas

- **Leading zeros**: track `started` separately from "current digit value".
- **State space too large**: ensure your "non-tight, non-started" state space is bounded by `digits × small_state`. If it's exponential, rethink.
- **Off-by-one with `count(L-1)`**: handle `L = 0` carefully.
- **Negative numbers**: convert to non-negative first or split.

---

## 6. Aspects to know

- [x] The standard digit DP recipe (pos / tight / state)
- [x] Including `started` for problems with leading-zero sensitivity
- [x] Memoization rules (only memo when not tight)
- [x] Convert `[L, R]` → `count(R) - count(L-1)`
- [x] Multiple states (digit-sum + last digit + ...)
- [x] Counting via prefix-tight technique

---

**Next:** [problems.md](./problems.md), then [29-dp-on-strings](../29-dp-on-strings/).
