# 03 — HashMap & HashSet

> The most powerful data structures for converting O(n²) solutions into O(n). If you had to pick one data structure for interviews, this is it.

[← Strings](../02-strings/) | [Linked List →](../04-linked-list/)

---

## What's In This Section

| # | Topic | What You'll Learn |
|---|-------|-------------------|
| 1 | [HashMap & HashSet Internals](./01-internals.md) | How hashing works, collisions, rehashing |
| 2 | [Problems & Patterns](./02-problems.md) | Top interview problems using hashing |

---

## Why HashMap/HashSet Are Interview Kings

- **O(1) average lookup** — transforms brute force O(n²) into O(n)
- **Frequency counting** — the backbone of string/array problems
- **Seen/visited tracking** — duplicate detection, cycle detection
- **Two Sum pattern** — complement lookup
- **Understanding internals** — favorite Java interview topic

---

## Quick Reference

| Operation | HashMap | HashSet | TreeMap | TreeSet |
|-----------|---------|---------|---------|---------|
| put/add | O(1) avg | O(1) avg | O(log n) | O(log n) |
| get/contains | O(1) avg | O(1) avg | O(log n) | O(log n) |
| remove | O(1) avg | O(1) avg | O(log n) | O(log n) |
| Ordered? | No | No | Yes (sorted) | Yes (sorted) |
| Nulls? | 1 null key | 1 null | No null key | No null |

---

[← Strings](../02-strings/) | [Internals →](./01-internals.md)
