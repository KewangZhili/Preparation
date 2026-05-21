# 28 — Digit DP — Problems

---

## P1 — Count numbers ≤ N with digit sum equal K

```java
String S;
Long[][][] memo;
long countDigitSum(long N, int K) {
    if (N < 0) return 0;
    S = Long.toString(N);
    memo = new Long[S.length()][K + 1][2];
    return rec(0, 0, 1, K);
}
long rec(int pos, int sum, int tight, int K) {
    if (sum > K) return 0;
    if (pos == S.length()) return sum == K ? 1 : 0;
    if (memo[pos][sum][tight] != null) return memo[pos][sum][tight];
    int maxD = (tight == 1) ? S.charAt(pos) - '0' : 9;
    long total = 0;
    for (int d = 0; d <= maxD; d++) {
        int newTight = (tight == 1 && d == maxD) ? 1 : 0;
        total += rec(pos + 1, sum + d, newTight, K);
    }
    return memo[pos][sum][tight] = total;
}
```

---

## P2 — Count numbers in [L, R] without digit '7'

`count(R) - count(L-1)` where `count` excludes any number containing `7`.

State: `(pos, tight, started)`. Skip `d == 7`.

---

## P3 — Count numbers in [L, R] with at most K different digits

State: `(pos, mask of digits used, tight, started)`. `mask` is a 10-bit set.

Total states: digits × 2^10 × 2 × 2.

---

## P4 — Count "lucky" numbers (containing only digits 4 and 7)

Almost trivial — at each position, only choices are 4 or 7.

---

## Practice

- CF 401D — Roman and Numbers
- CF 55D — Beautiful numbers
- CF 1036C — Classy Numbers
- AtCoder ABC 154E — Almost Everywhere Zero
- AtCoder ABC 224F — Problem where each digit affects the sum
- LeetCode 233, 600, 902, 1012

---

**Next:** [29-dp-on-strings](../29-dp-on-strings/)
