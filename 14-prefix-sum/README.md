# 14 — Prefix Sum

> Pre-compute running totals to answer range queries in O(1).

[← Two Pointer](../13-two-pointer/) | [Monotonic Stack/Queue →](../15-monotonic-stack-queue/)

---

## Core Idea

```
Array:      [2, 4, 1, 3, 5]
Prefix Sum: [2, 6, 7, 10, 15]

Sum of range [1, 3] = prefix[3] - prefix[0] = 10 - 2 = 8
Verify: 4 + 1 + 3 = 8 ✓
```

**Build: O(n). Query any range: O(1).**

---

## Template

```java
// Build
int[] prefix = new int[n + 1]; // 1-indexed for cleaner code
for (int i = 0; i < n; i++) {
    prefix[i + 1] = prefix[i] + nums[i];
}

// Query sum [left, right] (0-indexed in original)
int rangeSum = prefix[right + 1] - prefix[left];
```

---

## Classic Problems

### Subarray Sum Equals K (LeetCode 560)

```java
public int subarraySum(int[] nums, int k) {
    Map<Integer, Integer> prefixCount = new HashMap<>();
    prefixCount.put(0, 1);
    int sum = 0, count = 0;
    
    for (int num : nums) {
        sum += num;
        count += prefixCount.getOrDefault(sum - k, 0);
        prefixCount.merge(sum, 1, Integer::sum);
    }
    return count;
}
```

### Product of Array Except Self (LeetCode 238)

```java
public int[] productExceptSelf(int[] nums) {
    int n = nums.length;
    int[] result = new int[n];
    
    result[0] = 1;
    for (int i = 1; i < n; i++) result[i] = result[i-1] * nums[i-1];
    
    int rightProduct = 1;
    for (int i = n - 1; i >= 0; i--) {
        result[i] *= rightProduct;
        rightProduct *= nums[i];
    }
    return result;
}
```

### 2D Prefix Sum (Range Sum Query 2D — LeetCode 304)

```java
class NumMatrix {
    int[][] prefix;
    
    public NumMatrix(int[][] matrix) {
        int m = matrix.length, n = matrix[0].length;
        prefix = new int[m + 1][n + 1];
        
        for (int i = 1; i <= m; i++)
            for (int j = 1; j <= n; j++)
                prefix[i][j] = matrix[i-1][j-1] + prefix[i-1][j] 
                               + prefix[i][j-1] - prefix[i-1][j-1];
    }
    
    public int sumRegion(int r1, int c1, int r2, int c2) {
        return prefix[r2+1][c2+1] - prefix[r1][c2+1] 
               - prefix[r2+1][c1] + prefix[r1][c1];
    }
}
```

---

## Pattern Recognition

```
SIGNALS:
• "Sum of subarray/range" → Prefix Sum
• "Count subarrays with sum K" → Prefix Sum + HashMap
• "Product except self" → Prefix/Suffix product
• "2D range queries" → 2D Prefix Sum
```

---

[← Two Pointer](../13-two-pointer/) | [Monotonic Stack/Queue →](../15-monotonic-stack-queue/)
