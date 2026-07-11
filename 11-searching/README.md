# 11 — Searching (Binary Search)

> Binary Search is the most important algorithm to master for interviews. It appears in disguise everywhere.

[← Sorting](../10-sorting/) | [Sliding Window →](../12-sliding-window/)

---

## ELI10

You're guessing a number between 1 and 100. Each guess, I say "higher" or "lower." The smartest strategy? Always guess the middle. You'll find any number in at most 7 guesses (log₂ 100 ≈ 7).

---

## The Template (Memorize This)

```java
public int binarySearch(int[] arr, int target) {
    int left = 0, right = arr.length - 1;
    
    while (left <= right) {
        int mid = left + (right - left) / 2; // avoid overflow
        
        if (arr[mid] == target) return mid;
        else if (arr[mid] < target) left = mid + 1;
        else right = mid - 1;
    }
    
    return -1; // not found
}
```

**Critical:** Use `left + (right - left) / 2` not `(left + right) / 2` to avoid integer overflow.

---

## Variations

### Find First Occurrence (Lower Bound)

```java
public int findFirst(int[] arr, int target) {
    int left = 0, right = arr.length - 1, result = -1;
    
    while (left <= right) {
        int mid = left + (right - left) / 2;
        if (arr[mid] == target) {
            result = mid;
            right = mid - 1; // keep searching LEFT for earlier occurrence
        } else if (arr[mid] < target) left = mid + 1;
        else right = mid - 1;
    }
    return result;
}
```

### Find Last Occurrence (Upper Bound)

```java
public int findLast(int[] arr, int target) {
    int left = 0, right = arr.length - 1, result = -1;
    
    while (left <= right) {
        int mid = left + (right - left) / 2;
        if (arr[mid] == target) {
            result = mid;
            left = mid + 1; // keep searching RIGHT for later occurrence
        } else if (arr[mid] < target) left = mid + 1;
        else right = mid - 1;
    }
    return result;
}
```

### Search in Rotated Sorted Array (LeetCode 33)

```java
public int search(int[] nums, int target) {
    int left = 0, right = nums.length - 1;
    
    while (left <= right) {
        int mid = left + (right - left) / 2;
        if (nums[mid] == target) return mid;
        
        // Left half is sorted
        if (nums[left] <= nums[mid]) {
            if (target >= nums[left] && target < nums[mid]) right = mid - 1;
            else left = mid + 1;
        }
        // Right half is sorted
        else {
            if (target > nums[mid] && target <= nums[right]) left = mid + 1;
            else right = mid - 1;
        }
    }
    return -1;
}
```

### Find Minimum in Rotated Array (LeetCode 153)

```java
public int findMin(int[] nums) {
    int left = 0, right = nums.length - 1;
    
    while (left < right) {
        int mid = left + (right - left) / 2;
        if (nums[mid] > nums[right]) left = mid + 1; // min is in right half
        else right = mid; // min is in left half (including mid)
    }
    return nums[left];
}
```

### Binary Search on Answer (Search Space Reduction)

**Pattern:** When the answer is in a range and you can check "is X a valid answer?" in O(n).

**Koko Eating Bananas (LeetCode 875):**

```java
public int minEatingSpeed(int[] piles, int h) {
    int left = 1, right = Arrays.stream(piles).max().orElse(1);
    
    while (left < right) {
        int mid = left + (right - left) / 2;
        if (canFinish(piles, mid, h)) right = mid;     // try slower
        else left = mid + 1;                            // need faster
    }
    return left;
}

private boolean canFinish(int[] piles, int speed, int h) {
    int hours = 0;
    for (int pile : piles) {
        hours += (pile + speed - 1) / speed; // ceil division
    }
    return hours <= h;
}
```

---

## When to Recognize Binary Search

```
SIGNALS:
• "Sorted array" → classic binary search
• "Rotated sorted array" → modified binary search
• "Find minimum/maximum that satisfies..." → binary search on answer
• "Kth element" → binary search on value
• "Monotonic function" → binary search on answer space
```

---

## Common Problems

| Problem | Type |
|---------|------|
| Search in sorted array | Classic |
| First/Last position | Bounds |
| Search rotated array | Modified |
| Find peak element | Condition-based |
| Sqrt(x) | Search on answer |
| Koko eating bananas | Search on answer |
| Capacity to ship packages | Search on answer |
| Median of two sorted arrays | Advanced |

---

## Summary

```
┌──────────────────────────────────────────────────┐
│         BINARY SEARCH CHEAT SHEET                │
├──────────────────────────────────────────────────┤
│                                                  │
│  TEMPLATE:                                       │
│  left=0, right=n-1                               │
│  while (left <= right):                          │
│    mid = left + (right-left)/2                   │
│    if found: return                              │
│    if too small: left = mid+1                    │
│    if too big: right = mid-1                     │
│                                                  │
│  VARIATIONS:                                     │
│  • First occurrence: save result, go left        │
│  • Last occurrence: save result, go right        │
│  • Rotated: check which half is sorted           │
│  • On answer: binary search the answer space     │
│                                                  │
│  PITFALLS:                                       │
│  • Overflow: use left+(right-left)/2             │
│  • Off-by-one: <= vs <, mid+1 vs mid            │
│  • Infinite loop: ensure search space shrinks    │
│                                                  │
└──────────────────────────────────────────────────┘
```

---

[← Sorting](../10-sorting/) | [Sliding Window →](../12-sliding-window/)
