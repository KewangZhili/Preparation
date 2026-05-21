# 10 — Tries

> Goal: prefix-based string lookups in O(L) where L is the string length. Also the classical structure for "max XOR pair" problems.

---

## 1. What a trie is

A trie (prefix tree) stores a set of strings as a tree where each edge is labeled with one character (or one bit, for binary tries). A path from root to a node spells out a prefix.

Operations:
- **Insert(s):** O(|s|).
- **Contains(s):** O(|s|).
- **Has prefix p:** O(|p|).
- **Count of strings with prefix p:** O(|p|) if you maintain a count per node.

---

## 2. Java implementation (lowercase a–z)

```java
class Trie {
    Trie[] ch = new Trie[26];
    boolean end;
    int cntEnd;          // number of strings ending here
    int cntPrefix;       // number of strings passing through

    void insert(String s) {
        Trie n = this;
        n.cntPrefix++;
        for (int i = 0; i < s.length(); i++) {
            int c = s.charAt(i) - 'a';
            if (n.ch[c] == null) n.ch[c] = new Trie();
            n = n.ch[c];
            n.cntPrefix++;
        }
        n.end = true;
        n.cntEnd++;
    }

    boolean contains(String s) {
        Trie n = this;
        for (int i = 0; i < s.length(); i++) {
            int c = s.charAt(i) - 'a';
            if (n.ch[c] == null) return false;
            n = n.ch[c];
        }
        return n.end;
    }

    int countWithPrefix(String p) {
        Trie n = this;
        for (int i = 0; i < p.length(); i++) {
            int c = p.charAt(i) - 'a';
            if (n.ch[c] == null) return 0;
            n = n.ch[c];
        }
        return n.cntPrefix;
    }
}
```

For arbitrary characters, use `HashMap<Character, Trie>` instead of an array — slower but flexible.

---

## 3. Array-of-arrays trie (faster, memory-friendly)

For high performance, store the trie as flat arrays:

```java
static int N = 200_005;
static int[][] ch = new int[N][26];
static int[] cntPrefix = new int[N];
static boolean[] end = new boolean[N];
static int sz = 1;          // node 0 is root

static void insert(String s) {
    int n = 0;
    cntPrefix[n]++;
    for (int i = 0; i < s.length(); i++) {
        int c = s.charAt(i) - 'a';
        if (ch[n][c] == 0) ch[n][c] = sz++;
        n = ch[n][c];
        cntPrefix[n]++;
    }
    end[n] = true;
}
```

This is what you'll see in fast-trie templates. Avoids `new Trie()` per node.

---

## 4. Rust implementation

```rust
struct Trie {
    ch: Vec<[i32; 26]>,
    end: Vec<bool>,
    cnt: Vec<i32>,
}

impl Trie {
    fn new() -> Self {
        Self { ch: vec![[-1; 26]], end: vec![false], cnt: vec![0] }
    }
    fn insert(&mut self, s: &str) {
        let mut n = 0usize;
        self.cnt[n] += 1;
        for &b in s.as_bytes() {
            let c = (b - b'a') as usize;
            if self.ch[n][c] == -1 {
                let nx = self.ch.len();
                self.ch.push([-1; 26]);
                self.end.push(false);
                self.cnt.push(0);
                self.ch[n][c] = nx as i32;
            }
            n = self.ch[n][c] as usize;
            self.cnt[n] += 1;
        }
        self.end[n] = true;
    }
    fn contains_prefix(&self, p: &str) -> bool {
        let mut n = 0usize;
        for &b in p.as_bytes() {
            let c = (b - b'a') as usize;
            if self.ch[n][c] == -1 { return false; }
            n = self.ch[n][c] as usize;
        }
        true
    }
}
```

---

## 5. Binary trie — the XOR pattern

For "maximize/minimize XOR with a number from a set":

Insert each number bit-by-bit (MSB first). To find max XOR with `x`, walk the trie greedily preferring the bit that flips with `x`'s current bit.

```java
class BinTrie {
    int[][] ch = new int[3_000_000][2];
    int sz = 1;

    void insert(int x) {
        int n = 0;
        for (int b = 30; b >= 0; b--) {
            int bit = (x >> b) & 1;
            if (ch[n][bit] == 0) ch[n][bit] = sz++;
            n = ch[n][bit];
        }
    }
    int maxXor(int x) {
        int n = 0, ans = 0;
        for (int b = 30; b >= 0; b--) {
            int bit = (x >> b) & 1;
            int want = 1 - bit;
            if (ch[n][want] != 0) { ans |= (1 << b); n = ch[n][want]; }
            else n = ch[n][bit];
        }
        return ans;
    }
}
```

Used in problems like "max XOR pair in array", LeetCode 421, CF 706D, etc.

---

## 6. Aspects to know

- [x] Trie node structure (alphabet array vs HashMap)
- [x] Insert / contains / count-with-prefix
- [x] Array-flat tries for speed
- [x] Binary trie for XOR maximization
- [x] Suggested-words / autocomplete
- [x] Word-search-in-grid (DFS + trie)
- [x] Counting distinct substrings (related to suffix structures)

---

**Next:** [problems.md](./problems.md), then [11-graphs-representation](../11-graphs-representation/).
