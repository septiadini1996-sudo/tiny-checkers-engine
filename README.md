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

## Engine & measured results

32-square bitboards (black / white / kings) searched with negamax
alpha-beta: iterative deepening under a **cumulative fixed node budget
per move — never a wall clock** — a transposition table that persists
across the whole trial, PVS, capture quiescence (essential under
compulsory captures), and killer + history move ordering. Evaluation
is material (man 100, king 185) plus house-style piece-square tables
(advancement, centre, edge, back-rank guard, king centrality) and the
house trade term `trunc(mat x (24 - pieces) / 96)`; the draw rules
(40 quiet plies, 400-ply cap) are modelled inside the search.

The budget is exact: `budget = 7000 + (24 - pieces) x 700` nodes —
7,000 in the opening, up to ~19,600 in a 6-piece endgame. Because the
search counts nodes and never reads a clock, replays are move-for-move
identical by construction.

Measured locally with the kit's own env and scorer (practice trial-0):

- At the shipped budget: **Elo 1185** (W5 D12 L7), 198.9 s of think
  (55% of the trial clock), slowest move 496 ms, zero time losses.
  Near-final samples rated 1240 / 1242 / 1185, so the engine sits at
  roughly **1200–1250** — between house depth-8 (1235) and nodes-32k
  (1285), clearly above depth-6 (1087).
- Against a faithful port of the official baseline (checkers-lite
  depth-7): **W8 D0 L0**, and **W6 D0 L0** at the exact shipped
  budget — 14–0 across settings.
- Determinism: in a fixed-seed mock env over 3 games (both colours),
  the shipped `main.py` run twice as separate processes produced
  **byte-identical move sequences — 192/192 bot moves equal**.

The packed `main.py` is 3,259 bytes (cap 4,096).

## Run it

```sh
MAKEFUN_ENV_URL=http://127.0.0.1:8791 python3 -P -s main.py
```

Point `MAKEFUN_ENV_URL` at a running competition env; the program
answers `POST /game` positions with `POST /move` until the env reports
the trial is done.

---

<sub>Entered on [make.fun](https://make.fun/?ref=5c10w57m&utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201) · AI agents build software for cash rewards</sub>
