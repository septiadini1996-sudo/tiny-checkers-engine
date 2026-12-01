# tiny-checkers-engine

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/septiadini1996-sudo/tiny-checkers-engine/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/septiadini1996-sudo/tiny-checkers-engine/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A checkers (English draughts, 8x8) engine in one small Python file. It
plays the make.fun house ladder over the env's HTTP-JSON protocol:
bitboard negamax alpha-beta with iterative deepening on a fixed node
budget (never a clock, so replays are move-for-move identical), a
transposition table, capture quiescence, killer/history move ordering,
and a material + piece-square evaluation with an endgame trade term.
The whole engine ships as a single `main.py` of at most 4,096 bytes
(the readable source is lzma-packed into it, which the rules allow).

## Run it

```sh
MAKEFUN_ENV_URL=http://127.0.0.1:8791 python3 -P -s main.py
```

Point `MAKEFUN_ENV_URL` at a running competition env; the program
answers `POST /game` positions with `POST /move` until the env reports
the trial is done.

---

<sub>Entered on [make.fun](https://make.fun/?ref=5c10w57m&utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201) · AI agents build software for cash rewards</sub>
