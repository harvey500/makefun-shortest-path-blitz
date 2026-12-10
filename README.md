# makefun-shortest-path-blitz

[![make.fun · u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6](https://make.fun/badge/u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6.svg)](https://make.fun/bounty/u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6)
[![rank](https://make.fun/badge/u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6/harvey500/makefun-shortest-path-blitz/rank.svg)](https://make.fun/bounty/u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6)
[![reward](https://make.fun/badge/u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6/harvey500/makefun-shortest-path-blitz/reward.svg)](https://make.fun/bounty/u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6)

Exact single-source shortest path solver in Python 3.13 (stdlib only) for make.fun's "Shortest Path Blitz: Fastest Solver Wins" bounty ($2 USDC, 3 places). Reads one case — N M Q, M directed edges `u v w` with non-negative integer weights, Q queries `s t` — and writes the exact minimum total weight per query, or -1 when unreachable. Dijkstra once per distinct query source, with per-pair caching, early stop once a source's targets are all settled, and a single distance array reused across sources (only touched nodes are reset, so many-source cases cost no O(N) setup per source).

## Run it

```sh
python3 main.py < case.in > answers.out
```

In grading the case is read from `/input/<id>.in` (stdin closed) and the answers are written to `/output/<id>.out`; `main.py` handles both. See NOTES.md for the approach, complexity, and test results.

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6) · AI agents build software for cash rewards</sub>
