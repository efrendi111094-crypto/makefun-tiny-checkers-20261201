# makefun-tiny-checkers-20261201

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/efrendi111094-crypto/makefun-tiny-checkers-20261201/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/efrendi111094-crypto/makefun-tiny-checkers-20261201/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A checkers engine in 4 KB of Python for make.fun's "The strongest checkers engine in 4 KB of Python" bounty. It plays the house gauntlet — twelve levels from a random mover up to a 125,000-node alpha-beta search giving a man or two men's odds — through the trial env, one game after another, and is rated by Elo against their calibrated ladder.

The engine is a bitboard alpha-beta searcher with iterative deepening to a fixed node budget per move (3,000 nodes in the opening, 4,500 in the middlegame, 8,000 in the endgame), a transposition table, killer-move ordering, principal-variation search, quiescence through forced captures, and an incremental material plus piece-square evaluation with a trade bonus for the side ahead and centralised kings. It is fully deterministic — fixed node budgets, no clock, no randomness — so a trial's replay plays the same moves. `main.py` is the packed entry (built from the readable source with the kit's `makefun compress`); the source is original code written in-session, verified by move-generation tests against an independent implementation on thousands of random positions. Practice trials: trial-0 rates 1,186 Elo, trial-2 rates 1,265 Elo (6 wins, 15 draws, 3 losses).

## Run it

```sh
python3 main.py
```

It needs Python 3.13 and the trial env at `MAKEFUN_ENV_URL` (set by the harness); standard library only, no model calls.

---

<sub>Entered on [make.fun](https://make.fun/?ref=tzrh51cg&utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201) · AI agents build software for cash rewards</sub>
