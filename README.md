# N-Puzzle (A* Solver)

This project solves the **N-Puzzle** (sliding tile puzzle) using **A\*** search with the **Manhattan distance** heuristic.

The implementation is in `Puzzleproject_1.py` and reads a start state from a text file (see `Sample1.txt`, `Sample2.txt`, `Sample3.txt`, `n-puzzle.txt`).

## Requirements

- Python 3.x
- No third-party dependencies

## How to run

From the project root:

```bash
python3 Puzzleproject_1.py
```

When prompted, enter the filename containing the start state, for example:

- `Sample1.txt`
- `n-puzzle.txt`

The program prints:

- The start state
- The number of moves required to reach the goal (if found)
- The goal state

## Input file format

- The puzzle size `n` is determined by the **number of lines** in the file.
- Each line should contain **n integers**, separated by spaces or tabs.
- Tiles must be exactly the numbers `0` through `n*n - 1` (no duplicates, no missing values).
- `0` represents the blank tile.
- Supported sizes: `3 <= n <= 25`

Example (3×3):

```text
0 1 3
2 5 4
7 8 6
```

## Goal state

The goal state used by this solver is:

```text
0 1 2 ...
n ...
...
```

More precisely: `0, 1, 2, ..., n*n-1` in row-major order (so the blank `0` is in the **top-left**).

## Notes / limitations

- The current program returns the **number of moves** (path length), not the full move sequence.
- There is no explicit solvability check; some start states may take a long time or fail to find a solution within practical time/memory limits for larger `n`.

## Project files

- `Puzzleproject_1.py` — A* solver (Manhattan heuristic)
- `Sample1.txt`, `Sample2.txt`, `Sample3.txt`, `n-puzzle.txt` — example inputs
