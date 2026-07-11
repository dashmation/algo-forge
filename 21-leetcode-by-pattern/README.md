# 21 — LeetCode Problems Organized by Pattern

> Practice problems grouped by the pattern they test. Not random — intentional.

[← Interview Patterns](../20-interview-patterns/) | [Java Interview →](../22-java-interview/)

---

## How to Use This List

1. Pick a pattern you're studying
2. Solve Easy first to build confidence
3. Move to Medium for interview-level practice
4. Attempt Hard only after mastering Medium
5. For each problem: identify pattern BEFORE looking at solutions

---

## Two Pointer

| # | Problem | Difficulty | Why This Pattern |
|---|---------|-----------|-----------------|
| 167 | Two Sum II (Sorted) | Easy | Classic converging pointers |
| 15 | 3Sum | Medium | Sort + two pointer inner loop |
| 11 | Container With Most Water | Medium | Move shorter line |
| 42 | Trapping Rain Water | Hard | Left/right max tracking |
| 26 | Remove Duplicates | Easy | Fast/slow same direction |
| 283 | Move Zeroes | Easy | Write pointer pattern |
| 125 | Valid Palindrome | Easy | Converging pointers |

---

## Sliding Window

| # | Problem | Difficulty | Why This Pattern |
|---|---------|-----------|-----------------|
| 209 | Min Size Subarray Sum | Medium | Variable window, shrink when valid |
| 3 | Longest Substring No Repeat | Medium | Variable window + HashMap |
| 424 | Longest Repeating Char Replacement | Medium | Window validity = chars to replace ≤ k |
| 567 | Permutation in String | Medium | Fixed window + frequency match |
| 76 | Minimum Window Substring | Hard | Variable window + character count |
| 239 | Sliding Window Maximum | Hard | Monotonic deque |
| 438 | Find All Anagrams | Medium | Fixed window + frequency |

---

## Binary Search

| # | Problem | Difficulty | Why This Pattern |
|---|---------|-----------|-----------------|
| 704 | Binary Search | Easy | Classic template |
| 33 | Search Rotated Sorted Array | Medium | Modified binary search |
| 153 | Find Minimum in Rotated Array | Medium | Compare with rightmost |
| 34 | First & Last Position | Medium | Lower/upper bound |
| 875 | Koko Eating Bananas | Medium | Binary search on answer |
| 1011 | Capacity to Ship Packages | Medium | Binary search on answer |
| 4 | Median of Two Sorted Arrays | Hard | Binary search on partition |

---

## Tree DFS

| # | Problem | Difficulty | Why This Pattern |
|---|---------|-----------|-----------------|
| 104 | Maximum Depth | Easy | Recursion base case |
| 226 | Invert Binary Tree | Easy | Process + recurse |
| 100 | Same Tree | Easy | Compare recursively |
| 236 | Lowest Common Ancestor | Medium | Post-order DFS |
| 543 | Diameter of Binary Tree | Easy | Height + global max |
| 98 | Validate BST | Medium | Range passing |
| 124 | Binary Tree Max Path Sum | Hard | Global variable + recursion |
| 297 | Serialize/Deserialize | Hard | Preorder with markers |

---

## BFS

| # | Problem | Difficulty | Why This Pattern |
|---|---------|-----------|-----------------|
| 102 | Level Order Traversal | Medium | BFS with level size |
| 200 | Number of Islands | Medium | BFS/DFS grid exploration |
| 994 | Rotting Oranges | Medium | Multi-source BFS |
| 127 | Word Ladder | Hard | BFS shortest transformation |
| 752 | Open the Lock | Medium | BFS state exploration |
| 286 | Walls and Gates | Medium | Multi-source BFS |

---

## Graph

| # | Problem | Difficulty | Why This Pattern |
|---|---------|-----------|-----------------|
| 207 | Course Schedule | Medium | Topological sort / cycle |
| 210 | Course Schedule II | Medium | Topological ordering |
| 133 | Clone Graph | Medium | DFS + HashMap |
| 743 | Network Delay Time | Medium | Dijkstra |
| 787 | Cheapest Flights K Stops | Medium | Bellman-Ford |
| 323 | Connected Components | Medium | Union-Find / DFS |
| 1584 | Min Cost Connect Points | Medium | Kruskal's MST |

---

## Heap / Priority Queue

| # | Problem | Difficulty | Why This Pattern |
|---|---------|-----------|-----------------|
| 215 | Kth Largest Element | Medium | Min-heap size k |
| 347 | Top K Frequent | Medium | Frequency + heap |
| 23 | Merge K Sorted Lists | Hard | Min-heap of heads |
| 295 | Find Median from Stream | Hard | Two heaps |
| 621 | Task Scheduler | Medium | Max-heap greedy |
| 973 | K Closest Points | Medium | Max-heap size k |

---

## HashMap / HashSet

| # | Problem | Difficulty | Why This Pattern |
|---|---------|-----------|-----------------|
| 1 | Two Sum | Easy | Complement lookup |
| 49 | Group Anagrams | Medium | Sorted key grouping |
| 128 | Longest Consecutive Sequence | Medium | Start-of-sequence check |
| 560 | Subarray Sum Equals K | Medium | Prefix sum + HashMap |
| 146 | LRU Cache | Medium | HashMap + DLL |
| 380 | Insert Delete GetRandom O(1) | Medium | HashMap + ArrayList |

---

## Dynamic Programming

| # | Problem | Difficulty | Why This Pattern |
|---|---------|-----------|-----------------|
| 70 | Climbing Stairs | Easy | 1D Fibonacci |
| 198 | House Robber | Medium | Skip/take pattern |
| 322 | Coin Change | Medium | Unbounded knapsack |
| 300 | Longest Increasing Subsequence | Medium | LIS pattern |
| 1143 | Longest Common Subsequence | Medium | 2D string DP |
| 72 | Edit Distance | Medium | 2D operations |
| 416 | Partition Equal Subset Sum | Medium | 0/1 Knapsack |
| 62 | Unique Paths | Medium | Grid DP |
| 139 | Word Break | Medium | 1D DP with inner loop |
| 312 | Burst Balloons | Hard | Interval DP |

---

## Backtracking

| # | Problem | Difficulty | Why This Pattern |
|---|---------|-----------|-----------------|
| 78 | Subsets | Medium | Include/exclude |
| 46 | Permutations | Medium | Used array |
| 39 | Combination Sum | Medium | Reuse allowed |
| 40 | Combination Sum II | Medium | Skip duplicates |
| 79 | Word Search | Medium | Grid DFS backtrack |
| 51 | N-Queens | Hard | Constraint satisfaction |
| 131 | Palindrome Partitioning | Medium | Partition + check |

---

## Stack

| # | Problem | Difficulty | Why This Pattern |
|---|---------|-----------|-----------------|
| 20 | Valid Parentheses | Easy | Matching pairs |
| 155 | Min Stack | Medium | Auxiliary min tracking |
| 150 | Evaluate RPN | Medium | Operand stack |
| 739 | Daily Temperatures | Medium | Monotonic stack |
| 84 | Largest Rectangle Histogram | Hard | Monotonic stack |
| 394 | Decode String | Medium | Nested structure |

---

## Linked List

| # | Problem | Difficulty | Why This Pattern |
|---|---------|-----------|-----------------|
| 206 | Reverse Linked List | Easy | Three pointer dance |
| 141 | Linked List Cycle | Easy | Floyd's slow/fast |
| 21 | Merge Two Sorted Lists | Easy | Dummy node + merge |
| 19 | Remove Nth From End | Medium | Two pointer gap |
| 143 | Reorder List | Medium | Mid + reverse + merge |
| 23 | Merge K Sorted Lists | Hard | Heap of heads |
| 25 | Reverse Nodes in K-Group | Hard | Iterative reverse |

---

## Greedy

| # | Problem | Difficulty | Why This Pattern |
|---|---------|-----------|-----------------|
| 55 | Jump Game | Medium | Track max reach |
| 45 | Jump Game II | Medium | BFS-like levels |
| 134 | Gas Station | Medium | Reset on negative |
| 435 | Non-overlapping Intervals | Medium | Sort by end time |
| 763 | Partition Labels | Medium | Last occurrence tracking |
| 621 | Task Scheduler | Medium | Max frequency first |

---

## Intervals

| # | Problem | Difficulty | Why This Pattern |
|---|---------|-----------|-----------------|
| 56 | Merge Intervals | Medium | Sort + extend |
| 57 | Insert Interval | Medium | Find position + merge |
| 435 | Non-overlapping Intervals | Medium | Greedy by end time |
| 252 | Meeting Rooms | Easy | Sort + check overlap |
| 253 | Meeting Rooms II | Medium | Min-heap / sweep line |

---

[← Interview Patterns](../20-interview-patterns/) | [Java Interview →](../22-java-interview/)
