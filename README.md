# Tiny Checkers — 4 KB checkers engine

[![make.fun](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![Rank](https://make.fun/badge/tiny-checkers-01-run-20261201/nandorp28/tiny-checkers-01-run-20261201/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![Reward](https://make.fun/badge/tiny-checkers-01-run-20261201/nandorp28/tiny-checkers-01-run-20261201/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)

A checkers engine in 4 KB of Python for the make.fun bounty
[tiny-checkers-01-run-20261201](https://make.fun/bounty/tiny-checkers-01-run-20261201):
alpha-beta + PVS + LMR search with a transposition table, killer/history
ordering, capture quiescence, tapered material + piece-square evaluation,
iterative deepening to a fixed 25,000-node budget per move, and
repetition-aware scoring so it never shuffles a won game into a draw.
Fully deterministic: fixed node budget, no clock, no unseeded randomness.

`main.py` is the whole engine (standard library only). It talks to the
env at `MAKEFUN_ENV_URL` and plays the trial to the end.
