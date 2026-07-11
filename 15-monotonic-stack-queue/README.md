# 15 — Monotonic Stack & Queue

> Maintain elements in sorted order to answer "next greater/smaller" questions in O(n).

[← Prefix Sum](../14-prefix-sum/) | [Dynamic Programming →](../16-dynamic-programming/)

---

## Core Concept

A **monotonic stack** maintains elements in strictly increasing or decreasing order. When a new element violates the order, pop elements until order is restored.

---

## Monotonic Decreasing Stack → Find Next Greater Element

```java
// For each element, find the next element that is GREATER
public int[] nextGreaterElement(int[] nums) {
    int n = nums.length;
    int[] result = new int[n];
    Arrays.fill(result, -1);
    Deque<Integer> stack = new ArrayDeque<>(); // stores indices
    
    for (int i = 0; i < n; i++) {
        while (!stack.isEmpty() && nums[stack.peek()] < nums[i]) {
            result[stack.pop()] = nums[i];
        }
        stack.push(i);
    }
    return result;
}
```

```
nums = [2, 1, 2, 4, 3]

i=0: push 0.         stack=[0]            vals: [2]
i=1: 1<2, push 1.    stack=[0,1]          vals: [2,1]
i=2: 2>1, pop 1→result[1]=2. 2=2, stop. push 2.  stack=[0,2]
i=3: 4>2, pop 2→result[2]=4. 4>2, pop 0→result[0]=4. push 3. stack=[3]
i=4: 3<4, push 4.    stack=[3,4]

Result: [4, 2, 4, -1, -1]
```

---

## Monotonic Increasing Stack → Find Next Smaller Element

```java
public int[] nextSmallerElement(int[] nums) {
    int n = nums.length;
    int[] result = new int[n];
    Arrays.fill(result, -1);
    Deque<Integer> stack = new ArrayDeque<>();
    
    for (int i = 0; i < n; i++) {
        while (!stack.isEmpty() && nums[stack.peek()] > nums[i]) {
            result[stack.pop()] = nums[i];
        }
        stack.push(i);
    }
    return result;
}
```

---

## Classic Problems

### Daily Temperatures (LeetCode 739)

```java
public int[] dailyTemperatures(int[] temperatures) {
    int n = temperatures.length;
    int[] result = new int[n];
    Deque<Integer> stack = new ArrayDeque<>();
    
    for (int i = 0; i < n; i++) {
        while (!stack.isEmpty() && temperatures[stack.peek()] < temperatures[i]) {
            int prev = stack.pop();
            result[prev] = i - prev;
        }
        stack.push(i);
    }
    return result;
}
```

### Largest Rectangle in Histogram (LeetCode 84)

```java
public int largestRectangleArea(int[] heights) {
    Deque<Integer> stack = new ArrayDeque<>();
    int maxArea = 0, n = heights.length;
    
    for (int i = 0; i <= n; i++) {
        int h = (i == n) ? 0 : heights[i];
        while (!stack.isEmpty() && h < heights[stack.peek()]) {
            int height = heights[stack.pop()];
            int width = stack.isEmpty() ? i : i - stack.peek() - 1;
            maxArea = Math.max(maxArea, height * width);
        }
        stack.push(i);
    }
    return maxArea;
}
```

### Sliding Window Maximum (Monotonic Deque — LeetCode 239)

```java
public int[] maxSlidingWindow(int[] nums, int k) {
    Deque<Integer> deque = new ArrayDeque<>(); // decreasing values
    int[] result = new int[nums.length - k + 1];
    
    for (int i = 0; i < nums.length; i++) {
        while (!deque.isEmpty() && deque.peekFirst() < i - k + 1) deque.pollFirst();
        while (!deque.isEmpty() && nums[deque.peekLast()] < nums[i]) deque.pollLast();
        deque.offerLast(i);
        if (i >= k - 1) result[i - k + 1] = nums[deque.peekFirst()];
    }
    return result;
}
```

---

## Decision Guide

```
┌──────────────────────────────────────────────────┐
│      MONOTONIC STACK/QUEUE PATTERNS              │
├──────────────────────────────────────────────────┤
│                                                  │
│  "Next GREATER element" → Decreasing stack       │
│  "Next SMALLER element" → Increasing stack       │
│  "Previous greater/smaller" → Same, iterate RTL  │
│  "Largest rectangle" → Monotonic stack           │
│  "Sliding window max/min" → Monotonic deque      │
│  "Stock span" → Monotonic stack                  │
│  "Remove K digits" → Monotonic stack             │
│                                                  │
└──────────────────────────────────────────────────┘
```

---

[← Prefix Sum](../14-prefix-sum/) | [Dynamic Programming →](../16-dynamic-programming/)
