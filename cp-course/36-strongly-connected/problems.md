# 36 — Strongly Connected Components — Problems

---

## P1 — Count SCCs

(See README's `kosaraju` returning `c`.)

---

## P2 — Min edges to add to make whole graph one SCC

**Approach.** Build SCC condensation. Count source SCCs and sink SCCs. Answer = `max(sources, sinks)` (0 if already one SCC).

---

## P3 — 2-SAT (recognize)

For clauses `(x_i OR x_j)`, build implication graph: `(¬a → b)` and `(¬b → a)`. SAT iff for every variable, `v` and `¬v` are in different SCCs.

Heavy for 1800. Recognize the pattern.

---

## Practice

- CF 22E — Scheme
- CF 427C — Checkposts
- CF Edu — "SCC" course
- CF 776D — The Door Problem (2-SAT)

---

**Next:** [37-lca-binary-lifting](../37-lca-binary-lifting/)
