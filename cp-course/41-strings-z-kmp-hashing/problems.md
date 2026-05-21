# 41 — KMP / Z / Hashing — Problems

---

## P1 — Substring search (KMP or Z)

(See README.)

---

## P2 — Smallest period of a string

**Problem.** Length of the smallest string `t` such that `s = t + t + ... + t`.

**Approach.** Compute KMP `pi[]`. If `n % (n - pi[n-1]) == 0`, smallest period is `n - pi[n-1]`. Else `n` (no shorter period).

---

## P3 — Number of distinct substrings (rolling hash)

**Approach.** For each length `L = 1..n`, hash every substring of length `L`; count distinct hashes; sum. O(n²) using hashing with O(1) substring queries.

For a more efficient method, use suffix array + LCP — module [42](../42-strings-suffix/).

---

## P4 — Compare two substrings (rolling hash)

```java
boolean equal(int l1, int r1, int l2, int r2) {
    return hash.sub(l1, r1) == hash.sub(l2, r2);
}
```

For adversarial CF, use double hashing (two `(base, mod)` pairs).

---

## P5 — Find longest palindrome (Manacher's algorithm)

For O(n) palindrome detection, Manacher's. Heavyweight; expand-around-center in O(n²) handles most contest cases.

```java
// Manacher's; returns array p[i] = radius of longest palindrome centered at i (after padding)
int[] manacher(String s) {
    StringBuilder sb = new StringBuilder("^");
    for (int i = 0; i < s.length(); i++) sb.append('#').append(s.charAt(i));
    sb.append("#$");
    String t = sb.toString();
    int n = t.length();
    int[] p = new int[n];
    int c = 0, r = 0;
    for (int i = 1; i < n - 1; i++) {
        if (i < r) p[i] = Math.min(r - i, p[2 * c - i]);
        while (t.charAt(i + 1 + p[i]) == t.charAt(i - 1 - p[i])) p[i]++;
        if (i + p[i] > r) { c = i; r = i + p[i]; }
    }
    return p;
}
```

---

## Practice

- LeetCode 28, 459, 686, 5, 214 (shortest palindrome, KMP)
- CF Edu — "Suffix Array" / "String Matching" courses
- CF 432D — Prefixes and Suffixes (KMP `pi[]`)
- CF 471D — MUH and Cube Walls (Z + array transform)
- CF 526D — Om Nom and Necklace
- CF 25E — Test (KMP triple-search)

---

**Next:** [42-strings-suffix](../42-strings-suffix/)
