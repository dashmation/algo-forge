# 13 — Two Pointer

> Two pointers moving through data — the simplest technique that eliminates nested loops.

[← Sliding Window](../12-sliding-window/) | [Prefix Sum →](../14-prefix-sum/)

---

## Types of Two Pointer

### 1. Opposite Direction (Converging)

Start from both ends, move toward each other.

```
[1, 2, 3, 4, 5, 6, 7]
 L                   R    → L moves right, R moves left
```

**Use for:** Sorted array pair sum, container with most water, palindrome check.

### 2. Same Direction (Fast/Slow)

Both start from beginning, move at different speeds.

```
[1, 2, 0, 3, 0, 4]
 S
 F                        → F scans, S marks write position
```

**Use for:** Remove duplicates, move zeros, linked list cycle.

---

## Classic Problems

### Two Sum II — Sorted Array (LeetCode 167)

```java
public int[] twoSum(int[] numbers, int target) {
    int left = 0, right = numbers.length - 1;
    
    while (left < right) {
        int sum = numbers[left] + numbers[right];
        if (sum == target) return new int[]{left + 1, right + 1};
        else if (sum < target) left++;
        else right--;
    }
    return new int[]{};
}
```

### 3Sum (LeetCode 15)

```java
public List<List<Integer>> threeSum(int[] nums) {
    Arrays.sort(nums);
    List<List<Integer>> result = new ArrayList<>();
    
    for (int i = 0; i < nums.length - 2; i++) {
        if (i > 0 && nums[i] == nums[i-1]) continue; // skip duplicates
        
        int left = i + 1, right = nums.length - 1;
        while (left < right) {
            int sum = nums[i] + nums[left] + nums[right];
            if (sum == 0) {
                result.add(Arrays.asList(nums[i], nums[left], nums[right]));
                while (left < right && nums[left] == nums[left+1]) left++;
                while (left < right && nums[right] == nums[right-1]) right--;
                left++; right--;
            } else if (sum < 0) left++;
            else right--;
        }
    }
    return result;
}
```

### Remove Duplicates from Sorted Array (LeetCode 26)

```java
public int removeDuplicates(int[] nums) {
    if (nums.length == 0) return 0;
    int slow = 0; // write pointer
    
    for (int fast = 1; fast < nums.length; fast++) {
        if (nums[fast] != nums[slow]) {
            slow++;
            nums[slow] = nums[fast];
        }
    }
    return slow + 1;
}
```

### Trapping Rain Water (LeetCode 42)

```java
public int trap(int[] height) {
    int left = 0, right = height.length - 1;
    int leftMax = 0, rightMax = 0, water = 0;
    
    while (left < right) {
        if (height[left] < height[right]) {
            leftMax = Math.max(leftMax, height[left]);
            water += leftMax - height[left];
            left++;
        } else {
            rightMax = Math.max(rightMax, height[right]);
            water += rightMax - height[right];
            right--;
        }
    }
    return water;
}
```

---

## Pattern Recognition

```
┌──────────────────────────────────────────────────┐
│        TWO POINTER DECISION GUIDE                │
├──────────────────────────────────────────────────┤
│                                                  │
│  OPPOSITE DIRECTION:                             │
│  • "Pair with sum X in sorted array"             │
│  • "Palindrome check"                            │
│  • "Container with most water"                   │
│  • "3Sum / 4Sum" (sort first)                    │
│                                                  │
│  SAME DIRECTION:                                 │
│  • "Remove duplicates in-place"                  │
│  • "Move zeros"                                  │
│  • "Partition array"                             │
│  • Linked list: cycle, middle, kth from end      │
│                                                  │
│  KEY: sorted array + pair/triplet → two pointer  │
│                                                  │
└──────────────────────────────────────────────────┘
```

---

[← Sliding Window](../12-sliding-window/) | [Prefix Sum →](../14-prefix-sum/)
