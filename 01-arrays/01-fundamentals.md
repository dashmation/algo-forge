# Array Fundamentals

> A contiguous block of memory that stores elements of the same type, accessible by index.

[← Arrays](./README.md) | [Techniques →](./02-techniques.md)

---

## Table of Contents

1. [ELI10: What Is an Array?](#eli10-what-is-an-array)
2. [Real-Life Analogy](#real-life-analogy)
3. [Why Arrays Exist](#why-arrays-exist)
4. [Internal Working — How Arrays Live in Memory](#internal-working)
5. [Java Arrays vs ArrayList](#java-arrays-vs-arraylist)
6. [Operations](#operations)
7. [Common Interview Questions About Arrays](#common-interview-questions-about-arrays)
8. [When to Use / Not Use Arrays](#when-to-use--not-use-arrays)
9. [Summary](#summary)

---

## ELI10: What Is an Array?

Imagine a row of lockers in school. Each locker:
- Has a **number** (index) — Locker 0, Locker 1, Locker 2...
- Holds **one thing** (value)
- Is **right next to** the other lockers (contiguous memory)

You can instantly go to Locker #5 because you know exactly where it is. You don't need to check lockers 0 through 4 first.

---

## Real-Life Analogy

| Real Life | Array Equivalent |
|-----------|-----------------|
| Row of mailboxes | Array in memory |
| Mailbox number | Index |
| Letter inside | Value stored |
| Apartment building, Room 305 | `arr[305]` — direct access |
| Train with numbered seats | Fixed size, ordered, indexed |

---

## Why Arrays Exist

1. **O(1) random access** — Jump to any element instantly using index
2. **Cache-friendly** — Elements are stored together in memory (CPU cache loves this)
3. **Simple** — No overhead of pointers or metadata per element
4. **Foundation** — Strings, ArrayLists, Heaps, Hash Tables are built on arrays internally

---

## Internal Working

### Memory Layout

```
Array: int[] arr = {10, 20, 30, 40, 50}

Memory Address:  1000  1004  1008  1012  1016
                ┌─────┬─────┬─────┬─────┬─────┐
                │  10 │  20 │  30 │  40 │  50 │
                └─────┴─────┴─────┴─────┴─────┘
Index:            [0]   [1]   [2]   [3]   [4]

Each int = 4 bytes
Address of arr[i] = base_address + (i × element_size)
Address of arr[3] = 1000 + (3 × 4) = 1012
```

**This is WHY access is O(1)** — Simple arithmetic gives you the exact memory location.

### What Happens When You Create an Array in Java

```java
int[] arr = new int[5];
```

1. JVM allocates `5 × 4 = 20 bytes` of contiguous memory on the heap
2. All elements initialized to `0` (default for int)
3. `arr` is a reference variable on the stack pointing to that memory

```
Stack:          Heap:
┌─────┐        ┌───┬───┬───┬───┬───┐
│ arr ─────────→│ 0 │ 0 │ 0 │ 0 │ 0 │
└─────┘        └───┴───┴───┴───┴───┘
```

---

## Java Arrays vs ArrayList

### Raw Array (`int[]`)

```java
// Declaration & Initialization
int[] arr = new int[5];              // size fixed at creation
int[] arr2 = {1, 2, 3, 4, 5};       // literal initialization
int[] arr3 = new int[]{1, 2, 3};    // anonymous array

// Access
int val = arr[2];        // O(1)
arr[2] = 99;             // O(1)

// Length
int len = arr.length;    // field, not method!

// Iterate
for (int i = 0; i < arr.length; i++) { }
for (int num : arr) { }  // enhanced for-loop
```

### ArrayList (`ArrayList<Integer>`)

```java
// Declaration
ArrayList<Integer> list = new ArrayList<>();       // empty
ArrayList<Integer> list2 = new ArrayList<>(100);   // initial capacity

// Operations
list.add(10);            // O(1) amortized — adds at end
list.add(0, 99);         // O(n) — inserts at index, shifts everything
list.get(2);             // O(1)
list.set(2, 42);         // O(1)
list.remove(0);          // O(n) — shifts everything left
list.size();             // O(1)
list.contains(10);       // O(n) — linear search
list.isEmpty();          // O(1)

// Convert Array ↔ ArrayList
Integer[] arr = list.toArray(new Integer[0]);
List<Integer> list = Arrays.asList(arr);  // fixed-size!
List<Integer> list = new ArrayList<>(Arrays.asList(arr)); // mutable
```

### Comparison

| Feature | int[] | ArrayList<Integer> |
|---------|-------|--------------------|
| Size | Fixed at creation | Dynamic (grows) |
| Primitives | Yes (int, char) | No (Integer, Character) |
| Memory | Compact | More overhead (boxing) |
| Null elements | No (primitives) | Yes |
| Type safety | Runtime ArrayStoreException | Compile-time generics |
| Performance | Faster (no boxing) | Slightly slower |
| Methods | Just `.length` | Rich API (add, remove, contains) |

**Interview default:** Use raw arrays unless you need dynamic sizing. Mention trade-offs.

---

## Operations

### 1. Traversal

```java
// Forward
for (int i = 0; i < arr.length; i++) {
    System.out.println(arr[i]);
}

// Backward
for (int i = arr.length - 1; i >= 0; i--) {
    System.out.println(arr[i]);
}

// Enhanced for-each (when you don't need index)
for (int num : arr) {
    System.out.println(num);
}
```

### 2. Searching

```java
// Linear Search — O(n)
public int linearSearch(int[] arr, int target) {
    for (int i = 0; i < arr.length; i++) {
        if (arr[i] == target) return i;
    }
    return -1;
}

// Binary Search (sorted array) — O(log n)
public int binarySearch(int[] arr, int target) {
    int left = 0, right = arr.length - 1;
    while (left <= right) {
        int mid = left + (right - left) / 2;
        if (arr[mid] == target) return mid;
        else if (arr[mid] < target) left = mid + 1;
        else right = mid - 1;
    }
    return -1;
}
```

### 3. Insertion

```java
// Insert at index — O(n) because of shifting
public int[] insertAt(int[] arr, int index, int value) {
    int[] newArr = new int[arr.length + 1];
    for (int i = 0; i < index; i++) {
        newArr[i] = arr[i];
    }
    newArr[index] = value;
    for (int i = index; i < arr.length; i++) {
        newArr[i + 1] = arr[i];
    }
    return newArr;
}
```

**Visualization:**
```
Insert 99 at index 2:

Before: [10, 20, 30, 40, 50]
                     ↓ shift right
After:  [10, 20, 99, 30, 40, 50]
```

### 4. Deletion

```java
// Delete at index — O(n) because of shifting
public int[] deleteAt(int[] arr, int index) {
    int[] newArr = new int[arr.length - 1];
    for (int i = 0; i < index; i++) {
        newArr[i] = arr[i];
    }
    for (int i = index + 1; i < arr.length; i++) {
        newArr[i - 1] = arr[i];
    }
    return newArr;
}
```

### 5. Reversal (In-Place)

```java
// O(n) time, O(1) space
public void reverse(int[] arr) {
    int left = 0, right = arr.length - 1;
    while (left < right) {
        int temp = arr[left];
        arr[left] = arr[right];
        arr[right] = temp;
        left++;
        right--;
    }
}
```

**Visualization:**
```
[1, 2, 3, 4, 5]
 L              R     swap(1,5) → [5, 2, 3, 4, 1]
    L        R        swap(2,4) → [5, 4, 3, 2, 1]
       L=R            L meets R → done!
```

### 6. Rotation

```java
// Rotate left by k positions
// [1,2,3,4,5], k=2 → [3,4,5,1,2]
// Trick: Three reverses!
public void rotateLeft(int[] arr, int k) {
    k = k % arr.length; // handle k > length
    reverse(arr, 0, k - 1);        // reverse first k:    [2,1,3,4,5]
    reverse(arr, k, arr.length - 1); // reverse rest:     [2,1,5,4,3]
    reverse(arr, 0, arr.length - 1); // reverse all:      [3,4,5,1,2]
}

private void reverse(int[] arr, int start, int end) {
    while (start < end) {
        int temp = arr[start];
        arr[start] = arr[end];
        arr[end] = temp;
        start++;
        end--;
    }
}
```

---

## Common Interview Questions About Arrays

### Q: Why is array access O(1)?
**A:** Because arrays are contiguous in memory. The address of element `i` is: `base + i * element_size`. It's just arithmetic — no traversal needed.

### Q: Why is insertion/deletion O(n)?
**A:** Because shifting is required. Inserting in the middle means every element after must move one position.

### Q: What's the difference between array and linked list?
| | Array | Linked List |
|-|-------|-------------|
| Access | O(1) by index | O(n) — must traverse |
| Insert/Delete at middle | O(n) — shift | O(1) — if you have the node |
| Memory | Contiguous, compact | Scattered, pointer overhead |
| Cache | Excellent (spatial locality) | Poor |

### Q: How does ArrayList grow?
**A:** When full, it creates a new array of **1.5× the current size**, copies everything over. That specific add is O(n), but amortized over many adds, it's O(1) per add.

---

## When to Use / Not Use Arrays

### Use Arrays When:
- You know the size in advance
- You need O(1) random access
- You're doing index-based operations
- Memory efficiency matters (primitives)
- You need cache-friendly iteration

### Don't Use Arrays When:
- Size changes frequently → use ArrayList
- Frequent insertions/deletions at arbitrary positions → use LinkedList
- You need key-value pairs → use HashMap
- You need unique elements only → use HashSet
- You need sorted order with dynamic inserts → use TreeMap/TreeSet

---

## Summary

```
┌──────────────────────────────────────────────────┐
│              ARRAY FUNDAMENTALS                   │
├──────────────────────────────────────────────────┤
│                                                  │
│  WHAT: Contiguous memory, fixed size, O(1) access│
│                                                  │
│  OPERATIONS:                                     │
│  • Access:    O(1)                               │
│  • Search:    O(n) unsorted, O(log n) sorted     │
│  • Insert:    O(n) — shifting required           │
│  • Delete:    O(n) — shifting required           │
│  • Traverse:  O(n)                               │
│                                                  │
│  JAVA:                                           │
│  • int[] — fixed, primitives, fast               │
│  • ArrayList — dynamic, objects, convenient      │
│                                                  │
│  KEY INSIGHT:                                    │
│  Arrays are fast for reading, slow for inserting.│
│  Use when size is known and access pattern is    │
│  index-based.                                    │
│                                                  │
└──────────────────────────────────────────────────┘
```

---

[← Arrays](./README.md) | [Techniques →](./02-techniques.md)
