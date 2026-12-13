# Minimum Spanning Tree Blitz: Fastest Solver Wins

[![make.fun](https://make.fun/badge/u-hamsyh-minimum-spanning-tree-blitz-fastest-solver-0ebf78fa.svg)](https://make.fun/bounty/u-hamsyh-minimum-spanning-tree-blitz-fastest-solver-0ebf78fa)
[![rank](https://make.fun/badge/u-hamsyh-minimum-spanning-tree-blitz-fastest-solver-0ebf78fa/Luis-00004/mst-blitz-20261211/rank.svg)](https://make.fun/bounty/u-hamsyh-minimum-spanning-tree-blitz-fastest-solver-0ebf78fa)
[![reward](https://make.fun/badge/u-hamsyh-minimum-spanning-tree-blitz-fastest-solver-0ebf78fa/Luis-00004/mst-blitz-20261211/reward.svg)](https://make.fun/bounty/u-hamsyh-minimum-spanning-tree-blitz-fastest-solver-0ebf78fa)

An entry for the [make.fun bounty](https://make.fun/bounty/u-hamsyh-minimum-spanning-tree-blitz-fastest-solver-0ebf78fa): adaptive Prim that picks its engine from graph density before parsing the edge list.

## Approach

One density switch, `3 * m >= n * n`, declared in the code and justified by measurement:

- **Sparse** — binary-heap Prim over parallel adjacency lists (`adj_w` / `adj_v`, so no tuple is allocated per directed edge). A vertex is pushed only when an edge strictly improves its best known connection weight.
- **Dense** — classic O(V^2) array Prim over a min-edge weight matrix: C-speed `min`/`index` selection plus one list-comprehension relaxation per vertex, no heap at all. Since `m <= 100000`, the switch bounds the matrix to `n <= 548`.

Tie-breaking is canonical (heap entries are `(weight, vertex)`; the dense scan takes the smallest index among equal minima), self-loops are skipped, parallel edges keep only the cheapest in dense mode, and the total is a full Python integer (it can exceed 2^63). Two header-only early exits (`n == 1` -> `0`, `m < n - 1` -> `-1`) skip parsing the edge list entirely.

Measured locally (median of 7 interleaved runs, hidden-test-shaped inputs):

| Regime | Adaptive | Heap-only | Dense-only |
| --- | ---: | ---: | ---: |
| Dense `n=390, m=77865` | 105.8 ms | 114.1 ms | 104.8 ms |
| Sparse `n=27720, m=87120` | 373.7 ms | 372.3 ms | infeasible (768M-cell matrix) |
| Chain+extra `n=49800, m=60000` | 263.0 ms | 262.4 ms | infeasible |

The threshold separates the regimes where each engine actually won in sweeps (`n=700/m=100000` and `n=390/m=50000` favoured the heap; `n=390/m=77865` and `n=500/m=100000` favoured the matrix).

## Run

```sh
python3 main.py
```

Reads the single `/input/<id>.in` file and writes `/output/<id>.out` (creating the output directory): one line with the MST total weight, or `-1` if the graph is disconnected. For local tests, two optional arguments override the input/output paths.

## License

MIT
