# tiny-checkers-4k

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/ozamimei0-collab/tiny-checkers-4k/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/ozamimei0-collab/tiny-checkers-4k/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A checkers engine in one Python file for the [make.fun tiny-checkers-01-run-20261201](https://make.fun/bounty/tiny-checkers-01-run-20261201)
competition. Original code, written from scratch: a 32-square board, alpha-beta
search with PVS, capture-only quiescence (captures are compulsory in English
draughts, so there is no stand-pat when a capture is available), a
transposition table, killer moves and MVV-LVA move ordering, and a fixed
25,000-node budget per move. No clock and no unseeded randomness, so a trial
replays move for move.

`main.py` holds the engine as an lzma-packed payload with its unpacker
(allowed by the size rule; the packed file is under 4,096 bytes). It plays
through the env at `MAKEFUN_ENV_URL`: `POST /game` serves the game in play,
`POST /move` sends a move as the squares its piece stands on in turn
(c3d4, a3c5e7). The board is rebuilt from the env's position string each
turn, so the driver never replays.

## Practice Elo (local, kit env + scorer)

- trial-0: 1100 (4 wins, 16 draws, 4 losses)
- trial-1: 1048 (5 wins, 12 draws, 7 losses)
- trial-2: 1074 (3 wins, 15 draws, 6 losses)
- trial-3: 1014 (3 wins, 16 draws, 5 losses)
- trial-4: 1089 (4 wins, 15 draws, 5 losses)

Mean 1065; the house baseline (checkers-lite, a 4 KB port of the MIT
checkers-lite engine) rates about 1160 on the same ladder.

## Run a practice trial

Start the kit env for a practice trial, then point the engine at it:

    MAKEFUN_ENV_URL=http://127.0.0.1:8120 python3 main.py

## License

MIT, see LICENSE.
