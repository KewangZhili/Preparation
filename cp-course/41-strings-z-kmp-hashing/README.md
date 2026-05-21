# 41 — String Algorithms: Z, KMP, Polynomial Hashing

> Goal: O(n + m) substring matching and prefix-function-based string algorithms.

---

## 1. KMP — prefix function ("failure function")

For string `s`, define `pi[i]` = length of the longest proper prefix of `s[0..i]` that is also a suffix.

```java
int[] kmpFail(String s) {
    int n = s.length();
    int[] pi = new int[n];
    for (int i = 1; i < n; i++) {
        int j = pi[i - 1];
        while (j > 0 && s.charAt(i) != s.charAt(j)) j = pi[j - 1];
        if (s.charAt(i) == s.charAt(j)) j++;
        pi[i] = j;
    }
    return pi;
}
```

For substring search of `pat` in `text`: run KMP on `pat + '#' + text`, look for positions where `pi[i] == pat.length()`.

```java
int kmpFind(String text, String pat) {
    String s = pat + "#" + text;
    int[] pi = kmpFail(s);
    int n = pat.length();
    for (int i = n + 1; i < s.length(); i++) {
        if (pi[i] == n) return i - 2 * n;       // index in text
    }
    return -1;
}
```

O(n + m).

---

## 2. Z-function

For string `s`, `z[i]` = length of the longest substring starting at `i` that's also a prefix of `s`. (`z[0]` undefined or `n`.)

```java
int[] z(String s) {
    int n = s.length();
    int[] z = new int[n];
    int l = 0, r = 0;
    for (int i = 1; i < n; i++) {
        if (i < r) z[i] = Math.min(r - i, z[i - l]);
        while (i + z[i] < n && s.charAt(z[i]) == s.charAt(i + z[i])) z[i]++;
        if (i + z[i] > r) { l = i; r = i + z[i]; }
    }
    return z;
}
```

For substring search of `pat` in `text`: compute z of `pat + '#' + text`, look for `z[i] == pat.length()`.

KMP and Z-function are roughly interchangeable for substring matching. Z is sometimes a tiny bit easier to write.

---

## 3. Polynomial hashing (rolling hash)

Treat a string as a base-`B` number mod `M`. Compute prefix hashes; query any substring's hash in O(1).

```java
class Hash {
    long[] h, pw;
    long MOD = 1_000_000_007L;
    long BASE = 131;
    Hash(String s) {
        int n = s.length();
        h = new long[n + 1];
        pw = new long[n + 1];
        pw[0] = 1;
        for (int i = 0; i < n; i++) {
            h[i + 1] = (h[i] * BASE + s.charAt(i)) % MOD;
            pw[i + 1] = pw[i] * BASE % MOD;
        }
    }
    long sub(int l, int r) {       // hash of s[l..r] inclusive
        return ((h[r + 1] - h[l] * pw[r - l + 1]) % MOD + MOD) % MOD;
    }
}
```

For collision resistance against adversarial test cases on Codeforces, use **two hashes** with different `(BASE, MOD)` pairs and compare both.

---

## 4. When to use each

| Tool | Use case |
|---|---|
| KMP `pi[]` | Substring search; "is this string a periodic repetition?"; structural prefix-suffix queries |
| Z-function | Substring search; "for each i, length of common prefix with full string" |
| Polynomial hashing | Compare arbitrary substrings; substring equality; rolling-window comparisons |

For pure search, KMP/Z are cleaner. For *arbitrary substring comparison* (not just one pattern vs text), hashing is the tool.

---

## 5. Aspects to know

- [x] KMP prefix function
- [x] Z function
- [x] Substring search with KMP/Z
- [x] Polynomial hashing (with double hashing to defeat anti-hash)
- [x] Comparing two substrings of the same text in O(1)
- [x] Number of distinct substrings (via hashing or suffix structures)
- [x] Periodicity and rotations of a string

---

**Next:** [problems.md](./problems.md), then [42-strings-suffix](../42-strings-suffix/).
