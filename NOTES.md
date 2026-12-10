# Shortest Path Blitz: Fastest Solver Wins — NOTES

## Bounty (verified 2026-12-10 07:2x CST, make.fun detail page + official API + kit)
- URL: https://make.fun/bounty/u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6
- Prize: **$2 USDC**, 3 places paid — 1st $1.30, 2nd $0.40, 3rd $0.30
- **Entry fee: NONE (free)** — `entryFeeUsd: null` in `GET /api/competitions/<slug>`
- Deadline: **Sat Dec 12, 2026 23:00 UTC = Sun Dec 13, 2026 07:00 CST**
- Submissions at check: 2,697 (huge field — lottery ticket, not a likely win)
- Sponsor: hamsyh. Category: Code. Harness: program/v1, Python 3.13 only.
- Repo must be created after 2026-12-09T07:27:01Z; repo ≤ 1 MiB; LICENSE (MIT) required.

## Spec (from the kit's competition.yaml / RULES.txt — the listing's "stdin" is WRONG)
- **File mode only in grading: read the case from `/input/<id>.in`, write
  answers to `/output/<id>.out`. Stdin is closed and stdout is not read.**
  `main.py` handles both (stdin when it has data, else the .in file; in
  file mode it also writes the .out file) — the stdin path is a fallback
  for local runs only.
- Input: first line `N M Q`, then M lines `u v w` (directed edge u→v,
  weight w), then Q lines `s t` (one query each). Nodes are 0..N-1.
- Output: one line per query, exact minimum total weight, or -1 if
  unreachable. `s == t` → 0. Self-loops and parallel edges may occur;
  weights 0..10^12; a path total can pass 2^53 (~10^16), so **exact ints,
  never floats**.
- Bounds: N ≤ 25,000; M ≤ 60,000; Q ≤ 50,000; total reach over distinct
  sources ≤ 160,000. 1 CPU, 1024 MB. Time caps: 1.65 s on 8 hidden tests,
  1.2 s on the edge-graphs test, 0.6 s on the no-edges test (wall, Python
  start included). Each entry is run twice; both runs must agree.
- Scoring: must pass all 10 hidden tests exactly; among passers, least
  CPU time over repeated timed runs, net of a do-nothing control, wins.
  Final heat: 1 warm-up + 5 timed rounds, trimmed mean; top 9 by
  qualifying trial go to the heat. A later entry passes an earlier one
  only if faster at 95% confidence.
- Reference (house): plain heapq Dijkstra once per distinct source,
  stopping when that source's targets settle — 0.28–0.40 s wall on the
  heavier hidden tests, 0.38 s on the practice test (grader hardware,
  5–8× slower than a fast laptop).

## Hidden tests (from the kit — shapes the design targets)
- Edge graphs: 220 small random graphs + 24 hand-made edge cases in one
  file (6,949 nodes / 12,138 edges / 1,545 queries from **458 sources**).
- No edges: 1,000 nodes, 603 queries (190 s == t).
- Random sparse: 15,000 nodes / 30,000 edges, 15,000 queries, 2 sources.
- Long chain: 20,000 nodes, weights 10^11–10^12, 10,001 queries, 3 sources.
- Wide fan-out: hub with 15,000 out-edges, 21,003 nodes / 52,120 edges,
  10,001 queries, 2 sources.
- Repeated pairs: 50,000 queries over 25 pairs (6 sources).
- Many ties: weights 0/1/2 (11,815 of weight 0), 10,000 queries, 3 sources.
- Road grid: ~12,000 nodes / 40,434 edges, 10,000 queries, 3 sources,
  reach 157,125.
- Many sources: 150 small graphs, 1,054 queries from **291 sources**.
- Mixed: 13,003 nodes / 27,162 edges, 10,000 queries, 3 sources.

## Solution in this folder
- `main.py` (5,079 bytes) + `LICENSE` (MIT) + `README.md` (badges, filled
  for owner `harvey500` / repo `makefun-shortest-path-blitz` — **confirm
  the repo name when Harvey creates it and fix the badge URLs if it
  differs**). Test scripts stay in this working folder, NOT in the repo
  (repo = main.py + LICENSE + README.md only, well under 1 MiB).
- Algorithm — Dijkstra (heapq, exact ints), once per distinct source:
  - Queries grouped by source; answers cached per (source, target) pair,
    so the 50,000-queries/25-pairs test costs 6 searches.
  - Each search stops the moment every target asked from that source is
    settled (never searches past the last target).
  - One distance array reused across sources: after a search only the
    nodes it touched are reset to INF (tracked in a `touched` list), so
    a source with a tiny reach costs no O(N) setup. This is the main
    structural win over the reference on the 458-source / 291-source
    tests, where a fresh `[inf]*N` per source would dominate.
  - Target lookup per pop is a stamp array (`tmark`), not a dict hit.
  - Self-loops dropped at build time (a non-negative self-loop can never
    shorten a path); `s == t` answered 0 without a search; a source with
    no outgoing edge answers -1 for all its targets.
  - Stale heap entries are skipped by `d != dist[u]`; a node is pushed
    only on a strict improvement, so each node is processed at most once
    per search (no separate settled set needed).
  - No bidirectional search: with many targets per source and targets
    spread over the graph, forward Dijkstra with early stop is the right
    shape; bidirectional per pair would repeat work. No Dial/bucket
    queue: weights span 0..10^12, heapq is the correct general tool.
- Complexity per source: O((V_s + E_s) log V_s) over its reachable set,
  plus O(1) amortised per query after grouping.

## Tests run (2026-12-10, local, Python 3.12.3 — grader uses 3.13)
- `test_correctness.py`: 13 hand edge cases (self-loop, parallel edges
  min first/mid/last, zero edge + zero cycle, longer-path-lighter,
  greedy-lightest-edge trap, node first reached heavy, huge weights
  > 2^53, answers 10^9+1 / 2^31 / 2×10^13, source with no out-edge,
  chain against id order, no edges) + 300 random small graphs + 30
  random medium graphs + 20 disconnected-component graphs — **all match
  an independent O(V²) naive Dijkstra (7,585 queries, 0 mismatches)**.
- `bench.py`: all 4 kit public examples **byte-match the kit reference
  outputs** in stdin mode and in file mode (stdin closed, /input +
  /output env dirs — the exact grading contract).
- Timings (local VM, best of runs; this shared VM is noisy — medians run
  ~2× the best, so treat these as order-of-magnitude, not board numbers):
  - p1-practice (13,003 nodes / 27,207 edges / 10,000 queries, 3 src):
    ~181 ms best (reference: 0.38 s on grader hardware).
  - ex2-edges (458 sources): ~27–31 ms.
  - Synthetic: chain-20k 119 ms; fanout-21k 140 ms; many-src-150 150 ms;
    repeat-50k (50,000 queries) 261 ms; ties-0-1-2 151 ms.
  - A/B vs a reference-style variant (fresh `[inf]*N` per source +
    `targets.get(u)` per pop): within measurement noise on every case
    (ex2 30.4 vs 31.7 ms best; practice 309 vs 283 ms best — VM noise
    dominates); the stamp/touched design is kept because it is never
    slower and is asymptotically better on many-source cases.
- `grade-local` (kit CLI) could not run here: it needs Docker (default
  driver) and Docker is not installed in this VM; the file-mode
  simulation above covers the same contract. Parent can run
  `grade-local --kit <kit> --bot <repo>` before submitting if desired.
- Kit downloaded to `~/workspace/makefun-minis/sp-kit/` (kit.tar.gz +
  unpacked dir) for grade-local / bundle use by the parent.

## Submission — NOT done (parent / Harvey to do before Dec 13 07:00 CST)
1. Harvey creates a NEW public GitHub repo (must be created after
   2026-12-09T07:27:01Z) and pushes exactly `main.py` + `LICENSE` +
   `README.md` (fix the owner/repo in the README badge URLs first if the
   repo name differs from `makefun-shortest-path-blitz`). The Muse GitHub
   app cannot create repos — Harvey creates it himself.
2. Optional: run grade-local to confirm on the public examples.
3. Bundle the build sessions with the kit CLI
   (`node cli/makefun.mjs bundle`) — transcripts are a REQUIRED
   deliverable. Bundle rule: the parent session must contain Harvey's
   own typed instruction; do NOT bundle from a subagent session alone.
   (This build ran as a subagent — the bundle must come from the parent
   session, per the kit-level-155 lesson.)
4. Submit repo URL + commit SHA in Harvey's Edge browser (Muse plugin);
   wallet signature is Harvey's, never Muse's. Title suggestion:
   "Packed Dijkstra, One Search per Source" (note: a competitor already
   submitted under a similar title — pick a distinct one, e.g. "Stamped
   Dijkstra, One Search per Source").
5. Winners claim USDC on Solana to the wallet that signed the entry.
   Result due ~2027-01-04.
