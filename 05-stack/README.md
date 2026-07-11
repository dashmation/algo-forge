# 05 — Stack

> Last In, First Out (LIFO). The data structure behind undo buttons, browser history, and 20% of interview problems.

[← Linked List](../04-linked-list/) | [Queue & Deque →](../06-queue-deque/)

---

## What's In This Section

| # | Topic | What You'll Learn |
|---|-------|-------------------|
| 1 | [Stack Fundamentals & Problems](./01-stack-complete.md) | How stacks work, classic problems, monotonic stack intro |

---

## Why Stacks Matter

- **Matching problems** — Parentheses, HTML tags, expressions
- **Undo/Redo** — Last action done = first to undo
- **DFS** — Recursion IS a stack (call stack)
- **Monotonic stack** — Next Greater Element, histogram problems
- **Expression evaluation** — Calculators, compilers

---

## Quick Reference

| Operation | Time | Java Method |
|-----------|------|-------------|
| Push | O(1) | `stack.push(x)` |
| Pop | O(1) | `stack.pop()` |
| Peek | O(1) | `stack.peek()` |
| isEmpty | O(1) | `stack.isEmpty()` |
| Size | O(1) | `stack.size()` |

**Java:** Use `Deque<Integer> stack = new ArrayDeque<>()` (not `Stack<>` which is legacy).

---

[← Linked List](../04-linked-list/) | [Stack Complete →](./01-stack-complete.md)
