# 16 — Dynamic Programming

> The most feared interview topic — but it's just "smart recursion with memory." Learn to recognize patterns, not memorize solutions.

[← Monotonic Stack/Queue](../15-monotonic-stack-queue/) | [Greedy →](../17-greedy/)

---

## ELI10

Imagine climbing stairs. At each step, you can go 1 or 2 steps. To know how many ways to reach step 10, you need to know ways to reach step 9 (then +1) and step 8 (then +2). Instead of recalculating from scratch, **remember** previous answers.

DP = **Recursion + Memoization** = Avoid solving the same subproblem twice.

---

## When Is a Problem DP?

Two properties:
1. **Optimal substructure** — Optimal solution contains optimal solutions to subproblems
2. **Overlapping subproblems** — Same subproblems are solved multiple times

**Signals in questions:**
- "Find the minimum/maximum..."
- "Count the number of ways..."
- "Is it possible to..."
- "Longest/shortest subsequence/substring..."

---

## Two Approaches

### Top-Down (Memoization) — Recursive + Cache

```java
int[] memo;
public int solve(int n) {
    if (n <= 1) return n;
    if (memo[n] != -1) return memo[n];
    memo[n] = solve(n-1) + solve(n-2);
    return memo[n];
}
```

### Bottom-Up (Tabulation) — Iterative + Table

```java
public int solve(int n) {
    int[] dp = new int[n + 1];
    dp[0] = 0; dp[1] = 1;
    for (int i = 2; i <= n; i++) {
        dp[i] = dp[i-1] + dp[i-2];
    }
    return dp[n];
}
```

**Interview preference:** Start with top-down (easier to think), then optimize to bottom-up.

---

## DP Categories

| Category | Examples |
|----------|---------|
| 1D DP | Climbing Stairs, House Robber, Coin Change |
| 2D DP | Longest Common Subsequence, Edit Distance, Grid Paths |
| Knapsack | 0/1 Knapsack, Subset Sum, Partition Equal |
| String DP | Palindrome, Edit Distance, Regex |
| Interval DP | Burst Balloons, Matrix Chain Multiplication |
| State Machine | Best Time to Buy/Sell Stock with cooldown |

---

## Essential Problems

### 1. Climbing Stairs (LeetCode 70)

```java
public int climbStairs(int n) {
    if (n <= 2) return n;
    int prev2 = 1, prev1 = 2;
    for (int i = 3; i <= n; i++) {
        int curr = prev1 + prev2;
        prev2 = prev1;
        prev1 = curr;
    }
    return prev1;
}
// dp[i] = dp[i-1] + dp[i-2] — same as fibonacci!
```

### 2. House Robber (LeetCode 198)

```java
// Can't rob adjacent houses. Maximize money.
public int rob(int[] nums) {
    if (nums.length == 1) return nums[0];
    int prev2 = 0, prev1 = 0;
    for (int num : nums) {
        int curr = Math.max(prev1, prev2 + num); // skip or take
        prev2 = prev1;
        prev1 = curr;
    }
    return prev1;
}
// dp[i] = max(dp[i-1], dp[i-2] + nums[i])
```

### 3. Coin Change (LeetCode 322)

```java
// Minimum coins to make amount
public int coinChange(int[] coins, int amount) {
    int[] dp = new int[amount + 1];
    Arrays.fill(dp, amount + 1); // impossible value
    dp[0] = 0;
    
    for (int i = 1; i <= amount; i++) {
        for (int coin : coins) {
            if (coin <= i) {
                dp[i] = Math.min(dp[i], dp[i - coin] + 1);
            }
        }
    }
    return dp[amount] > amount ? -1 : dp[amount];
}
// dp[i] = min(dp[i - coin] + 1) for each coin
```

### 4. Longest Common Subsequence (LeetCode 1143)

```java
public int longestCommonSubsequence(String text1, String text2) {
    int m = text1.length(), n = text2.length();
    int[][] dp = new int[m + 1][n + 1];
    
    for (int i = 1; i <= m; i++) {
        for (int j = 1; j <= n; j++) {
            if (text1.charAt(i-1) == text2.charAt(j-1)) {
                dp[i][j] = dp[i-1][j-1] + 1;
            } else {
                dp[i][j] = Math.max(dp[i-1][j], dp[i][j-1]);
            }
        }
    }
    return dp[m][n];
}
```

### 5. 0/1 Knapsack

```java
// Items have weight and value. Maximize value within capacity W.
public int knapsack(int[] weights, int[] values, int W) {
    int n = weights.length;
    int[][] dp = new int[n + 1][W + 1];
    
    for (int i = 1; i <= n; i++) {
        for (int w = 0; w <= W; w++) {
            dp[i][w] = dp[i-1][w]; // don't take item i
            if (weights[i-1] <= w) {
                dp[i][w] = Math.max(dp[i][w], 
                    dp[i-1][w - weights[i-1]] + values[i-1]); // take item i
            }
        }
    }
    return dp[n][W];
}
```

### 6. Longest Increasing Subsequence (LeetCode 300)

```java
// O(n²) DP
public int lengthOfLIS(int[] nums) {
    int[] dp = new int[nums.length];
    Arrays.fill(dp, 1);
    int maxLen = 1;
    
    for (int i = 1; i < nums.length; i++) {
        for (int j = 0; j < i; j++) {
            if (nums[j] < nums[i]) {
                dp[i] = Math.max(dp[i], dp[j] + 1);
            }
        }
        maxLen = Math.max(maxLen, dp[i]);
    }
    return maxLen;
}

// O(n log n) with patience sorting
public int lengthOfLIS(int[] nums) {
    List<Integer> tails = new ArrayList<>();
    for (int num : nums) {
        int pos = Collections.binarySearch(tails, num);
        if (pos < 0) pos = -(pos + 1);
        if (pos == tails.size()) tails.add(num);
        else tails.set(pos, num);
    }
    return tails.size();
}
```

### 7. Edit Distance (LeetCode 72)

```java
public int minDistance(String word1, String word2) {
    int m = word1.length(), n = word2.length();
    int[][] dp = new int[m + 1][n + 1];
    
    for (int i = 0; i <= m; i++) dp[i][0] = i;
    for (int j = 0; j <= n; j++) dp[0][j] = j;
    
    for (int i = 1; i <= m; i++) {
        for (int j = 1; j <= n; j++) {
            if (word1.charAt(i-1) == word2.charAt(j-1)) {
                dp[i][j] = dp[i-1][j-1];
            } else {
                dp[i][j] = 1 + Math.min(dp[i-1][j-1],    // replace
                               Math.min(dp[i-1][j],        // delete
                                        dp[i][j-1]));      // insert
            }
        }
    }
    return dp[m][n];
}
```

### 8. Unique Paths (LeetCode 62)

```java
public int uniquePaths(int m, int n) {
    int[][] dp = new int[m][n];
    for (int i = 0; i < m; i++) dp[i][0] = 1;
    for (int j = 0; j < n; j++) dp[0][j] = 1;
    
    for (int i = 1; i < m; i++)
        for (int j = 1; j < n; j++)
            dp[i][j] = dp[i-1][j] + dp[i][j-1];
    
    return dp[m-1][n-1];
}
```

---

## DP Problem-Solving Framework

```
┌──────────────────────────────────────────────────┐
│         DP PROBLEM-SOLVING STEPS                 │
├──────────────────────────────────────────────────┤
│                                                  │
│  1. IDENTIFY: Is it DP?                          │
│     → Optimal/count + overlapping subproblems    │
│                                                  │
│  2. DEFINE STATE:                                │
│     → What does dp[i] represent?                 │
│     → dp[i] = "answer for first i elements"     │
│                                                  │
│  3. FIND RECURRENCE:                             │
│     → How does dp[i] relate to smaller states?   │
│     → dp[i] = f(dp[i-1], dp[i-2], ...)         │
│                                                  │
│  4. BASE CASE:                                   │
│     → dp[0] = ?, dp[1] = ?                      │
│                                                  │
│  5. ITERATION ORDER:                             │
│     → Fill table so dependencies are ready       │
│                                                  │
│  6. ANSWER:                                      │
│     → Usually dp[n] or max(dp[...])              │
│                                                  │
│  7. OPTIMIZE SPACE (optional):                   │
│     → If dp[i] only depends on dp[i-1],         │
│       use two variables instead of array         │
│                                                  │
└──────────────────────────────────────────────────┘
```

---

## Common DP Patterns Cheat Sheet

| Pattern | Recurrence | Examples |
|---------|-----------|----------|
| Linear | dp[i] = f(dp[i-1], dp[i-2]) | Climbing Stairs, House Robber |
| Knapsack | dp[i][w] = max(skip, take) | Subset Sum, Coin Change |
| LCS/Strings | dp[i][j] based on match/no-match | LCS, Edit Distance |
| LIS | dp[i] = max(dp[j]+1) for j<i | Longest Increasing Subsequence |
| Grid | dp[i][j] = f(dp[i-1][j], dp[i][j-1]) | Unique Paths, Min Path Sum |
| Interval | dp[i][j] = f(dp[i][k], dp[k][j]) | Burst Balloons |
| Bitmask | dp[mask] for subset states | Traveling Salesman |

---

[← Monotonic Stack/Queue](../15-monotonic-stack-queue/) | [Greedy →](../17-greedy/)
