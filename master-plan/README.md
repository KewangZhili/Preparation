# Master Plan — 4 Courses, 1 Calendar

A unified study plan covering:
- **Java course** at `~/java-course/` (30 modules + 4 deep-dive supplements).
- **Rust course** at `~/rust-course/` (29 modules + 2 deep-dive supplements).
- **CP course** at `~/cp-course/` (49 modules + per-topic problems).
- **System Design course** at `~/sd-course/` (57 modules across networks, HLD, LLD).

Time budget: **30 min Mon–Wed (1.5h), 1 hr Thu (1h), 2 hr Fri/Sat/Sun (6h) = ~ 8.5 hours/week.**

This document gives:
1. The recommended order across courses.
2. A weekly timetable.
3. A multi-month calendar showing what to do, what to interleave, and why.

---

## 1. Why this order

You have four overlapping skill ladders:

- **Java** — your primary language. Foundation for everything (CP solutions, SD interviews, day-job at SFDC).
- **Rust** — secondary language. Reinforces ownership/lifetimes thinking. Useful for performance-critical CP and modern services.
- **CP** — algorithm fluency + interview-ready DSA. Helps with Java/Rust by enforcing fast, correct code.
- **SD** — architecture / interview / production skill. Required for senior engineering.

The dependencies:
- Java basics (modules 01–11) must come before serious CP.
- CP DSA (basic data structures, M01–06) reinforces Java OOP / collections.
- Java concurrency / JVM (M18–21) deepens *while* doing CP graphs/DP.
- Rust ownership (M05–07) is best learned after Java is comfortable.
- SD networking + storage can run in parallel with anything.
- SD HLD case studies are best after seeing some Java/Spring patterns (M25–26).

The order below interleaves all four with these dependencies in mind.

---

## 2. The weekly timetable (recurring)

Per-week shape (8.5 h):

```
Mon (30 min): light study — read 1 short module / problem
Tue (30 min): same
Wed (30 min): same
Thu (1 hr):  medium block — 1 module deep, or 1 medium CP problem
Fri (2 hr):  long block — typically CP focused (problems / contest)
Sat (2 hr):  long block — CP virtual contest OR new course module
Sun (2 hr):  long block — review + writing OR system design case study
```

This shape repeats every week. The *content* per slot rotates as the calendar progresses.

---

## 3. The 6-month calendar

| Phase | Weeks | Java | Rust | CP | SD |
|---|---|---|---|---|---|
| **1. Java foundations** | 1–4 | M01–11 | — | M01–03 | M01–03 |
| **2. CP DSA basics** | 5–8 | M12–17 | — | M04–13 (linear DS) | M04–08 (networking) |
| **3. Concurrency + intro Rust** | 9–12 | M18–22 + 21b | M01–07 | M14–20 (algos) | M09–15 (storage) |
| **4. Spring + DP + Rust progress** | 13–16 | M23–27 + 25b/26b | M08–14 | M21–25 (recursion + DP) | M16–22 (distributed + service) |
| **5. SD HLD focus** | 17–20 | M27b + 28 | M15–20 | M26–32 (DP + graphs) | M23–35 (ops + HLD) |
| **6. Polish + LLD + competition** | 21–24 | M28–29 review | M21–28 | M33–48 (advanced + roadmap) | M36–56 (HLD + LLD) |

Each phase is ~ 4 weeks ≈ 34 hours.

Below — what to actually do each week.

---

## 4. Phase 1 — Java foundations (Weeks 1–4)

Goal: be able to write any small Java program. Get a feel for the JVM. Set up CP toolchain.

### Week 1
- Mon–Wed (30 min each): Java M01 (what is Java), M02 (compilation pipeline), M03 (variables/primitives).
- Thu (1 hr): Java M04 (operators/control flow/methods).
- Fri (2 hr): Java M05 (Strings/arrays) + 1 LeetCode easy.
- Sat (2 hr): Java M06 (classes/objects). Code 1 small class (BankAccount). SD M01 (fundamentals).
- Sun (2 hr): Java M07 (packages) + M08 (access/static/final). SD M02 (CAP) + M03 (back-of-envelope).

### Week 2
- Mon–Wed: Java M09 (OOP pillars) over 3 days.
- Thu: Java M10 (inheritance/interfaces).
- Fri: Java M11 (equality/enums/records). 2 LeetCode easy.
- Sat: CP M00 (setup). Verify Java template works on Codeforces (submit 4A — Watermelon).
- Sun: CP M01 (arrays). Solve 5 array problems.

### Week 3
- Mon–Wed: SD M01 (re-read / consolidate), SD M02 + M03 deeper. Compute back-of-envelope for 2 systems on paper.
- Thu: Java M12 (generics).
- Fri: CP M01 problems P1–P10. Time them.
- Sat: CP M02 (strings). 5 string problems.
- Sun: CP M03 (linked lists) — read + solve interview classics.

### Week 4
- Mon–Wed: SD M04 (OSI/TCP/UDP), M05 (HTTP/HTTPS).
- Thu: Java M13 (collections).
- Fri: CP M04 (stacks + monotonic). Solve P1–P5.
- Sat: CP M05 (queues/deques). Solve sliding window max + min.
- Sun: SD M06 (DNS/CDN), M07 (LB), M08 (WS/gRPC).

**Phase 1 milestone**: you can write and submit Java code on Codeforces; you can describe TCP vs UDP, CAP, and load balancing.

---

## 5. Phase 2 — CP DSA + Networking (Weeks 5–8)

Goal: comfort with all linear data structures. Networking fluency.

### Week 5
- Mon–Wed: Java M14 (exceptions). Code error-handling patterns.
- Thu: Java M15 (lambdas).
- Fri: CP M06 (hash maps). 5 map problems including subarray sum K.
- Sat: CP M07 (heaps). K-th largest, top-K, merge K sorted.
- Sun: SD M09 (relational), M10 (NoSQL).

### Week 6
- Mon–Wed: Java M16 (streams).
- Thu: Java M17 (file I/O).
- Fri: CP M08 (binary trees). DFS + BFS templates.
- Sat: CP M09 (BST). LeetCode tree problems.
- Sun: SD M11 (KV), M12 (caching). Sketch a cache architecture for an imagined service.

### Week 7
- Mon–Wed: SD M13 (search), M14 (blob), M15 (warehouses).
- Thu: CP M10 (tries) + max XOR pair.
- Fri: CP M11 (graph rep) + M12 (DSU). Implement DSU template.
- Sat: CP M13 (segment trees). Code one full template; range-sum problem.
- Sun: CP M14 (Fenwick). Inversions count.

### Week 8
- Mon–Wed: SD M16 (replication/partitioning), M17 (consensus).
- Thu: CP M15 (sparse tables). Apply to 1 GCD-range problem.
- Fri: 1 virtual CF Div3 contest. Up to 90 min then upsolve.
- Sat: CP M16 (sorting). Counting sort + Java's `Arrays.sort` issue.
- Sun: CP M17 (binary search). Code template; 5 problems.

**Phase 2 milestone**: You can implement DSU, BIT, segment tree from memory. Confident on CF Div3 problems.

---

## 6. Phase 3 — Concurrency + Rust intro + Algos (Weeks 9–12)

Goal: Java concurrency and JVM internals. Start Rust. Master core algo patterns.

### Week 9
- Mon–Wed: Java M18 (concurrency basics + JMM).
- Thu: Java M19 (executors, locks, atomics).
- Fri: CP M18 (two pointers) + M19 (sliding window). 5 problems mixing both.
- Sat: CP M20 (prefix sums + diff arrays). Subarray sum K (revisit).
- Sun: SD M18 (distributed transactions, sagas), M19 (Kafka).

### Week 10
- Mon–Wed: Java M20 (CompletableFuture + virtual threads).
- Thu: Java M21 (JVM internals — read in two passes).
- Fri: 1 CF virtual Div3. Upsolve to time-limit.
- Sat: Rust M01 (intro), M02 (compilation), M03 (variables).
- Sun: Rust M04 (operators). Submit 1 Rust solution to a CF problem (Watermelon).

### Week 11
- Mon–Wed: Java M21b (JVM deep). Read with attention.
- Thu: Java M22 (modern Java — records, sealed, pattern matching).
- Fri: Rust M05 (ownership) — most important Rust module.
- Sat: Rust M06 (borrowing). Solve 1 CP problem in Rust.
- Sun: Rust M07 (lifetimes). Small struct exercise.

### Week 12
- Mon–Wed: SD M20 (microservices), M21 (API design), M22 (event-driven).
- Thu: CP M21 (recursion/backtracking). Code subset/permutation generators.
- Fri: 1 CF virtual Div2 (first 3 problems).
- Sat: CP M22 (D&C) + power by squaring. Modular exponentiation template.
- Sun: CP M23 (greedy). 5 greedy problems with proof attempts.

**Phase 3 milestone**: Java concurrency + JVM clear. Rust ownership intuitive. Can solve CF Div3 fully.

---

## 7. Phase 4 — Spring + DP + Rust core (Weeks 13–16)

Goal: Spring Boot proficiency. DP fluency. Rust types/traits.

### Week 13
- Mon–Wed: Java M23 (build tools). Create a Maven + Gradle project.
- Thu: Java M24 (testing). Write 5 JUnit tests.
- Fri: CP M24 (DP intro). Atcoder Educational DP A–C.
- Sat: CP M25 (classical DP). Atcoder DP D–H.
- Sun: SD M23 (serverless), M24 (observability).

### Week 14
- Mon–Wed: Java M25 (Spring core). Build a small Spring app from memory.
- Thu: Java M25b (Spring core deep — proxies, lifecycle).
- Fri: CP M25 problems. LeetCode 322, 416, 300.
- Sat: CP M26 (tree DP). Tree diameter + house robber on tree.
- Sun: SD M25 (security), M26 (rate limiting).

### Week 15
- Mon–Wed: Java M26 (Spring Boot). Build a CRUD service end-to-end.
- Thu: Java M26b (Spring Boot deep — JPA gotchas, Actuator).
- Fri: 1 CF virtual Div2.
- Sat: CP M27 (bitmask DP). TSP + Atcoder DP O.
- Sun: Rust M08 (strings), M09 (structs/enums/matching).

### Week 16
- Mon–Wed: Java M27 (enterprise patterns).
- Thu: Java M27b (security/caching/messaging).
- Fri: CP M28 (digit DP). 1 problem.
- Sat: CP M29 (string DP). LCS + edit distance + palindrome partitioning.
- Sun: Rust M10 (modules), M11 (generics).

**Phase 4 milestone**: Built a Spring Boot service. Can solve standard DP from memory. Rust traits clear.

---

## 8. Phase 5 — SD HLD focus + Graphs (Weeks 17–20)

Goal: Architectural fluency. Comfort with all graph algorithms.

### Week 17
- Mon–Wed: SD M27 (resilience), M28 (CI/CD), M29 (containers/K8s).
- Thu: CP M30 (DP optimizations — recognize forms).
- Fri: CP M31 (BFS/DFS) + M32 (shortest paths). Code Dijkstra.
- Sat: CP M33 (MST). Code Kruskal.
- Sun: SD M30 (HLD template). Sketch URL shortener on paper.

### Week 18
- Mon–Wed: SD M31 (URL shortener), M32 (Twitter), M33 (chat). Sketch each.
- Thu: CP M34 (topo sort). Course schedule problem.
- Fri: 1 CF virtual Div2 + upsolve.
- Sat: CP M35 (bridges/articulation). Code Tarjan.
- Sun: Rust M12 (traits). Implement a few standard traits.

### Week 19
- Mon–Wed: SD M34 (Uber), M35 (YouTube). Trace through architecture.
- Thu: CP M36 (SCC). Kosaraju code.
- Fri: CP M37 (LCA). Binary lifting code.
- Sat: Rust M13 (collections), M14 (error handling).
- Sun: SD M36 (Instagram), M37 (rate limiter — LLD-flavored).

### Week 20
- Mon–Wed: SD M38 (payment), M39 (autocomplete).
- Thu: Rust M15 (closures/iterators). Convert 2 CP solutions to iterator-style.
- Fri: 1 CF virtual Div2.
- Sat: SD M40 (distributed cache), M41 (notification).
- Sun: SD M42 (collab doc). Sketch CRDT-based design.

**Phase 5 milestone**: Confident with all 12 HLD case studies. Strong on graphs.

---

## 9. Phase 6 — Polish + LLD + competition (Weeks 21–24)

Goal: Reach 1800 CF rating. Be ready for SD interviews.

### Week 21
- Mon–Wed: Rust M16 (smart pointers), M17 (file I/O).
- Thu: SD M43 (LLD fundamentals).
- Fri: CP M38 (number theory). Sieve + modular arithmetic.
- Sat: SD M44 (SOLID + patterns). Re-read.
- Sun: SD M45 (parking lot). Code in Java.

### Week 22
- Mon–Wed: Rust M18 (concurrency), M19 (async/Tokio).
- Thu: SD M46 (elevator). Code skeleton.
- Fri: CP M39 (combinatorics). nCr mod p template.
- Sat: SD M47 (vending machine), M48 (library mgmt).
- Sun: 1 CF virtual Div2 + upsolve.

### Week 23
- Mon–Wed: Rust M19b (async deep). Re-read.
- Thu: SD M49 (Splitwise). Code.
- Fri: CP M40 (bit manipulation). 5 XOR problems.
- Sat: SD M50 (snake/ladder), M51 (tic-tac-toe).
- Sun: CP M41 (KMP/Z/hashing). Code KMP from scratch.

### Week 24
- Mon–Wed: SD M52 (logger), M53 (LRU/LFU). LeetCode 146 + 460.
- Thu: SD M54 (rate limiter LLD).
- Fri: CP M42 (suffix structures — recognize), M43 (geometry — basic).
- Sat: SD M55 (decision checklists). Mock HLD with a friend.
- Sun: SD M56 (roadmap + mock review). Mock LLD.

**Phase 6 milestone**: Ready for senior-level interviews. CP rating 1500–1800.

---

## 10. Beyond Week 24

Continuing skills compound. After 6 months:

- **Daily** (30 min on weekdays): one CP problem rated 1500–1800. Or read one engineering blog post.
- **Weekly**: 1 virtual CF contest (Saturday). 1 SD case study revisit.
- **Monthly**: Build something. A side project that uses 3+ technologies (e.g., Rust + Postgres + Redis + Kafka).
- **Quarterly**: Mock interview round (with friend / Pramp / interviewing.io).
- **Yearly**: Read one major book — DDIA, Designing Distributed Systems, The Pragmatic Programmer, ML systems book, etc.

---

## 11. Tracking

Maintain a simple sheet:

| Date | Course | Module | Time | Notes |
|---|---|---|---|---|
| 2026-01-06 | Java | M01 | 30m | Hello world; Codeforces submit |
| 2026-01-07 | Java | M02 | 30m | Read JVM pipeline; ran javap -c |
| 2026-01-12 | CP | M01 problems | 2h | Solved P1-P10; Kadane in 5 min |
| ... |

Look at it each weekend. Note what you skipped and reschedule.

---

## 12. The two non-negotiable rules

1. **Don't break the streak.** If you miss a day, do 10 minutes the next; don't skip the week.
2. **Practice > reading.** Reading without coding ≈ no progress. Type each example. Submit each problem. Build each service.

---

## 13. Calendar overview (visual)

```
Month 1 (W1-4):  [Java foundations + CP basics + SD networking]
Month 2 (W5-8):  [Java + CP DSA + SD storage]
Month 3 (W9-12): [Concurrency + Rust + CP algos + SD distributed]
Month 4 (W13-16):[Spring Boot + DP + Rust types + SD ops]
Month 5 (W17-20):[SD HLD case studies + Graphs + Rust traits]
Month 6 (W21-24):[Polish + LLD + competition + mock interviews]
```

After Month 6: Strong Java + competent Rust + 1500-1800 CP + ready-to-interview SD.

---

## 14. Why this plan works

- **Spaced repetition** built in: each course gets touched every week, so concepts don't fade.
- **Interleaving**: Java concepts get reinforced by CP problems; SD concepts by case studies.
- **Compounding**: Java/Rust foundation → makes CP faster → makes SD easier (you understand performance / scaling).
- **Realistic time budget**: 8.5 h/week sustains for years; not the 20+ h/week burnout pattern.

---

## 15. Adjustments

If you fall behind on **CP**: skip to easier problems. Better to consistently solve 800-rated than to grind on stuck 1500-rated.

If you fall behind on **SD**: skip a case study or a deep-dive. The basics (M01–08) are critical; the case studies are skill-building but skippable.

If you fall behind on **Java/Rust**: prioritize Java (it's your daily-driver). Rust can wait.

Reset weekly; don't carry guilt.

---

## 16. Files

- `~/master-plan/README.md` (this file).
- `~/master-plan/calendar.md` — week-by-week breakdown (next file).
- `~/master-plan/tracking.md` — your log (start writing here).

---

This is the plan. Start at week 1. Review every Sunday.

— Best of luck.
