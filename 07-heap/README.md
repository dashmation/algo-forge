# 07 — Heap / Priority Queue

> Get the min/max in O(1), insert/remove in O(log n). The go-to for "Top K" and "Kth largest" problems.

[← Queue & Deque](../06-queue-deque/) | [Trees →](../08-trees/)

---

## What's In This Section

| # | Topic | What You'll Learn |
|---|-------|-------------------|
| 1 | [Heap Complete](./01-heap-complete.md) | How heaps work, PriorityQueue, Top-K patterns |

---

## Why Heaps Matter

- **Top K problems** — Most frequent, K closest, K largest
- **Merge K sorted** — Classic heap application
- **Running median** — Two heaps technique
- **Scheduling** — Process highest priority first
- **Dijkstra's shortest path** — Min-heap for next closest

---

## Quick Reference

| Operation | Min-Heap | Max-Heap |
|-----------|----------|----------|
| peek (get min/max) | O(1) | O(1) |
| offer (insert) | O(log n) | O(log n) |
| poll (remove min/max) | O(log n) | O(log n) |
| Build from array | O(n) | O(n) |

```java
// Min-Heap (default)
PriorityQueue<Integer> minHeap = new PriorityQueue<>();

// Max-Heap
PriorityQueue<Integer> maxHeap = new PriorityQueue<>(Collections.reverseOrder());
```

---

[← Queue & Deque](../06-queue-deque/) | [Heap Complete →](./01-heap-complete.md)
