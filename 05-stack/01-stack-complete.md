# Stack — Complete Guide

> LIFO: Last In, First Out. Think of a stack of plates — you can only add/remove from the top.

[← Stack](./README.md) | [Queue & Deque →](../06-queue-deque/)

---

## Table of Contents

1. [ELI10](#eli10)
2. [Real-Life Analogy](#real-life-analogy)
3. [Internal Working](#internal-working)
4. [Java Implementation](#java-implementation)
5. [Classic Problems](#classic-problems)
6. [Monotonic Stack Introduction](#monotonic-stack-introduction)
7. [Interview Tips](#interview-tips)
8. [Summary](#summary)

---

## ELI10

A stack is like a Pringles can. You put chips in one by one, and the last chip you put in is the first one you eat. You can't reach the bottom chip without removing all the ones above it.

---

## Real-Life Analogy

| Real Life | Stack Operation |
|-----------|----------------|
| Stack of plates | push = place plate on top, pop = take top plate |
| Browser back button | Each page push'd, back button pop's |
| Undo in Word | Each action push'd, Ctrl+Z pop's |
| Call stack | Function calls push'd, returns pop |

---

## Internal Working

```
push(1), push(2), push(3):

    ┌───┐
    │ 3 │  ← TOP (last in)
    ├───┤
    │ 2 │
    ├───┤
    │ 1 │  ← BOTTOM (first in)
    └───┘

pop() → returns 3
peek() → returns 2 (new top, doesn't remove)
```

---

## Java Implementation

### Recommended: ArrayDeque as Stack

```java
Deque<Integer> stack = new ArrayDeque<>();

stack.push(10);    // push to top
stack.push(20);
stack.push(30);

stack.peek();      // 30 (view top, don't remove)
stack.pop();       // 30 (remove and return top)
stack.isEmpty();   // false
stack.size();      // 2
```

### Why NOT `java.util.Stack`?

```java
// DON'T use this in interviews (legacy, synchronized, slow)
Stack<Integer> stack = new Stack<>();

// USE this instead
Deque<Integer> stack = new ArrayDeque<>();
```

`Stack` extends `Vector` (legacy synchronized class). `ArrayDeque` is faster, modern, and recommended by Java docs.

---

## Classic Problems

### 1. Valid Parentheses (LeetCode 20)

**Problem:** Given string with `(){}[]`, check if valid.

```java
public boolean isValid(String s) {
    Deque<Character> stack = new ArrayDeque<>();
    
    for (char c : s.toCharArray()) {
        if (c == '(' || c == '{' || c == '[') {
            stack.push(c);
        } else {
            if (stack.isEmpty()) return false;
            char top = stack.pop();
            if (c == ')' && top != '(') return false;
            if (c == '}' && top != '{') return false;
            if (c == ']' && top != '[') return false;
        }
    }
    
    return stack.isEmpty(); // must be empty at end
}
```

**Visualization:**
```
Input: "{[()]}"

Process:  { → push    stack: [{]
          [ → push    stack: [{, []
          ( → push    stack: [{, [, (]
          ) → pop (   stack: [{, []     ✓ matches
          ] → pop [   stack: [{]        ✓ matches
          } → pop {   stack: []         ✓ matches
          
Stack empty → VALID
```

---

### 2. Min Stack (LeetCode 155)

**Problem:** Design a stack that supports push, pop, top, and retrieving the minimum in O(1).

```java
class MinStack {
    private Deque<Integer> stack = new ArrayDeque<>();
    private Deque<Integer> minStack = new ArrayDeque<>();
    
    public void push(int val) {
        stack.push(val);
        // Push to minStack if val <= current min
        if (minStack.isEmpty() || val <= minStack.peek()) {
            minStack.push(val);
        }
    }
    
    public void pop() {
        int val = stack.pop();
        if (val == minStack.peek()) {
            minStack.pop();
        }
    }
    
    public int top() {
        return stack.peek();
    }
    
    public int getMin() {
        return minStack.peek();
    }
}
```

**Visualization:**
```
push(5): stack=[5], minStack=[5]
push(3): stack=[5,3], minStack=[5,3]
push(7): stack=[5,3,7], minStack=[5,3]  (7>3, don't push)
push(2): stack=[5,3,7,2], minStack=[5,3,2]
getMin() → 2
pop():   stack=[5,3,7], minStack=[5,3]
getMin() → 3
```

---

### 3. Evaluate Reverse Polish Notation (LeetCode 150)

**Problem:** Evaluate expression in postfix notation.

```
Input: ["2","1","+","3","*"]
Process: (2+1)*3 = 9
```

```java
public int evalRPN(String[] tokens) {
    Deque<Integer> stack = new ArrayDeque<>();
    
    for (String token : tokens) {
        if ("+-*/".contains(token)) {
            int b = stack.pop(); // second operand
            int a = stack.pop(); // first operand
            switch (token) {
                case "+": stack.push(a + b); break;
                case "-": stack.push(a - b); break;
                case "*": stack.push(a * b); break;
                case "/": stack.push(a / b); break;
            }
        } else {
            stack.push(Integer.parseInt(token));
        }
    }
    
    return stack.pop();
}
```

---

### 4. Daily Temperatures (LeetCode 739)

**Problem:** For each day, find how many days until a warmer temperature.

```
Input:  [73, 74, 75, 71, 69, 72, 76, 73]
Output: [1,  1,  4,  2,  1,  1,  0,  0]
```

**This is a Monotonic Stack problem:**

```java
public int[] dailyTemperatures(int[] temperatures) {
    int n = temperatures.length;
    int[] result = new int[n];
    Deque<Integer> stack = new ArrayDeque<>(); // stores INDICES
    
    for (int i = 0; i < n; i++) {
        // Pop all indices where temperature is less than current
        while (!stack.isEmpty() && temperatures[stack.peek()] < temperatures[i]) {
            int prevIndex = stack.pop();
            result[prevIndex] = i - prevIndex;
        }
        stack.push(i);
    }
    
    return result; // remaining indices in stack have no warmer day (stay 0)
}
```

**Visualization:**
```
temps = [73, 74, 75, 71, 69, 72, 76, 73]

i=0: push 0.         stack=[0]
i=1: 74>73, pop 0→result[0]=1. push 1.  stack=[1]
i=2: 75>74, pop 1→result[1]=1. push 2.  stack=[2]
i=3: 71<75, push 3.  stack=[2,3]
i=4: 69<71, push 4.  stack=[2,3,4]
i=5: 72>69, pop 4→result[4]=1. 72>71, pop 3→result[3]=2. push 5. stack=[2,5]
i=6: 76>72, pop 5→result[5]=1. 76>75, pop 2→result[2]=4. push 6. stack=[6]
i=7: 73<76, push 7.  stack=[6,7]

Result: [1, 1, 4, 2, 1, 1, 0, 0]
```

---

### 5. Largest Rectangle in Histogram (LeetCode 84) — Hard

**Problem:** Find the largest rectangle area in a histogram.

```
heights = [2, 1, 5, 6, 2, 3]

      █
    █ █
    █ █   █
█   █ █ █ █
█ █ █ █ █ █
─────────────
2 1 5 6 2 3

Largest rectangle = 10 (height 5, width 2 at indices 2-3)
Actually: height=2, width=5 at indices 1-5 = 10 as well
```

```java
public int largestRectangleArea(int[] heights) {
    Deque<Integer> stack = new ArrayDeque<>();
    int maxArea = 0;
    int n = heights.length;
    
    for (int i = 0; i <= n; i++) {
        int currHeight = (i == n) ? 0 : heights[i]; // sentinel at end
        
        while (!stack.isEmpty() && currHeight < heights[stack.peek()]) {
            int height = heights[stack.pop()];
            int width = stack.isEmpty() ? i : i - stack.peek() - 1;
            maxArea = Math.max(maxArea, height * width);
        }
        
        stack.push(i);
    }
    
    return maxArea;
}
```

---

### 6. Decode String (LeetCode 394)

**Problem:** `"3[a2[c]]"` → `"accaccacc"`

```java
public String decodeString(String s) {
    Deque<StringBuilder> strStack = new ArrayDeque<>();
    Deque<Integer> numStack = new ArrayDeque<>();
    StringBuilder current = new StringBuilder();
    int num = 0;
    
    for (char c : s.toCharArray()) {
        if (Character.isDigit(c)) {
            num = num * 10 + (c - '0');
        } else if (c == '[') {
            numStack.push(num);
            strStack.push(current);
            current = new StringBuilder();
            num = 0;
        } else if (c == ']') {
            int repeat = numStack.pop();
            StringBuilder prev = strStack.pop();
            for (int i = 0; i < repeat; i++) {
                prev.append(current);
            }
            current = prev;
        } else {
            current.append(c);
        }
    }
    
    return current.toString();
}
```

---

## Monotonic Stack Introduction

A **monotonic stack** maintains elements in sorted order (either increasing or decreasing).

### When to Use
- "Next greater element"
- "Next smaller element"
- "Previous greater/smaller element"
- Histogram problems
- Stock span

### Types

```
Monotonic INCREASING stack (bottom to top):
[1, 3, 5, 7]  — used to find NEXT SMALLER element

Monotonic DECREASING stack (bottom to top):
[7, 5, 3, 1]  — used to find NEXT GREATER element
```

### Next Greater Element (LeetCode 496)

```java
// For each element, find the next element that is greater
public int[] nextGreaterElement(int[] nums) {
    int n = nums.length;
    int[] result = new int[n];
    Arrays.fill(result, -1);
    Deque<Integer> stack = new ArrayDeque<>(); // decreasing stack
    
    for (int i = 0; i < n; i++) {
        while (!stack.isEmpty() && nums[stack.peek()] < nums[i]) {
            result[stack.pop()] = nums[i]; // nums[i] is the next greater
        }
        stack.push(i);
    }
    
    return result;
}
```

> Full monotonic stack coverage in [15-monotonic-stack-queue](../15-monotonic-stack-queue/).

---

## Interview Tips

1. **Recognize stack problems:** Matching (parentheses), undo, nested structures, "next greater/smaller"
2. **Use ArrayDeque** not Stack class
3. **Store indices** not values in monotonic stack (you can always get value from array)
4. **Edge cases:** Empty stack when popping, single element
5. **Stack + Queue = advanced problems** (like implementing queue with stacks)

---

## Summary

```
┌──────────────────────────────────────────────────┐
│              STACK CHEAT SHEET                    │
├──────────────────────────────────────────────────┤
│                                                  │
│  LIFO: Last In, First Out                        │
│  Java: Deque<> stack = new ArrayDeque<>()        │
│                                                  │
│  OPERATIONS: push, pop, peek — all O(1)          │
│                                                  │
│  PATTERNS:                                       │
│  • Matching brackets → push open, pop on close   │
│  • Evaluate expression → operand stack           │
│  • Next greater element → monotonic stack        │
│  • Nested decode → two stacks (str + num)        │
│  • Min in O(1) → auxiliary min stack             │
│                                                  │
│  SIGNALS IN QUESTIONS:                           │
│  • "Valid parentheses" → stack                   │
│  • "Next greater/smaller" → monotonic stack      │
│  • "Evaluate expression" → stack                 │
│  • "Decode/flatten nested" → stack               │
│                                                  │
└──────────────────────────────────────────────────┘
```

---

[← Stack](./README.md) | [Queue & Deque →](../06-queue-deque/)
