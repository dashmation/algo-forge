# 20 — Interview Patterns Recognition Guide

> The #1 skill in coding interviews: recognizing WHICH pattern to apply. This is your decision tree.

[← Divide & Conquer](../19-divide-and-conquer/) | [LeetCode by Pattern →](../21-leetcode-by-pattern/)

---

## The Master Pattern Recognition Table

| If you see... | Think... | Pattern |
|---------------|----------|---------|
| Sorted array + find target | Binary Search | [11-searching](../11-searching/) |
| Sorted array + pair with sum | Two Pointer (opposite) | [13-two-pointer](../13-two-pointer/) |
| Subarray/substring with condition | Sliding Window | [12-sliding-window](../12-sliding-window/) |
| O(1) lookup needed | HashMap/HashSet | [03-hashmap-hashset](../03-hashmap-hashset/) |
| Find duplicate / missing in [1,n] | Cyclic Sort or Bit XOR | [01-arrays](../01-arrays/) |
| Top K / Kth largest | Heap | [07-heap](../07-heap/) |
| Tree problem | DFS (recursion) or BFS (queue) | [08-trees](../08-trees/) |
| Graph traversal | BFS (shortest) or DFS (all paths) | [09-graphs](../09-graphs/) |
| Dependencies / ordering | Topological Sort | [09-graphs](../09-graphs/) |
| Connected components | Union-Find or DFS | [09-graphs](../09-graphs/) |
| Generate all combinations | Backtracking | [18-backtracking](../18-backtracking/) |
| Optimal with overlapping subproblems | Dynamic Programming | [16-dynamic-programming](../16-dynamic-programming/) |
| Locally optimal → globally optimal | Greedy | [17-greedy](../17-greedy/) |
| Next greater/smaller element | Monotonic Stack | [15-monotonic-stack-queue](../15-monotonic-stack-queue/) |
| Range sum queries | Prefix Sum | [14-prefix-sum](../14-prefix-sum/) |
| Matching/nesting | Stack | [05-stack](../05-stack/) |
| Merge K sorted | Heap | [07-heap](../07-heap/) |
| Linked list mid/cycle | Fast/Slow pointer | [04-linked-list](../04-linked-list/) |
| Intervals overlap/merge | Sort + scan | [01-arrays](../01-arrays/) |
| Prefix matching / autocomplete | Trie | [08-trees](../08-trees/) |

---

## Pattern Decision Flowchart

```
START: Read the problem
│
├── Is input SORTED (or can it be sorted cheaply)?
│   ├── Yes + Find target → BINARY SEARCH
│   ├── Yes + Pair/triplet sum → TWO POINTER
│   └── Yes + Merge/intersect → TWO POINTER
│
├── Is it about SUBARRAY / SUBSTRING?
│   ├── With sum/count condition → SLIDING WINDOW or PREFIX SUM + HASHMAP
│   ├── Longest/shortest with property → SLIDING WINDOW
│   └── Fixed size window → FIXED SLIDING WINDOW
│
├── Is it about a TREE?
│   ├── Level by level → BFS (queue)
│   ├── Path / height / depth → DFS (recursion)
│   └── BST property → Inorder or range validation
│
├── Is it about a GRAPH?
│   ├── Shortest path (unweighted) → BFS
│   ├── Shortest path (weighted) → DIJKSTRA
│   ├── All paths / cycle detect → DFS
│   ├── Task ordering → TOPOLOGICAL SORT
│   └── Connected? → UNION-FIND
│
├── Does it ask "generate ALL"?
│   └── Subsets/permutations/combinations → BACKTRACKING
│
├── Does it ask "minimum/maximum" with choices?
│   ├── Can I make local choices? → Try GREEDY (verify!)
│   └── Need global optimal? → DYNAMIC PROGRAMMING
│
├── Does it involve MATCHING or NESTING?
│   └── Parentheses, tags, expressions → STACK
│
└── Does it involve FREQUENCY or EXISTENCE?
    └── Count, deduplicate, lookup → HASHMAP / HASHSET
```

---

## Keywords → Pattern Mapping

| Keywords in Problem | Pattern |
|--------------------:|---------|
| "contiguous subarray", "substring" | Sliding Window |
| "sorted array", "O(log n)" | Binary Search |
| "pairs", "triplets", "sorted" | Two Pointer |
| "frequency", "count occurrences" | HashMap |
| "duplicates", "unique" | HashSet |
| "k closest", "top k", "kth" | Heap |
| "shortest path", "minimum distance" | BFS / Dijkstra |
| "number of islands", "connected" | DFS/BFS/Union-Find |
| "prerequisites", "order" | Topological Sort |
| "generate all", "all possible" | Backtracking |
| "minimum cost", "maximum profit" | DP or Greedy |
| "longest increasing" | DP (LIS) |
| "edit distance", "transform" | DP (2D) |
| "coin change", "ways to make" | DP (Unbounded Knapsack) |
| "can partition", "subset sum" | DP (0/1 Knapsack) |
| "next greater", "stock span" | Monotonic Stack |
| "sliding window maximum" | Monotonic Deque |
| "intervals", "merge", "overlap" | Sort by start/end |
| "palindrome" | Two Pointer / DP |
| "anagram" | Frequency Array / Sliding Window |
| "prefix", "autocomplete" | Trie |
| "balanced parentheses" | Stack |
| "LRU", "design cache" | HashMap + Doubly Linked List |
| "median of stream" | Two Heaps |

---

## Mental Models for Each Pattern

### Sliding Window Mental Model
> "I'm looking through a window that grows and shrinks. I expand right until invalid, then shrink from left."

### Two Pointer Mental Model
> "Two fingers on the array. Move the one that helps get closer to the answer."

### Binary Search Mental Model
> "The answer is in a sorted range. I can eliminate half each time."

### DFS Mental Model
> "Go as deep as possible, then backtrack. I'm exploring all branches."

### BFS Mental Model
> "Explore layer by layer. Closest things first."

### DP Mental Model
> "The answer to this problem depends on answers to smaller versions. I'll build up from base cases."

### Backtracking Mental Model
> "Try a choice, explore, undo, try next. I'm building solutions one decision at a time."

### Greedy Mental Model
> "At each step, make the best available choice. Trust that it leads to the best overall."

---

## Common Mistakes in Pattern Selection

| Mistake | Why It's Wrong | Correct |
|---------|---------------|---------|
| Using DP when Greedy works | Overkill, slower | Check if greedy choice property holds |
| Using O(n²) brute force with HashMap available | Missed optimization | Always consider HashMap for O(1) lookups |
| Using DFS when BFS gives shortest path | DFS doesn't guarantee shortest | BFS = shortest in unweighted graphs |
| Using sorting when problem is about subarrays | Sorting destroys order | Use sliding window / prefix sum |
| Confusing sliding window with two pointer | Different patterns | Sliding window: subarray. Two pointer: pair in sorted. |

---

## Interview Approach Template

```
1. UNDERSTAND (2 min)
   → Clarify inputs, outputs, constraints
   → Ask about edge cases

2. PATTERN (1 min)
   → "This looks like a [pattern] problem because..."
   → State your approach out loud

3. PSEUDOCODE (2 min)
   → Outline the algorithm at high level
   → Confirm with interviewer before coding

4. CODE (15 min)
   → Write clean, working code
   → Use meaningful names

5. TEST (3 min)
   → Dry run with example
   → Check edge cases

6. COMPLEXITY (1 min)
   → State time and space
   → Discuss if optimization is possible
```

---

[← Divide & Conquer](../19-divide-and-conquer/) | [LeetCode by Pattern →](../21-leetcode-by-pattern/)
