# Rubik's Cube Solver

[![Rank](https://make.fun/badge/rubiks-cube-solver-01-run-20261206/vjmunggahari-ui/rubiks-cube-solver-ono10/rank.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261206)
[![Reward](https://make.fun/badge/rubiks-cube-solver-01-run-20261206/vjmunggahari-ui/rubiks-cube-solver-ono10/reward.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261206)

A fast, deterministic Rubik's Cube solver for make.fun's `rubiks-cube-solver-01-run-20261206`.
One program, `main.ts` at the repo root, answers all 10 cubes of a set in a single 60-second run.

## How it works

A Kociemba two-phase solver (from the kit's MIT baseline) that searches deeper than the
house baseline: iterative deepening over maxLength 17 → 22 with a deterministic node
budget, keeping the shortest solution found per cube. Every solution is verified by
replaying it on the scrambled cube before it is written out. No clock, no network,
no randomness — two runs write byte-identical answers.

## Run it

```sh
node main.ts   # reads /input/<id>/cube.txt, writes /output/<id>/solution.txt
```

## Grade it (practice set)

```sh
node cli/makefun.mjs grade-local --kit <kit> --bot <repo> --driver docker
```

Practice score: filled in by the builder after grading.
