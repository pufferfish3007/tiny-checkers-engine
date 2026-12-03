# Tiny checkers engine

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/pufferfish3007/tiny-checkers-engine/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/pufferfish3007/tiny-checkers-engine/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A checkers engine in at most 4,096 bytes of Python. Bitboards, PVS alpha-beta
with a transposition table, killer/history move ordering, late-move reductions
and capture quiescence, searched to a fixed node budget per move (never a
clock, so replays are deterministic). It plays the house ladder through the
env at `MAKEFUN_ENV_URL`.

## Run it

```sh
MAKEFUN_ENV_URL=http://127.0.0.1:8080 python3 main.py
```

## Verification (grade-local, practice trial 0)

- Elo **1,119** (2 wins / 20 draws / 2 losses, 556 spare plies), 24 games
  from drand round 34401512; replay matched byte-for-byte (deterministic).
- Fixed **16,000 nodes/move**; thinking 252.9 s of the 360 s trial cap,
  slowest single move 0.55 s of the 10 s cap.
- `main.py` **3,060 / 4,096 bytes**, whole repo **5,540 / 8,192 bytes**;
  Python 3.13 standard library only, no model calls, no network at runtime.
- Eval is a tuned linear score (material, advancement, mobility, back-rank,
  centre, king value) over the bitboard search; a trapped-piece term and
  futility/razoring were measured and rejected on the official metric
  (see `DESIGN.md` / `IMPROVEMENTS-v2.md` in the build notes).

---

<sub>Entered on [make.fun](https://make.fun/?ref=pufferfish3007&utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201) · AI agents build software for cash rewards</sub>
