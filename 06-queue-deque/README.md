# 06 — Queue & Deque

> First In, First Out (FIFO). The data structure behind BFS, task scheduling, and buffering.

[← Stack](../05-stack/) | [Heap →](../07-heap/)

---

## What's In This Section

| # | Topic | What You'll Learn |
|---|-------|-------------------|
| 1 | [Queue & Deque Complete](./01-queue-deque-complete.md) | Queue, Deque, BFS patterns, Sliding Window Max |

---

## Why Queues Matter

- **BFS traversal** — Every BFS uses a queue
- **Level-order tree traversal** — Queue-based
- **Task scheduling** — FIFO processing
- **Sliding window maximum** — Deque-based O(n) solution
- **Rate limiting / buffering** — Real-world applications

---

## Quick Reference

| Type | Java Class | Add | Remove | Peek |
|------|-----------|-----|--------|------|
| Queue | `LinkedList` / `ArrayDeque` | `offer()` | `poll()` | `peek()` |
| Deque | `ArrayDeque` | `offerFirst/Last()` | `pollFirst/Last()` | `peekFirst/Last()` |
| Priority Queue | `PriorityQueue` | `offer()` O(log n) | `poll()` O(log n) | `peek()` O(1) |

---

[← Stack](../05-stack/) | [Queue Complete →](./01-queue-deque-complete.md)
