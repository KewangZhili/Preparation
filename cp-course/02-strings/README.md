# 02 — Strings

> Goal: handle text properly. Strings are *just* arrays of characters / bytes — but the contest API surface is large and easy to slow yourself down with.

---

## 1. Java vs Rust strings, in CP terms

**Java**
- `String` is immutable. Concat with `+` allocates. Use `StringBuilder` for building.
- `s.charAt(i)` returns a `char` (16-bit UTF-16 code unit).
- For competitive code, treat strings as byte arrays via `s.toCharArray()` when speed matters.

**Rust**
- `String` is owned, growable; `&str` is borrowed.
- For ASCII-only data (the vast majority of CP), use `s.as_bytes()` to get `&[u8]` and index by byte. *Don't* mess with `chars()` if you don't need Unicode.

```rust
let s: &str = ...;
let b: &[u8] = s.as_bytes();        // index in O(1) as bytes
let c: u8 = b[i];
let is_a = c == b'a';
```

---

## 2. Common ops

| Op | Java | Rust |
|---|---|---|
| Length | `s.length()` | `s.len()` (bytes!) |
| Char at | `s.charAt(i)` | `s.as_bytes()[i]` |
| Substring | `s.substring(l, r)` | `&s[l..r]` (byte indices, must be UTF-8 boundary) |
| Compare | `s.equals(t)` / `s.compareTo(t)` | `s == t` / `s.cmp(t)` |
| To array | `s.toCharArray()` | `s.as_bytes()` (read-only) or `s.chars().collect::<Vec<_>>()` |
| Reverse | `new StringBuilder(s).reverse().toString()` | `s.chars().rev().collect::<String>()` |
| Split | `s.split("regex")` | `s.split(' ')` etc. |
| Build | `StringBuilder` | `String::with_capacity(n)` + `push_str` |

Concat in a loop:
- Java: **always** `StringBuilder`. `s += x` in a loop is O(n²).
- Rust: `String::push_str` / `String::push`.

---

## 3. CP-specific patterns

### 3.1 Parse digits character-by-character

```java
int n = s.length();
int sum = 0;
for (int i = 0; i < n; i++) sum += s.charAt(i) - '0';
```

```rust
let sum: u32 = s.bytes().map(|b| (b - b'0') as u32).sum();
```

### 3.2 Frequency array (lowercase a–z)

```java
int[] cnt = new int[26];
for (char c : s.toCharArray()) cnt[c - 'a']++;
```

```rust
let mut cnt = [0i32; 26];
for &b in s.as_bytes() { cnt[(b - b'a') as usize] += 1; }
```

### 3.3 Palindrome check (two pointers)

```java
static boolean isPal(String s) {
    int i = 0, j = s.length() - 1;
    while (i < j) {
        if (s.charAt(i) != s.charAt(j)) return false;
        i++; j--;
    }
    return true;
}
```

```rust
fn is_pal(s: &str) -> bool {
    let b = s.as_bytes();
    let (mut i, mut j) = (0usize, b.len() - 1);
    while i < j {
        if b[i] != b[j] { return false; }
        i += 1; j -= 1;
    }
    true
}
```

(For `s.len() == 0`, handle specially or use `i + 1 < j + 2` style.)

### 3.4 Hash maps over strings

If keys are short or you have many strings, hashing the strings is fine. For repeated occurrence counting:
- Java: `HashMap<String, Integer>` + `merge(s, 1, Integer::sum)`.
- Rust: `HashMap<String, i32>` + `*entry(s).or_insert(0) += 1`.

For very long strings, **polynomial hashing** (module [41](../41-strings-z-kmp-hashing/)) is the technique.

---

## 4. Aspects to know

- [x] Read a token / a line / multiple words
- [x] Convert to char/byte array
- [x] Reverse, lowercase/uppercase
- [x] Compare lexicographically
- [x] Frequency counts
- [x] Palindrome check
- [x] Anagram detection
- [x] Substring search (naive + KMP — module [41](../41-strings-z-kmp-hashing/))
- [x] String splitting / joining
- [x] Numeric parsing
- [x] Polynomial hashing (module [41](../41-strings-z-kmp-hashing/))
- [x] Trie operations (module [10](../10-tries/))
- [x] Suffix structures (module [42](../42-strings-suffix/))

---

## 5. Try this

1. Read a string; output it reversed.
2. Read a string; output the count of each lowercase letter.
3. Check palindrome ignoring case and non-alpha characters.
4. Anagram check between two strings.
5. Longest common prefix of N strings.

Then go through [problems.md](./problems.md).

---

**Next:** [problems.md](./problems.md), then [03-linked-lists](../03-linked-lists/).
