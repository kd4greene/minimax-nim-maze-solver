# Game Trees, Nim & Mazes: Search and Minimax Solvers

Three planning problems, solved exactly with recursive search and dynamic programming:

| Problem | Method | Insight |
|---|---|---|
| **Game tree** (4 levels, 11 terminal rewards) | Single-agent search vs. **minimax** vs. **maximin** | The same tree is worth **20** to a lone optimizer but only **1** against an adversary. Who controls each move changes everything. |
| **Nim** (take 1 or 2 sticks) | Memoized minimax over every game state | Positions with stick counts divisible by 3 are losing for the player to move. |
| **Maze** (+100 goal, −1 per step) | Breadth-first shortest path → state values | Each state's value = 100 − its distance to the goal. |

**Skills:** adversarial search · minimax · memoization and dynamic programming · BFS

<sub>Built for AI in the Field (DX704), M.S. in Data Science and Artificial Intelligence, Boston University, Fall 2026. Problem setup, simulators, and datasets provided by the course.</sub>
