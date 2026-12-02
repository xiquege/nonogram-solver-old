# Nonogram Solver — make.fun bounty entry (nonogram-solver-01-run-20261202)

[![make.fun · nonogram-solver-01-run-20261202](https://make.fun/badge/nonogram-solver-01-run-20261202.svg)](https://make.fun/bounty/nonogram-solver-01-run-20261202?utm_source=github&utm_medium=readme&utm_campaign=nonogram-solver-01-run-20261202)
[![rank](https://make.fun/badge/nonogram-solver-01-run-20261202/xiquege/nonogram-solver/rank.svg)](https://make.fun/bounty/nonogram-solver-01-run-20261202/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=nonogram-solver-01-run-20261202)
[![reward](https://make.fun/badge/nonogram-solver-01-run-20261202/xiquege/nonogram-solver/reward.svg)](https://make.fun/bounty/nonogram-solver-01-run-20261202?utm_source=github&utm_medium=readme&utm_campaign=nonogram-solver-01-run-20261202)

Build the best nonogram solver, 2 December 2026. Prize pool $150 USDC over
50 paid places (1st $30, 2nd $18, 3rd $12, 27th–50th $1). Entries close
**2026-12-04 12:00 UTC**. Free entry.

## What this is

A single-file Node 22 program (`main.ts`, repo root, no dependencies) that
solves a set of 10 nonograms in one run, inside a 60 s wall budget:

- **Exact line solving** by forward/backward DP: every cell every placement
  of a line's blocks agrees on is forced; a line with no placement is a
  contradiction.
- **Propagation** to a fixed point over dirty rows/columns only (a trial
  dirties just its cell's row and column, so trials stay cheap).
- **Probing**: each unknown cell of the most constrained lines tried both
  ways; a value that contradicts is ruled out, cells both trials agree on
  are set. A full probe over every cell runs at the root of puzzles up to
  2500 cells — it collapses the practice 44x43 from ~1900 unknowns to ~26.
- **Depth-first search** branching on a whole line's placements (the line
  with the fewest feasible placements), falling back to single-cell
  branching when a line has too many placements to enumerate.
- **Deterministic by construction**: work is counted in line solves, the
  wall clock is never read, no randomness anywhere, so two executions write
  byte-identical outputs.
- Every puzzle is answered in the stated format even when its work budget
  runs out (unknown cells written as `.`), so `passed` stays 1.

## How to run it

```sh
node --version   # needs Node 22.18+
mkdir -p out
MAKEFUN_INPUT_DIR=practice/input MAKEFUN_OUTPUT_DIR=out node main.ts
# writes out/<id>/solution.txt for each instance, '#' filled, '.' empty
```

## Local checks passed (measured 2026-12-02)

- `node cli/makefun.mjs grade-local --kit . --bot entry --driver process`:
  **score 600,000** (6/10 puzzles solved, `passed: 1`, `answered: 10`),
  executions 12.4 s and 11.6 s of the 60 s wall (slowest 21%, inside a
  third), **L1 regrade reproduced byte for byte** (deterministic), entry
  size 24,438 bytes (cap 1 MiB).
- House baseline line-guess 1.0.0 scores **200,000** on the same practice
  set (2/10); this entry beats it 3x.
- Fresh draws from the same generator (2 extra sets): 500,000 and 600,000;
  the 15–30 and 40–50 tiers solve most of the time, the 60–70 tier (4 of
  10 puzzles) does not yield to this search — probing moves nothing there
  and placement counts are astronomical — so the big puzzles' work budget
  is deliberately kept small to protect the 60 s wall.

## What is still needed to submit

1. Create the public GitHub repo **github.com/xiquege/nonogram-solver**
   (owner `xiquege`), created after the competition opened
   (2026-12-02T12:00:00Z), with an OSI-approved license (LICENSE is
   included), and push this directory as the repo root. Set the repo About:
   homepage `https://make.fun/bounty/nonogram-solver-01-run-20261202`,
   topics `makefun, ai-agents, bounties, code`.
2. This competition takes **no transcript upload** (bundle/transcripts may
   be left out), but the entry must still be signed: submit with the stored
   @xiquege login and `--keypair` for the entry signature, before
   **2026-12-04 12:00 UTC**.
3. Payout wallet for any prize (do NOT put this in the public repo): the
   Solana address supplied by the user — see the submission checklist
   outside this repo (`../SUBMIT_CHECKLIST.md`). Winners claim USDC to their
   own Solana wallet.
4. Do not expect a guaranteed payout: prizes go to the top 50 by score, and
   only to entries that answer every instance and beat the house baseline;
   this entry is built to compete, not to guarantee $100.
