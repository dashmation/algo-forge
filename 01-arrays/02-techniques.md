# Array Techniques

> The core algorithms and patterns that solve 80% of array interview problems.

[← Fundamentals](./01-fundamentals.md) | [Problems →](./03-problems.md)

---

## Table of Contents

1. [Kadane's Algorithm (Maximum Subarray)](#kadanes-algorithm)
2. [Dutch National Flag (3-Way Partition)](#dutch-national-flag)
3. [Prefix Sum](#prefix-sum)
4. [In-Place Manipulation](#in-place-manipulation)
5. [Moore's Voting Algorithm (Majority Element)](#moores-voting-algorithm)
6. [Merge Intervals](#merge-intervals)
7. [Cyclic Sort](#cyclic-sort)

---

## Kadane's Algorithm

### Problem
Find the contiguous subarray with the maximum sum.

### ELI10
Imagine you're collecting coins along a path. Some are gold (+), some are cursed (-). At each step, you decide: "Should I keep collecting from where I started, or start fresh from here?"

### Intuition
At each position, you have two choices:
1. **Extend** the current subarray (add current element to running sum)
2. **Start fresh** from current element (if running sum went negative)

### Visualization

```
Array: [-2, 1, -3, 4, -1, 2, 1, -5, 4]

Position:  -2   1  -3   4  -1   2   1  -5   4
Current:   -2   1  -2   4   3   5   6   1   5
Max so far: -2  1   1   4   4   5   6   6   6
           fresh! ↑         ↑keep extending↑
                  start fresh at 4
                  (because -2 < 0, starting over is better)

Answer: 6 (subarray [4, -1, 2, 1])
```

### Java Implementation

```java
public int maxSubArray(int[] nums) {
    int currentSum = nums[0];  // sum of current subarray
    int maxSum = nums[0];      // best answer seen so far
    
    for (int i = 1; i < nums.length; i++) {
        // Key decision: extend current subarray or start new one?
        currentSum = Math.max(nums[i], currentSum + nums[i]);
        maxSum = Math.max(maxSum, currentSum);
    }
    
    return maxSum;
}
```

### Dry Run

```
nums = [-2, 1, -3, 4, -1, 2, 1, -5, 4]

i=0: currentSum=-2, maxSum=-2
i=1: max(1, -2+1)=max(1,-1)=1,     maxSum=1
i=2: max(-3, 1+(-3))=max(-3,-2)=-2, maxSum=1
i=3: max(4, -2+4)=max(4,2)=4,       maxSum=4
i=4: max(-1, 4+(-1))=max(-1,3)=3,   maxSum=4
i=5: max(2, 3+2)=max(2,5)=5,        maxSum=5
i=6: max(1, 5+1)=max(1,6)=6,        maxSum=6
i=7: max(-5, 6+(-5))=max(-5,1)=1,   maxSum=6
i=8: max(4, 1+4)=max(4,5)=5,        maxSum=6

Return 6
```

### Complexity
- Time: O(n) — single pass
- Space: O(1) — two variables

### Edge Cases
- All negative: returns the least negative (max single element)
- All positive: returns sum of entire array
- Single element: returns that element

### Variation: Find the actual subarray

```java
public int[] maxSubArrayWithIndices(int[] nums) {
    int currentSum = nums[0], maxSum = nums[0];
    int start = 0, end = 0, tempStart = 0;
    
    for (int i = 1; i < nums.length; i++) {
        if (nums[i] > currentSum + nums[i]) {
            currentSum = nums[i];
            tempStart = i;    // new subarray starts here
        } else {
            currentSum += nums[i];
        }
        
        if (currentSum > maxSum) {
            maxSum = currentSum;
            start = tempStart;
            end = i;
        }
    }
    return Arrays.copyOfRange(nums, start, end + 1);
}
```

---

## Dutch National Flag

### Problem
Sort an array containing only 0s, 1s, and 2s in one pass.

### ELI10
Imagine sorting balls into three buckets — red(0), white(1), blue(2). You walk through the line once. Reds go left, blues go right, whites stay in the middle.

### Intuition
Use three pointers:
- `low` — everything before `low` is 0
- `mid` — current element being examined
- `high` — everything after `high` is 2
- Between `low` and `mid` is all 1s

### Visualization

```
Initial: [2, 0, 2, 1, 1, 0]
          L                H
          M

Step 1: arr[M]=2, swap with H, H--
         [0, 0, 2, 1, 1, 2]
          L              H
          M

Step 2: arr[M]=0, swap with L, L++, M++
         [0, 0, 2, 1, 1, 2]
             L           H
             M

Step 3: arr[M]=0, swap with L, L++, M++
         [0, 0, 2, 1, 1, 2]
                L        H
                M

Step 4: arr[M]=2, swap with H, H--
         [0, 0, 1, 1, 2, 2]
                L     H
                M

Step 5: arr[M]=1, M++
         [0, 0, 1, 1, 2, 2]
                L  H
                   M

Step 6: arr[M]=1, M++
         [0, 0, 1, 1, 2, 2]
                L  H
                      M > H → STOP

Result: [0, 0, 1, 1, 2, 2] ✓
```

### Java Implementation

```java
public void sortColors(int[] nums) {
    int low = 0, mid = 0, high = nums.length - 1;
    
    while (mid <= high) {
        if (nums[mid] == 0) {
            swap(nums, low, mid);
            low++;
            mid++;
        } else if (nums[mid] == 1) {
            mid++;
        } else { // nums[mid] == 2
            swap(nums, mid, high);
            high--;
            // DON'T increment mid! New element at mid needs checking.
        }
    }
}

private void swap(int[] arr, int i, int j) {
    int temp = arr[i];
    arr[i] = arr[j];
    arr[j] = temp;
}
```

### Complexity
- Time: O(n) — single pass
- Space: O(1) — in-place

### Common Mistake
Incrementing `mid` after swapping with `high`. The element swapped from `high` hasn't been checked yet!

---

## Prefix Sum

### Problem
Answer multiple range sum queries efficiently.

### ELI10
Instead of adding numbers every time someone asks "what's the sum from index 2 to 5?", pre-compute a running total. Then any range sum is just `prefix[end] - prefix[start-1]`.

### Intuition

```
Original:   [2, 4, 1, 3, 5]
Prefix Sum: [2, 6, 7, 10, 15]

Sum of index 1 to 3?
= prefix[3] - prefix[0]
= 10 - 2
= 8

Verify: 4 + 1 + 3 = 8 ✓
```

### Java Implementation

```java
// Build prefix sum array
public int[] buildPrefixSum(int[] arr) {
    int[] prefix = new int[arr.length];
    prefix[0] = arr[0];
    for (int i = 1; i < arr.length; i++) {
        prefix[i] = prefix[i - 1] + arr[i];
    }
    return prefix;
}

// Query range sum [left, right]
public int rangeSum(int[] prefix, int left, int right) {
    if (left == 0) return prefix[right];
    return prefix[right] - prefix[left - 1];
}
```

### Complexity
- Build: O(n)
- Query: O(1)
- Space: O(n)

### When to Use
- Multiple range sum queries on same array
- Subarray sum equals K
- Count subarrays with specific sum

---

## In-Place Manipulation

### Key Principle
Modify the array itself without using extra space. Common tricks:

### Trick 1: Use Array Values as Indices

**Problem:** Find all duplicates in array where 1 ≤ nums[i] ≤ n.

```java
// Mark visited by negating the value at index = |value| - 1
public List<Integer> findDuplicates(int[] nums) {
    List<Integer> result = new ArrayList<>();
    
    for (int i = 0; i < nums.length; i++) {
        int index = Math.abs(nums[i]) - 1;  // convert value to index
        
        if (nums[index] < 0) {
            result.add(index + 1);  // already visited → duplicate!
        } else {
            nums[index] = -nums[index];  // mark as visited
        }
    }
    return result;
}
```

**Visualization:**
```
nums = [4, 3, 2, 7, 8, 2, 3, 1]

i=0: val=4, mark index 3: [4, 3, 2, -7, 8, 2, 3, 1]
i=1: val=3, mark index 2: [4, 3, -2, -7, 8, 2, 3, 1]
i=2: val=2, mark index 1: [4, -3, -2, -7, 8, 2, 3, 1]
i=3: val=7, mark index 6: [4, -3, -2, -7, 8, 2, -3, 1]
i=4: val=8, mark index 7: [4, -3, -2, -7, 8, 2, -3, -1]
i=5: val=2, index 1 already negative! → 2 is duplicate
i=6: val=3, index 2 already negative! → 3 is duplicate
i=7: val=1, mark index 0: [-4, -3, -2, -7, 8, 2, -3, -1]

Result: [2, 3]
```

### Trick 2: Two-Pass Encoding

**Problem:** Set matrix row and column to zero if an element is zero.

```java
// Use first row and first column as markers
public void setZeroes(int[][] matrix) {
    int m = matrix.length, n = matrix[0].length;
    boolean firstRowZero = false, firstColZero = false;
    
    // Check if first row/col has zero
    for (int j = 0; j < n; j++) if (matrix[0][j] == 0) firstRowZero = true;
    for (int i = 0; i < m; i++) if (matrix[i][0] == 0) firstColZero = true;
    
    // Use first row/col as markers
    for (int i = 1; i < m; i++) {
        for (int j = 1; j < n; j++) {
            if (matrix[i][j] == 0) {
                matrix[i][0] = 0;  // mark row
                matrix[0][j] = 0;  // mark col
            }
        }
    }
    
    // Zero out based on markers
    for (int i = 1; i < m; i++) {
        for (int j = 1; j < n; j++) {
            if (matrix[i][0] == 0 || matrix[0][j] == 0) {
                matrix[i][j] = 0;
            }
        }
    }
    
    // Handle first row/col
    if (firstRowZero) for (int j = 0; j < n; j++) matrix[0][j] = 0;
    if (firstColZero) for (int i = 0; i < m; i++) matrix[i][0] = 0;
}
```

---

## Moore's Voting Algorithm

### Problem
Find the majority element (appears more than n/2 times).

### ELI10
Imagine an election. The majority candidate has MORE than half the votes. If we pair up one majority vote with one minority vote and "cancel" them, the majority candidate always survives.

### Intuition
Keep a `candidate` and a `count`. When count drops to 0, switch candidates. The true majority will always survive all the cancellations.

### Visualization

```
Array: [2, 2, 1, 1, 1, 2, 2]

i=0: candidate=2, count=1
i=1: same(2), count=2
i=2: diff(1), count=1
i=3: diff(1), count=0
i=4: count=0 → candidate=1, count=1
i=5: diff(2), count=0
i=6: count=0 → candidate=2, count=1

Candidate: 2
Verify: 2 appears 4 times out of 7 → majority ✓
```

### Java Implementation

```java
public int majorityElement(int[] nums) {
    int candidate = nums[0], count = 0;
    
    // Phase 1: Find candidate
    for (int num : nums) {
        if (count == 0) {
            candidate = num;
        }
        count += (num == candidate) ? 1 : -1;
    }
    
    // Phase 2: Verify (optional — problem guarantees majority exists)
    // int actualCount = 0;
    // for (int num : nums) if (num == candidate) actualCount++;
    // return actualCount > nums.length / 2 ? candidate : -1;
    
    return candidate;
}
```

### Complexity
- Time: O(n)
- Space: O(1)

---

## Merge Intervals

### Problem
Given a list of intervals, merge overlapping ones.

### ELI10
You have several time blocks on a calendar. If two blocks overlap, combine them into one longer block.

### Intuition
1. Sort intervals by start time
2. Walk through: if current interval overlaps with previous, merge them

### Visualization

```
Input:  [[1,3], [2,6], [8,10], [15,18]]

Sorted: [[1,3], [2,6], [8,10], [15,18]]

      1---3
        2------6
                  8---10
                            15---18

Merged: [1,6] [8,10] [15,18]

      1---------6
                  8---10
                            15---18
```

### Java Implementation

```java
public int[][] merge(int[][] intervals) {
    if (intervals.length <= 1) return intervals;
    
    // Sort by start time
    Arrays.sort(intervals, (a, b) -> a[0] - b[0]);
    
    List<int[]> merged = new ArrayList<>();
    int[] current = intervals[0];
    merged.add(current);
    
    for (int[] interval : intervals) {
        if (interval[0] <= current[1]) {
            // Overlapping — extend end
            current[1] = Math.max(current[1], interval[1]);
        } else {
            // No overlap — start new interval
            current = interval;
            merged.add(current);
        }
    }
    
    return merged.toArray(new int[merged.size()][]);
}
```

### Complexity
- Time: O(n log n) — sorting dominates
- Space: O(n) — result storage

---

## Cyclic Sort

### Problem
Sort an array where values are in range [1, n] or [0, n-1] in O(n) without extra space.

### ELI10
Each number "knows" where it should go. Number 3 should be at index 2 (0-based). Just keep swapping numbers to their correct positions.

### Intuition
For each position, if the number there isn't correct, swap it to where it belongs. Repeat until the current position has the correct number.

### Visualization

```
Array: [3, 1, 5, 4, 2]  (values 1-5, should be at index value-1)

i=0: arr[0]=3, should be at index 2. Swap → [5, 1, 3, 4, 2]
     arr[0]=5, should be at index 4. Swap → [2, 1, 3, 4, 5]
     arr[0]=2, should be at index 1. Swap → [1, 2, 3, 4, 5]
     arr[0]=1, correct! Move to i=1.
i=1: arr[1]=2, correct!
i=2: arr[2]=3, correct!
i=3: arr[3]=4, correct!
i=4: arr[4]=5, correct!

Result: [1, 2, 3, 4, 5]
```

### Java Implementation

```java
// Sort array where values are 1 to n
public void cyclicSort(int[] nums) {
    int i = 0;
    while (i < nums.length) {
        int correctIndex = nums[i] - 1; // where this number should be
        
        if (nums[i] != nums[correctIndex]) {
            swap(nums, i, correctIndex);
        } else {
            i++;
        }
    }
}
```

### Use Cases
- Find missing number
- Find duplicate number
- Find all missing numbers
- Find all duplicates

### Complexity
- Time: O(n) — each element swapped at most once
- Space: O(1)

---

## Technique Selection Guide

```
┌─────────────────────────────────────────────────────────┐
│  "Which technique do I use?"                            │
├─────────────────────────────────────────────────────────┤
│                                                         │
│  Maximum subarray sum?      → Kadane's Algorithm        │
│  Sort 0s, 1s, 2s?          → Dutch National Flag       │
│  Range sum queries?         → Prefix Sum                │
│  Find duplicates (1-n)?     → Cyclic Sort / Negation   │
│  Find majority element?     → Moore's Voting            │
│  Merge overlapping ranges?  → Sort + Merge Intervals    │
│  O(1) space constraint?     → In-place tricks           │
│                                                         │
│  Two arrays/sorted?         → Two Pointer (next section)│
│  Subarray with property?    → Sliding Window            │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

---

[← Fundamentals](./01-fundamentals.md) | [Problems →](./03-problems.md)
