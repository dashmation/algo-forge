# Array Problems — Top Interview Questions

> The problems you WILL see in interviews. Solved with full explanations.

[← Techniques](./02-techniques.md) | [Strings →](../02-strings/)

---

## Table of Contents

1. [Two Sum](#1-two-sum)
2. [Best Time to Buy and Sell Stock](#2-best-time-to-buy-and-sell-stock)
3. [Contains Duplicate](#3-contains-duplicate)
4. [Product of Array Except Self](#4-product-of-array-except-self)
5. [Maximum Subarray](#5-maximum-subarray)
6. [Move Zeroes](#6-move-zeroes)
7. [Rotate Array](#7-rotate-array)
8. [Container With Most Water](#8-container-with-most-water)
9. [Trapping Rain Water](#9-trapping-rain-water)
10. [Next Permutation](#10-next-permutation)

---

## 1. Two Sum

**LeetCode 1 — Easy**

### Problem
Given an array of integers and a target, return indices of two numbers that add up to the target.

### Example
```
Input:  nums = [2, 7, 11, 15], target = 9
Output: [0, 1]  (because 2 + 7 = 9)
```

### Brute Force — O(n²)

```java
public int[] twoSum(int[] nums, int target) {
    for (int i = 0; i < nums.length; i++) {
        for (int j = i + 1; j < nums.length; j++) {
            if (nums[i] + nums[j] == target) {
                return new int[]{i, j};
            }
        }
    }
    return new int[]{};
}
```

### Optimized — HashMap O(n)

**Insight:** For each number `x`, we need `target - x`. If we've seen `target - x` before, we have our answer.

```java
public int[] twoSum(int[] nums, int target) {
    Map<Integer, Integer> map = new HashMap<>(); // value → index
    
    for (int i = 0; i < nums.length; i++) {
        int complement = target - nums[i];
        
        if (map.containsKey(complement)) {
            return new int[]{map.get(complement), i};
        }
        
        map.put(nums[i], i); // store for future lookups
    }
    return new int[]{};
}
```

### Dry Run

```
nums = [2, 7, 11, 15], target = 9

i=0: complement = 9-2 = 7, map doesn't have 7, store {2:0}
i=1: complement = 9-7 = 2, map HAS 2 at index 0! Return [0, 1] ✓
```

### Complexity
- Time: O(n)
- Space: O(n) — HashMap

### Interview Follow-ups
- "What if the array is sorted?" → Use two pointers, O(1) space
- "What if there are multiple valid pairs?" → Collect all pairs
- "What if you need three numbers?" → That's 3Sum (use sorting + two pointers)

---

## 2. Best Time to Buy and Sell Stock

**LeetCode 121 — Easy**

### Problem
Given prices where `prices[i]` is the price on day i, find the maximum profit from one buy-sell transaction.

### Example
```
Input:  [7, 1, 5, 3, 6, 4]
Output: 5  (buy at 1, sell at 6)
```

### Visualization
```
Price: 7  1  5  3  6  4
       │     │
       │  ↑  │     ↑
       │  │  │     │
       ↓  │  ↓  ↑  │  ↓
          buy      sell
       
       Track minimum price seen so far.
       At each day: profit = current_price - min_price_so_far
```

### Java Implementation

```java
public int maxProfit(int[] prices) {
    int minPrice = Integer.MAX_VALUE;
    int maxProfit = 0;
    
    for (int price : prices) {
        minPrice = Math.min(minPrice, price);           // cheapest buy so far
        maxProfit = Math.max(maxProfit, price - minPrice); // best sell today
    }
    
    return maxProfit;
}
```

### Dry Run

```
prices = [7, 1, 5, 3, 6, 4]

price=7: minPrice=7,  profit=0,  maxProfit=0
price=1: minPrice=1,  profit=0,  maxProfit=0
price=5: minPrice=1,  profit=4,  maxProfit=4
price=3: minPrice=1,  profit=2,  maxProfit=4
price=6: minPrice=1,  profit=5,  maxProfit=5
price=4: minPrice=1,  profit=3,  maxProfit=5

Return 5
```

### Complexity
- Time: O(n)
- Space: O(1)

---

## 3. Contains Duplicate

**LeetCode 217 — Easy**

### Problem
Return true if any value appears at least twice.

### Approaches

```java
// Approach 1: HashSet — O(n) time, O(n) space
public boolean containsDuplicate(int[] nums) {
    Set<Integer> seen = new HashSet<>();
    for (int num : nums) {
        if (!seen.add(num)) return true; // add returns false if already exists
    }
    return false;
}

// Approach 2: Sort — O(n log n) time, O(1) space
public boolean containsDuplicate(int[] nums) {
    Arrays.sort(nums);
    for (int i = 1; i < nums.length; i++) {
        if (nums[i] == nums[i - 1]) return true;
    }
    return false;
}
```

### Interview Discussion
- HashSet is faster but uses more memory
- Sorting modifies the input (mention this!)
- Ask: "Can I modify the input array?"

---

## 4. Product of Array Except Self

**LeetCode 238 — Medium**

### Problem
Given array `nums`, return array where `result[i]` = product of all elements except `nums[i]`. **Without using division.**

### Example
```
Input:  [1, 2, 3, 4]
Output: [24, 12, 8, 6]
```

### Intuition
For each position, the answer = (product of everything to the LEFT) × (product of everything to the RIGHT)

### Visualization
```
nums:   [1,   2,   3,   4]

Left products (prefix):
        [1,   1,   2,   6]
         ^    1    1×2  1×2×3

Right products (suffix):
        [24,  12,  4,   1]
        2×3×4 3×4  4    ^

Result = left × right:
        [1×24, 1×12, 2×4, 6×1]
        [24,   12,   8,   6] ✓
```

### Java Implementation

```java
public int[] productExceptSelf(int[] nums) {
    int n = nums.length;
    int[] result = new int[n];
    
    // Pass 1: Left products (prefix product)
    result[0] = 1;
    for (int i = 1; i < n; i++) {
        result[i] = result[i - 1] * nums[i - 1];
    }
    
    // Pass 2: Multiply with right products (suffix product)
    int rightProduct = 1;
    for (int i = n - 1; i >= 0; i--) {
        result[i] *= rightProduct;
        rightProduct *= nums[i];
    }
    
    return result;
}
```

### Complexity
- Time: O(n) — two passes
- Space: O(1) — output array doesn't count as extra space

### Common Mistake
Using division: `totalProduct / nums[i]`. This fails when `nums[i] == 0`.

---

## 5. Maximum Subarray

**LeetCode 53 — Medium**

(Covered in detail in [Techniques → Kadane's Algorithm](./02-techniques.md#kadanes-algorithm))

```java
public int maxSubArray(int[] nums) {
    int currentSum = nums[0], maxSum = nums[0];
    for (int i = 1; i < nums.length; i++) {
        currentSum = Math.max(nums[i], currentSum + nums[i]);
        maxSum = Math.max(maxSum, currentSum);
    }
    return maxSum;
}
```

---

## 6. Move Zeroes

**LeetCode 283 — Easy**

### Problem
Move all zeroes to the end, maintaining relative order of non-zero elements. In-place.

### Example
```
Input:  [0, 1, 0, 3, 12]
Output: [1, 3, 12, 0, 0]
```

### Intuition
Use a write pointer (`insertPos`). Walk through the array; when you find a non-zero, write it at `insertPos` and advance. Fill remaining with zeros.

### Visualization
```
[0, 1, 0, 3, 12]
 R
 W

[0, 1, 0, 3, 12]  R=0 (zero, skip)
    R
 W

[1, 1, 0, 3, 12]  R=1 (non-zero, write at W, W++)
    R
    W

[1, 1, 0, 3, 12]  R=0 (zero, skip)
       R
    W

[1, 3, 0, 3, 12]  R=3 (non-zero, write at W, W++)
          R
       W

[1, 3, 12, 3, 12] R=12 (non-zero, write at W, W++)
              R
          W

Fill W to end with 0:
[1, 3, 12, 0, 0] ✓
```

### Java Implementation

```java
// Approach 1: Two-pass (clearer)
public void moveZeroes(int[] nums) {
    int insertPos = 0;
    
    // Move all non-zeroes to front
    for (int num : nums) {
        if (num != 0) {
            nums[insertPos++] = num;
        }
    }
    
    // Fill rest with zeros
    while (insertPos < nums.length) {
        nums[insertPos++] = 0;
    }
}

// Approach 2: Single-pass swap (optimal)
public void moveZeroes(int[] nums) {
    int insertPos = 0;
    for (int i = 0; i < nums.length; i++) {
        if (nums[i] != 0) {
            // Swap only if positions differ (avoid unnecessary writes)
            if (i != insertPos) {
                nums[insertPos] = nums[i];
                nums[i] = 0;
            }
            insertPos++;
        }
    }
}
```

### Complexity
- Time: O(n)
- Space: O(1)

---

## 7. Rotate Array

**LeetCode 189 — Medium**

### Problem
Rotate array to the right by `k` steps.

### Example
```
Input:  [1, 2, 3, 4, 5, 6, 7], k=3
Output: [5, 6, 7, 1, 2, 3, 4]
```

### The Three-Reverse Trick

```
Original:    [1, 2, 3, 4, 5, 6, 7], k=3

Step 1: Reverse entire array
             [7, 6, 5, 4, 3, 2, 1]

Step 2: Reverse first k elements
             [5, 6, 7, 4, 3, 2, 1]

Step 3: Reverse remaining elements
             [5, 6, 7, 1, 2, 3, 4] ✓
```

### Java Implementation

```java
public void rotate(int[] nums, int k) {
    k = k % nums.length;  // handle k > length
    
    reverse(nums, 0, nums.length - 1);  // reverse all
    reverse(nums, 0, k - 1);             // reverse first k
    reverse(nums, k, nums.length - 1);   // reverse rest
}

private void reverse(int[] arr, int start, int end) {
    while (start < end) {
        int temp = arr[start];
        arr[start] = arr[end];
        arr[end] = temp;
        start++;
        end--;
    }
}
```

### Complexity
- Time: O(n)
- Space: O(1)

### Edge Case
`k = 0` or `k = nums.length` → no rotation needed.

---

## 8. Container With Most Water

**LeetCode 11 — Medium**

### Problem
Given heights, find two lines that form a container holding the most water.

### Visualization
```
Height:  1  8  6  2  5  4  8  3  7
Index:   0  1  2  3  4  5  6  7  8

         |                 |
         |  |           |  |
         |  |     |     |  |     |
         |  |     |  |  |  |     |
         |  |     |  |  |  |  |  |
         |  |  |  |  |  |  |  |  |
      |  |  |  |  |  |  |  |  |  |
      __________________________ 
      0  1  2  3  4  5  6  7  8

Best: lines at index 1 (height 8) and index 8 (height 7)
Water = min(8, 7) × (8 - 1) = 7 × 7 = 49
```

### Two Pointer Approach

**Insight:** Start with widest container (left=0, right=end). Move the SHORTER line inward (because moving the taller one can only reduce area).

```java
public int maxArea(int[] height) {
    int left = 0, right = height.length - 1;
    int maxWater = 0;
    
    while (left < right) {
        int width = right - left;
        int h = Math.min(height[left], height[right]);
        maxWater = Math.max(maxWater, width * h);
        
        // Move the shorter line inward
        if (height[left] < height[right]) {
            left++;
        } else {
            right--;
        }
    }
    
    return maxWater;
}
```

### Why Move the Shorter Line?
- Area = min(left, right) × width
- If we move the taller line, width decreases and min can only stay same or decrease → area can never increase
- If we move the shorter line, width decreases but min might increase → area might increase

### Complexity
- Time: O(n)
- Space: O(1)

---

## 9. Trapping Rain Water

**LeetCode 42 — Hard**

### Problem
Given elevation map, compute how much water can be trapped.

### Visualization
```
height = [0, 1, 0, 2, 1, 0, 1, 3, 2, 1, 2, 1]

         3|               █
         2|       █ ░ ░ ░ █ █ ░ █
         1|   █ ░ █ █ ░ █ █ █ █ █ █
         0|_█_█_█_█_█_█_█_█_█_█_█_█_
            0 1 0 2 1 0 1 3 2 1 2 1

░ = trapped water = 6 units
```

### Intuition
At each position, water trapped = `min(maxLeft, maxRight) - height[i]`

### Java Implementation — Two Pointer (Optimal)

```java
public int trap(int[] height) {
    int left = 0, right = height.length - 1;
    int leftMax = 0, rightMax = 0;
    int water = 0;
    
    while (left < right) {
        if (height[left] < height[right]) {
            if (height[left] >= leftMax) {
                leftMax = height[left]; // new left boundary
            } else {
                water += leftMax - height[left]; // water trapped here
            }
            left++;
        } else {
            if (height[right] >= rightMax) {
                rightMax = height[right];
            } else {
                water += rightMax - height[right];
            }
            right--;
        }
    }
    
    return water;
}
```

### Dry Run (abbreviated)
```
height = [0, 1, 0, 2, 1, 0, 1, 3, 2, 1, 2, 1]
left=0, right=11, leftMax=0, rightMax=0

h[0]=0 < h[11]=1: leftMax=0, no water, left++
h[1]=1 > h[11]=1: rightMax=1, no water, right--
h[1]=1 > h[10]=2: rightMax=2, no water, right--  (wrong - they're equal)
...continues...
Total water = 6
```

### Complexity
- Time: O(n)
- Space: O(1)

### Alternative: Pre-computed arrays (O(n) space, easier to understand)

```java
public int trap(int[] height) {
    int n = height.length;
    int[] leftMax = new int[n];
    int[] rightMax = new int[n];
    
    leftMax[0] = height[0];
    for (int i = 1; i < n; i++) leftMax[i] = Math.max(leftMax[i-1], height[i]);
    
    rightMax[n-1] = height[n-1];
    for (int i = n-2; i >= 0; i--) rightMax[i] = Math.max(rightMax[i+1], height[i]);
    
    int water = 0;
    for (int i = 0; i < n; i++) {
        water += Math.min(leftMax[i], rightMax[i]) - height[i];
    }
    return water;
}
```

---

## 10. Next Permutation

**LeetCode 31 — Medium**

### Problem
Find the next lexicographically greater permutation. If last permutation, wrap to first.

### Example
```
[1, 2, 3] → [1, 3, 2]
[3, 2, 1] → [1, 2, 3]  (wrap around)
[1, 1, 5] → [1, 5, 1]
```

### Algorithm

```
Step 1: Find the rightmost pair where arr[i] < arr[i+1] (the "dip")
Step 2: Find the smallest element to the right of i that is larger than arr[i]
Step 3: Swap them
Step 4: Reverse everything to the right of i
```

### Visualization
```
[1, 5, 8, 4, 7, 6, 5, 3, 1]

Step 1: Find dip from right: 4 < 7 (index 3)
        [1, 5, 8, 4↑, 7, 6, 5, 3, 1]

Step 2: Find smallest bigger than 4 from right: 5 (index 6)
        [1, 5, 8, 4, 7, 6, 5↑, 3, 1]

Step 3: Swap 4 and 5
        [1, 5, 8, 5, 7, 6, 4, 3, 1]

Step 4: Reverse everything after index 3
        [1, 5, 8, 5, 1, 3, 4, 6, 7]
```

### Java Implementation

```java
public void nextPermutation(int[] nums) {
    int n = nums.length;
    int i = n - 2;
    
    // Step 1: Find the dip
    while (i >= 0 && nums[i] >= nums[i + 1]) {
        i--;
    }
    
    if (i >= 0) {
        // Step 2: Find smallest element > nums[i] from right
        int j = n - 1;
        while (nums[j] <= nums[i]) {
            j--;
        }
        // Step 3: Swap
        swap(nums, i, j);
    }
    
    // Step 4: Reverse from i+1 to end
    reverse(nums, i + 1, n - 1);
}

private void swap(int[] arr, int i, int j) {
    int temp = arr[i]; arr[i] = arr[j]; arr[j] = temp;
}

private void reverse(int[] arr, int start, int end) {
    while (start < end) {
        swap(arr, start++, end--);
    }
}
```

### Complexity
- Time: O(n)
- Space: O(1)

---

## Problem Patterns Quick Reference

| Problem | Pattern | Key Insight |
|---------|---------|-------------|
| Two Sum | HashMap | Complement lookup |
| Buy/Sell Stock | Track min | Max profit = price - minSoFar |
| Contains Duplicate | HashSet | Set.add() returns false for dupes |
| Product Except Self | Prefix/Suffix | Left product × Right product |
| Maximum Subarray | Kadane's | Extend or start fresh |
| Move Zeroes | Write pointer | Non-zeros go to front |
| Rotate Array | Three reverses | Reverse all, reverse parts |
| Container Water | Two pointers | Move shorter line |
| Trapping Rain Water | Two pointers | min(leftMax, rightMax) - height |
| Next Permutation | Right-to-left scan | Find dip, swap, reverse |

---

## Interview Tips for Array Problems

1. **Always ask:** "Is the array sorted?" — This changes the approach entirely.
2. **Always ask:** "Can I modify the input?" — Determines if in-place is okay.
3. **Consider edge cases:** Empty array, single element, all same elements, all zeros.
4. **Start brute force:** Show you can solve it, THEN optimize.
5. **Common optimizations:**
   - Nested loops → HashMap (O(n² → O(n)))
   - Multiple passes → Single pass with tracking
   - Extra array → Two pointers / in-place

---

[← Techniques](./02-techniques.md) | [Strings →](../02-strings/)
