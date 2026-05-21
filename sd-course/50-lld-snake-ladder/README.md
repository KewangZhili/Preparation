# 50 — LLD: Snake and Ladder

## 1. Requirements

- N×N board (typically 10×10 = 100 squares).
- Multiple players.
- Snakes (head → tail; lower).
- Ladders (bottom → top; higher).
- Dice roll.
- First to reach 100 wins.

---

## 2. Entities

- **Board** (squares + snakes + ladders).
- **Snake** / **Ladder** (start, end).
- **Player**.
- **Dice**.
- **Game** (orchestrator).

---

## 3. Class skeleton

```java
class Snake {
    int head, tail;       // head > tail
}
class Ladder {
    int bottom, top;      // top > bottom
}

class Board {
    int size;
    Map<Integer, Integer> jumpMap;     // square → destination (snake or ladder)

    Board(int size, List<Snake> snakes, List<Ladder> ladders) {
        this.size = size;
        jumpMap = new HashMap<>();
        for (Snake s : snakes) jumpMap.put(s.head, s.tail);
        for (Ladder l : ladders) jumpMap.put(l.bottom, l.top);
    }

    int getDestination(int square) {
        return jumpMap.getOrDefault(square, square);
    }
}

class Dice {
    int sides;
    Random rng;
    Dice(int sides) { this.sides = sides; this.rng = new Random(); }
    int roll() { return 1 + rng.nextInt(sides); }
}

class Player {
    String name;
    int position;       // 0 = before start
}

class Game {
    Board board;
    Dice dice;
    Queue<Player> players;
    Player winner;

    void play() {
        while (winner == null) {
            Player p = players.poll();
            playTurn(p);
            players.offer(p);            // round-robin
        }
        System.out.println("Winner: " + winner.name);
    }

    private void playTurn(Player p) {
        int roll = dice.roll();
        int next = p.position + roll;
        if (next > board.size) return;       // overshoot — stay
        next = board.getDestination(next);
        p.position = next;
        if (next == board.size) winner = p;
    }
}
```

---

## 4. Extensions

- Multiple dice (roll N dice; sum).
- Re-roll on certain numbers (6s grant another turn).
- Variable board sizes / snake/ladder configs.
- Network play (replace local players with network handlers).

---

## 5. Aspects to consider

- Dice as a strategy (regular die vs custom die for testing) — easy mock.
- Game terminates always (random walk on finite state). Can prove expected steps with Markov chain.

---

**Next:** [51-lld-tic-tac-toe](../51-lld-tic-tac-toe/)
