# 12 — Sliding Window

> The technique that solves "subarray/substring with property X" problems in O(n).

[← Searching](../11-searching/) | [Two Pointer →](../13-two-pointer/)

---

## ELI10

Imagine looking through a window on a train. As the train moves, the view changes — some things enter the window on one side, others leave from the other side. You never go backward.

---

## When to Use Sliding Window

**Signals in the problem:**
- "Contiguous subarray/substring"
- "Maximum/minimum of subarrays of size K"
- "Longest/shortest substring with condition"
- "Subarray with sum ≥ target"

---

## Two Types

### Fixed Window Size

```java
// Maximum sum of subarray of size k
public int maxSumFixed(int[] arr, int k) {
    int windowSum = 0, maxSum = 0;
    
    for (int i = 0; i < arr.length; i++) {
        windowSum += arr[i];            // add right element
        
        if (i >= k) {
            windowSum -= arr[i - k];    // remove left element
        }
        
        if (i >= k - 1) {
            maxSum = Math.max(maxSum, windowSum);
        }
    }
    return maxSum;
}
```

### Variable Window Size (Expand/Shrink)

```java
// Template:
int left = 0;
for (int right = 0; right < n; right++) {
    // EXPAND: add arr[right] to window
    
    while (window is invalid) {
        // SHRINK: remove arr[left] from window
        left++;
    }
    
    // UPDATE answer with current valid window
}
```

---

## Classic Problems

### Minimum Size Subarray Sum (LeetCode 209)

```java
public int minSubArrayLen(int target, int[] nums) {
    int left = 0, sum = 0, minLen = Integer.MAX_VALUE;
    
    for (int right = 0; right < nums.length; right++) {
        sum += nums[right];
        
        while (sum >= target) {
            minLen = Math.min(minLen, right - left + 1);
            sum -= nums[left++];
        }
    }
    
    return minLen == Integer.MAX_VALUE ? 0 : minLen;
}
```

### Longest Substring Without Repeating (LeetCode 3)

```java
public int lengthOfLongestSubstring(String s) {
    Map<Character, Integer> lastSeen = new HashMap<>();
    int left = 0, maxLen = 0;
    
    for (int right = 0; right < s.length(); right++) {
        char c = s.charAt(right);
        if (lastSeen.containsKey(c) && lastSeen.get(c) >= left) {
            left = lastSeen.get(c) + 1;
        }
        lastSeen.put(c, right);
        maxLen = Math.max(maxLen, right - left + 1);
    }
    return maxLen;
}
```

### Longest Repeating Character Replacement (LeetCode 424)

```java
public int characterReplacement(String s, int k) {
    int[] count = new int[26];
    int left = 0, maxFreq = 0, maxLen = 0;
    
    for (int right = 0; right < s.length(); right++) {
        count[s.charAt(right) - 'A']++;
        maxFreq = Math.max(maxFreq, count[s.charAt(right) - 'A']);
        
        // Window invalid: chars to replace > k
        while ((right - left + 1) - maxFreq > k) {
            count[s.charAt(left) - 'A']--;
            left++;
        }
        
        maxLen = Math.max(maxLen, right - left + 1);
    }
    return maxLen;
}
```

### Permutation in String (LeetCode 567)

```java
public boolean checkInclusion(String s1, String s2) {
    if (s1.length() > s2.length()) return false;
    
    int[] count = new int[26];
    for (char c : s1.toCharArray()) count[c - 'a']++;
    
    int left = 0, required = s1.length();
    
    for (int right = 0; right < s2.length(); right++) {
        if (count[s2.charAt(right) - 'a']-- > 0) required--;
        
        if (required == 0) return true;
        
        if (right - left + 1 == s1.length()) {
            if (++count[s2.charAt(left) - 'a'] > 0) required++;
            left++;
        }
    }
    return false;
}
```

---

## Pattern Recognition

```
┌──────────────────────────────────────────────────┐
│        SLIDING WINDOW DECISION GUIDE             │
├──────────────────────────────────────────────────┤
│                                                  │
│  Fixed window (size k):                          │
│  • Max sum of size k                             │
│  • Contains permutation of length k              │
│  • Average of subarrays of size k                │
│                                                  │
│  Variable window (find optimal size):            │
│  • Longest substring with ≤ k distinct chars     │
│  • Smallest subarray with sum ≥ target           │
│  • Longest without repeating                     │
│  • Longest with at most k replacements           │
│                                                  │
│  KEY INSIGHT:                                    │
│  • Expand right to include more                  │
│  • Shrink left when window becomes invalid       │
│  • Never go backward → O(n) guaranteed           │
│                                                  │
└──────────────────────────────────────────────────┘
```

---

[← Searching](../11-searching/) | [Two Pointer →](../13-two-pointer/)
