# 44 — Game Theory: Nim, Sprague-Grundy

> Goal: solve "two-player zero-sum impartial game" problems via Grundy numbers.

---

## 1. Nim

The most basic combinatorial game. Several piles of stones; each turn, remove ≥ 1 from one pile; whoever can't move loses.

**Sprague-Grundy theorem says:** The game is a win for the first player iff `XOR of all pile sizes != 0`. The optimal move is to make the XOR 0.

---

## 2. Grundy numbers

For an impartial game where the game can be decomposed:

```
g(state) = mex({ g(next_state) for next_state reachable from state })
```

Where `mex` is the minimum excludant — the smallest non-negative integer not in the set.

`g(state) == 0` means *losing* position (for the player to move).
`g(state) != 0` means *winning* position.

For composite games (XOR of independent subgames), `g(combined) = XOR(g(sub1), g(sub2), ...)`. This is the **Sprague-Grundy theorem**.

---

## 3. Computing Grundy values

```java
int grundy(int state) {
    if (memo[state] != -1) return memo[state];
    Set<Integer> reachable = new HashSet<>();
    for (int next : moves(state)) reachable.add(grundy(next));
    int mex = 0;
    while (reachable.contains(mex)) mex++;
    return memo[state] = mex;
}
```

For most problems, you compute Grundy values for small states then look for a pattern.

---

## 4. Common games

- **Nim**: g(pile of n) = n.
- **Misère Nim** (last player to move loses): same XOR rule for piles ≥ 2; edge case for piles all = 1.
- **Subtraction game** (each turn remove `s ∈ S`): periodic Grundy values, often.
- **Staircase Nim**, **Coin Turning Game**, **Hackenbush** — special cases with neat closed forms.

---

## 5. The recipe

Many "two-player impartial game" problems decompose:
1. Identify the game pieces / components.
2. Compute Grundy values for components.
3. XOR them.
4. Non-zero → first player wins.

Often the components have small state spaces (n ≤ 100 or so), so Grundy computation is straightforward.

---

## 6. Aspects to know

- [x] Nim with XOR rule
- [x] Grundy number / mex
- [x] Sprague-Grundy theorem (XOR of subgames)
- [x] Common patterns (Nim, subtraction games, staircase Nim)
- [x] Pattern-finding by computing small Grundy tables

---

**Next:** [problems.md](./problems.md), then [45-meet-in-middle](../45-meet-in-middle/).
