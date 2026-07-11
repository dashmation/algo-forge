# Advanced Trees — AVL, Trie, Segment Tree, Fenwick Tree

> Beyond basic binary trees — specialized tree structures for specific problems.

[← Binary Tree & BST](./01-binary-tree-and-bst.md) | [Graphs →](../09-graphs/)

---

## Table of Contents

1. [AVL Tree (Self-Balancing BST)](#avl-tree)
2. [Trie (Prefix Tree)](#trie)
3. [Segment Tree](#segment-tree)
4. [Fenwick Tree (Binary Indexed Tree)](#fenwick-tree)

---

## AVL Tree

### What & Why
A BST that **automatically balances** itself after insertions/deletions, guaranteeing O(log n) for all operations.

**Problem with regular BST:** If you insert sorted data (1,2,3,4,5), it becomes a linked list → O(n) operations.

### Balance Factor
`balance(node) = height(left) - height(right)`

Valid AVL: balance factor is -1, 0, or 1 for every node.

### Rotations

```
RIGHT ROTATION (Left-Left case):
        30                 20
       /                  /  \
      20        →       10    30
     /
    10

LEFT ROTATION (Right-Right case):
    10                     20
      \                   /  \
       20       →       10    30
        \
         30

LEFT-RIGHT (Left-Right case):
      30              30              25
     /               /               /  \
    20      →      25       →      20    30
      \           /
       25        20

RIGHT-LEFT (Right-Left case):
    10              10               15
      \               \             /  \
       20     →        15    →    10    20
      /                  \
     15                   20
```

**Interview note:** You rarely need to implement AVL from scratch. Know the concept, rotations, and when to use TreeMap (Java's Red-Black Tree, which is similar).

---

## Trie

### ELI10
A Trie is a tree where each path from root to a node spells out a word. It's like autocomplete — type "app" and it knows "apple", "application", "append" are possibilities.

### Visualization

```
Insert: "app", "apple", "api", "bat"

          root
         /    \
        a      b
        |      |
        p      a
       / \     |
      p   i    t*
      |
      l
      |
      e*

* = marks end of a complete word
```

### Implementation

```java
class TrieNode {
    TrieNode[] children = new TrieNode[26];
    boolean isEndOfWord = false;
}

class Trie {
    private TrieNode root = new TrieNode();
    
    // Insert: O(m) where m = word length
    public void insert(String word) {
        TrieNode curr = root;
        for (char c : word.toCharArray()) {
            int idx = c - 'a';
            if (curr.children[idx] == null) {
                curr.children[idx] = new TrieNode();
            }
            curr = curr.children[idx];
        }
        curr.isEndOfWord = true;
    }
    
    // Search exact word: O(m)
    public boolean search(String word) {
        TrieNode node = findNode(word);
        return node != null && node.isEndOfWord;
    }
    
    // Check if any word starts with prefix: O(m)
    public boolean startsWith(String prefix) {
        return findNode(prefix) != null;
    }
    
    private TrieNode findNode(String s) {
        TrieNode curr = root;
        for (char c : s.toCharArray()) {
            int idx = c - 'a';
            if (curr.children[idx] == null) return null;
            curr = curr.children[idx];
        }
        return curr;
    }
}
```

### When to Use Trie
- **Autocomplete** — Find all words with prefix
- **Spell checking** — Check if word exists
- **Word search** — DFS on grid + Trie
- **IP routing** — Longest prefix match
- **Word Break** — Dictionary matching

### Trie vs HashMap for String Lookup

| | Trie | HashMap |
|-|------|---------|
| Exact search | O(m) | O(m) average |
| Prefix search | O(m) | O(n) — check all keys |
| Space | Can be large (26 children/node) | More compact |
| Sorted iteration | Natural (DFS) | Requires sorting |

---

## Segment Tree

### What & Why
Answers **range queries** (sum, min, max) in O(log n) while supporting **point updates** in O(log n).

**Problem:** Given an array, answer "what's the sum of elements from index 2 to 7?" and "update index 5 to value 10" — both efficiently.

| Approach | Query | Update |
|----------|-------|--------|
| Brute force | O(n) | O(1) |
| Prefix sum | O(1) | O(n) |
| **Segment Tree** | **O(log n)** | **O(log n)** |

### Visualization

```
Array: [1, 3, 5, 7, 9, 11]

Segment Tree (sum):
                  [36]             ← sum of [0..5]
              /          \
          [9]              [27]     ← sum of [0..2] and [3..5]
         /    \           /    \
      [4]     [5]     [16]    [11]  ← sum of [0..1],[2..2],[3..4],[5..5]
     /   \           /    \
   [1]   [3]      [7]    [9]       ← individual elements
```

### Implementation

```java
class SegmentTree {
    int[] tree;
    int n;
    
    public SegmentTree(int[] nums) {
        n = nums.length;
        tree = new int[4 * n]; // safe size
        build(nums, 1, 0, n - 1);
    }
    
    private void build(int[] nums, int node, int start, int end) {
        if (start == end) {
            tree[node] = nums[start];
        } else {
            int mid = (start + end) / 2;
            build(nums, 2 * node, start, mid);
            build(nums, 2 * node + 1, mid + 1, end);
            tree[node] = tree[2 * node] + tree[2 * node + 1];
        }
    }
    
    // Point update: set nums[idx] = val
    public void update(int idx, int val, int node, int start, int end) {
        if (start == end) {
            tree[node] = val;
        } else {
            int mid = (start + end) / 2;
            if (idx <= mid) update(idx, val, 2 * node, start, mid);
            else update(idx, val, 2 * node + 1, mid + 1, end);
            tree[node] = tree[2 * node] + tree[2 * node + 1];
        }
    }
    
    // Range query: sum of [l, r]
    public int query(int l, int r, int node, int start, int end) {
        if (r < start || end < l) return 0; // no overlap
        if (l <= start && end <= r) return tree[node]; // complete overlap
        int mid = (start + end) / 2;
        return query(l, r, 2 * node, start, mid) + 
               query(l, r, 2 * node + 1, mid + 1, end);
    }
}
```

---

## Fenwick Tree (Binary Indexed Tree)

### What & Why
A simpler alternative to Segment Tree for **prefix sum queries** and **point updates**, both in O(log n). Uses less memory and is easier to code.

### Key Insight
Uses the binary representation of indices to store partial sums.

```
Index (1-based):  1    2    3    4    5    6    7    8
Original:         3    2    -1   6    5    4    -3   3
BIT:              3    5    -1   10   5    9    -3   19
                  │    │         │              │    │
                  │    └─sum[1..2]└─sum[1..4]   │    └─sum[1..8]
                  └─sum[1..1]                   └─sum[7..7]
```

### Implementation

```java
class FenwickTree {
    int[] tree;
    int n;
    
    public FenwickTree(int n) {
        this.n = n;
        tree = new int[n + 1]; // 1-indexed
    }
    
    // Add val to index i (1-based)
    public void update(int i, int val) {
        while (i <= n) {
            tree[i] += val;
            i += i & (-i); // add lowest set bit
        }
    }
    
    // Prefix sum [1..i]
    public int query(int i) {
        int sum = 0;
        while (i > 0) {
            sum += tree[i];
            i -= i & (-i); // remove lowest set bit
        }
        return sum;
    }
    
    // Range sum [l..r]
    public int rangeQuery(int l, int r) {
        return query(r) - query(l - 1);
    }
}
```

**Interview note:** Fenwick Trees appear in problems like "Count of Smaller Numbers After Self" and "Range Sum Query - Mutable."

---

## When to Use Each

| Problem | Use |
|---------|-----|
| Prefix search / autocomplete | Trie |
| Dictionary word existence | Trie or HashSet |
| Range sum with updates | Segment Tree or Fenwick |
| Range min/max with updates | Segment Tree |
| Self-balancing sorted data | TreeMap (Red-Black) |
| Guaranteed O(log n) BST ops | AVL / Red-Black |

---

[← Binary Tree & BST](./01-binary-tree-and-bst.md) | [Graphs →](../09-graphs/)
