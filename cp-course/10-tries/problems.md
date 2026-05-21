# 10 — Tries — Problems

---

## P1 — Standard string trie (insert / search / startsWith)

See README.

---

## P2 — Maximum XOR of two numbers in array

**Problem.** Array `a[]`. Find `max(a[i] ^ a[j])`.

**Approach.** Insert all into a binary trie. For each `a[i]`, query maxXor.

**Java:** see README's `BinTrie` — call `insert(a[i])` for all, then `maxXor(a[i])` for each.

```java
int best = 0;
BinTrie t = new BinTrie();
for (int x : a) t.insert(x);
for (int x : a) best = Math.max(best, t.maxXor(x));
```

---

## P3 — Count pairs with XOR < K

**Approach.** Binary trie maintaining subtree counts. For each query bit, depending on `k`'s bit and `x`'s bit, decide which subtree contributes "all" and which to recurse into.

This is a more advanced trick — variant in CF 706D and similar.

```java
class CntTrie {
    int[][] ch = new int[/*size*/3_000_000][2];
    int[] cnt = new int[3_000_000];
    int sz = 1;

    void insert(int x) {
        int n = 0;
        for (int b = 30; b >= 0; b--) {
            int bit = (x >> b) & 1;
            if (ch[n][bit] == 0) ch[n][bit] = sz++;
            n = ch[n][bit];
            cnt[n]++;
        }
    }
    int countLess(int x, int k) {       // # of inserted y with x^y < k
        int n = 0, ans = 0;
        for (int b = 30; b >= 0; b--) {
            if (n == 0 && cnt[ch[n][(x>>b)&1]] == 0 && cnt[ch[n][1-((x>>b)&1)]] == 0) break;
            int xb = (x >> b) & 1, kb = (k >> b) & 1;
            if (kb == 1) {
                if (ch[n][xb] != 0) ans += cnt[ch[n][xb]];     // all of these y produce 0 in this bit -> y^x < k
                n = ch[n][xb ^ 1];
            } else {
                n = ch[n][xb];
            }
            if (n == 0) return ans;
        }
        return ans;
    }
}
```

Used in CF 706D (in solving format-shifted problems).

---

## P4 — Word search II (LeetCode 212)

**Problem.** Given board of letters and list of words, return all words found in the board.

**Approach.** Build a trie of words. DFS from each cell, advancing in both the trie and the board.

```java
char[][] board;
int R, C;
Set<String> found;
class Trie { Trie[] ch = new Trie[26]; String word; }

List<String> findWords(char[][] b, String[] words) {
    board = b; R = b.length; C = b[0].length;
    Trie root = new Trie();
    for (String w : words) {
        Trie n = root;
        for (char c : w.toCharArray()) {
            int i = c - 'a';
            if (n.ch[i] == null) n.ch[i] = new Trie();
            n = n.ch[i];
        }
        n.word = w;
    }
    found = new HashSet<>();
    for (int r = 0; r < R; r++) for (int c = 0; c < C; c++) dfs(r, c, root);
    return new ArrayList<>(found);
}
void dfs(int r, int c, Trie n) {
    if (r < 0 || r >= R || c < 0 || c >= C) return;
    char ch = board[r][c];
    if (ch == '#' || n.ch[ch - 'a'] == null) return;
    n = n.ch[ch - 'a'];
    if (n.word != null) found.add(n.word);
    board[r][c] = '#';
    dfs(r+1, c, n); dfs(r-1, c, n); dfs(r, c+1, n); dfs(r, c-1, n);
    board[r][c] = ch;
}
```

---

## Practice

- LeetCode 208, 212, 421, 1707 (max XOR with element from array)
- CF 706D — Vasiliy's Multiset (binary trie + insert/erase/maxXor with offline)
- CF 282E — Sausage Maximization
- CF 1216F — Wi-Fi (trie or other)
- CF 271D — Good Substrings (counting distinct substrings via trie)

---

**Next:** [11-graphs-representation](../11-graphs-representation/)
