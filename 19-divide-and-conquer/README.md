# 19 — Divide and Conquer

> Split the problem into smaller subproblems, solve each independently, combine results.

[← Backtracking](../18-backtracking/) | [Interview Patterns →](../20-interview-patterns/)

---

## Core Idea

```
1. DIVIDE: Break problem into smaller subproblems
2. CONQUER: Solve each subproblem recursively
3. COMBINE: Merge solutions into final answer
```

---

## Classic Examples

### Merge Sort (The Textbook D&C)

```java
public void mergeSort(int[] arr, int l, int r) {
    if (l >= r) return;
    int mid = l + (r - l) / 2;
    mergeSort(arr, l, mid);       // divide left
    mergeSort(arr, mid + 1, r);   // divide right
    merge(arr, l, mid, r);        // combine
}
```

### Quick Select — Kth Largest in O(n) Average

```java
public int findKthLargest(int[] nums, int k) {
    int target = nums.length - k; // kth largest = (n-k)th smallest
    return quickSelect(nums, 0, nums.length - 1, target);
}

private int quickSelect(int[] nums, int left, int right, int target) {
    int pivotIdx = partition(nums, left, right);
    
    if (pivotIdx == target) return nums[pivotIdx];
    else if (pivotIdx < target) return quickSelect(nums, pivotIdx + 1, right, target);
    else return quickSelect(nums, left, pivotIdx - 1, target);
}

private int partition(int[] nums, int left, int right) {
    int pivot = nums[right], i = left;
    for (int j = left; j < right; j++) {
        if (nums[j] <= pivot) swap(nums, i++, j);
    }
    swap(nums, i, right);
    return i;
}
```

### Count Inversions (Modified Merge Sort)

```java
public int countInversions(int[] arr, int l, int r) {
    if (l >= r) return 0;
    int mid = l + (r - l) / 2;
    int count = countInversions(arr, l, mid) + countInversions(arr, mid + 1, r);
    count += mergeCount(arr, l, mid, r);
    return count;
}

private int mergeCount(int[] arr, int l, int mid, int r) {
    int[] temp = new int[r - l + 1];
    int i = l, j = mid + 1, k = 0, inversions = 0;
    
    while (i <= mid && j <= r) {
        if (arr[i] <= arr[j]) temp[k++] = arr[i++];
        else {
            inversions += (mid - i + 1); // all remaining in left are inversions
            temp[k++] = arr[j++];
        }
    }
    while (i <= mid) temp[k++] = arr[i++];
    while (j <= r) temp[k++] = arr[j++];
    System.arraycopy(temp, 0, arr, l, temp.length);
    return inversions;
}
```

### Maximum Subarray (D&C approach)

```java
public int maxSubArray(int[] nums, int l, int r) {
    if (l == r) return nums[l];
    int mid = l + (r - l) / 2;
    int leftMax = maxSubArray(nums, l, mid);
    int rightMax = maxSubArray(nums, mid + 1, r);
    int crossMax = maxCrossing(nums, l, mid, r);
    return Math.max(crossMax, Math.max(leftMax, rightMax));
}
```

---

## When to Use

```
SIGNALS:
• Problem can be split into independent subproblems
• Merge sort / Quick sort style problems
• "Count pairs/inversions"
• Binary search on answer

D&C vs DP:
• D&C: subproblems are INDEPENDENT (no overlap)
• DP: subproblems OVERLAP (reuse answers)
```

---

[← Backtracking](../18-backtracking/) | [Interview Patterns →](../20-interview-patterns/)
