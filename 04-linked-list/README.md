# 04 — Linked List

> The data structure that teaches you pointer manipulation — a fundamental skill for interviews.

[← HashMap & HashSet](../03-hashmap-hashset/) | [Stack →](../05-stack/)

---

## What's In This Section

| # | Topic | What You'll Learn |
|---|-------|-------------------|
| 1 | [Linked List Fundamentals](./01-fundamentals.md) | Singly, Doubly, Circular — how they work |
| 2 | [Problems & Patterns](./02-problems.md) | Reversal, cycle detection, merge, and more |

---

## Why Linked Lists Matter

- **Tests pointer manipulation** — the #1 source of bugs in interviews
- **Foundation for other structures** — Stacks, Queues, LRU Cache, Graphs
- **Classic interview staple** — Reverse, detect cycle, merge sorted lists
- **O(1) insert/delete** — when you have a reference to the node

---

## Quick Comparison

| Operation | Array | Linked List |
|-----------|-------|-------------|
| Access by index | O(1) | O(n) |
| Insert at head | O(n) | O(1) |
| Insert at tail | O(1) amortized | O(1) with tail pointer |
| Insert at middle | O(n) | O(1) if you have the node |
| Delete | O(n) | O(1) if you have the node |
| Memory | Contiguous, compact | Scattered, pointer overhead |
| Cache performance | Excellent | Poor |

---

[← HashMap & HashSet](../03-hashmap-hashset/) | [Fundamentals →](./01-fundamentals.md)
