# Big O Notation

> How to measure if your code is fast or slow — without running it.

[← Basics](./README.md) | [Recursion →](./02-recursion.md)

---

## Table of Contents

1. [ELI10: What Is Big O?](#eli10-what-is-big-o)
2. [Real-Life Analogy](#real-life-analogy)
3. [Why Big O Exists](#why-big-o-exists)
4. [Where It's Used in Real Software](#where-its-used-in-real-software)
5. [The Big O Family](#the-big-o-family)
6. [How to Calculate Big O](#how-to-calculate-big-o)
7. [Common Interview Patterns](#common-interview-patterns)
8. [Space Complexity](#space-complexity)
9. [Practice Problems](#practice-problems)
10. [Common Mistakes](#common-mistakes)
11. [Interview Tips](#interview-tips)
12. [Summary](#summary)

---

## ELI10: What Is Big O?

Imagine you have a bookshelf with books. Someone asks you: "How long does it take to find a specific book?"

- If your books are **randomly placed**: You might need to check every single book. That's **slow**.
- If your books are **sorted alphabetically**: You can open the middle, decide left or right, repeat. That's **fast**.

Big O is a way to describe **how much work your code does as the input gets bigger**.

It answers: "If I give you 10 items, it's fast. But what happens when I give you 10 million items?"

---

## Real-Life Analogy

Think of a restaurant:

| Scenario | Big O | Explanation |
|----------|-------|-------------|
| Checking if the lights are on | O(1) | Just look up. Doesn't matter how many tables. |
| Calling each table to take orders | O(n) | More tables = more time, linearly. |
| Every person shakes hands with every other person | O(n²) | 10 people = 100 handshakes. 100 people = 10,000. |
| Splitting diners into groups, then sub-groups | O(log n) | Each split cuts the work in half. |

---

## Why Big O Exists

In interviews, you can't run your code on a benchmark. You need a **language** to communicate performance:

- "My solution runs in O(n log n)" — Interviewer thinks: "Good, that's optimal for sorting."
- "My solution runs in O(n²)" — Interviewer thinks: "Can you do better?"

Big O strips away constants and lower-order terms to focus on **growth rate**.

```
5n + 3       → O(n)       (drop constants and small terms)
2n² + 100n   → O(n²)      (n² dominates as n grows)
3             → O(1)       (constant, doesn't grow)
```

---

## Where It's Used in Real Software

| Use Case | Why Big O Matters |
|----------|-------------------|
| Database queries | O(n) scan vs O(log n) index lookup |
| Search autocomplete | Must respond in < 100ms — need O(1) or O(log n) |
| Social media feeds | Sorting millions of posts — need O(n log n) |
| Real-time gaming | Physics calculations per frame — need O(1) or O(n) |
| Route planning (GPS) | Graph algorithms — O(V + E) vs O(V²) |

---

## The Big O Family

From fastest to slowest:

```
Speed:  FAST ←――――――――――――――――――――――――――――→ SLOW

        O(1)   O(log n)   O(n)   O(n log n)   O(n²)   O(2ⁿ)   O(n!)
        ↓        ↓         ↓        ↓           ↓        ↓       ↓
     Constant Logarithmic Linear Linearithmic Quadratic Expon. Factorial
```

### Visual Growth Comparison

```
n = 10:
O(1)       →  1
O(log n)   →  3
O(n)       →  10
O(n log n) →  33
O(n²)      →  100
O(2ⁿ)      →  1,024
O(n!)      →  3,628,800

n = 1,000:
O(1)       →  1
O(log n)   →  10
O(n)       →  1,000
O(n log n) →  10,000
O(n²)      →  1,000,000
O(2ⁿ)      →  🔥 (universe dies first)
O(n!)      →  🔥🔥🔥
```

---

### O(1) — Constant Time

**What it means:** No matter how big the input, it takes the same amount of time.

```java
// O(1) — Array access by index
public int getFirst(int[] arr) {
    return arr[0]; // Always one operation
}

// O(1) — HashMap lookup
public boolean contains(HashMap<String, Integer> map, String key) {
    return map.containsKey(key); // Average O(1)
}
```

**Examples:** Array index access, HashMap get/put, Stack push/pop

---

### O(log n) — Logarithmic Time

**What it means:** Each step cuts the problem in half. 

**Analogy:** Guessing a number 1–1000. Each guess eliminates half. You need at most 10 guesses (log₂ 1000 ≈ 10).

```java
// O(log n) — Binary Search
public int binarySearch(int[] arr, int target) {
    int left = 0, right = arr.length - 1;
    
    while (left <= right) {
        int mid = left + (right - left) / 2; // avoid overflow
        
        if (arr[mid] == target) return mid;
        else if (arr[mid] < target) left = mid + 1;
        else right = mid - 1;
    }
    return -1;
}
```

**Examples:** Binary search, balanced BST operations, divide and conquer

---

### O(n) — Linear Time

**What it means:** You visit every element once.

```java
// O(n) — Find maximum
public int findMax(int[] arr) {
    int max = arr[0];
    for (int num : arr) {    // visits each element once
        max = Math.max(max, num);
    }
    return max;
}
```

**Examples:** Linear search, traversing a list, counting elements

---

### O(n log n) — Linearithmic Time

**What it means:** You do something logarithmic for each element (or vice versa).

```java
// O(n log n) — Sorting
public void sortArray(int[] arr) {
    Arrays.sort(arr); // Java uses TimSort — O(n log n)
}
```

**Why it matters:** This is the **best possible** time for comparison-based sorting. If your solution needs sorted data, you accept O(n log n).

**Examples:** Merge sort, quick sort (average), heap sort

---

### O(n²) — Quadratic Time

**What it means:** For every element, you look at every other element. Nested loops.

```java
// O(n²) — Check all pairs
public boolean hasDuplicateNaive(int[] arr) {
    for (int i = 0; i < arr.length; i++) {        // O(n)
        for (int j = i + 1; j < arr.length; j++) { // O(n)
            if (arr[i] == arr[j]) return true;
        }
    }
    return false;
}
```

**Interview flag:** If you write O(n²) and n can be 10⁵+, the interviewer expects you to optimize.

**Examples:** Bubble sort, brute force pair problems, nested loops

---

### O(2ⁿ) — Exponential Time

**What it means:** The work doubles with each additional element.

```java
// O(2ⁿ) — Naive Fibonacci
public int fib(int n) {
    if (n <= 1) return n;
    return fib(n - 1) + fib(n - 2); // Two recursive calls each time
}
```

**When you see this:** Usually means you need DP (Dynamic Programming) to optimize.

---

## How to Calculate Big O

### Rule 1: Drop Constants

```java
// This is O(n), not O(2n)
for (int i = 0; i < n; i++) { }  // n operations
for (int i = 0; i < n; i++) { }  // n operations
// Total: 2n → O(n)
```

### Rule 2: Drop Lower-Order Terms

```java
// This is O(n²), not O(n² + n)
for (int i = 0; i < n; i++) {         // O(n²)
    for (int j = 0; j < n; j++) { }
}
for (int i = 0; i < n; i++) { }       // O(n)
// Total: n² + n → O(n²)
```

### Rule 3: Different Inputs = Different Variables

```java
// This is O(a * b), NOT O(n²)
public void process(int[] arrA, int[] arrB) {
    for (int a : arrA) {        // O(a)
        for (int b : arrB) {    // O(b)
            // ...
        }
    }
}
```

### Rule 4: Sequential = Add, Nested = Multiply

```java
// Sequential: O(a + b)
for (int x : arrA) { }   // O(a)
for (int y : arrB) { }   // O(b)

// Nested: O(a * b)
for (int x : arrA) {     // O(a)
    for (int y : arrB) { // O(b)
    }
}
```

### Rule 5: Log Appears When You Halve

Anytime the loop variable **doubles** or **halves**, it's logarithmic:

```java
// O(log n) — i doubles each time
for (int i = 1; i < n; i *= 2) { }

// O(log n) — i halves each time
for (int i = n; i > 0; i /= 2) { }
```

---

## Common Interview Patterns

### Quick Reference Table

| Code Pattern | Big O | Example |
|-------------|-------|---------|
| Single loop | O(n) | Find max, sum |
| Nested loop (same array) | O(n²) | Brute force pairs |
| Loop with halving | O(log n) | Binary search |
| Sort then scan | O(n log n) | Sort + linear pass |
| HashMap lookup in loop | O(n) | Two sum with HashMap |
| Recursion with 2 calls | O(2ⁿ) | Naive fibonacci |
| Recursion with halving | O(log n) | Binary search recursive |
| Recursion on all permutations | O(n!) | Generate permutations |

### Amortized Complexity

Some operations are **usually** O(1) but **occasionally** expensive:

| Structure | Operation | Amortized | Worst Case |
|-----------|-----------|-----------|------------|
| ArrayList | add() | O(1) | O(n) — when resizing |
| HashMap | put() | O(1) | O(n) — when rehashing |
| StringBuilder | append() | O(1) | O(n) — when resizing |

**Interview tip:** Say "amortized O(1)" when discussing ArrayList/HashMap operations.

---

## Space Complexity

Space complexity measures **extra memory** your algorithm uses (not counting input).

```java
// O(1) space — only using a few variables
public int sum(int[] arr) {
    int total = 0;  // one variable regardless of input size
    for (int num : arr) {
        total += num;
    }
    return total;
}

// O(n) space — creating a new structure proportional to input
public int[] copyArray(int[] arr) {
    int[] copy = new int[arr.length]; // new array of size n
    for (int i = 0; i < arr.length; i++) {
        copy[i] = arr[i];
    }
    return copy;
}

// O(n) space — recursion uses stack space
public int factorial(int n) {
    if (n <= 1) return 1;
    return n * factorial(n - 1); // n stack frames
}
```

### Space Complexity Cheat Sheet

| Technique | Space |
|-----------|-------|
| Variables / pointers | O(1) |
| HashMap with n entries | O(n) |
| Recursion depth d | O(d) |
| 2D matrix n×m | O(n×m) |
| Sorting (in-place) | O(1) or O(log n) |
| Sorting (merge sort) | O(n) |

---

## Practice Problems

### Determine the Big O:

**Problem 1:**
```java
public void mystery1(int n) {
    for (int i = 0; i < n; i++) {
        for (int j = 0; j < n; j++) {
            System.out.println(i + j);
        }
    }
}
```
<details>
<summary>Answer</summary>
O(n²) — nested loops, each going to n.
</details>

---

**Problem 2:**
```java
public void mystery2(int n) {
    for (int i = 0; i < n; i++) {
        for (int j = i; j < n; j++) {  // j starts at i!
            System.out.println(i + j);
        }
    }
}
```
<details>
<summary>Answer</summary>
O(n²) — Even though inner loop does n-1, n-2, ... 1 iterations, 
the sum is n(n-1)/2 = n²/2 → still O(n²).
</details>

---

**Problem 3:**
```java
public void mystery3(int n) {
    for (int i = 1; i < n; i *= 2) {
        System.out.println(i);
    }
}
```
<details>
<summary>Answer</summary>
O(log n) — i doubles each iteration. Prints: 1, 2, 4, 8, 16...
Takes log₂(n) iterations to reach n.
</details>

---

**Problem 4:**
```java
public void mystery4(int n) {
    for (int i = 0; i < n; i++) {       // O(n)
        for (int j = 1; j < n; j *= 2) { // O(log n)
            System.out.println(i + j);
        }
    }
}
```
<details>
<summary>Answer</summary>
O(n log n) — outer loop O(n), inner loop O(log n). Nested = multiply.
</details>

---

**Problem 5:**
```java
public int mystery5(int[] arr) {
    HashMap<Integer, Integer> map = new HashMap<>();
    for (int num : arr) {
        map.put(num, map.getOrDefault(num, 0) + 1);
    }
    int max = 0;
    for (int val : map.values()) {
        max = Math.max(max, val);
    }
    return max;
}
```
<details>
<summary>Answer</summary>
Time: O(n) — two sequential loops, each O(n). O(n + n) = O(n).
Space: O(n) — HashMap can have up to n entries.
</details>

---

## Common Mistakes

| Mistake | Reality |
|---------|---------|
| "O(2n) is different from O(n)" | No. Drop constants. Both are O(n). |
| "O(n + m) simplifies to O(n)" | Only if m ≤ n. Keep both if they're independent. |
| "HashMap is always O(1)" | Average O(1), worst case O(n) due to collisions. |
| "Recursion is always O(2ⁿ)" | Depends on number of recursive calls and depth. |
| "O(log n) means binary search only" | Any halving/doubling pattern is O(log n). |
| "Space complexity ignores input" | Correct! Only count EXTRA space. |

---

## Interview Tips

1. **Always state complexity after coding.** Don't wait to be asked.
2. **Say both time AND space.** "This runs in O(n) time and O(1) space."
3. **If you write O(n²), immediately ask:** "Can I do better?" — Show the interviewer you're thinking about optimization.
4. **Know the lower bounds:**
   - Comparison sorting: O(n log n) minimum
   - Searching unsorted: O(n) minimum
   - Searching sorted: O(log n) minimum
5. **When in doubt, count the operations:**
   - How many times does the outer loop run?
   - For each outer iteration, how many times does the inner loop run?
   - Multiply them.

---

## Summary

```
┌────────────────────────────────────────────────────┐
│              BIG O CHEAT SHEET                      │
├────────────────────────────────────────────────────┤
│  O(1)       → HashMap lookup, array index          │
│  O(log n)   → Binary search, halving patterns      │
│  O(n)       → Single pass, linear scan             │
│  O(n log n) → Sorting, divide & conquer            │
│  O(n²)      → Nested loops (brute force)           │
│  O(2ⁿ)      → Recursion without memoization        │
│  O(n!)      → Permutations                         │
├────────────────────────────────────────────────────┤
│  RULES:                                            │
│  • Drop constants: O(3n) → O(n)                    │
│  • Drop lower terms: O(n² + n) → O(n²)            │
│  • Different inputs: keep separate O(a + b)        │
│  • Sequential: add. Nested: multiply.              │
│  • Halving = log. Doubling = log.                  │
└────────────────────────────────────────────────────┘
```

---

[← Basics](./README.md) | [Recursion →](./02-recursion.md)
