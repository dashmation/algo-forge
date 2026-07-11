# DSA Interview Preparation Roadmap

> Your 7–14 day plan to go from "I forgot everything" to "I can handle a coding interview."

[← Back to README](./README.md)

---

## How This Roadmap Works

This roadmap has two tracks:

| Track | Duration | For Who |
|-------|----------|---------|
| **Speed Run** | 7 days | You have an interview next week |
| **Deep Dive** | 14 days | You have 2 weeks and want thorough prep |

**Rules:**
1. Follow the order — topics build on each other
2. Don't skip the "basics" day even if you think you know it
3. Solve at least 2–3 problems per topic
4. Use the cheat sheets for daily revision
5. If a topic feels easy, speed through it. If it feels hard, spend extra time.

---

## 7-Day Speed Run

> Focus: High-ROI topics that appear in 80% of interviews.

### Day 1: Foundations & Arrays
| Time | Topic | Section |
|------|-------|---------|
| 1 hr | Big O Notation | [00-basics/01-big-o.md](./00-basics/01-big-o.md) |
| 1 hr | Recursion Refresher | [00-basics/02-recursion.md](./00-basics/02-recursion.md) |
| 2 hr | Arrays — Core Techniques | [01-arrays/](./01-arrays/) |
| 1 hr | Practice: Two Sum, Best Time to Buy Stock, Max Subarray | |

**By end of day:** You should be comfortable with array traversal, Kadane's algorithm, and basic recursion.

---

### Day 2: HashMap + Two Pointer + Sliding Window
| Time | Topic | Section |
|------|-------|---------|
| 1.5 hr | HashMap & HashSet | [03-hashmap-hashset/](./03-hashmap-hashset/) |
| 1.5 hr | Two Pointer Technique | [13-two-pointer/](./13-two-pointer/) |
| 1.5 hr | Sliding Window | [12-sliding-window/](./12-sliding-window/) |
| 0.5 hr | Practice: Group Anagrams, 3Sum, Longest Substring Without Repeating |

**By end of day:** You can recognize when to use HashMap vs Two Pointer vs Sliding Window.

---

### Day 3: Linked List + Stack + Queue
| Time | Topic | Section |
|------|-------|---------|
| 1.5 hr | Linked List (Singly + Doubly) | [04-linked-list/](./04-linked-list/) |
| 1.5 hr | Stack & Monotonic Stack | [05-stack/](./05-stack/) |
| 1 hr | Queue & Deque | [06-queue-deque/](./06-queue-deque/) |
| 1 hr | Practice: Reverse LL, Valid Parentheses, Next Greater Element |

**By end of day:** You can reverse a linked list in your sleep and recognize stack-based problems.

---

### Day 4: Trees (Binary Tree + BST)
| Time | Topic | Section |
|------|-------|---------|
| 2 hr | Binary Tree Traversals (DFS & BFS) | [08-trees/](./08-trees/) |
| 2 hr | Binary Search Tree | [08-trees/](./08-trees/) |
| 1 hr | Practice: Max Depth, Validate BST, LCA, Level Order Traversal |

**By end of day:** You can traverse trees in all orders, know when to use DFS vs BFS on trees.

---

### Day 5: Binary Search + Sorting + Heap
| Time | Topic | Section |
|------|-------|---------|
| 1.5 hr | Binary Search Variations | [11-searching/](./11-searching/) |
| 1 hr | Quick Sort + Merge Sort (understand, not memorize) | [10-sorting/](./10-sorting/) |
| 1.5 hr | Heap / Priority Queue | [07-heap/](./07-heap/) |
| 1 hr | Practice: Search Rotated Array, Top K Frequent, Merge K Lists |

**By end of day:** You can write binary search without bugs and use heaps for Top-K problems.

---

### Day 6: Graphs + Dynamic Programming (Basics)
| Time | Topic | Section |
|------|-------|---------|
| 2 hr | Graph BFS + DFS | [09-graphs/](./09-graphs/) |
| 2.5 hr | DP — Start from Zero | [16-dynamic-programming/](./16-dynamic-programming/) |
| 0.5 hr | Practice: Number of Islands, Climbing Stairs, Coin Change |

**By end of day:** You can traverse graphs and identify when a problem has overlapping subproblems.

---

### Day 7: Patterns + Revision
| Time | Topic | Section |
|------|-------|---------|
| 1.5 hr | Interview Patterns (recognition guide) | [20-interview-patterns/](./20-interview-patterns/) |
| 1 hr | Backtracking Essentials | [18-backtracking/](./18-backtracking/) |
| 1 hr | Java Interview Topics | [22-java-interview/](./22-java-interview/) |
| 1.5 hr | Cheat Sheets + Full Revision | [23-cheat-sheets/](./23-cheat-sheets/) |

**By end of day:** You can recognize problem patterns, know Java internals, and have quick-reference sheets ready.

---

## 14-Day Deep Dive

> Same content as Speed Run but with more depth, more problems, and additional topics.

### Week 1: Core Data Structures & Techniques

| Day | Topics | Hours | Section |
|-----|--------|-------|---------|
| 1 | Big O, Recursion, Bit Manipulation | 4–5 | [00-basics/](./00-basics/) |
| 2 | Arrays (all techniques) | 4–5 | [01-arrays/](./01-arrays/) |
| 3 | Strings + HashMap + HashSet | 4–5 | [02-strings/](./02-strings/), [03-hashmap-hashset/](./03-hashmap-hashset/) |
| 4 | Linked List (Singly, Doubly, Circular) | 4–5 | [04-linked-list/](./04-linked-list/) |
| 5 | Stack + Queue + Deque | 4–5 | [05-stack/](./05-stack/), [06-queue-deque/](./06-queue-deque/) |
| 6 | Heap + Sorting Algorithms | 4–5 | [07-heap/](./07-heap/), [10-sorting/](./10-sorting/) |
| 7 | Binary Search (all variations) + Revision | 4–5 | [11-searching/](./11-searching/) |

### Week 2: Advanced Structures, Algorithms & Patterns

| Day | Topics | Hours | Section |
|-----|--------|-------|---------|
| 8 | Binary Tree + BST | 4–5 | [08-trees/](./08-trees/) |
| 9 | AVL + Trie + Segment Tree | 4–5 | [08-trees/](./08-trees/) |
| 10 | Graphs (DFS, BFS, Topological Sort, Union Find) | 5–6 | [09-graphs/](./09-graphs/) |
| 11 | Graphs (Dijkstra, MST, Bellman-Ford) + Sliding Window + Two Pointer + Prefix Sum | 5–6 | [09-graphs/](./09-graphs/), [12-sliding-window/](./12-sliding-window/), [13-two-pointer/](./13-two-pointer/), [14-prefix-sum/](./14-prefix-sum/) |
| 12 | Dynamic Programming (full) | 5–6 | [16-dynamic-programming/](./16-dynamic-programming/) |
| 13 | Greedy + Backtracking + Divide & Conquer | 5–6 | [17-greedy/](./17-greedy/), [18-backtracking/](./18-backtracking/), [19-divide-and-conquer/](./19-divide-and-conquer/) |
| 14 | Interview Patterns + Java Interview + Cheat Sheets + Full Revision | 5–6 | [20-interview-patterns/](./20-interview-patterns/), [22-java-interview/](./22-java-interview/), [23-cheat-sheets/](./23-cheat-sheets/) |

---

## Daily Practice Routine

Follow this structure every day:

```
┌─────────────────────────────────────────────┐
│         DAILY STUDY STRUCTURE               │
├─────────────────────────────────────────────┤
│                                             │
│  1. READ the concept (30 min)               │
│     → Understand the "why"                  │
│     → Study the analogy                     │
│     → Look at the diagram                   │
│                                             │
│  2. STUDY the code (30 min)                 │
│     → Read brute force                      │
│     → Read optimized                        │
│     → Understand the optimization           │
│                                             │
│  3. SOLVE problems without looking (1 hr)   │
│     → Try brute force yourself              │
│     → Try to optimize                       │
│     → Only peek if stuck > 20 min           │
│                                             │
│  4. REVIEW mistakes (15 min)                │
│     → What pattern did you miss?            │
│     → What edge case got you?               │
│     → Write it in your notes                │
│                                             │
│  5. REVISE yesterday's topic (15 min)       │
│     → Use cheat sheets                      │
│     → Re-solve 1 problem from yesterday     │
│                                             │
└─────────────────────────────────────────────┘
```

---

## Priority Matrix

Not all topics are equal. Here's what appears most in interviews:

### Must-Know (Appears in 80%+ of interviews)
- Arrays & Strings
- HashMap
- Two Pointer
- Sliding Window
- Binary Search
- Trees (BFS/DFS)
- Graphs (BFS/DFS)
- Dynamic Programming (at least basics)
- Stack

### Important (Appears in 50%+ of interviews)
- Linked List
- Heap / Priority Queue
- Backtracking
- Sorting (understanding, not implementation)
- Greedy

### Good to Know (Appears in 20%+ of interviews)
- Trie
- Union Find
- Topological Sort
- Segment Tree / Fenwick Tree
- Monotonic Stack/Queue
- Bit Manipulation

---

## How To Know You're Ready

Check yourself against this list:

```
□ I can explain Big O for any code I write
□ I can reverse a linked list without thinking
□ I can write binary search without off-by-one errors
□ I can traverse a tree in all 4 orders
□ I can do BFS and DFS on a graph
□ I can recognize sliding window problems
□ I can recognize two pointer problems
□ I can use a HashMap to solve frequency problems
□ I can identify when DP is needed
□ I can write a basic DP solution (top-down + bottom-up)
□ I can use a heap for Top-K problems
□ I can explain HashMap internals in Java
□ I can discuss trade-offs between data structures
□ I can solve a Medium LeetCode in 20-30 minutes
□ I can explain my approach before coding
```

If you check 12+ boxes, you're ready. If not, keep practicing.

---

## Interview Day Tips

1. **Clarify before coding** — Ask about input constraints, edge cases, expected output
2. **Think out loud** — The interviewer wants to see your thought process
3. **Start with brute force** — Say "The naive approach would be..." then optimize
4. **Communicate trade-offs** — "This uses O(n) extra space but gives us O(n) time"
5. **Test your code** — Walk through with a small example
6. **Know your complexities** — Always state time and space complexity
7. **Don't panic on Hard** — Most interviewers don't expect you to solve Hard perfectly

---

## What Interviewers Actually Evaluate

| What They Say | What They Mean |
|---------------|----------------|
| "Solve this problem" | "Show me how you think" |
| "Can you optimize?" | "Do you know the right data structure?" |
| "What about edge cases?" | "Are you thorough?" |
| "Walk me through your code" | "Can you communicate clearly?" |
| "What's the complexity?" | "Do you understand performance?" |
| "Any questions for me?" | "Are you genuinely interested?" |

---

**Ready? Let's start → [Begin with Basics](./00-basics/)**

---

[← README](./README.md) | [Basics →](./00-basics/)
