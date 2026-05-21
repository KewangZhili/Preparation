# 46 — LLD: Elevator System

## 1. Requirements

- Building with N floors and M elevators.
- Users press up/down buttons on each floor (external).
- Inside elevator: floor buttons (internal).
- Optimize: minimize wait time.
- Multiple elevators coordinate.

---

## 2. Entities

- **Building** (holds elevators, floors).
- **Elevator** (state: current floor, direction, doors, queue).
- **Floor**.
- **ExternalRequest** (floor + direction).
- **InternalRequest** (target floor inside elevator).
- **Dispatcher** (assigns requests to elevators).
- **Direction** enum: UP, DOWN, IDLE.

---

## 3. Class skeleton

```java
enum Direction { UP, DOWN, IDLE }
enum ElevatorState { MOVING, IDLE, MAINTENANCE }

class Elevator {
    int id;
    int currentFloor;
    Direction direction;
    ElevatorState state;
    SortedSet<Integer> upRequests;       // floors to visit going up
    SortedSet<Integer> downRequests;
    int capacity;
    int currentLoad;

    void addRequest(int floor) {
        if (floor > currentFloor) upRequests.add(floor);
        else if (floor < currentFloor) downRequests.add(floor);
    }

    void step() {
        if (state == ElevatorState.MAINTENANCE) return;
        if (direction == Direction.UP) {
            if (!upRequests.isEmpty()) {
                int next = upRequests.first();
                if (currentFloor == next) { openDoors(); upRequests.remove(next); return; }
                currentFloor++;
            } else {
                direction = !downRequests.isEmpty() ? Direction.DOWN : Direction.IDLE;
            }
        } else if (direction == Direction.DOWN) {
            // similar for down
        }
        // ...
    }

    void openDoors()  { /* ... */ }
    void closeDoors() { /* ... */ }
}

interface DispatchStrategy {
    Elevator pickElevator(List<Elevator> elevators, ExternalRequest req);
}

class NearestCarStrategy implements DispatchStrategy {
    public Elevator pickElevator(List<Elevator> elevators, ExternalRequest req) {
        return elevators.stream()
            .filter(e -> e.state != ElevatorState.MAINTENANCE)
            .min(Comparator.comparingInt(e -> distance(e, req)))
            .orElseThrow();
    }
    private int distance(Elevator e, ExternalRequest req) {
        // 0 if going same direction and floor in path; else penalty
        ...
    }
}

class Dispatcher {
    List<Elevator> elevators;
    DispatchStrategy strategy;

    void requestExternally(int floor, Direction dir) {
        Elevator e = strategy.pickElevator(elevators, new ExternalRequest(floor, dir));
        e.addRequest(floor);
    }

    void requestInternally(int elevatorId, int floor) {
        Elevator e = findById(elevatorId);
        e.addRequest(floor);
    }
}
```

---

## 4. Algorithm

For each elevator:
- Maintain `upRequests` and `downRequests` (sorted).
- While moving UP: serve next floor in `upRequests`.
- When `upRequests` empty: switch to DOWN if `downRequests` non-empty; else IDLE.
- When at a floor matching a request: open doors briefly, remove request.

This is a simplified **SCAN/Look algorithm** (similar to disk seek scheduling).

---

## 5. Strategy variants

- **Nearest car**: minimize distance.
- **Energy-saving**: prefer IDLE elevators on certain floors.
- **Group / zoned**: dedicate elevators to floor ranges (low/high).
- **Express**: elevator skipping odd floors during peak hours.

Strategy pattern lets you swap.

---

## 6. Concurrency

Each elevator runs in its own thread (or event loop). Dispatcher is thread-safe (synchronize request handling).

---

## 7. Extensions

- Maintenance mode.
- Capacity (overload alarm).
- Earthquake / fire mode (return all to ground floor; stop service).
- Per-user authorization (cards for restricted floors).

---

**Next:** [47-lld-vending-machine](../47-lld-vending-machine/)
