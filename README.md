# FreyaCube — 48-view two-phase Rubik's cube solver (practice 724,554)

[![bounty](https://make.fun/badge/rubiks-cube-solver-01-run-20261129.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261129)
[![rank](https://make.fun/badge/rubiks-cube-solver-01-run-20261129/ziberwew/rubiks-cube-solver-01-run-20261129/rank.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261129)
[![reward](https://make.fun/badge/rubiks-cube-solver-01-run-20261129/ziberwew/rubiks-cube-solver-01-run-20261129/reward.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261129)

Deterministic TypeScript solver for the make.fun Rubik's cube bounty: exhaustive two-phase (Kociemba) search over all 48 cube views (24 rotations × normal/inverse), with a shared deterministic node budget — 600M nodes, ~28 s for 10 cubes locally (grader limit 60 s).

- Practice set (official kit scorer): **724,554** — lengths 16,17,18,20,18,19,19,19,20,17 (house two-phase baseline 564,967)
- Random sets (same distribution, fresh seeds): 750,307 / 723,833 / 803,704
- 10/10 solved on every set; repeated runs produce byte-identical outputs.

Run: `node main.ts` — reads `/input/<id>/cube.txt`, writes `/output/<id>/solution.txt` (fixed paths per the competition rules; no environment reads). Runtime: Node **≥ 22.18** (type stripping for `.ts` entrypoint). No dependencies, no clock, no randomness — the node budget alone decides when the search stops.
