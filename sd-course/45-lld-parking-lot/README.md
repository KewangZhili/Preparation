# 45 — LLD: Parking Lot

## 1. Requirements

- Multi-floor parking lot.
- Different vehicle types: motorcycle, car, truck — different spot sizes.
- Issue ticket on entry; charge by duration on exit.
- Multiple entry / exit gates.
- Find available spot quickly.
- Display board showing free counts.

---

## 2. Entities

- **ParkingLot** (the whole facility).
- **ParkingFloor** (floor with spots).
- **ParkingSpot** (one spot, typed).
- **Vehicle** + subclasses (Car, Motorcycle, Truck).
- **Ticket** (issued on entry).
- **Receipt** (issued on exit).
- **PricingStrategy**.
- **EntryGate / ExitGate**.
- **DisplayBoard**.

---

## 3. Class skeleton (Java)

```java
enum SpotType { MOTORCYCLE, COMPACT, LARGE }
enum VehicleType { MOTORCYCLE, CAR, TRUCK }

abstract class Vehicle {
    String licensePlate;
    VehicleType type;
}
class Car        extends Vehicle { Car()        { type = VehicleType.CAR; } }
class Motorcycle extends Vehicle { Motorcycle() { type = VehicleType.MOTORCYCLE; } }
class Truck      extends Vehicle { Truck()      { type = VehicleType.TRUCK; } }

class ParkingSpot {
    int spotId;
    SpotType type;
    Vehicle currentVehicle;     // null if free
    boolean isFree() { return currentVehicle == null; }
    boolean canFit(Vehicle v) { /* matching logic */ ... }
}

class ParkingFloor {
    int floorNumber;
    List<ParkingSpot> spots;
    Map<SpotType, Queue<ParkingSpot>> freeSpots;       // O(1) availability lookup

    Optional<ParkingSpot> findFreeSpot(SpotType type) {
        Queue<ParkingSpot> q = freeSpots.get(type);
        return Optional.ofNullable(q.peek());
    }
}

class Ticket {
    String ticketId;
    Vehicle vehicle;
    ParkingSpot spot;
    Instant issuedAt;
}

interface PricingStrategy {
    long calculate(VehicleType type, Duration duration);
}

class HourlyPricing implements PricingStrategy {
    public long calculate(VehicleType type, Duration d) {
        long hours = (d.toMinutes() + 59) / 60;
        return switch (type) {
            case MOTORCYCLE -> hours * 100;        // 1 USD/hr
            case CAR        -> hours * 200;
            case TRUCK      -> hours * 400;
        };
    }
}

class ParkingLot {
    List<ParkingFloor> floors;
    Map<String, Ticket> activeTickets;       // ticketId → ticket
    PricingStrategy pricing;

    public synchronized Ticket parkVehicle(Vehicle v) {
        SpotType need = matchSpotType(v);
        for (ParkingFloor f : floors) {
            Optional<ParkingSpot> s = f.findFreeSpot(need);
            if (s.isPresent()) {
                ParkingSpot spot = s.get();
                spot.currentVehicle = v;
                f.freeSpots.get(need).remove(spot);
                Ticket t = new Ticket(UUID.randomUUID().toString(), v, spot, Instant.now());
                activeTickets.put(t.ticketId, t);
                return t;
            }
        }
        throw new RuntimeException("Lot full");
    }

    public synchronized Receipt unparkVehicle(String ticketId) {
        Ticket t = activeTickets.remove(ticketId);
        if (t == null) throw new IllegalArgumentException("Invalid ticket");
        Duration d = Duration.between(t.issuedAt, Instant.now());
        long fee = pricing.calculate(t.vehicle.type, d);
        t.spot.currentVehicle = null;
        // restore to free pool ...
        return new Receipt(ticketId, fee, Instant.now());
    }

    private SpotType matchSpotType(Vehicle v) {
        return switch (v.type) {
            case MOTORCYCLE -> SpotType.MOTORCYCLE;
            case CAR        -> SpotType.COMPACT;
            case TRUCK      -> SpotType.LARGE;
        };
    }
}
```

---

## 4. Concurrency

`parkVehicle` and `unparkVehicle` are `synchronized` at the lot level — coarse but simple. For higher throughput, lock per-floor or per-spot.

For finer control: `ConcurrentLinkedQueue` per spot type.

---

## 5. Extensions

- **Reservations**: pre-book a spot for a future time. Add `reservedUntil` to spot.
- **Multiple pricing strategies** (daily flat rate, peak/off-peak, monthly subscription). Strategy pattern handles this.
- **Different gates**: entry/exit are stateless services calling `parkVehicle` / `unparkVehicle`.
- **Display board**: subscribed to spot state changes (Observer pattern).

---

## 6. Aspects to know

- Strategy pattern for pricing.
- Factory pattern for vehicle creation.
- Concurrency at the right granularity.
- Extension points (new vehicle types, new pricing models).

---

**Next:** [46-lld-elevator](../46-lld-elevator/)
