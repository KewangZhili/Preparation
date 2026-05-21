# 48 — Roadmap to 1800+

> The concrete week-by-week plan to get from "I know the modules in this course" to "I'm rated 1800+ on Codeforces".

---

## 0. Prerequisite

You've worked through modules 00–47 of this course. You can read each module's `README.md` and code its key algorithms from memory. Most "Try this" problems have been done.

If you're not there yet, do that first. The roadmap below assumes you can write any standard algorithm in this course on demand.

---

## 1. The 1800 plateau — what's actually required

Codeforces 1800 means consistently solving Div2 A, B, C and Div2 D more often than not. The skills required:

1. **Speed on A/B**: simple ad-hoc, math, simulation. Solve in 10–20 minutes total.
2. **Recognition on C**: identify the technique within 5 minutes; code in 20.
3. **D = the differentiator**: usually one of the canonical patterns from this course (DP, BS-on-answer, greedy + sort, simple graph traversal, number theory, two-pointer + invariant).

You don't need new algorithms above what this course covers. You need **familiarity** — pattern recognition built up by solving 200–400 problems.

---

## 2. The phased plan

### Phase 1 (weeks 1–3): Confirm fundamentals

- Re-read modules 00–06. Confirm fast I/O, `int`/`long` discipline, hash-map idioms.
- Solve 30 CF problems rated 800–1100. Goal: speed on A/B.
- ~ 1 hour/day equivalent (you have 30 min Mon–Wed, 1h Thu, 2h Fri/Sat/Sun ≈ 8h/week).

### Phase 2 (weeks 4–7): Linear / search / sort patterns

- Modules 16–20.
- Solve 30 CF problems rated 1100–1400 emphasizing two-pointer, sliding window, BS, prefix sums.
- Start tracking which category each problem fell into in a personal patterns book.

### Phase 3 (weeks 8–11): Graphs

- Modules 31–34 (BFS/DFS, shortest paths, MST, topo).
- Solve 25 problems rated 1300–1600 emphasizing graphs.
- 35 (bridges/articulation), 36 (SCC), 37 (LCA) — read the modules; solve 1–2 problems each. These appear less frequently at 1800.

### Phase 4 (weeks 12–15): DP — the big block

- Modules 24–25 deeply. 26 (tree DP) heavily.
- Atcoder DP Educational Contest A–Z. Probably the single best DP training resource ever made.
- ~ 30 DP problems on CF rated 1400–1700.
- Module 27 (bitmask DP) — solve 5 problems.

### Phase 5 (weeks 16–18): Greedy / Number theory / Bits / Strings

- Modules 23 (greedy), 38–41.
- ~ 30 mixed problems rated 1400–1700.
- Heavy emphasis on **proving** greedy correctness (exchange argument).

### Phase 6 (weeks 19–22): Contest practice

- Daily virtual contests on CF (a past Div2 round).
- After each: read editorial; classify problems; redo any you couldn't solve.
- Goal: solve A, B, C consistently in under 60 minutes; fail D less often.

### Phase 7 (weeks 23+): Live contests

- Compete in every CF Round you can.
- Don't change your training. Keep the daily problem habit.

---

## 3. Per-day micro-routine (assuming this course's time budget)

**Mon, Tue, Wed (30 min/day):**
- Solve 1 easy problem (rated 800–1300). Or read 1 module + 1 problem.
- Don't push. Just consistency.

**Thu (1 h):**
- 1 medium problem (rated 1300–1600).
- Read editorial if you couldn't solve in 45 minutes. Re-implement the next day if you struggled.

**Fri (2 h):**
- 1 virtual contest (Div2; first 3 problems).
- Or 2 medium problems.

**Sat (2 h):**
- 1 full virtual Div2 contest.
- Spend 30 min on upsolving (problems you couldn't solve, with editorial help).

**Sun (2 h):**
- Read 1 module from this course (the one you're due for).
- Solve 2 problems matching that module's topic.

Total: ~10 h/week. With this pace, plan ~20–30 weeks to reach 1800 if you start at 1200, depending on background.

---

## 4. Tracking your progress

Maintain a spreadsheet:
- Date, problem, rating, time spent, technique used, "got it / read editorial / couldn't".
- Weekly summary: which technique categories you used / failed at most.

When you see a category dominating your "couldn't" column, it's your weakness for next week's emphasis.

---

## 5. Specific problem lists

### "Speed up A/B" (rated 800–1100)

CF: 4A, 1A, 71A, 158A, 4C, 50A, 281A, 339A, 282A, 705A, 137A, 200B, 977A, 1352A, 1196A, 1335A.

### "Pattern recognition C" (rated 1100–1400)

CF: 1352B, 1335C, 1077B, 1294B, 1325C, 1362C, 1335B, 1359B, 1296B, 1426A, 1234B2, 1399C.

### "DP D" (rated 1400–1700)

CF Edu DP Contest A through Z (almost all of them).
CF: 1188A1, 467C, 1097D, 1118F1, 1133E, 1183D, 1426E.

### "Graph D" (rated 1400–1700)

CF: 1064B (or D series), 754B, 519E, 1148D, 1167C, 1334B.

### "BS on answer / two-pointer D" (rated 1400–1700)

CF: 1118D2, 1117C, 1132C, 1182D, 1117C, 1117B, 1117C.

(Many CF problems have moved positions over years; use the rating filter on CF problemset to find current 1400–1700 ratings.)

---

## 6. Common ratings traps

- **Plateau at 1500.** The fix is usually DP. Spend a focused 2 weeks on Atcoder DP Contest.
- **Plateau at 1700.** The fix is usually graph DP / tree DP / harder DP optimizations.
- **Random WA in C/D.** Implementation discipline. Rewrite using `long`, double-check edge cases (n=1, all-equal, max), test on random inputs.
- **TLE on accepted-looking solutions.** Re-check complexity; check `HashMap` adversarial; check `Arrays.sort(int[])`.

---

## 7. Mental discipline

- **Don't skip problems.** If you can't solve, read editorial fully, re-implement, *then* move on.
- **Don't grind too far above your rating.** Stay 100–200 above; struggle, but make progress.
- **Don't memorize "tricks" without understanding.** A trick you don't understand will fail in a slightly different context.
- **Sleep before rated contests.** Tired brains tilt easily after one WA.

---

## 8. The 1800 contract

If you do the plan above for 6 months:
- ~ 240 problems solved.
- ~ 24 virtual contests.
- ~ 24 live rounds.

You will be 1800. The math works. Just be consistent.

---

That's the plan. Now execute.

— Back to [README](../README.md).
