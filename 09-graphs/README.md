# 09 — Graphs

> Networks of connected nodes. From social networks to GPS routing — graphs model relationships.

[← Trees](../08-trees/) | [Sorting →](../10-sorting/)

---

## What's In This Section

| # | Topic | What You'll Learn |
|---|-------|-------------------|
| 1 | [Graph Fundamentals & Traversal](./01-fundamentals-and-traversal.md) | Representation, DFS, BFS, Topological Sort, Union Find |
| 2 | [Shortest Path & MST](./02-shortest-path-and-mst.md) | Dijkstra, Bellman-Ford, Floyd-Warshall, Prim, Kruskal |

---

## Why Graphs Matter

- **Model real-world relationships** — social networks, maps, dependencies
- **~15% of interview problems** involve graphs
- **Tests BFS/DFS mastery** at a deeper level than trees
- **Shows algorithmic maturity** — Dijkstra, topological sort, union find

---

## Quick Reference

| Algorithm | Use Case | Time |
|-----------|----------|------|
| BFS | Shortest path (unweighted) | O(V + E) |
| DFS | Cycle detection, connected components | O(V + E) |
| Topological Sort | Task ordering with dependencies | O(V + E) |
| Dijkstra | Shortest path (weighted, no negative) | O((V+E) log V) |
| Bellman-Ford | Shortest path (allows negative) | O(V × E) |
| Floyd-Warshall | All pairs shortest path | O(V³) |
| Union-Find | Connected components, cycle detection | O(α(n)) ≈ O(1) |
| Kruskal/Prim | Minimum Spanning Tree | O(E log E) |

---

[← Trees](../08-trees/) | [Fundamentals →](./01-fundamentals-and-traversal.md)
