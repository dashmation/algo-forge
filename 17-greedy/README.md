# 17 — Greedy

> Make the locally optimal choice at each step, hoping it leads to the globally optimal solution.

[← Dynamic Programming](../16-dynamic-programming/) | [Backtracking →](../18-backtracking/)

---

## ELI10

You're at a buffet and can only carry one plate. Greedy strategy: always pick the most delicious item you can see right now. Sometimes this works perfectly (coin change with standard denominations), sometimes it doesn't (0/1 knapsack).

---

## Greedy vs DP

| | Greedy | DP |
|-|--------|-----|
| Choice | Best local choice NOW | Consider ALL options |
| Guarantee | Not always optimal | Always optimal |
| Speed | Usually faster | Usually slower |
| Proof | Need to prove correctness | Correctness by exhaustion |

**Use Greedy when:** The problem has the "greedy choice property" — a locally optimal choice leads to a globally optimal solution.

---

## Classic Problems

### 1. Activity Selection / Meeting Rooms II

```java
// Maximum non-overlapping intervals
public int eraseOverlapIntervals(int[][] intervals) {
    Arrays.sort(intervals, (a, b) -> a[1] - b[1]); // sort by END time
    int count = 0, prevEnd = Integer.MIN_VALUE;
    
    for (int[] interval : intervals) {
        if (interval[0] >= prevEnd) {
            prevEnd = interval[1]; // take this interval
        } else {
            count++; // remove this interval (overlaps)
        }
    }
    return count;
}
```

### 2. Jump Game (LeetCode 55)

```java
public boolean canJump(int[] nums) {
    int maxReach = 0;
    for (int i = 0; i < nums.length; i++) {
        if (i > maxReach) return false;
        maxReach = Math.max(maxReach, i + nums[i]);
    }
    return true;
}
```

### 3. Jump Game II (LeetCode 45) — Minimum Jumps

```java
public int jump(int[] nums) {
    int jumps = 0, currentEnd = 0, farthest = 0;
    for (int i = 0; i < nums.length - 1; i++) {
        farthest = Math.max(farthest, i + nums[i]);
        if (i == currentEnd) {
            jumps++;
            currentEnd = farthest;
        }
    }
    return jumps;
}
```

### 4. Gas Station (LeetCode 134)

```java
public int canCompleteCircuit(int[] gas, int[] cost) {
    int totalGas = 0, currentGas = 0, start = 0;
    for (int i = 0; i < gas.length; i++) {
        totalGas += gas[i] - cost[i];
        currentGas += gas[i] - cost[i];
        if (currentGas < 0) {
            start = i + 1;
            currentGas = 0;
        }
    }
    return totalGas >= 0 ? start : -1;
}
```

### 5. Task Scheduler (LeetCode 621)

```java
public int leastInterval(char[] tasks, int n) {
    int[] freq = new int[26];
    for (char t : tasks) freq[t - 'A']++;
    Arrays.sort(freq);
    
    int maxFreq = freq[25];
    int idleSlots = (maxFreq - 1) * n;
    
    for (int i = 24; i >= 0 && freq[i] > 0; i--) {
        idleSlots -= Math.min(freq[i], maxFreq - 1);
    }
    
    return tasks.length + Math.max(0, idleSlots);
}
```

### 6. Partition Labels (LeetCode 763)

```java
public List<Integer> partitionLabels(String s) {
    int[] lastIndex = new int[26];
    for (int i = 0; i < s.length(); i++) lastIndex[s.charAt(i) - 'a'] = i;
    
    List<Integer> result = new ArrayList<>();
    int start = 0, end = 0;
    
    for (int i = 0; i < s.length(); i++) {
        end = Math.max(end, lastIndex[s.charAt(i) - 'a']);
        if (i == end) {
            result.add(end - start + 1);
            start = end + 1;
        }
    }
    return result;
}
```

---

## Pattern Recognition

```
SIGNALS for Greedy:
• "Minimum number of..." (intervals, jumps, coins with standard denominations)
• "Maximum non-overlapping..."
• "Schedule/assign optimally"
• Sorting + greedy choice often works

PROVE GREEDY WORKS by:
• Showing greedy choice is always part of some optimal solution
• Or showing any non-greedy choice can be improved by greedy choice
```

---

[← Dynamic Programming](../16-dynamic-programming/) | [Backtracking →](../18-backtracking/)
