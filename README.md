# Nonogram Solver

[![make.fun](https://make.fun/badge/nonogram-solver-01-run-20261202.svg)](https://make.fun/bounty/nonogram-solver-01-run-20261202?utm_source=github&utm_medium=readme&utm_campaign=nonogram-solver-01-run-20261202)
[![rank](https://make.fun/badge/nonogram-solver-01-run-20261202/casg7322-ui/nonogram-solver-01-run-20261202/rank.svg)](https://make.fun/bounty/nonogram-solver-01-run-20261202/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=nonogram-solver-01-run-20261202)
[![reward](https://make.fun/badge/nonogram-solver-01-run-20261202/casg7322-ui/nonogram-solver-01-run-20261202/reward.svg)](https://make.fun/bounty/nonogram-solver-01-run-20261202?utm_source=github&utm_medium=readme&utm_campaign=nonogram-solver-01-run-20261202)

A nonogram solver for the make.fun `nonogram-solver-01-run-20261202`
bounty, written from scratch in a single dependency-free file (`main.ts`,
Node 22). The bounty puzzles are generated so that pure line-solving
cannot finish them, so the solver combines several layers:

- **DP line solver** (forward/backward block-placement DP over each row
  and column) computing forced cells, with per-line result caches and a
  propagation queue that only re-solves lines whose cells changed.
- **Belief propagation**: row/column extrinsic log-odds messages from a
  weighted (log-space) version of the same DP, with damping and
  reinforcement.
- **BP-guided decimation**: fix batches of the most polarized cells
  (requiring two differently seeded BP runs to agree), propagate, probe
  lopsided cells, and backtrack chronologically over batch decisions
  when a contradiction appears.
- **Exact finish**: DFS with placement branching on the most
  constrained line, placement lookahead with unanimous forcing, full
  probing in the endgame core, and nogood clause learning from
  propagation conflicts. Decimation hands off to DFS by replaying its
  batch decisions as branch points, so wrong decisions can be flipped.
- **Local search + guided repair**: min-conflicts over line placements
  seeded from the best partial grid, then solution-guided DFS biased
  toward the near-solution.
- **Budgeting**: puzzles are ordered by root-propagation difficulty and
  share one deterministic operation budget with carry-over and salted
  retries; every budget is an operation count, never wall clock, so two
  runs write byte-identical solutions.

## Run locally

```sh
mkdir -p out
MAKEFUN_INPUT_DIR=<input> MAKEFUN_OUTPUT_DIR=out node main.ts
```

It reads `$MAKEFUN_INPUT_DIR/<id>/puzzle.txt` (width, height, then row
clues top-to-bottom and column clues left-to-right; an empty clue is
`0`) and writes `$MAKEFUN_OUTPUT_DIR/<id>/solution.txt` (H lines of W
characters, `#` filled, `.` empty). It writes only to
`$MAKEFUN_OUTPUT_DIR`, reads nothing outside the input directory, and
uses no network or dependencies. On the kit practice set it solves
10/10 puzzles (score 1,000,000) in about 18 seconds.
