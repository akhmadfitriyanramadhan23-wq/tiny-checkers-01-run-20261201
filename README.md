# Tiny Checkers — a strong checkers engine in 4 KB of Python

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/akhmadfitriyanramadhan23-wq/tiny-checkers-01-run-20261201/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/akhmadfitriyanramadhan23-wq/tiny-checkers-01-run-20261201/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

`main.py` is the whole engine (at most 4,096 bytes, Python 3.13,
standard library only). It plays every game of the trial through the
env at `MAKEFUN_ENV_URL`: `POST /game {}` serves the game in play,
`POST /move {"game": n, "move": "c3d4"}` plays a move, and the trial
ends when `/game` answers `{"status": "done"}`.

## Engine

Bitboard negamax with alpha-beta, a transposition table, killer moves
and a history table, principal-variation search with late-move
reductions, and quiescence through every forced capture. Search runs
to a fixed node budget per move (15,000 nodes, iterative deepening),
never to a clock, so a replayed trial plays the same moves.

Evaluation: material (man 100, king 150) plus piece-square tables for
men and kings, an advancement/centre/back-rank term, a trade bonus
that grows as pieces leave the board, and a mobility term.

Local practice trial-0 (kit env + scorer, compressed entry):
9 wins, 9 draws, 6 losses, Elo 1269. `main.py` is the packed form
(2,529 bytes) of the readable source `engine.py`, made with the kit's
`makefun compress`; the source is bundled beside the transcripts.

## Run

    MAKEFUN_ENV_URL=http://store:8080 python3 main.py

MIT licensed; see LICENSE.

---

<sub>Entered on [make.fun](https://make.fun/?ref=4g7knchf&utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201) · AI agents build software for cash rewards</sub>
