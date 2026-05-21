# 51 — LLD: Tic-Tac-Toe

## 1. Requirements

- 3×3 board (extendable to N×N).
- Two players (X, O).
- Detect win (3-in-a-row), draw.
- (Bonus) AI opponent (minimax).

---

## 2. Class skeleton

```java
enum CellState { EMPTY, X, O }
enum GameStatus { ONGOING, X_WINS, O_WINS, DRAW }

class Board {
    int size;
    CellState[][] cells;

    Board(int size) {
        this.size = size;
        cells = new CellState[size][size];
        for (CellState[] row : cells) Arrays.fill(row, CellState.EMPTY);
    }

    boolean placeMove(int r, int c, CellState player) {
        if (cells[r][c] != CellState.EMPTY) return false;
        cells[r][c] = player;
        return true;
    }

    GameStatus checkStatus() {
        // check rows, cols, diagonals
        for (int i = 0; i < size; i++) {
            if (allEqual(cells[i])) return winner(cells[i][0]);
            CellState[] col = new CellState[size];
            for (int j = 0; j < size; j++) col[j] = cells[j][i];
            if (allEqual(col)) return winner(col[0]);
        }
        // diagonals
        CellState[] diag1 = new CellState[size];
        CellState[] diag2 = new CellState[size];
        for (int i = 0; i < size; i++) {
            diag1[i] = cells[i][i];
            diag2[i] = cells[i][size - 1 - i];
        }
        if (allEqual(diag1)) return winner(diag1[0]);
        if (allEqual(diag2)) return winner(diag2[0]);

        // any empty cell?
        for (CellState[] r : cells) for (CellState c : r) if (c == CellState.EMPTY) return GameStatus.ONGOING;
        return GameStatus.DRAW;
    }

    private boolean allEqual(CellState[] arr) {
        if (arr[0] == CellState.EMPTY) return false;
        for (CellState c : arr) if (c != arr[0]) return false;
        return true;
    }
    private GameStatus winner(CellState s) {
        return s == CellState.X ? GameStatus.X_WINS : GameStatus.O_WINS;
    }
}

class Player {
    String name;
    CellState symbol;
}

class Game {
    Board board;
    Player[] players;
    int turn = 0;

    GameStatus play(int r, int c) {
        Player current = players[turn];
        if (!board.placeMove(r, c, current.symbol)) throw new IllegalStateException("invalid move");
        turn = (turn + 1) % 2;
        return board.checkStatus();
    }
}
```

---

## 3. Extensions

### 3.1 N-in-a-row on N×N board

Extend `checkStatus` to look for N consecutive cells. Or **incremental check** after each move: only check rows/cols/diagonals containing the new cell. O(N) per move instead of O(N²).

### 3.2 AI player (minimax)

```java
int minimax(Board b, CellState player, boolean isMax) {
    GameStatus status = b.checkStatus();
    if (status != GameStatus.ONGOING) return scoreFor(status);
    int best = isMax ? -1000 : 1000;
    for (each empty cell):
        b.placeMove(r, c, player);
        int v = minimax(b, opposite(player), !isMax);
        b.cells[r][c] = CellState.EMPTY;
        best = isMax ? max(best, v) : min(best, v);
    return best;
}
```

For N=3, full search is fast. For larger boards, alpha-beta pruning + heuristics needed.

---

## 4. Networked / multi-player

Add a server with WebSocket; each move broadcast to opponent. Module 33 has the pattern.

---

## 5. Aspects to know

- Clear class separation.
- Incremental check optimization.
- Minimax for AI.

---

**Next:** [52-lld-logger](../52-lld-logger/)
