# 18 — Backtracking

> Systematic trial-and-error: try a choice, explore, undo if it fails, try next.

[← Greedy](../17-greedy/) | [Divide & Conquer →](../19-divide-and-conquer/)

---

## ELI10

Imagine solving a maze. At each fork, you pick a path. If you hit a dead end, you **backtrack** to the last fork and try another path. You keep doing this until you find the exit (or prove no exit exists).

---

## Template

```java
public void backtrack(List<List<Integer>> result, List<Integer> current, 
                      int[] nums, int start) {
    // Base case: add current state to results (if valid)
    result.add(new ArrayList<>(current));
    
    for (int i = start; i < nums.length; i++) {
        // CHOOSE
        current.add(nums[i]);
        
        // EXPLORE
        backtrack(result, current, nums, i + 1); // i+1 for subsets, i for reuse
        
        // UN-CHOOSE (backtrack)
        current.remove(current.size() - 1);
    }
}
```

---

## Classic Problems

### 1. Subsets (LeetCode 78)

```java
public List<List<Integer>> subsets(int[] nums) {
    List<List<Integer>> result = new ArrayList<>();
    backtrack(result, new ArrayList<>(), nums, 0);
    return result;
}

private void backtrack(List<List<Integer>> result, List<Integer> curr, int[] nums, int start) {
    result.add(new ArrayList<>(curr));
    for (int i = start; i < nums.length; i++) {
        curr.add(nums[i]);
        backtrack(result, curr, nums, i + 1);
        curr.remove(curr.size() - 1);
    }
}
```

### 2. Permutations (LeetCode 46)

```java
public List<List<Integer>> permute(int[] nums) {
    List<List<Integer>> result = new ArrayList<>();
    backtrack(result, new ArrayList<>(), nums, new boolean[nums.length]);
    return result;
}

private void backtrack(List<List<Integer>> result, List<Integer> curr, 
                       int[] nums, boolean[] used) {
    if (curr.size() == nums.length) {
        result.add(new ArrayList<>(curr));
        return;
    }
    for (int i = 0; i < nums.length; i++) {
        if (used[i]) continue;
        used[i] = true;
        curr.add(nums[i]);
        backtrack(result, curr, nums, used);
        curr.remove(curr.size() - 1);
        used[i] = false;
    }
}
```

### 3. Combination Sum (LeetCode 39)

```java
public List<List<Integer>> combinationSum(int[] candidates, int target) {
    List<List<Integer>> result = new ArrayList<>();
    backtrack(result, new ArrayList<>(), candidates, target, 0);
    return result;
}

private void backtrack(List<List<Integer>> result, List<Integer> curr, 
                       int[] candidates, int remaining, int start) {
    if (remaining == 0) { result.add(new ArrayList<>(curr)); return; }
    if (remaining < 0) return;
    
    for (int i = start; i < candidates.length; i++) {
        curr.add(candidates[i]);
        backtrack(result, curr, candidates, remaining - candidates[i], i); // i not i+1: reuse allowed
        curr.remove(curr.size() - 1);
    }
}
```

### 4. N-Queens (LeetCode 51)

```java
public List<List<String>> solveNQueens(int n) {
    List<List<String>> result = new ArrayList<>();
    char[][] board = new char[n][n];
    for (char[] row : board) Arrays.fill(row, '.');
    solve(result, board, 0);
    return result;
}

private void solve(List<List<String>> result, char[][] board, int row) {
    if (row == board.length) {
        result.add(construct(board));
        return;
    }
    for (int col = 0; col < board.length; col++) {
        if (isValid(board, row, col)) {
            board[row][col] = 'Q';
            solve(result, board, row + 1);
            board[row][col] = '.';
        }
    }
}

private boolean isValid(char[][] board, int row, int col) {
    for (int i = 0; i < row; i++) {
        if (board[i][col] == 'Q') return false;
        if (col-(row-i) >= 0 && board[i][col-(row-i)] == 'Q') return false;
        if (col+(row-i) < board.length && board[i][col+(row-i)] == 'Q') return false;
    }
    return true;
}
```

### 5. Word Search (LeetCode 79)

```java
public boolean exist(char[][] board, String word) {
    for (int i = 0; i < board.length; i++)
        for (int j = 0; j < board[0].length; j++)
            if (dfs(board, word, i, j, 0)) return true;
    return false;
}

private boolean dfs(char[][] board, String word, int r, int c, int idx) {
    if (idx == word.length()) return true;
    if (r < 0 || r >= board.length || c < 0 || c >= board[0].length) return false;
    if (board[r][c] != word.charAt(idx)) return false;
    
    char temp = board[r][c];
    board[r][c] = '#'; // mark visited
    
    boolean found = dfs(board, word, r+1, c, idx+1) || dfs(board, word, r-1, c, idx+1)
                 || dfs(board, word, r, c+1, idx+1) || dfs(board, word, r, c-1, idx+1);
    
    board[r][c] = temp; // restore (backtrack)
    return found;
}
```

---

## Pattern Recognition

```
SIGNALS:
• "Generate all..." (subsets, permutations, combinations)
• "Find all valid..." (N-Queens, Sudoku)
• "Path exists?" (Word search, maze)
• Constraint satisfaction problems

KEY INSIGHT:
• Backtracking = DFS + pruning
• Always UN-DO your choice after exploring
• Prune early to avoid unnecessary work
```

---

[← Greedy](../17-greedy/) | [Divide & Conquer →](../19-divide-and-conquer/)
