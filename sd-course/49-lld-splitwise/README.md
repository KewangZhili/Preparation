# 49 — LLD: Splitwise

## 1. Requirements

- Add expense; split among N users.
- Equal / exact / percentage / share split.
- Track who owes whom.
- Show balance per user.
- Settle up.
- Groups (closed sets of users).

---

## 2. Entities

- **User**.
- **Group**.
- **Expense** (paid by, split type, total, participants).
- **Split** (per-user share).
- **Balance** (between two users; net).
- **SettlementService**.

---

## 3. Core idea: graph of debts

`balance[A][B] = how much A owes B` (or negative if B owes A). Maintain pairwise balance per user pair.

When A pays $100 for 4 people including A:
- Each owes $25.
- A → B: -25 (B owes A 25).
- B → A: +25 (B owes A 25). Same thing; symmetric.

Actually maintain `balanceSheet.get(A).get(B) = X` meaning A owes B X.

---

## 4. Class skeleton

```java
class User {
    String id;
    String name;
}

enum SplitType { EQUAL, EXACT, PERCENT }

class Split {
    User user;
    long amountCents;          // for EXACT: actual amount
                               // for PERCENT: percent
                               // for EQUAL: ignored
}

class Expense {
    String expenseId;
    User paidBy;
    long totalCents;
    SplitType type;
    List<Split> splits;
    String description;
    Instant ts;
}

class ExpenseManager {
    Map<String, User> users;
    // balanceSheet[A][B] = how much A owes B (positive); negative means B owes A
    Map<String, Map<String, Long>> balanceSheet = new HashMap<>();

    public void addExpense(Expense e) {
        Map<User, Long> shares = computeShares(e);
        for (Map.Entry<User, Long> s : shares.entrySet()) {
            User u = s.getKey();
            long owed = s.getValue();
            if (u.equals(e.paidBy)) continue;
            adjust(u.id, e.paidBy.id, owed);
        }
    }

    private Map<User, Long> computeShares(Expense e) {
        Map<User, Long> out = new HashMap<>();
        switch (e.type) {
            case EQUAL: {
                long share = e.totalCents / e.splits.size();
                for (Split s : e.splits) out.put(s.user, share);
                break;
            }
            case EXACT:
                for (Split s : e.splits) out.put(s.user, s.amountCents);
                break;
            case PERCENT:
                for (Split s : e.splits)
                    out.put(s.user, e.totalCents * s.amountCents / 100);
                break;
        }
        return out;
    }

    private void adjust(String fromId, String toId, long delta) {
        long cur = balanceSheet.computeIfAbsent(fromId, k -> new HashMap<>())
                                .getOrDefault(toId, 0L);
        balanceSheet.get(fromId).put(toId, cur + delta);
        long curRev = balanceSheet.computeIfAbsent(toId, k -> new HashMap<>())
                                   .getOrDefault(fromId, 0L);
        balanceSheet.get(toId).put(fromId, curRev - delta);
    }

    public Map<String, Long> showBalance(String userId) {
        return balanceSheet.getOrDefault(userId, Map.of());
    }

    public void settle(String fromId, String toId, long amount) {
        adjust(fromId, toId, -amount);
    }
}
```

---

## 5. Strategy pattern

Different `SplitStrategy`s. The `computeShares` method acts as the strategy hub; cleaner: each strategy is its own class.

```java
interface SplitStrategy { Map<User, Long> compute(Expense e); }
class EqualSplit implements SplitStrategy { ... }
class ExactSplit implements SplitStrategy { ... }
class PercentSplit implements SplitStrategy { ... }
```

---

## 6. Settlement simplification

For groups, the pairwise balance graph can be simplified ("simplify debts"):
- If A owes B 10, B owes C 10 → simplify: A owes C 10.

Reduces the number of transactions. Algorithm: greedy (largest creditor + largest debtor settle).

---

## 7. Concurrency

`addExpense` and `settle` mutate `balanceSheet`. Synchronize at user-pair level (lock on a canonical (min, max) of IDs).

---

## 8. Extensions

- Currency conversion (multi-currency expenses).
- Recurring expenses.
- Receipts (image upload).
- Notifications (push when added to expense).

---

**Next:** [50-lld-snake-ladder](../50-lld-snake-ladder/)
