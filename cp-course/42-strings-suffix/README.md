# 42 — Suffix Arrays / Automata — Overview

> Goal: recognize when these tools apply. Building them is heavyweight; for 1800 you mostly *know they exist* and use libraries / templates when needed.

---

## 1. Suffix array

The sorted array of all suffixes of `s` (represented by starting indices).

For `s = "banana"`, suffixes are `["banana", "anana", "nana", "ana", "na", "a"]`; sorted: `["a", "ana", "anana", "banana", "na", "nana"]`; SA = `[5, 3, 1, 0, 4, 2]`.

Construction in O(n log² n) (cyclic doubling) or O(n log n) (DC3/SA-IS). For 1800 use a templated O(n log n) version.

LCP array (longest common prefix between consecutive suffixes in SA order) computed in O(n) via Kasai's algorithm.

Applications:
- Number of distinct substrings = `n*(n+1)/2 - sum(LCP[i])`.
- Longest common substring of two strings (concatenate with separator; find max LCP that crosses).
- Substring search via binary search on SA.

---

## 2. Suffix automaton (SAM)

A linear-size automaton recognizing all substrings of `s`. Built in O(n) (online).

Used for:
- Counting distinct substrings.
- Longest common substring of two strings.
- Pattern matching with multiple queries.

Heavy. Most 1800 problems can be solved without SAM.

---

## 3. Aho-Corasick

For matching a *set* of patterns against a text simultaneously. Builds a trie + failure links (KMP-style). Time linear in input + total pattern length + occurrences.

Used in: "find all occurrences of any of K patterns in text".

---

## 4. Aspects to know

- [x] Recognize suffix array problems (distinct substrings, LCP, longest common substring)
- [x] Know SAM exists (for advanced problems)
- [x] Aho-Corasick for multi-pattern search

For 1800: KMP, Z, and rolling hash cover most string-matching problems. Reach for SA/SAM only after you've seen a few problems where they're really required.

---

**Next:** [problems.md](./problems.md), then [43-geometry-basic](../43-geometry-basic/).
