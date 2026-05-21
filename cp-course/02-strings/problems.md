# 02 — Strings — Standard Problems

---

## P1 — Reverse string in place

**Java:**
```java
static void reverse(char[] s) {
    int i = 0, j = s.length - 1;
    while (i < j) { char t = s[i]; s[i] = s[j]; s[j] = t; i++; j--; }
}
```

**Rust:**
```rust
fn reverse(s: &mut [u8]) {
    let n = s.len();
    for i in 0..n/2 { s.swap(i, n - 1 - i); }
}
```

---

## P2 — Anagram check (two strings)

**Approach.** Compare frequency arrays of size 26. O(n).

**Java:**
```java
static boolean isAnagram(String a, String b) {
    if (a.length() != b.length()) return false;
    int[] cnt = new int[26];
    for (int i = 0; i < a.length(); i++) {
        cnt[a.charAt(i) - 'a']++;
        cnt[b.charAt(i) - 'a']--;
    }
    for (int x : cnt) if (x != 0) return false;
    return true;
}
```

**Rust:**
```rust
fn is_anagram(a: &str, b: &str) -> bool {
    if a.len() != b.len() { return false; }
    let mut cnt = [0i32; 26];
    for (&x, &y) in a.as_bytes().iter().zip(b.as_bytes()) {
        cnt[(x - b'a') as usize] += 1;
        cnt[(y - b'a') as usize] -= 1;
    }
    cnt.iter().all(|&v| v == 0)
}
```

---

## P3 — Longest common prefix (N strings)

**Approach.** Compare with first string char-by-char until mismatch. O(total length).

**Java:**
```java
static String lcp(String[] s) {
    if (s.length == 0) return "";
    String first = s[0];
    int len = first.length();
    for (int i = 1; i < s.length; i++) {
        len = Math.min(len, s[i].length());
        for (int j = 0; j < len; j++) {
            if (first.charAt(j) != s[i].charAt(j)) { len = j; break; }
        }
    }
    return first.substring(0, len);
}
```

**Rust:**
```rust
fn lcp(s: &[String]) -> String {
    if s.is_empty() { return String::new(); }
    let first = s[0].as_bytes();
    let mut len = first.len();
    for t in &s[1..] {
        let tb = t.as_bytes();
        len = len.min(tb.len());
        for j in 0..len {
            if first[j] != tb[j] { len = j; break; }
        }
    }
    String::from_utf8(first[..len].to_vec()).unwrap()
}
```

---

## P4 — Group anagrams

**Approach.** Key each string by its sorted form (or 26-char frequency string).

**Java:**
```java
import java.util.*;

static List<List<String>> groupAnagrams(String[] s) {
    HashMap<String, List<String>> m = new HashMap<>();
    for (String x : s) {
        char[] c = x.toCharArray();
        Arrays.sort(c);
        String k = new String(c);
        m.computeIfAbsent(k, kk -> new ArrayList<>()).add(x);
    }
    return new ArrayList<>(m.values());
}
```

**Rust:**
```rust
use std::collections::HashMap;

fn group_anagrams(s: Vec<String>) -> Vec<Vec<String>> {
    let mut m: HashMap<Vec<u8>, Vec<String>> = HashMap::new();
    for x in s {
        let mut k = x.as_bytes().to_vec();
        k.sort_unstable();
        m.entry(k).or_default().push(x);
    }
    m.into_values().collect()
}
```

---

## P5 — Longest substring without repeating characters

**Approach.** Sliding window. Track last position of each character; when seen, advance left to `lastPos + 1`. O(n).

**Java:**
```java
static int longestUnique(String s) {
    int[] lastSeen = new int[256];
    Arrays.fill(lastSeen, -1);
    int best = 0, l = 0;
    for (int r = 0; r < s.length(); r++) {
        char c = s.charAt(r);
        if (lastSeen[c] >= l) l = lastSeen[c] + 1;
        lastSeen[c] = r;
        best = Math.max(best, r - l + 1);
    }
    return best;
}
```

**Rust:**
```rust
fn longest_unique(s: &str) -> usize {
    let b = s.as_bytes();
    let mut last_seen = vec![-1i64; 256];
    let mut best = 0usize;
    let mut l = 0i64;
    for r in 0..b.len() {
        let c = b[r] as usize;
        if last_seen[c] >= l { l = last_seen[c] + 1; }
        last_seen[c] = r as i64;
        best = best.max((r as i64 - l + 1) as usize);
    }
    best
}
```

---

## P6 — String compression

**Problem.** Replace runs of the same character with `<char><count>`, e.g. `aaabbc` → `a3b2c1`.

**Java:**
```java
static String compress(String s) {
    StringBuilder sb = new StringBuilder();
    int n = s.length(), i = 0;
    while (i < n) {
        int j = i;
        while (j < n && s.charAt(j) == s.charAt(i)) j++;
        sb.append(s.charAt(i)).append(j - i);
        i = j;
    }
    return sb.toString();
}
```

**Rust:**
```rust
fn compress(s: &str) -> String {
    let b = s.as_bytes();
    let mut out = String::new();
    let mut i = 0;
    while i < b.len() {
        let mut j = i;
        while j < b.len() && b[j] == b[i] { j += 1; }
        out.push(b[i] as char);
        out.push_str(&(j - i).to_string());
        i = j;
    }
    out
}
```

---

## P7 — Valid parentheses (only one bracket type)

**Java:**
```java
static boolean valid(String s) {
    int bal = 0;
    for (int i = 0; i < s.length(); i++) {
        if (s.charAt(i) == '(') bal++;
        else bal--;
        if (bal < 0) return false;
    }
    return bal == 0;
}
```

**Rust:**
```rust
fn valid(s: &str) -> bool {
    let mut bal = 0i32;
    for &c in s.as_bytes() {
        bal += if c == b'(' { 1 } else { -1 };
        if bal < 0 { return false; }
    }
    bal == 0
}
```

---

## P8 — Valid parentheses (multiple bracket types)

**Approach.** Stack of expected close brackets. For `(`, push `)`; for `[`, push `]`; for `{`, push `}`. For close brackets, pop and verify.

**Java:**
```java
import java.util.*;

static boolean valid(String s) {
    Deque<Character> st = new ArrayDeque<>();
    for (int i = 0; i < s.length(); i++) {
        char c = s.charAt(i);
        if      (c == '(') st.push(')');
        else if (c == '[') st.push(']');
        else if (c == '{') st.push('}');
        else if (st.isEmpty() || st.pop() != c) return false;
    }
    return st.isEmpty();
}
```

**Rust:**
```rust
fn valid(s: &str) -> bool {
    let mut st: Vec<u8> = Vec::new();
    for &c in s.as_bytes() {
        match c {
            b'(' => st.push(b')'),
            b'[' => st.push(b']'),
            b'{' => st.push(b'}'),
            _ => match st.pop() { Some(x) if x == c => (), _ => return false },
        }
    }
    st.is_empty()
}
```

---

## P9 — Naive substring search

**Approach.** For each starting position `i` in `text`, compare against `pat`.  O(n·m).

**Java:**
```java
static int find(String text, String pat) {
    int n = text.length(), m = pat.length();
    for (int i = 0; i + m <= n; i++) {
        int j = 0;
        while (j < m && text.charAt(i + j) == pat.charAt(j)) j++;
        if (j == m) return i;
    }
    return -1;
}
```

**Rust:**
```rust
fn find(t: &str, p: &str) -> Option<usize> {
    let (tb, pb) = (t.as_bytes(), p.as_bytes());
    if pb.is_empty() { return Some(0); }
    for i in 0..=tb.len().saturating_sub(pb.len()) {
        if tb[i..i + pb.len()] == *pb { return Some(i); }
    }
    None
}
```

For O(n+m) string matching, see [41 — KMP / Z](../41-strings-z-kmp-hashing/).

---

## P10 — Longest palindromic substring (expand around center)

**Approach.** For each index `i`, expand both odd-length (around `i`) and even-length (around `i, i+1`). O(n²).

**Java:**
```java
static String longestPal(String s) {
    int bestL = 0, bestR = 0;
    for (int i = 0; i < s.length(); i++) {
        int[] a = expand(s, i, i);
        int[] b = expand(s, i, i + 1);
        if (a[1] - a[0] > bestR - bestL) { bestL = a[0]; bestR = a[1]; }
        if (b[1] - b[0] > bestR - bestL) { bestL = b[0]; bestR = b[1]; }
    }
    return s.substring(bestL, bestR + 1);
}
static int[] expand(String s, int l, int r) {
    while (l >= 0 && r < s.length() && s.charAt(l) == s.charAt(r)) { l--; r++; }
    return new int[]{l + 1, r - 1};
}
```

**Rust:**
```rust
fn longest_pal(s: &str) -> String {
    let b = s.as_bytes();
    let n = b.len();
    let (mut bl, mut br) = (0usize, 0usize);
    let expand = |l: i64, r: i64| -> (i64, i64) {
        let (mut l, mut r) = (l, r);
        while l >= 0 && (r as usize) < n && b[l as usize] == b[r as usize] { l -= 1; r += 1; }
        (l + 1, r - 1)
    };
    for i in 0..n {
        let (l1, r1) = expand(i as i64, i as i64);
        let (l2, r2) = expand(i as i64, i as i64 + 1);
        if (r1 - l1) > (br as i64 - bl as i64) { bl = l1 as usize; br = r1 as usize; }
        if l2 <= r2 && (r2 - l2) > (br as i64 - bl as i64) { bl = l2 as usize; br = r2 as usize; }
    }
    String::from_utf8(b[bl..=br].to_vec()).unwrap()
}
```

For O(n) palindrome detection, **Manacher's algorithm** exists. Mostly overkill for 1800.

---

## Practice list

- CF 4C — Registration system
- CF 122B — Lucky Substring
- CF 271A — Beautiful Year
- CF 580A — Kefa and First Steps *(strings + max-window-ish)*
- CF 158B — Taxi *(string-ish; greedy)*
- CF 432D — Prefixes and Suffixes *(KMP — covered later)*
- CF 379A — New Year Garland
- CF 230A — Dragons
- CF 1245A — Good ol' Numbers Coloring
- CF 1006A / B / C series

---

**Next:** [03-linked-lists](../03-linked-lists/)
