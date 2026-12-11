# Minimum Spanning Tree Blitz: Fastest Solver Wins

A fast Kruskal solver in pure Python 3.13 (standard library only): union-find with path halving and union by size, exact integer weights (no floats), self-loops dropped while building the edge list.

It reads one undirected weighted graph from `/input/<id>.in` and writes the total weight of a minimum spanning tree to `/output/<id>.out`, or `-1` when the graph is not connected. A single vertex is connected and its answer is `0`.

[![make.fun bounty](https://make.fun/badge/u-hamsyh-minimum-spanning-tree-blitz-fastest-solver-0ebf78fa.svg)](https://make.fun/bounty/u-hamsyh-minimum-spanning-tree-blitz-fastest-solver-0ebf78fa)
[![make.fun rank](https://make.fun/badge/u-hamsyh-minimum-spanning-tree-blitz-fastest-solver-0ebf78fa/nurilamrullah-lab/minimum-spanning-tree-blitz/rank.svg)](https://make.fun/bounty/u-hamsyh-minimum-spanning-tree-blitz-fastest-solver-0ebf78fa)
[![make.fun reward](https://make.fun/badge/u-hamsyh-minimum-spanning-tree-blitz-fastest-solver-0ebf78fa/nurilamrullah-lab/minimum-spanning-tree-blitz/reward.svg)](https://make.fun/bounty/u-hamsyh-minimum-spanning-tree-blitz-fastest-solver-0ebf78fa)

## Bounty

[Minimum Spanning Tree Blitz: Fastest Solver Wins](https://make.fun/bounty/u-hamsyh-minimum-spanning-tree-blitz-fastest-solver-0ebf78fa) on make.fun — fastest correct solver wins. Local test: 7/7 public examples pass, practice test (17,600 vertices, 50,600 edges) in 0.287 s against a 1.5 s cap.

## Run

`main.py` reads the graph from `/input/<id>.in` (the only file in `/input`) and writes its answer to `/output/<id>.out`. Input format: first line `n m`, then `m` lines `u v w`.
