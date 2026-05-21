# 47 — LLD: Vending Machine

## 1. Requirements

- Inventory of products at fixed prices.
- Accept coins / bills.
- Select product → dispense if enough credit.
- Refund insufficient.
- Refill / change inventory by operator.

---

## 2. Pattern: State pattern

Vending machine has clear states:
- **Idle** — waiting for coin.
- **HasCoin** — coins inserted; waiting for selection.
- **Dispensing** — handing out product.
- **OutOfStock** — for selected item.

Each state knows which transitions are valid. Replaces big `if/else`.

---

## 3. Class skeleton

```java
interface State {
    void insertCoin(Coin c);
    void selectProduct(String code);
    void cancel();
    void refill();           // operator-only
}

class VendingMachine {
    Map<String, Product> products;       // code → product
    Map<String, Integer> stock;
    long currentCredit;
    State currentState;
    State idleState, hasCoinState, dispensingState, outOfStockState;

    public VendingMachine() {
        idleState        = new IdleState(this);
        hasCoinState     = new HasCoinState(this);
        dispensingState  = new DispensingState(this);
        outOfStockState  = new OutOfStockState(this);
        currentState = idleState;
    }

    public void insertCoin(Coin c)     { currentState.insertCoin(c); }
    public void selectProduct(String s){ currentState.selectProduct(s); }
    public void cancel()               { currentState.cancel(); }

    void setState(State s) { currentState = s; }
}

class IdleState implements State {
    VendingMachine vm;
    public void insertCoin(Coin c) { vm.currentCredit += c.value; vm.setState(vm.hasCoinState); }
    public void selectProduct(String s) { System.out.println("Insert coin first"); }
    public void cancel() { /* nothing to cancel */ }
    public void refill() { /* operator action */ }
}

class HasCoinState implements State {
    VendingMachine vm;
    public void insertCoin(Coin c) { vm.currentCredit += c.value; }
    public void selectProduct(String code) {
        Product p = vm.products.get(code);
        if (p == null) { System.out.println("Invalid"); return; }
        if (vm.stock.getOrDefault(code, 0) <= 0) { vm.setState(vm.outOfStockState); return; }
        if (vm.currentCredit < p.price) { System.out.println("Need more"); return; }
        vm.setState(vm.dispensingState);
        vm.dispense(code);
    }
    public void cancel() {
        refundCredit();
        vm.currentCredit = 0;
        vm.setState(vm.idleState);
    }
    void refundCredit() { /* return coins */ }
}
// DispensingState: hand out product, change, return to idle
// OutOfStockState: refund, return to idle
```

---

## 4. Strategy: refunding change

Smallest change: greedy picks largest denominations. (Not always optimal — DP for arbitrary denominations.)

---

## 5. Concurrency

Single user at a time per machine; usually no concurrency. If coin insertion is asynchronous, synchronize state transitions.

---

## 6. Extensions

- Credit / debit card payment.
- Multi-currency.
- Loyalty program.
- Remote inventory monitoring (IoT).

---

**Next:** [48-lld-library-mgmt](../48-lld-library-mgmt/)
