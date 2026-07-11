# Heap / Priority Queue — Complete Guide

> A complete binary tree where parent is always smaller (min-heap) or larger (max-heap) than children.

[← Heap](./README.md) | [Trees →](../08-trees/)

---

## Table of Contents

1. [ELI10](#eli10)
2. [Real-Life Analogy](#real-life-analogy)
3. [How Heaps Work Internally](#how-heaps-work-internally)
4. [Java PriorityQueue](#java-priorityqueue)
5. [Classic Problems](#classic-problems)
6. [Two Heaps Pattern](#two-heaps-pattern)
7. [Interview Tips](#interview-tips)
8. [Summary](#summary)

---

## ELI10

Imagine a tournament bracket. The winner (smallest or largest) always bubbles up to the top. When you remove the champion, the next best takes over.

A heap guarantees: "The top element is always the min (or max)."

---

## Real-Life Analogy

| Real Life | Heap Equivalent |
|-----------|----------------|
| Hospital ER triage | Most critical patient seen first (max priority) |
| Print queue | Highest priority job prints first |
| Task scheduler | Next most important task |
| Autocomplete | Top-K suggestions by frequency |

---

## How Heaps Work Internally

### Structure: Complete Binary Tree stored as Array

```
Min-Heap:
           1
         /   \
        3     5
       / \   /
      7   4 8

Array: [1, 3, 5, 7, 4, 8]
Index:  0  1  2  3  4  5

Parent of i: (i-1)/2
Left child of i: 2*i + 1
Right child of i: 2*i + 2
```

### Insert (offer) — Bubble Up

```
Insert 2 into [1, 3, 5, 7, 4, 8]:

Step 1: Add at end → [1, 3, 5, 7, 4, 8, 2]
Step 2: Bubble up (compare with parent):
        2 < 5 (parent at index 2)? Yes → swap
        [1, 3, 2, 7, 4, 8, 5]
        2 < 1 (parent at index 0)? No → done

Result: [1, 3, 2, 7, 4, 8, 5]

           1
         /   \
        3     2     ← 2 bubbled up
       / \   / \
      7   4 8   5
```

### Remove Min (poll) — Bubble Down

```
Remove min from [1, 3, 2, 7, 4, 8, 5]:

Step 1: Replace root with last element → [5, 3, 2, 7, 4, 8]
Step 2: Bubble down (swap with smaller child):
        5 > min(3,2)=2 → swap with 2
        [2, 3, 5, 7, 4, 8]
        5 > min(8)=8? No → done

Result: [2, 3, 5, 7, 4, 8]

           2
         /   \
        3     5
       / \   /
      7   4 8
```

---

## Java PriorityQueue

```java
// Min-Heap (default — smallest element has highest priority)
PriorityQueue<Integer> minHeap = new PriorityQueue<>();
minHeap.offer(5);
minHeap.offer(2);
minHeap.offer(8);
minHeap.peek();  // 2 (smallest)
minHeap.poll();  // 2 (removes smallest)

// Max-Heap (largest element has highest priority)
PriorityQueue<Integer> maxHeap = new PriorityQueue<>(Collections.reverseOrder());
maxHeap.offer(5);
maxHeap.offer(2);
maxHeap.offer(8);
maxHeap.peek();  // 8 (largest)

// Custom comparator (sort by frequency, then alphabetically)
PriorityQueue<int[]> pq = new PriorityQueue<>((a, b) -> {
    if (a[1] != b[1]) return b[1] - a[1]; // higher frequency first
    return a[0] - b[0];                     // then smaller value
});
```

### Key PriorityQueue Methods

```java
pq.offer(x);     // O(log n) — insert
pq.poll();       // O(log n) — remove and return min/max
pq.peek();       // O(1)     — view min/max without removing
pq.size();       // O(1)
pq.isEmpty();    // O(1)
pq.contains(x);  // O(n)     — NOT O(log n)!
pq.remove(x);    // O(n)     — linear scan needed
```

---

## Classic Problems

### 1. Kth Largest Element (LeetCode 215)

**Problem:** Find the kth largest element in an unsorted array.

**Approach:** Min-heap of size k. The top is always the kth largest.

```java
public int findKthLargest(int[] nums, int k) {
    PriorityQueue<Integer> minHeap = new PriorityQueue<>();
    
    for (int num : nums) {
        minHeap.offer(num);
        if (minHeap.size() > k) {
            minHeap.poll(); // remove smallest — keep only k largest
        }
    }
    
    return minHeap.peek(); // kth largest is the smallest in our k elements
}
// Time: O(n log k), Space: O(k)
```

**Why min-heap of size k?**
```
nums = [3,2,1,5,6,4], k=2

Process: add 3 → [3]
         add 2 → [2,3]       size=k=2
         add 1 → [1,2,3]     size>k → poll 1 → [2,3]
         add 5 → [2,3,5]     size>k → poll 2 → [3,5]
         add 6 → [3,5,6]     size>k → poll 3 → [5,6]
         add 4 → [4,5,6]     size>k → poll 4 → [5,6]

peek() = 5 ← 2nd largest ✓
```

---

### 2. Top K Frequent Elements (LeetCode 347)

```java
public int[] topKFrequent(int[] nums, int k) {
    // Count frequencies
    Map<Integer, Integer> freq = new HashMap<>();
    for (int num : nums) freq.merge(num, 1, Integer::sum);
    
    // Min-heap by frequency, size k
    PriorityQueue<Integer> heap = new PriorityQueue<>(
        (a, b) -> freq.get(a) - freq.get(b)
    );
    
    for (int num : freq.keySet()) {
        heap.offer(num);
        if (heap.size() > k) heap.poll();
    }
    
    int[] result = new int[k];
    for (int i = 0; i < k; i++) result[i] = heap.poll();
    return result;
}
```

---

### 3. Merge K Sorted Lists (LeetCode 23)

**Problem:** Merge k sorted linked lists into one sorted list.

```java
public ListNode mergeKLists(ListNode[] lists) {
    PriorityQueue<ListNode> heap = new PriorityQueue<>(
        (a, b) -> a.val - b.val
    );
    
    // Add all list heads
    for (ListNode list : lists) {
        if (list != null) heap.offer(list);
    }
    
    ListNode dummy = new ListNode(0);
    ListNode curr = dummy;
    
    while (!heap.isEmpty()) {
        ListNode smallest = heap.poll();
        curr.next = smallest;
        curr = curr.next;
        
        if (smallest.next != null) {
            heap.offer(smallest.next);
        }
    }
    
    return dummy.next;
}
// Time: O(N log k) where N = total nodes, k = number of lists
```

---

### 4. K Closest Points to Origin (LeetCode 973)

```java
public int[][] kClosest(int[][] points, int k) {
    // Max-heap by distance, keep k smallest
    PriorityQueue<int[]> maxHeap = new PriorityQueue<>(
        (a, b) -> (b[0]*b[0] + b[1]*b[1]) - (a[0]*a[0] + a[1]*a[1])
    );
    
    for (int[] point : points) {
        maxHeap.offer(point);
        if (maxHeap.size() > k) maxHeap.poll();
    }
    
    return maxHeap.toArray(new int[k][]);
}
```

---

## Two Heaps Pattern

### Find Median from Data Stream (LeetCode 295)

**Problem:** Design a structure that supports addNum and findMedian efficiently.

**Intuition:** Keep two heaps:
- Max-heap for the smaller half
- Min-heap for the larger half
- Median is derived from the tops

```
Numbers: [1, 5, 3, 8, 2]

After all inserts:
maxHeap (left half):  [3, 2, 1]  ← top is max of left = 3
minHeap (right half): [5, 8]     ← top is min of right = 5

Median = 3 (odd count, left heap has more)
```

```java
class MedianFinder {
    private PriorityQueue<Integer> maxHeap; // left half (smaller numbers)
    private PriorityQueue<Integer> minHeap; // right half (larger numbers)
    
    public MedianFinder() {
        maxHeap = new PriorityQueue<>(Collections.reverseOrder());
        minHeap = new PriorityQueue<>();
    }
    
    public void addNum(int num) {
        maxHeap.offer(num);
        minHeap.offer(maxHeap.poll()); // balance: move max of left to right
        
        // Keep sizes: left can have at most 1 more than right
        if (minHeap.size() > maxHeap.size()) {
            maxHeap.offer(minHeap.poll());
        }
    }
    
    public double findMedian() {
        if (maxHeap.size() > minHeap.size()) {
            return maxHeap.peek();
        }
        return (maxHeap.peek() + minHeap.peek()) / 2.0;
    }
}
// addNum: O(log n), findMedian: O(1)
```

---

### 5. Task Scheduler (LeetCode 621)

```java
public int leastInterval(char[] tasks, int n) {
    int[] freq = new int[26];
    for (char task : tasks) freq[task - 'A']++;
    
    PriorityQueue<Integer> maxHeap = new PriorityQueue<>(Collections.reverseOrder());
    for (int f : freq) if (f > 0) maxHeap.offer(f);
    
    int time = 0;
    
    while (!maxHeap.isEmpty()) {
        List<Integer> temp = new ArrayList<>();
        
        // Process n+1 slots (one cycle)
        for (int i = 0; i <= n; i++) {
            if (!maxHeap.isEmpty()) {
                int count = maxHeap.poll() - 1;
                if (count > 0) temp.add(count);
            }
            time++;
            if (maxHeap.isEmpty() && temp.isEmpty()) break;
        }
        
        // Add remaining tasks back
        for (int count : temp) maxHeap.offer(count);
    }
    
    return time;
}
```

---

## Interview Tips

1. **"Top K" / "Kth largest/smallest"** → Heap immediately
2. **Min-heap of size K** for "K largest" (counterintuitive but efficient)
3. **Max-heap of size K** for "K smallest"
4. **Know the complexity:** offer/poll = O(log n), peek = O(1)
5. **Two heaps** for median/balance problems
6. **Heap vs Sort:** Heap is better when K << N (don't need all elements sorted)

---

## Summary

```
┌──────────────────────────────────────────────────┐
│              HEAP CHEAT SHEET                     │
├──────────────────────────────────────────────────┤
│                                                  │
│  Min-Heap: new PriorityQueue<>()                │
│  Max-Heap: new PriorityQueue<>(reverseOrder())  │
│                                                  │
│  PATTERNS:                                       │
│  • Kth largest → min-heap size k                 │
│  • Kth smallest → max-heap size k                │
│  • Top K frequent → freq map + heap              │
│  • Merge K sorted → min-heap of k heads          │
│  • Running median → two heaps (max-left, min-right)│
│  • Scheduling → max-heap by frequency            │
│                                                  │
│  SIGNALS:                                        │
│  • "Kth" / "Top K" / "K closest" → Heap        │
│  • "Merge K sorted" → Min-heap                  │
│  • "Median of stream" → Two heaps               │
│  • "Schedule with cooldown" → Max-heap + queue   │
│                                                  │
└──────────────────────────────────────────────────┘
```

---

[← Heap](./README.md) | [Trees →](../08-trees/)
