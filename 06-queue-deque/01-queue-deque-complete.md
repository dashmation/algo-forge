# Queue & Deque — Complete Guide

> Queue: FIFO (First In, First Out). Deque: Double-Ended Queue — insert/remove from both ends.

[← Queue & Deque](./README.md) | [Heap →](../07-heap/)

---

## Table of Contents

1. [ELI10](#eli10)
2. [Real-Life Analogy](#real-life-analogy)
3. [Queue Types](#queue-types)
4. [Java Queue API](#java-queue-api)
5. [Deque (Double-Ended Queue)](#deque)
6. [BFS Pattern with Queue](#bfs-pattern-with-queue)
7. [Classic Problems](#classic-problems)
8. [Summary](#summary)

---

## ELI10

**Queue:** Like a line at a movie theater. First person in line gets served first. New people join at the back.

**Deque:** Like a line where VIPs can cut to the front AND people can leave from both ends.

---

## Real-Life Analogy

| Real Life | Queue Type |
|-----------|-----------|
| Line at supermarket | Regular Queue (FIFO) |
| Print queue | Regular Queue |
| Airport security (priority lanes) | Priority Queue |
| Playlist (add to front or back) | Deque |
| Undo/Redo history with limit | Deque (bounded) |

---

## Queue Types

```
REGULAR QUEUE (FIFO):
  enqueue →  [1] [2] [3] [4]  → dequeue
             back          front

DEQUE (Double-ended):
  addFirst → [1] [2] [3] [4] ← addLast
  removeFirst →              ← removeLast

PRIORITY QUEUE (min/max ordering):
  offer → [sorted internally] → poll (smallest/largest)
```

---

## Java Queue API

### Queue Interface Methods

```java
Queue<Integer> queue = new LinkedList<>();  // or new ArrayDeque<>()

// Safe methods (return null/false on failure)
queue.offer(1);    // add to back — returns true/false
queue.poll();      // remove from front — returns null if empty
queue.peek();      // view front — returns null if empty

// Throwing methods (throw exception on failure)
queue.add(1);      // add — throws IllegalStateException if full
queue.remove();    // remove — throws NoSuchElementException if empty
queue.element();   // view — throws NoSuchElementException if empty
```

**Interview preference:** Use `offer/poll/peek` — they're safer and show you know the API.

### Implementing Queue with Stack (LeetCode 232)

```java
class MyQueue {
    private Deque<Integer> pushStack = new ArrayDeque<>();
    private Deque<Integer> popStack = new ArrayDeque<>();
    
    public void push(int x) {
        pushStack.push(x);
    }
    
    public int pop() {
        if (popStack.isEmpty()) {
            while (!pushStack.isEmpty()) {
                popStack.push(pushStack.pop());
            }
        }
        return popStack.pop();
    }
    
    public int peek() {
        if (popStack.isEmpty()) {
            while (!pushStack.isEmpty()) {
                popStack.push(pushStack.pop());
            }
        }
        return popStack.peek();
    }
    
    public boolean empty() {
        return pushStack.isEmpty() && popStack.isEmpty();
    }
}
// Amortized O(1) for all operations
```

---

## Deque

A Deque (pronounced "deck") supports insertion and removal at both ends in O(1).

```java
Deque<Integer> deque = new ArrayDeque<>();

// Front operations
deque.offerFirst(1);   // add to front
deque.pollFirst();     // remove from front
deque.peekFirst();     // view front

// Back operations
deque.offerLast(2);    // add to back
deque.pollLast();      // remove from back
deque.peekLast();      // view back

// Can be used as Stack OR Queue
// As Stack: push/pop/peek (operates on front)
// As Queue: offer/poll/peek (offer=back, poll=front)
```

### When to Use Deque

- **Sliding Window Maximum** — Maintain decreasing deque
- **Palindrome checking** — Compare from both ends
- **Work stealing** — Take from front, steal from back
- **BFS with 0-1 weights** — Add 0-weight to front, 1-weight to back

---

## BFS Pattern with Queue

The most important queue pattern for interviews:

```java
// BFS Template
public void bfs(Node start) {
    Queue<Node> queue = new LinkedList<>();
    Set<Node> visited = new HashSet<>();
    
    queue.offer(start);
    visited.add(start);
    
    while (!queue.isEmpty()) {
        Node current = queue.poll();
        
        // Process current node
        
        for (Node neighbor : current.neighbors) {
            if (!visited.contains(neighbor)) {
                visited.add(neighbor);
                queue.offer(neighbor);
            }
        }
    }
}

// BFS with Level Tracking (for trees / level-order)
public List<List<Integer>> levelOrder(TreeNode root) {
    List<List<Integer>> result = new ArrayList<>();
    if (root == null) return result;
    
    Queue<TreeNode> queue = new LinkedList<>();
    queue.offer(root);
    
    while (!queue.isEmpty()) {
        int levelSize = queue.size();  // KEY: process one level at a time
        List<Integer> level = new ArrayList<>();
        
        for (int i = 0; i < levelSize; i++) {
            TreeNode node = queue.poll();
            level.add(node.val);
            
            if (node.left != null) queue.offer(node.left);
            if (node.right != null) queue.offer(node.right);
        }
        
        result.add(level);
    }
    return result;
}
```

---

## Classic Problems

### 1. Sliding Window Maximum (LeetCode 239) — Hard

**Problem:** Find maximum in each sliding window of size k.

```
Input:  nums = [1,3,-1,-3,5,3,6,7], k=3
Output: [3,3,5,5,6,7]

Window [1,3,-1]  → max=3
Window [3,-1,-3] → max=3
Window [-1,-3,5] → max=5
...
```

**Approach:** Monotonic Deque — maintain decreasing order of values.

```java
public int[] maxSlidingWindow(int[] nums, int k) {
    Deque<Integer> deque = new ArrayDeque<>(); // stores indices
    int[] result = new int[nums.length - k + 1];
    
    for (int i = 0; i < nums.length; i++) {
        // Remove indices outside window
        while (!deque.isEmpty() && deque.peekFirst() < i - k + 1) {
            deque.pollFirst();
        }
        
        // Remove smaller elements (they can never be max)
        while (!deque.isEmpty() && nums[deque.peekLast()] < nums[i]) {
            deque.pollLast();
        }
        
        deque.offerLast(i);
        
        // Window is complete (i >= k-1)
        if (i >= k - 1) {
            result[i - k + 1] = nums[deque.peekFirst()];
        }
    }
    
    return result;
}
```

**Visualization:**
```
nums = [1, 3, -1, -3, 5, 3, 6, 7], k=3
deque stores indices, maintains decreasing values

i=0: deque=[0]        (val: [1])
i=1: deque=[1]        (val: [3])     1<3, remove 1
i=2: deque=[1,2]      (val: [3,-1])  result[0]=nums[1]=3
i=3: deque=[1,2,3]    (val: [3,-1,-3]) result[1]=nums[1]=3
i=4: deque=[4]        (val: [5])     remove all<5, remove expired idx 1
     result[2]=nums[4]=5
i=5: deque=[4,5]      (val: [5,3])   result[3]=nums[4]=5
i=6: deque=[6]        (val: [6])     result[4]=nums[6]=6
i=7: deque=[7]        (val: [7])     result[5]=nums[7]=7

Result: [3, 3, 5, 5, 6, 7]
```

**Complexity:** Time O(n), Space O(k)

---

### 2. Number of Islands BFS (LeetCode 200)

```java
public int numIslands(char[][] grid) {
    int count = 0;
    int m = grid.length, n = grid[0].length;
    
    for (int i = 0; i < m; i++) {
        for (int j = 0; j < n; j++) {
            if (grid[i][j] == '1') {
                count++;
                bfs(grid, i, j);
            }
        }
    }
    return count;
}

private void bfs(char[][] grid, int row, int col) {
    Queue<int[]> queue = new LinkedList<>();
    queue.offer(new int[]{row, col});
    grid[row][col] = '0'; // mark visited
    
    int[][] dirs = {{0,1},{0,-1},{1,0},{-1,0}};
    
    while (!queue.isEmpty()) {
        int[] cell = queue.poll();
        for (int[] dir : dirs) {
            int r = cell[0] + dir[0], c = cell[1] + dir[1];
            if (r >= 0 && r < grid.length && c >= 0 && c < grid[0].length 
                && grid[r][c] == '1') {
                grid[r][c] = '0';
                queue.offer(new int[]{r, c});
            }
        }
    }
}
```

---

### 3. Rotting Oranges (LeetCode 994) — Multi-source BFS

**Problem:** All rotten oranges spread simultaneously. Find time to rot all.

```java
public int orangesRotting(int[][] grid) {
    Queue<int[]> queue = new LinkedList<>();
    int fresh = 0;
    int m = grid.length, n = grid[0].length;
    
    // Find all initially rotten oranges
    for (int i = 0; i < m; i++) {
        for (int j = 0; j < n; j++) {
            if (grid[i][j] == 2) queue.offer(new int[]{i, j});
            else if (grid[i][j] == 1) fresh++;
        }
    }
    
    if (fresh == 0) return 0;
    
    int[][] dirs = {{0,1},{0,-1},{1,0},{-1,0}};
    int minutes = 0;
    
    while (!queue.isEmpty()) {
        int size = queue.size();
        boolean rotted = false;
        
        for (int i = 0; i < size; i++) {
            int[] cell = queue.poll();
            for (int[] dir : dirs) {
                int r = cell[0] + dir[0], c = cell[1] + dir[1];
                if (r >= 0 && r < m && c >= 0 && c < n && grid[r][c] == 1) {
                    grid[r][c] = 2;
                    queue.offer(new int[]{r, c});
                    fresh--;
                    rotted = true;
                }
            }
        }
        if (rotted) minutes++;
    }
    
    return fresh == 0 ? minutes : -1;
}
```

---

### 4. Design Circular Queue (LeetCode 622)

```java
class MyCircularQueue {
    private int[] data;
    private int head, tail, size, capacity;
    
    public MyCircularQueue(int k) {
        data = new int[k];
        capacity = k;
        head = 0; tail = -1; size = 0;
    }
    
    public boolean enQueue(int value) {
        if (isFull()) return false;
        tail = (tail + 1) % capacity;
        data[tail] = value;
        size++;
        return true;
    }
    
    public boolean deQueue() {
        if (isEmpty()) return false;
        head = (head + 1) % capacity;
        size--;
        return true;
    }
    
    public int Front() { return isEmpty() ? -1 : data[head]; }
    public int Rear() { return isEmpty() ? -1 : data[tail]; }
    public boolean isEmpty() { return size == 0; }
    public boolean isFull() { return size == capacity; }
}
```

---

## Summary

```
┌──────────────────────────────────────────────────┐
│         QUEUE & DEQUE CHEAT SHEET                │
├──────────────────────────────────────────────────┤
│                                                  │
│  QUEUE: FIFO — offer(back), poll(front)          │
│  DEQUE: Both ends — offerFirst/Last, pollFirst/Last│
│  Java: ArrayDeque (fastest), LinkedList (also works)│
│                                                  │
│  KEY PATTERNS:                                   │
│  • BFS (graph/tree) → Queue                     │
│  • Level-order traversal → Queue + size trick   │
│  • Sliding window max → Monotonic Deque         │
│  • Multi-source BFS → All sources in queue first│
│  • Implement queue with stacks → 2 stacks      │
│                                                  │
│  SIGNALS:                                        │
│  • "Shortest path unweighted" → BFS             │
│  • "Level by level" → BFS with level size       │
│  • "Spread simultaneously" → Multi-source BFS   │
│  • "Maximum in window" → Monotonic Deque        │
│                                                  │
└──────────────────────────────────────────────────┘
```

---

[← Queue & Deque](./README.md) | [Heap →](../07-heap/)
