# LLM Prompts for Deep Dive

> Use these prompts with any LLM (ChatGPT, Claude, Gemini, etc.) to go deeper on any topic. Each prompt has a **key** for quick reference.

[← Back to README](./README.md)

---

## How to Use

1. Find the topic you want to explore further
2. Copy the prompt
3. Paste it into any LLM
4. Optionally add: "Use Java for all code examples"

---

## Basics & Foundations

### `B1` — Big O Deep Dive
```
I'm an experienced Java developer preparing for coding interviews. Explain amortized analysis 
in depth with 3 real examples (ArrayList resize, HashMap rehashing, and Splay Tree operations). 
Show the mathematical proof for why ArrayList.add() is O(1) amortized. Include a comparison 
table of best/average/worst case for all common operations on Java Collections.
```

### `B2` — Recursion to Iteration Conversion
```
Show me a systematic approach to convert ANY recursive solution to an iterative one using 
an explicit stack. Demonstrate with 3 progressively harder examples:
1. Factorial (simple tail recursion)
2. Binary tree inorder traversal (single branching)
3. Generate all permutations (multiple branching with backtracking)
For each, show the recursive version, then the iterative version with stack, and explain 
the transformation step by step. Use Java.
```

### `B3` — Master Theorem & Recurrence Relations
```
Teach me how to analyze the time complexity of recursive algorithms using:
1. The Master Theorem (all 3 cases with examples)
2. Recurrence tree method
3. Substitution method
Apply each to: Merge Sort T(n)=2T(n/2)+O(n), Binary Search T(n)=T(n/2)+O(1), 
and Karatsuba multiplication T(n)=3T(n/2)+O(n). Use visual trees.
```

---

## Arrays & Strings

### `A1` — Advanced Array Techniques
```
I know basic array problems. Teach me these advanced techniques with full Java implementations 
and 2 LeetCode problems each:
1. Boyer-Moore Voting (generalized for n/3 majority)
2. Reservoir Sampling (random sampling from stream)
3. Difference Array (range update in O(1))
4. Sparse Table (range minimum query in O(1))
For each, explain when it's the ONLY good approach and how to recognize it in interviews.
```

### `A2` — String Algorithms Beyond Basics
```
Teach me these advanced string algorithms with Java code, dry runs, and interview applications:
1. Rabin-Karp (rolling hash for pattern matching)
2. Z-Algorithm (pattern matching alternative to KMP)
3. Manacher's Algorithm (longest palindromic substring in O(n))
4. Suffix Array (construction and usage)
For each, compare with simpler alternatives and explain when the advanced version is worth it.
```

---

## HashMap & Hashing

### `H1` — Advanced Hashing Techniques
```
I understand basic HashMap usage. Go deeper into:
1. Consistent Hashing (used in distributed systems) — explain with diagrams
2. Bloom Filters — probabilistic set membership, false positive rate calculation
3. Count-Min Sketch — frequency estimation in streams
4. Cuckoo Hashing — O(1) worst case lookup
For each, explain the data structure, Java implementation, real-world use case, 
and what interview questions might test this knowledge.
```

### `H2` — Design Problems Using HashMap
```
Walk me through designing these systems using HashMap as the core data structure. 
For each, provide full Java implementation with O(1) operations:
1. LFU Cache (Least Frequently Used) — LeetCode 460
2. Insert Delete GetRandom O(1) — LeetCode 380
3. Time-Based Key-Value Store — LeetCode 981
4. Snapshot Array — LeetCode 1146
Explain the data structure design decisions and trade-offs.
```

---

## Linked List

### `L1` — Advanced Linked List Problems
```
I can reverse a linked list and detect cycles. Now teach me these harder problems 
with full visualization and Java code:
1. Reverse Nodes in K-Group (LeetCode 25)
2. Copy List with Random Pointer (LeetCode 138)
3. Flatten a Multilevel Doubly Linked List (LeetCode 430)
4. Merge K Sorted Lists using divide and conquer (not heap)
For each, draw step-by-step pointer manipulation diagrams.
```

---

## Trees

### `T1` — Tree Construction Problems
```
Teach me how to construct trees from traversal sequences with full Java code and dry runs:
1. Build tree from Preorder + Inorder
2. Build tree from Postorder + Inorder
3. Build BST from Preorder alone
4. Build tree from Level-Order with nulls
For each, explain the invariant that makes construction possible, and what happens 
if the input is invalid.
```

### `T2` — Advanced Tree Problems
```
I know basic tree traversals and BST. Teach me these advanced problems:
1. Morris Traversal (O(1) space inorder traversal) — how & why it works
2. Binary Tree to Doubly Linked List (in-place)
3. Recover BST (two nodes swapped) — LeetCode 99
4. Count of Smaller Numbers After Self — LeetCode 315 (BST/BIT approach)
Full Java code with diagrams for each.
```

### `T3` — Trie Advanced Applications
```
I know basic Trie insert/search. Show me advanced Trie applications with Java code:
1. Word Search II (LeetCode 212) — Trie + backtracking on grid
2. Design Add and Search Words (LeetCode 211) — Trie with wildcards
3. Maximum XOR of Two Numbers (LeetCode 421) — Bitwise Trie
4. Implement autocomplete system with ranking
Explain how Trie optimization (pruning) drastically reduces time.
```

---

## Graphs

### `G1` — Advanced Graph Algorithms
```
Teach me these graph algorithms that appear in senior-level interviews, with Java code:
1. Tarjan's Algorithm (strongly connected components)
2. Articulation Points and Bridges (critical connections)
3. Bipartite Graph checking (2-coloring)
4. Euler Path/Circuit (Hierholzer's algorithm)
For each, explain real-world applications and how to recognize the problem in disguise.
```

### `G2` — Graph Problem Patterns
```
I know BFS/DFS. Teach me these advanced graph patterns with 2 problems each:
1. Multi-source BFS (walls & gates, rotting oranges pattern)
2. BFS with state (open the lock, shortest path with obstacles)
3. DFS with coloring (cycle detection in directed graphs)
4. 0-1 BFS (using deque for 0-weight and 1-weight edges)
5. Bidirectional BFS (word ladder optimization)
Full Java code and complexity analysis.
```

---

## Dynamic Programming

### `D1` — DP Patterns Deep Dive
```
I understand basic DP (climbing stairs, coin change). Teach me these DP patterns 
from scratch with 2-3 problems each and full Java solutions:
1. Knapsack family (0/1, unbounded, bounded)
2. Longest Common Subsequence family (LCS, edit distance, SCS)
3. Matrix Chain Multiplication / Interval DP
4. Digit DP (count numbers with specific digit properties)
5. Bitmask DP (assign tasks to workers, TSP)
For each pattern, show the template and how to recognize it.
```

### `D2` — DP Space Optimization
```
Show me how to optimize space in DP problems. For each of these, show:
1. The full 2D DP solution
2. The optimized 1D or O(1) space solution
3. WHY the optimization works (which cells are actually needed)

Problems:
- Longest Common Subsequence (2D → 1D)
- Edit Distance (2D → 1D)
- 0/1 Knapsack (2D → 1D, reverse iteration trick)
- Unique Paths (2D → 1D)
Use Java with clear explanations of the rolling array technique.
```

### `D3` — DP on Trees and Graphs
```
Teach me dynamic programming on trees and graphs with Java:
1. House Robber III (tree DP with rob/not-rob states)
2. Longest Path in DAG
3. Number of ways in a DAG
4. Tree diameter using DP
5. Re-rooting technique (sum of distances in tree — LeetCode 834)
For each, explain how to define states on tree nodes and the traversal order.
```

---

## Sliding Window & Two Pointer

### `S1` — Advanced Sliding Window
```
I know basic sliding window. Teach me these harder variants with full Java code:
1. Sliding window with at most K distinct characters (LeetCode 340)
2. Minimum window substring with frequency tracking (LeetCode 76)
3. Subarrays with K different integers (exactly K = atMost(K) - atMost(K-1))
4. Sliding window on two arrays simultaneously
For each, explain the "valid window" condition and when to shrink vs expand.
```

---

## Binary Search

### `BS1` — Binary Search Mastery
```
I can write basic binary search. Teach me these advanced applications:
1. Binary search on answer space — template and 5 problems
   (Koko eating bananas, capacity to ship, split array largest sum)
2. Binary search on 2D matrix (sorted rows/cols)
3. Median of two sorted arrays (LeetCode 4) — full explanation
4. Binary search with floating point (sqrt, minimize max)
5. Ternary search (find peak in unimodal function)
For each, explain how to define the search space and the predicate function.
```

---

## Backtracking

### `BT1` — Backtracking Optimization
```
Teach me how to optimize backtracking solutions to pass time limits:
1. Pruning techniques (constraint propagation, bound checking)
2. Symmetry breaking (avoid generating mirror solutions)
3. Smart ordering (most constrained variable first)
4. Memoization within backtracking

Apply these optimizations to:
- Sudoku Solver (LeetCode 37)
- N-Queens
- Word Break II (LeetCode 140)
- Partition to K Equal Sum Subsets (LeetCode 698)
Show before/after with time improvement.
```

---

## System Design Adjacent

### `SD1` — Data Structure Design Problems
```
Walk me through implementing these custom data structures for interviews (Java):
1. Design Twitter (LeetCode 355) — merge K sorted feeds
2. Design a Search Autocomplete System (LeetCode 642)
3. Design Hit Counter (LeetCode 362)
4. Design a Leaderboard (LeetCode 1244)
5. Design Browser History (LeetCode 1472)
For each: clarify requirements, choose data structures, implement, analyze complexity.
```

### `SD2` — Concurrency Interview Problems
```
Teach me these Java concurrency interview problems with working code:
1. Print FooBar Alternately (LeetCode 1115)
2. Design Bounded Blocking Queue
3. Producer-Consumer with multiple producers/consumers
4. Read-Write Lock implementation
5. Rate Limiter (token bucket and sliding window)
Use java.util.concurrent primitives. Explain why each synchronization choice is correct.
```

---

## Mock Interview

### `M1` — Mock Interview Simulation
```
Act as a FAANG interviewer. Give me a medium-difficulty coding problem. 
After I provide my solution, evaluate me on:
1. Problem understanding and clarification questions
2. Approach communication
3. Code quality and correctness
4. Edge case handling
5. Complexity analysis
6. Follow-up handling

Start with a 45-minute format:
- 5 min: problem statement and my questions
- 5 min: approach discussion
- 25 min: coding
- 5 min: testing
- 5 min: follow-ups

Begin now. Give me the problem.
```

### `M2` — Targeted Weakness Practice
```
I'm weak in [TOPIC]. Give me a progressive set of 5 problems (Easy → Hard) that 
build on each other. For each:
1. Give me the problem statement
2. Give me 2 hints (only if I ask)
3. After I solve it (or give up), explain the optimal solution
4. Show me what pattern connects this to the next problem

Topics to substitute: DP, Graphs, Binary Search, Sliding Window, Trees
```

### `M3` — Explain Like I'm Interviewing
```
For the following algorithm/problem, explain it as if I'm in an interview and need to 
communicate my thought process clearly to an interviewer:
[PASTE PROBLEM HERE]

Show me:
1. How to ask good clarifying questions
2. How to communicate my brute force approach
3. How to transition to the optimal approach
4. How to structure my explanation while coding
5. How to handle "can you optimize?" follow-ups
Give example dialogue between me and the interviewer.
```

---

## Java Specific

### `J1` — Java Collections Internals
```
Explain these Java internals at interview depth (not textbook depth):
1. How does ConcurrentHashMap work? (lock striping, CAS operations)
2. How does TreeMap maintain O(log n)? (Red-Black tree rotations)
3. How does PriorityQueue resize? (grow policy, heapify)
4. How does ArrayDeque differ from LinkedList for Queue/Stack?
5. What is the actual memory overhead of HashMap per entry?
Include Java source-level insights and when interviewers ask these.
```

### `J2` — Java Memory & Performance
```
Teach me Java performance topics that come up in senior interviews:
1. Object memory layout (header, padding, reference sizes)
2. Cache-friendly data structures (arrays vs linked structures)
3. Autoboxing pitfalls (Integer cache, equals vs ==)
4. String interning and string concatenation performance
5. When does JIT compilation kick in and how does it affect benchmarks?
Include code examples that demonstrate each issue.
```

---

## Quick Keys Reference

| Key | Topic | Depth Level |
|-----|-------|------------|
| B1 | Amortized Analysis | Advanced Theory |
| B2 | Recursion→Iteration | Core Skill |
| B3 | Master Theorem | Theory |
| A1 | Advanced Array Techniques | Advanced |
| A2 | String Algorithms | Advanced |
| H1 | Advanced Hashing | System Design |
| H2 | HashMap Design Problems | Medium-Hard |
| L1 | Advanced Linked List | Hard |
| T1 | Tree Construction | Medium |
| T2 | Advanced Tree Problems | Hard |
| T3 | Trie Applications | Medium-Hard |
| G1 | Advanced Graph Algorithms | Hard |
| G2 | Graph Problem Patterns | Medium-Hard |
| D1 | DP Patterns Deep Dive | Medium-Hard |
| D2 | DP Space Optimization | Medium |
| D3 | DP on Trees/Graphs | Hard |
| S1 | Advanced Sliding Window | Medium-Hard |
| BS1 | Binary Search Mastery | Medium-Hard |
| BT1 | Backtracking Optimization | Hard |
| SD1 | Data Structure Design | Medium-Hard |
| SD2 | Concurrency Problems | Advanced |
| M1 | Mock Interview | Practice |
| M2 | Targeted Weakness Practice | Practice |
| M3 | Interview Communication | Soft Skill |
| J1 | Java Collections Internals | Advanced |
| J2 | Java Memory & Performance | Advanced |

---

## Usage Tips

1. **Before studying a section:** Use the prompt to get a preview of advanced content
2. **After studying a section:** Use the prompt to go deeper on weak areas
3. **Before interviews:** Use M1/M2/M3 for mock practice
4. **When stuck on a problem:** Ask the LLM to explain using M3 format
5. **For Java rounds:** Use J1/J2 to prepare for system-level questions

---

[← Back to README](./README.md)
