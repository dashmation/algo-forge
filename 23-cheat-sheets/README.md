# 23 — Cheat Sheets

> Quick-reference sheets for final revision before your interview. Print these or keep them open.

[← Java Interview](../22-java-interview/) | [Back to Main →](../README.md)

---

## Complexity Cheat Sheet

### Data Structure Operations

| Structure | Access | Search | Insert | Delete | Notes |
|-----------|--------|--------|--------|--------|-------|
| Array | O(1) | O(n) | O(n) | O(n) | Fast access, slow insert |
| ArrayList | O(1) | O(n) | O(1)* | O(n) | *amortized at end |
| LinkedList | O(n) | O(n) | O(1)† | O(1)† | †if you have the node |
| Stack | O(n) | O(n) | O(1) | O(1) | LIFO |
| Queue | O(n) | O(n) | O(1) | O(1) | FIFO |
| HashMap | — | O(1)* | O(1)* | O(1)* | *average case |
| HashSet | — | O(1)* | O(1)* | O(1)* | *average case |
| TreeMap | — | O(log n) | O(log n) | O(log n) | Sorted keys |
| PriorityQueue | O(1)‡ | O(n) | O(log n) | O(log n) | ‡peek only |
| Trie | — | O(m) | O(m) | O(m) | m = key length |

### Sorting Algorithms

| Algorithm | Best | Average | Worst | Space | Stable |
|-----------|------|---------|-------|-------|--------|
| Merge Sort | O(n log n) | O(n log n) | O(n log n) | O(n) | Yes |
| Quick Sort | O(n log n) | O(n log n) | O(n²) | O(log n) | No |
| Heap Sort | O(n log n) | O(n log n) | O(n log n) | O(1) | No |
| Tim Sort | O(n) | O(n log n) | O(n log n) | O(n) | Yes |
| Counting | O(n+k) | O(n+k) | O(n+k) | O(k) | Yes |

### Graph Algorithms

| Algorithm | Time | Space | Use |
|-----------|------|-------|-----|
| BFS | O(V+E) | O(V) | Shortest path (unweighted) |
| DFS | O(V+E) | O(V) | Traversal, cycle detection |
| Dijkstra | O((V+E)log V) | O(V) | Shortest path (weighted) |
| Bellman-Ford | O(VE) | O(V) | Negative weights |
| Floyd-Warshall | O(V³) | O(V²) | All pairs |
| Topological Sort | O(V+E) | O(V) | DAG ordering |
| Union-Find | O(α(n))≈O(1) | O(V) | Connected components |
| Kruskal MST | O(E log E) | O(V) | Min spanning tree |

---

## Pattern Recognition Cheat Sheet

| See This | Do This |
|----------|---------|
| Sorted array + target | Binary Search |
| Sorted + pair sum | Two Pointer (opposite ends) |
| Subarray/substring + condition | Sliding Window |
| Need O(1) lookup | HashMap/HashSet |
| Top K / Kth element | Heap (size K) |
| Tree traversal | DFS (recursion) or BFS (queue) |
| Shortest unweighted path | BFS |
| Dependencies ordering | Topological Sort |
| Connected components | Union-Find / DFS |
| Generate all solutions | Backtracking |
| Optimal + overlapping subproblems | DP |
| Next greater/smaller | Monotonic Stack |
| Range sum queries | Prefix Sum |
| Matching/nesting | Stack |
| Intervals | Sort + sweep |

---

## Java Collections Cheat Sheet

```java
// CREATION
List<Integer> list = new ArrayList<>();
Set<Integer> set = new HashSet<>();
Map<String, Integer> map = new HashMap<>();
Deque<Integer> stack = new ArrayDeque<>();
Queue<Integer> queue = new LinkedList<>();
PriorityQueue<Integer> minHeap = new PriorityQueue<>();
PriorityQueue<Integer> maxHeap = new PriorityQueue<>(Collections.reverseOrder());

// USEFUL OPERATIONS
map.getOrDefault(key, 0);
map.putIfAbsent(key, value);
map.computeIfAbsent(key, k -> new ArrayList<>());
map.merge(key, 1, Integer::sum);
Collections.sort(list);
Collections.reverse(list);
Arrays.sort(arr);
Arrays.fill(arr, 0);
Arrays.copyOfRange(arr, start, end);
String.valueOf(num);
Integer.parseInt(str);
Character.isLetterOrDigit(c);

// CONVERSIONS
int[] arr = list.stream().mapToInt(i -> i).toArray();
List<Integer> list = Arrays.stream(arr).boxed().collect(Collectors.toList());
String[] parts = str.split(",");
String joined = String.join(",", parts);
char[] chars = str.toCharArray();
String s = new String(chars);
```

---

## Binary Search Checklist

```
□ left = 0, right = n-1 (or appropriate bounds)
□ while (left <= right) — or left < right for certain variants
□ mid = left + (right - left) / 2 — prevent overflow
□ Clearly define what left and right represent
□ Ensure search space shrinks every iteration
□ Handle the "not found" case
□ For "first occurrence": save answer, go LEFT
□ For "last occurrence": save answer, go RIGHT
□ For "search on answer": define canAchieve(mid) predicate
```

---

## DP Checklist

```
□ Can I identify overlapping subproblems?
□ What is my STATE? (what does dp[i] or dp[i][j] represent?)
□ What is my RECURRENCE? (how does dp[i] depend on previous states?)
□ What are my BASE CASES?
□ What DIRECTION should I fill the table?
□ What is the FINAL ANSWER? (dp[n]? max of dp[]?)
□ Can I OPTIMIZE SPACE? (rolling array, two variables)
```

---

## Recursion Checklist

```
□ What is the BASE CASE? (smallest valid input)
□ What is the RECURSIVE CASE? (how to reduce)
□ Does each call make the problem SMALLER?
□ Do I TRUST the recursive call returns correct answer?
□ Am I handling NULL / empty inputs?
□ What's the SPACE complexity? (stack depth)
□ Should I MEMOIZE? (repeated subproblems)
```

---

## Sliding Window Checklist

```
□ Is this about a CONTIGUOUS subarray/substring?
□ Fixed or variable window?
□ What makes the window VALID?
□ When do I EXPAND? (always move right)
□ When do I SHRINK? (when invalid, move left)
□ What do I TRACK? (sum, count, frequency)
□ When do I UPDATE the answer?
```

---

## Interview Coding Checklist

```
BEFORE CODING:
□ Clarified inputs, outputs, constraints
□ Discussed edge cases
□ Identified the pattern
□ Stated approach and got buy-in

WHILE CODING:
□ Meaningful variable names
□ Handle edge cases (null, empty, single element)
□ No off-by-one errors
□ No integer overflow (use long or careful checks)
□ Modular code (helper functions when needed)

AFTER CODING:
□ Dry-run with an example
□ Test edge cases mentally
□ State time and space complexity
□ Discuss trade-offs if asked
□ Mention possible optimizations
```

---

## Common Edge Cases

| Data Type | Edge Cases |
|-----------|-----------|
| Array | Empty, single element, all same, sorted, reverse sorted |
| String | Empty, single char, all same chars, palindrome |
| Number | 0, negative, Integer.MAX_VALUE, Integer.MIN_VALUE |
| Linked List | null, single node, cycle |
| Tree | null, single node, skewed (linked list) |
| Graph | Disconnected, self-loop, no edges |
| Matrix | 1x1, single row, single column |

---

## Time Limit Guide

| n (input size) | Max acceptable complexity |
|---------------|--------------------------|
| n ≤ 10 | O(n!) — backtracking ok |
| n ≤ 20 | O(2ⁿ) — bitmask DP ok |
| n ≤ 500 | O(n³) — Floyd-Warshall ok |
| n ≤ 5000 | O(n²) — nested loops ok |
| n ≤ 10⁶ | O(n log n) — sort ok |
| n ≤ 10⁸ | O(n) — single pass only |
| n > 10⁸ | O(log n) or O(1) needed |

---

**You're ready. Trust your preparation. Go get that offer.**

---

[← Java Interview](../22-java-interview/) | [Back to Main →](../README.md)
