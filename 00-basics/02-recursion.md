# Recursion

> A function that calls itself to solve a smaller version of the same problem.

[← Big O](./01-big-o.md) | [Bit Manipulation →](./03-bit-manipulation.md)

---

## Table of Contents

1. [ELI10: What Is Recursion?](#eli10-what-is-recursion)
2. [Real-Life Analogy](#real-life-analogy)
3. [Why Recursion Exists](#why-recursion-exists)
4. [Where It's Used in Real Software](#where-its-used-in-real-software)
5. [The Three Laws of Recursion](#the-three-laws-of-recursion)
6. [How Recursion Works (The Call Stack)](#how-recursion-works-the-call-stack)
7. [Building Recursive Solutions](#building-recursive-solutions)
8. [Classic Problems](#classic-problems)
9. [Recursion vs Iteration](#recursion-vs-iteration)
10. [Tail Recursion](#tail-recursion)
11. [Common Mistakes](#common-mistakes)
12. [Interview Tips](#interview-tips)
13. [Practice Problems](#practice-problems)
14. [Summary](#summary)

---

## ELI10: What Is Recursion?

Imagine you're standing in a queue and want to know your position. You can't see the front.

So you ask the person in front: "What's your position?" They don't know either, so they ask the person in front of them. This continues until someone at the front says "I'm number 1!"

Then the answers come back: "I'm 1", "I'm 2", "I'm 3"... until it reaches you.

That's recursion:
1. **Ask a simpler version of the same question**
2. **Until you reach a trivial answer** (base case)
3. **Combine answers going back up**

---

## Real-Life Analogy

**Russian Nesting Dolls (Matryoshka):**

```
Open big doll → find medium doll inside
Open medium doll → find small doll inside
Open small doll → find tiny doll inside (BASE CASE: smallest!)
Close small doll ← put tiny back
Close medium doll ← put small back
Close big doll ← put medium back
```

Each "open" is a recursive call. The smallest doll is the base case. "Closing" is returning.

---

## Why Recursion Exists

Some problems are **naturally recursive** — they contain smaller instances of themselves:

- A **tree** is a node with smaller trees (subtrees)
- A **directory** contains files and sub-directories
- A **sentence** can be parsed into sub-expressions
- Finding **all permutations** requires choosing one item, then permuting the rest

Trying to solve these iteratively often requires managing your own stack, which recursion handles automatically.

---

## Where It's Used in Real Software

| Use Case | Recursive Nature |
|----------|-----------------|
| File system traversal | Directory contains sub-directories |
| JSON/XML parsing | Objects contain nested objects |
| DOM tree manipulation | Elements contain child elements |
| Git merge | Recursive merge strategy |
| Compiler (AST) | Expressions contain sub-expressions |
| React component rendering | Components render child components |

---

## The Three Laws of Recursion

Every recursive function MUST have:

### 1. Base Case — When to STOP

```java
if (n == 0) return 1; // STOP! Don't recurse further.
```

Without a base case → **infinite recursion → StackOverflowError**

### 2. Recursive Case — Make the problem SMALLER

```java
return n * factorial(n - 1); // n-1 is smaller than n
```

If the problem doesn't get smaller → **infinite recursion**

### 3. Progress — Each call MUST move toward the base case

```java
// GOOD: n decreases each time, eventually reaches 0
factorial(5) → factorial(4) → factorial(3) → ... → factorial(0) ✓

// BAD: n never changes
badFunction(5) → badFunction(5) → badFunction(5) → ... 💥
```

---

## How Recursion Works (The Call Stack)

When a function calls itself, Java pushes a new **stack frame** onto the call stack. Each frame has its own local variables.

### Example: factorial(4)

```java
public int factorial(int n) {
    if (n == 0) return 1;        // base case
    return n * factorial(n - 1);  // recursive case
}
```

### Visualization:

```
CALL STACK (grows down):

factorial(4)                    ← waiting for factorial(3)
  factorial(3)                  ← waiting for factorial(2)
    factorial(2)                ← waiting for factorial(1)
      factorial(1)              ← waiting for factorial(0)
        factorial(0)            ← BASE CASE! returns 1
      returns 1 * 1 = 1
    returns 2 * 1 = 2
  returns 3 * 2 = 6
returns 4 * 6 = 24

Answer: 24
```

### Memory View:

```
┌─────────────────────┐
│ factorial(0) → 1    │ ← Top of stack (resolved first)
├─────────────────────┤
│ factorial(1) → 1*1  │
├─────────────────────┤
│ factorial(2) → 2*1  │
├─────────────────────┤
│ factorial(3) → 3*2  │
├─────────────────────┤
│ factorial(4) → 4*6  │ ← Bottom of stack (called first)
└─────────────────────┘
```

**Key insight:** The stack has at most `n+1` frames → Space complexity is O(n).

---

## Building Recursive Solutions

### The Recipe

For any recursive problem, answer these questions:

1. **What is the simplest input?** → That's your base case.
2. **How can I make the input smaller?** → That's your recursive call.
3. **How do I combine the result?** → That's your return logic.

### Template:

```java
public ReturnType solve(Input input) {
    // Step 1: Base case
    if (input is trivial) {
        return trivial answer;
    }
    
    // Step 2: Recursive call (make input smaller)
    ReturnType subResult = solve(smaller input);
    
    // Step 3: Combine and return
    return combine(current info, subResult);
}
```

---

## Classic Problems

### 1. Factorial

```java
// Problem: Calculate n! = n × (n-1) × (n-2) × ... × 1
// Base case: 0! = 1
// Recursive: n! = n × (n-1)!

public int factorial(int n) {
    if (n == 0) return 1;          // base case
    return n * factorial(n - 1);    // n * (smaller problem)
}
```

**Dry run for factorial(5):**
```
factorial(5) = 5 * factorial(4)
             = 5 * (4 * factorial(3))
             = 5 * (4 * (3 * factorial(2)))
             = 5 * (4 * (3 * (2 * factorial(1))))
             = 5 * (4 * (3 * (2 * (1 * factorial(0)))))
             = 5 * (4 * (3 * (2 * (1 * 1))))
             = 5 * 4 * 3 * 2 * 1
             = 120
```

---

### 2. Fibonacci

```java
// Problem: fib(n) = fib(n-1) + fib(n-2)
// Base case: fib(0)=0, fib(1)=1

// NAIVE — O(2ⁿ) time, O(n) space
public int fib(int n) {
    if (n <= 1) return n;
    return fib(n - 1) + fib(n - 2);
}
```

**Why this is terrible — The Recursion Tree:**

```
                    fib(5)
                   /      \
              fib(4)      fib(3)
             /    \       /    \
         fib(3)  fib(2) fib(2) fib(1)
        /    \   /   \   /   \
    fib(2) fib(1) fib(1) fib(0) fib(1) fib(0)
    /   \
fib(1) fib(0)

Notice: fib(3) is calculated TWICE. fib(2) is calculated THREE times!
```

**OPTIMIZED — with memoization (O(n) time, O(n) space):**

```java
public int fib(int n) {
    int[] memo = new int[n + 1];
    Arrays.fill(memo, -1);
    return fibHelper(n, memo);
}

private int fibHelper(int n, int[] memo) {
    if (n <= 1) return n;
    if (memo[n] != -1) return memo[n]; // already computed!
    
    memo[n] = fibHelper(n - 1, memo) + fibHelper(n - 2, memo);
    return memo[n];
}
```

**Even better — iterative (O(n) time, O(1) space):**

```java
public int fib(int n) {
    if (n <= 1) return n;
    int prev2 = 0, prev1 = 1;
    for (int i = 2; i <= n; i++) {
        int curr = prev1 + prev2;
        prev2 = prev1;
        prev1 = curr;
    }
    return prev1;
}
```

---

### 3. Power (Exponentiation)

```java
// Problem: Calculate x^n
// Naive: x * x * x * ... (n times) → O(n)
// Smart: x^n = (x^(n/2))² → O(log n)

public double power(double x, int n) {
    if (n == 0) return 1;
    if (n < 0) return 1.0 / power(x, -n);
    
    double half = power(x, n / 2);  // only ONE recursive call
    
    if (n % 2 == 0) {
        return half * half;          // x^4 = (x^2)²
    } else {
        return half * half * x;      // x^5 = (x^2)² * x
    }
}
```

**Dry run for power(2, 10):**
```
power(2, 10) → half = power(2, 5)
  power(2, 5) → half = power(2, 2)
    power(2, 2) → half = power(2, 1)
      power(2, 1) → half = power(2, 0)
        power(2, 0) → returns 1 (BASE CASE)
      half=1, odd: 1*1*2 = 2
    half=2, even: 2*2 = 4
  half=4, odd: 4*4*2 = 32
half=32, even: 32*32 = 1024 ✓ (2^10 = 1024)
```

---

### 4. Reverse a String

```java
// Recursive approach
public String reverse(String s) {
    if (s.length() <= 1) return s;   // base case
    
    // Take last char + reverse of the rest
    return s.charAt(s.length() - 1) + reverse(s.substring(0, s.length() - 1));
}
```

**Visualization:**
```
reverse("hello")
= 'o' + reverse("hell")
= 'o' + 'l' + reverse("hel")
= 'o' + 'l' + 'l' + reverse("he")
= 'o' + 'l' + 'l' + 'e' + reverse("h")
= 'o' + 'l' + 'l' + 'e' + 'h'
= "olleh"
```

---

### 5. Check if Array is Sorted

```java
public boolean isSorted(int[] arr, int index) {
    // Base case: reached end (or single element)
    if (index >= arr.length - 1) return true;
    
    // Current pair not sorted? Return false
    if (arr[index] > arr[index + 1]) return false;
    
    // Check the rest
    return isSorted(arr, index + 1);
}
```

---

### 6. Sum of Digits

```java
public int sumOfDigits(int n) {
    if (n == 0) return 0;                    // base case
    return (n % 10) + sumOfDigits(n / 10);   // last digit + rest
}

// sumOfDigits(1234) = 4 + sumOfDigits(123)
//                   = 4 + 3 + sumOfDigits(12)
//                   = 4 + 3 + 2 + sumOfDigits(1)
//                   = 4 + 3 + 2 + 1 + sumOfDigits(0)
//                   = 4 + 3 + 2 + 1 + 0 = 10
```

---

## Recursion vs Iteration

| Aspect | Recursion | Iteration |
|--------|-----------|-----------|
| Readability | Often cleaner for trees/graphs | Cleaner for linear problems |
| Space | O(n) stack space | O(1) usually |
| Speed | Overhead from function calls | Slightly faster |
| Stack Overflow | Risk for deep recursion | No risk |
| When to use | Trees, graphs, divide & conquer | Simple loops, linear traversal |

### Converting Recursion to Iteration

Every recursion can be converted to iteration using an explicit stack:

```java
// Recursive
public int factorial(int n) {
    if (n == 0) return 1;
    return n * factorial(n - 1);
}

// Iterative equivalent
public int factorialIterative(int n) {
    int result = 1;
    for (int i = 2; i <= n; i++) {
        result *= i;
    }
    return result;
}
```

**Interview tip:** Know both approaches. Use recursion for clarity, mention you could convert to iterative if stack space is a concern.

---

## Tail Recursion

A recursive call is **tail recursive** if the recursive call is the **last thing** the function does.

```java
// NOT tail recursive — multiplication happens AFTER the recursive call returns
public int factorial(int n) {
    if (n == 0) return 1;
    return n * factorial(n - 1);  // must multiply after return
}

// TAIL recursive — recursive call is the last operation
public int factorialTail(int n, int accumulator) {
    if (n == 0) return accumulator;
    return factorialTail(n - 1, n * accumulator); // nothing to do after return
}

// Usage: factorialTail(5, 1) → 120
```

**Note:** Java does NOT optimize tail recursion (unlike Scala, Kotlin). But it's still a good interview discussion point.

---

## Thinking Recursively — The Mental Model

When facing a recursive problem, think:

```
┌─────────────────────────────────────────────────┐
│  "TRUST THE RECURSION"                           │
│                                                   │
│  1. Assume the recursive call works correctly     │
│  2. Only think about ONE level                    │
│  3. Handle the base case                          │
│  4. Combine current level with recursive result   │
│                                                   │
│  DON'T trace all the way down mentally.           │
│  Trust that solve(smaller) gives correct answer.  │
└─────────────────────────────────────────────────┘
```

### Example: Sum of linked list

```java
public int sum(ListNode head) {
    if (head == null) return 0;          // base: empty list sums to 0
    return head.val + sum(head.next);     // this node + sum of rest
    // ^ Trust that sum(head.next) correctly sums the rest
}
```

---

## Common Mistakes

| Mistake | Fix |
|---------|-----|
| No base case | Every recursive function needs a stopping condition |
| Base case doesn't cover all simple inputs | Check edge cases: null, empty, 0, 1, negative |
| Not making problem smaller | Ensure each call moves toward base case |
| Modifying shared state accidentally | Use parameters or return values instead |
| Forgetting stack space | Recursion depth = space complexity |
| Over-thinking | Don't trace all levels. Trust the recursion. |

---

## Interview Tips

1. **Start with base case** — Tell the interviewer: "First, let me identify when to stop."
2. **Identify subproblem** — "The smaller version of this problem is..."
3. **Trust the recursion** — Don't try to trace every call during explanation.
4. **Mention space complexity** — "This uses O(n) space due to recursion depth."
5. **Offer iterative alternative** — "I could also do this iteratively with a stack if space is a concern."
6. **Know when NOT to use recursion** — Simple loops, very deep recursion (n > 10,000).
7. **Memoization** — If you see repeated subproblems, mention it immediately.

---

## Practice Problems

| # | Problem | Difficulty | Key Concept |
|---|---------|-----------|-------------|
| 1 | Factorial | Easy | Basic recursion |
| 2 | Fibonacci | Easy | Repeated subproblems |
| 3 | Power(x, n) | Medium | Divide by 2 optimization |
| 4 | Reverse string | Easy | Shrink by 1 |
| 5 | Tower of Hanoi | Medium | Multiple recursive calls |
| 6 | Generate parentheses | Medium | Branching recursion |
| 7 | Permutations | Medium | Backtracking |
| 8 | Subsets | Medium | Include/Exclude pattern |
| 9 | Merge Sort | Medium | Divide & conquer |
| 10 | Tree traversals | Medium | Natural recursion |

---

## Summary

```
┌──────────────────────────────────────────────────┐
│              RECURSION CHEAT SHEET                │
├──────────────────────────────────────────────────┤
│                                                  │
│  THREE REQUIREMENTS:                             │
│  1. Base case (when to stop)                     │
│  2. Recursive case (make smaller)                │
│  3. Progress toward base case                    │
│                                                  │
│  MENTAL MODEL:                                   │
│  • Trust the recursive call works                │
│  • Only handle current level                     │
│  • Return combination of current + sub-result    │
│                                                  │
│  COMPLEXITY:                                     │
│  • Time: depends on number of calls              │
│  • Space: O(depth) due to call stack             │
│                                                  │
│  OPTIMIZATION:                                   │
│  • Memoize repeated subproblems                  │
│  • Convert to iterative if stack overflow risk   │
│  • Use tail recursion pattern when possible      │
│                                                  │
│  RED FLAGS (needs recursion):                    │
│  • "Generate all..."                             │
│  • "Find all paths..."                           │
│  • Tree/Graph problems                           │
│  • "Divide into subproblems..."                  │
│                                                  │
└──────────────────────────────────────────────────┘
```

---

[← Big O](./01-big-o.md) | [Bit Manipulation →](./03-bit-manipulation.md)
