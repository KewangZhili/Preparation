# 44 — SOLID + Design Patterns You Actually Use

> Goal: the patterns recurring in LLD interviews and real codebases.

---

## 1. SOLID — five principles

### S — Single Responsibility

Each class has one reason to change.

Bad:
```java
class User {
    void save() { ... DB code ... }
    void sendEmail() { ... SMTP code ... }
}
```
User changes for both DB and email reasons. Split:
```java
class User { ... }
class UserRepository { void save(User u) {} }
class EmailService { void send(User u, ...) {} }
```

### O — Open / Closed

Open for extension; closed for modification. Add functionality without editing existing code.

Achieved via **interfaces + new implementations** rather than `if`-chains:

```java
interface PaymentMethod { void pay(long amount); }
class CardPayment implements PaymentMethod { ... }
class WalletPayment implements PaymentMethod { ... }
class BankPayment implements PaymentMethod { ... }
// adding NEW method = new class; existing code unchanged
```

### L — Liskov Substitution

Subclass usable where parent is, without breaking caller assumptions.

Famous violation: `Square extends Rectangle` then breaking code that resizes rectangles independently. Solution: don't model Square as Rectangle subclass.

### I — Interface Segregation

Many small focused interfaces beat one fat one.

Bad:
```java
interface Worker {
    void work();
    void eat();
    void sleep();
}
class Robot implements Worker { ... eat() throws ... }
```

Better: separate `Workable`, `Eatable`, `Sleepable`. Robot only implements relevant ones.

### D — Dependency Inversion

Depend on abstractions, not concretes.

```java
class CheckoutService {
    private final PaymentGateway gateway;       // interface
    public CheckoutService(PaymentGateway g) { ... }
}
```

vs hard-coding `new StripeGateway()`. The former is testable, swappable.

---

## 2. The patterns you actually use

### 2.1 Strategy

Swap algorithms at runtime.

```java
interface PricingStrategy { long calculate(Order o); }
class RegularPricing implements PricingStrategy { ... }
class HolidayPricing implements PricingStrategy { ... }

class Cart {
    private PricingStrategy strategy;
    public void checkout() { return strategy.calculate(...); }
}
```

### 2.2 Factory / Abstract Factory

Encapsulate object creation.

```java
class VehicleFactory {
    static Vehicle create(String type) {
        return switch (type) {
            case "car" -> new Car();
            case "bike" -> new Bike();
            default -> throw new IllegalArgumentException();
        };
    }
}
```

Useful when creation logic is complex or input-dependent.

### 2.3 Singleton

Exactly one instance.

```java
public enum Logger {       // enum-based singleton — thread-safe by JVM
    INSTANCE;
    public void log(String msg) { ... }
}
```

(Many overuse this. Singleton makes testing harder.)

### 2.4 Observer / Publisher-Subscriber

```java
interface OrderObserver { void onOrderPlaced(Order o); }

class OrderService {
    private List<OrderObserver> observers = new ArrayList<>();
    public void subscribe(OrderObserver o) { observers.add(o); }
    public void place(Order o) {
        // ...
        for (var obs : observers) obs.onOrderPlaced(o);
    }
}
```

Used for event-driven design.

### 2.5 Decorator

Add behavior without subclassing.

```java
interface Coffee { int cost(); }
class BasicCoffee implements Coffee { public int cost() { return 5; } }
class MilkDecorator implements Coffee {
    private final Coffee inner;
    public MilkDecorator(Coffee c) { inner = c; }
    public int cost() { return inner.cost() + 2; }
}

Coffee c = new MilkDecorator(new BasicCoffee());   // 7
```

### 2.6 State

Object behavior depends on its state. Replace conditionals with state objects.

```java
interface VendingMachineState {
    void insertCoin();
    void selectProduct(String p);
    void dispense();
}
class IdleState implements VendingMachineState { ... }
class HasCoinState implements VendingMachineState { ... }
class DispensingState implements VendingMachineState { ... }
```

VendingMachine holds current state; delegates calls.

### 2.7 Composite

Tree-like structure where leaves and branches share interface.

```java
interface FileSystemEntry { long size(); }
class File implements FileSystemEntry { public long size() { ... } }
class Directory implements FileSystemEntry {
    List<FileSystemEntry> children;
    public long size() { return children.stream().mapToLong(FileSystemEntry::size).sum(); }
}
```

### 2.8 Builder

Construct complex objects step by step.

```java
class Pizza {
    static class Builder {
        private List<String> toppings = new ArrayList<>();
        public Builder addCheese()    { toppings.add("cheese"); return this; }
        public Builder addPepperoni() { toppings.add("pepperoni"); return this; }
        public Pizza build() { return new Pizza(toppings); }
    }
}
new Pizza.Builder().addCheese().addPepperoni().build();
```

Useful for objects with many optional params.

### 2.9 Adapter

Wrap an old API to match a new one.

```java
interface ModernPayment { void pay(long cents); }
class LegacyAdapter implements ModernPayment {
    private final LegacyPayment legacy;
    public void pay(long cents) {
        legacy.processPayment(cents / 100.0);
    }
}
```

### 2.10 Template Method

Parent defines skeleton; subclasses fill in steps.

```java
abstract class GameRound {
    public final void play() {
        setup();
        playMoves();
        determineWinner();
    }
    protected abstract void setup();
    protected abstract void playMoves();
    protected abstract void determineWinner();
}
```

---

## 3. Anti-patterns

- **God class** — 5000-line class doing everything. Violates SRP.
- **Anemic model** — data classes with no behavior; logic scattered. (Sometimes OK in CQRS.)
- **Static utility hell** — everything is static methods; testing impossible.
- **Singleton overuse** — global mutable state.

---

## 4. Recognizing patterns in problems

- "Multiple algorithms; choose at runtime" → **Strategy**.
- "Object's behavior changes with internal state" → **State**.
- "Notify many things when X happens" → **Observer**.
- "Build big object piecewise" → **Builder**.
- "Wrap old API" → **Adapter**.
- "Add features dynamically" → **Decorator**.
- "Tree of similar things" → **Composite**.
- "One instance ever" → **Singleton**.

---

## 5. Aspects to know

- [x] SOLID, with examples
- [x] Strategy, Factory, Singleton, Observer
- [x] Decorator, State, Composite, Builder, Adapter, Template Method
- [x] When each fits
- [x] Anti-patterns

---

**Next:** [45-lld-parking-lot](../45-lld-parking-lot/)
