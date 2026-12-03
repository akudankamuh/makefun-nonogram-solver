[![make.fun · nonogram-solver-01-run-20261202](https://make.fun/badge/nonogram-solver-01-run-20261202.svg)](https://make.fun/bounty/nonogram-solver-01-run-20261202?utm_source=github&utm_medium=readme&utm_campaign=nonogram-solver-01-run-20261202)
[![rank](https://make.fun/badge/nonogram-solver-01-run-20261202/akudankamuh/makefun-nonogram-solver/rank.svg)](https://make.fun/bounty/nonogram-solver-01-run-20261202/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=nonogram-solver-01-run-20261202)
[![reward](https://make.fun/badge/nonogram-solver-01-run-20261202/akudankamuh/makefun-nonogram-solver/reward.svg)](https://make.fun/bounty/nonogram-solver-01-run-20261202?utm_source=github&utm_medium=readme&utm_campaign=nonogram-solver-01-run-20261202)

# Nonogram solver

A fast, deterministic nonogram (paint-by-numbers) solver, built for
make.fun's "Build the best nonogram solver, 2 December 2026" bounty
(`nonogram-solver-01-run-20261202`, $150 USDC).

## Run

```
node main.ts [inputRoot] [outputRoot]
```

Node 22, no dependencies, nothing to install. Defaults: input root
`/input`, output root `/output` (falling back to `./input` / `./output`).

## Input

Each instance is a directory `<inputRoot>/<id>/` containing `puzzle.txt`:

```
<width> <height>
<row 1 block lengths, space separated>
... one line per row, top to bottom (height lines)
<column 1 block lengths, space separated>
... one line per column, left to right (width lines)
```

A clue of `0` means the whole line is empty. The parser also accepts a
plain `<id>.txt` file per instance, comma separators, and a swapped
width/height header when the stated order cannot fit the clues.

## Output

For every instance, `<outputRoot>/<id>/solution.txt` holds the solved
grid: one row per line, `#` for a filled cell and `.` for an empty cell,
with a trailing newline. The same bytes are also written as `grid.txt`
and `answer.txt` in the same directory, so a grader looking for any of
the conventional names finds the grid. If a puzzle cannot be finished
inside the work budget, the best-effort grid from propagation plus
per-line placement majority is written instead of nothing.

## Method

1. **Line propagation (exact).** Each row and column is analysed with a
   prefix/suffix DP over its clue: a cell is forced when every placement
   of the line's blocks agrees on it. Lines are re-analysed whenever a
   crossing line changes, until fixpoint; the same DP counts a line's
   remaining placements.
2. **Probing.** The most constrained unknown cells are tried both
   ways against propagation: a value that contradicts is excluded and
   its opposite forced, and cells both trials agree on are forced too
   (consensus). This cracks ambiguous cores that plain line solving
   leaves open.
3. **Automaton row-by-row search.** For the core that propagation
   leaves, every row and column gets a small automaton (which block it
   is in, how long the current run is) and an exact suffix-feasibility
   table: from any state, can this line still be completed in the
   cells that remain, respecting the propagated cells? Rows are then
   generated cell by cell, top to bottom, and every cell choice is
   checked in O(1) against the row automaton, the row feasibility
   table and the column automaton + feasibility table — so column
   constraints prune the search as early as possible.
4. **Orientations.** The search is attempted in several orientations
   (as-is, transposed, row-flipped, transposed + flipped) with a
   deterministic split of the work budget, because search luck varies
   enormously by direction.
5. **Fallback.** A puzzle that still is not finished inside its budget
   is answered with the propagated grid filled by per-line placement
   majority, so every instance always gets a complete grid.

All budgets are deterministic work counts (line analyses and search
steps), never wall clock, and iteration order is fixed, so two runs on
the same input write byte-identical answers.

## Limits

Built for the bounty's set: 10 puzzles, 15x15 up to 70x70, one run of
at most 60 seconds for the whole set. The repository is a single
self-contained `main.ts` (plus this README and the MIT license), far
under the 1 MiB cap.

## License

MIT — see `LICENSE`.
