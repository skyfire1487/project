# Tri-Othello — C++ Three-Player Hexagonal Game Engine

C++ console implementation of **Tri-Othello** (three-player Red / Green / Blue Othello played on a 13×13 hexagonal grid) featuring legal-move and multi-directional flip computation, dynamic positional weight and flip-frequency heuristic tables, and multi-player **Max^n** game-tree search supporting human and CPU players.

> **中文摘要**：以 C++ 實作的三人六角形黑白棋（Tri-Othello，紅／綠／藍三方對弈）引擎。實作 13×13 六向合法步與翻子判定、動態角落與翻轉頻率權重評估表，以及支援人機對戰的多人 **Max^n** 博弈樹搜尋演算法。

## Key Components

| File | Description |
|---|---|
| `Othello/board.h` | Board state, hexagonal adjacency/path/flip tables, heuristic weights, and `Board` class interface |
| `Othello/board.cpp` | Legal move generation, adjacent-move fallback, heuristic scoring (`ScoreCount`), and `maxn()` search |
| `Othello/Othello.cpp` | Game loop and turn coordination across three players |
| `Othello/Tri-Othello.cpp` | Console entry point for CPU vs. human match setup |
| `Othello.sln` | Visual Studio solution file |

## Build & Run

Open `Othello.sln` in Visual Studio (C++ Desktop workload) and build/run, or compile `Othello/Tri-Othello.cpp` and `Othello/board.cpp` with a C++17 compiler.
