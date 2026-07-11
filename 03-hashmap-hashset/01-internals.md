# HashMap & HashSet Internals

> Understanding how HashMap works internally is one of the most asked Java interview questions. Period.

[← HashMap & HashSet](./README.md) | [Problems →](./02-problems.md)

---

## Table of Contents

1. [ELI10: What Is a HashMap?](#eli10-what-is-a-hashmap)
2. [Real-Life Analogy](#real-life-analogy)
3. [Why Hashing Exists](#why-hashing-exists)
4. [How HashMap Works Internally](#how-hashmap-works-internally)
5. [Hash Function](#hash-function)
6. [Collision Handling](#collision-handling)
7. [Rehashing (Resizing)](#rehashing-resizing)
8. [HashSet — Under the Hood](#hashset--under-the-hood)
9. [equals() and hashCode() Contract](#equals-and-hashcode-contract)
10. [LinkedHashMap & TreeMap](#linkedhashmap--treemap)
11. [Common Interview Questions](#common-interview-questions)
12. [Summary](#summary)

---

## ELI10: What Is a HashMap?

Imagine a massive library with numbered shelves (0 to 15). When a new book arrives:
1. Look at the book's title
2. Use a magic formula (hash function) to calculate a shelf number
3. Put the book on that shelf

When someone wants that book:
1. Use the same magic formula on the title
2. Go directly to that shelf — no searching!

That's why it's O(1) — you know EXACTLY where to look.

---

## Real-Life Analogy

| Real Life | HashMap Equivalent |
|-----------|-------------------|
| Phone book | Name → Phone number |
| Dictionary | Word → Definition |
| Student ID system | ID → Student record |
| Post office boxes | Box number → Mail (hash → bucket) |
| Coat check | Ticket number → Your coat |

---

## Why Hashing Exists

| Without HashMap | With HashMap |
|----------------|--------------|
| Find element in array: O(n) | Find element by key: O(1) |
| Check if pair exists: O(n²) | Check complement exists: O(n) |
| Count frequencies: O(n²) with sorting | Count frequencies: O(n) |

Hashing converts the problem from "search" to "calculate and jump."

---

## How HashMap Works Internally

### Structure

```
HashMap<String, Integer> map = new HashMap<>();
map.put("Alice", 85);
map.put("Bob", 92);
map.put("Charlie", 78);

Internal Structure (capacity = 16):
┌─────────────────────────────────────────────────┐
│  Bucket Array (Node<K,V>[] table)                │
├───┬───┬───┬───┬───┬───┬───┬───┬───┬─────────────┤
│ 0 │ 1 │ 2 │ 3 │ 4 │ 5 │ 6 │ 7 │...│ 15          │
├───┼───┼───┼───┼───┼───┼───┼───┼───┼─────────────┤
│   │   │ ● │   │   │ ● │   │ ● │   │             │
└───┴───┴─│─┴───┴───┴─│─┴───┴─│─┴───┴─────────────┘
          │            │       │
          ▼            ▼       ▼
      ["Alice",85] ["Bob",92] ["Charlie",78]
```

### Key Components

```java
// Simplified internal structure
class HashMap<K, V> {
    Node<K,V>[] table;      // bucket array
    int size;               // number of entries
    int threshold;          // size * loadFactor (when to resize)
    float loadFactor;       // default 0.75
    
    static class Node<K,V> {
        int hash;           // cached hash value
        K key;
        V value;
        Node<K,V> next;     // linked list for collisions
    }
}
```

### The put() Process

```java
map.put("Alice", 85);
```

```
Step 1: Calculate hash
        hash("Alice") = some_number (e.g., 63476538)

Step 2: Calculate bucket index
        index = hash & (capacity - 1)  // bitwise AND (faster than %)
        index = 63476538 & 15 = 2      // bucket 2

Step 3: Check bucket
        If empty → create new Node, put in bucket
        If occupied → check each node:
            - Same key (equals())? → Update value
            - Different key? → Add to end of list (collision)

Step 4: Check if resize needed
        if (size > threshold) resize();
```

### The get() Process

```java
map.get("Alice");
```

```
Step 1: Calculate hash("Alice") → 63476538
Step 2: Calculate index: 63476538 & 15 = 2
Step 3: Go to bucket 2
Step 4: Compare keys using equals():
        - First node: key="Alice" → matches! Return value 85
```

---

## Hash Function

### Java's String hashCode()

```java
// String.hashCode() implementation
public int hashCode() {
    int h = 0;
    for (int i = 0; i < value.length; i++) {
        h = 31 * h + value[i];  // 31 is prime — good distribution
    }
    return h;
}

// Example: "Hi"
// h = 31 * 0 + 'H' = 72
// h = 31 * 72 + 'i' = 2232 + 105 = 2337
```

### HashMap's Additional Hashing (Perturbation)

```java
// HashMap spreads high bits to lower bits to improve distribution
static int hash(Object key) {
    int h = key.hashCode();
    return h ^ (h >>> 16);  // XOR with upper 16 bits
}
```

**Why?** If capacity is 16, only the last 4 bits of hash determine the bucket. The XOR ensures upper bits influence the bucket too.

---

## Collision Handling

A collision occurs when two different keys map to the same bucket.

### Before Java 8: Linked List Only

```
Bucket 5:
  ["Alice", 85] → ["Xavier", 91] → ["Zoe", 77] → null
  
  Worst case: O(n) lookup (all keys in same bucket)
```

### Java 8+: Linked List → Red-Black Tree

```
When a bucket has > 8 nodes AND table size ≥ 64:
  Linked list converts to a Red-Black Tree
  
  Worst case: O(log n) instead of O(n)

When bucket shrinks below 6 nodes:
  Tree converts back to linked list
```

```
Bucket 5 (as tree):
           ["Mark", 88]
          /             \
    ["Alice", 85]    ["Xavier", 91]
    /        \
["Amy",72] ["Andy",95]
```

### Collision Visualization

```
map.put("Aa", 1);   // "Aa".hashCode() = 2112
map.put("BB", 2);   // "BB".hashCode() = 2112  ← SAME HASH!

Bucket index = 2112 & 15 = 0

Bucket 0:
  ["Aa", 1] → ["BB", 2] → null
  
  get("BB"):
    1. hash("BB") → index 0
    2. Check bucket 0, first node: key="Aa" → not equal
    3. Next node: key="BB" → MATCH! Return 2
```

---

## Rehashing (Resizing)

### When Does Resizing Happen?

```
Default: capacity=16, loadFactor=0.75
Threshold = 16 * 0.75 = 12

When 13th element is added → RESIZE
New capacity = 32 (doubled)
New threshold = 32 * 0.75 = 24
```

### What Happens During Resize?

1. Create new array of double size
2. Recalculate bucket index for EVERY entry (because capacity changed)
3. Move entries to new buckets

```
Before (capacity=4):
Bucket: 0    1    2    3
        A    B    C    D,E

After resize (capacity=8):
Bucket: 0    1    2    3    4    5    6    7
        A              D         B    C    E
        
(Entries may move because: newIndex = hash & (newCapacity - 1))
```

### Performance Impact
- Resizing is O(n) — rehashes all entries
- But happens rarely (exponential growth)
- Amortized O(1) for put operations

### Optimization Tip
If you know the number of entries upfront:

```java
// Avoid resizing by setting initial capacity
Map<String, Integer> map = new HashMap<>(expectedSize * 4 / 3 + 1);
// Or simpler: just double the expected size
Map<String, Integer> map = new HashMap<>(expectedSize * 2);
```

---

## HashSet — Under the Hood

A HashSet is literally a HashMap where all values are the same dummy object:

```java
// Actual Java source (simplified)
public class HashSet<E> {
    private HashMap<E, Object> map;
    private static final Object PRESENT = new Object(); // dummy value
    
    public boolean add(E e) {
        return map.put(e, PRESENT) == null;
    }
    
    public boolean contains(Object o) {
        return map.containsKey(o);
    }
    
    public boolean remove(Object o) {
        return map.remove(o) == PRESENT;
    }
}
```

**Interview tip:** When asked "how does HashSet work?", say: "It's backed by a HashMap where elements are keys and values are a constant dummy object."

---

## equals() and hashCode() Contract

### The Rules (MUST follow all three):

1. **If `a.equals(b)` is true, then `a.hashCode() == b.hashCode()` MUST be true**
2. **If `a.hashCode() != b.hashCode()`, then `a.equals(b)` MUST be false**
3. **If `a.hashCode() == b.hashCode()`, `a.equals(b)` MAY be true or false** (collision is okay)

### What Breaks If You Violate This?

```java
class Person {
    String name;
    int age;
    
    // BROKEN: overrides equals but not hashCode!
    @Override
    public boolean equals(Object o) {
        if (this == o) return true;
        if (!(o instanceof Person)) return false;
        Person p = (Person) o;
        return name.equals(p.name) && age == p.age;
    }
    // No hashCode override → uses Object.hashCode() (memory address)
}

Person p1 = new Person("Alice", 30);
Person p2 = new Person("Alice", 30);

Set<Person> set = new HashSet<>();
set.add(p1);
set.contains(p2); // FALSE! Even though p1.equals(p2) is true
// Because p1 and p2 have different hashCodes → different buckets
```

### Correct Implementation

```java
@Override
public int hashCode() {
    return Objects.hash(name, age); // Java utility
}

@Override
public boolean equals(Object o) {
    if (this == o) return true;
    if (!(o instanceof Person p)) return false;
    return age == p.age && Objects.equals(name, p.name);
}
```

---

## LinkedHashMap & TreeMap

### LinkedHashMap — Insertion Order

```java
Map<String, Integer> map = new LinkedHashMap<>();
map.put("B", 2);
map.put("A", 1);
map.put("C", 3);

// Iteration order: B → A → C (insertion order preserved)
for (Map.Entry<String, Integer> e : map.entrySet()) {
    System.out.println(e.getKey()); // B, A, C
}
```

**Use case:** LRU Cache (with `accessOrder=true` constructor).

### TreeMap — Sorted by Key

```java
Map<String, Integer> map = new TreeMap<>();
map.put("B", 2);
map.put("A", 1);
map.put("C", 3);

// Iteration order: A → B → C (sorted by key)
map.firstKey();    // "A"
map.lastKey();     // "C"
map.floorKey("B"); // "B" (greatest key ≤ B)
map.ceilingKey("B"); // "B" (smallest key ≥ B)
```

**Use case:** Range queries, ordered iteration, floor/ceiling operations.

---

## Common Interview Questions

### Q: What is the time complexity of HashMap operations?
**A:** Average O(1) for get, put, remove. Worst case O(n) pre-Java 8, O(log n) Java 8+ (tree bins).

### Q: What happens when two keys have the same hashCode?
**A:** Collision. They go in the same bucket. Java 8 uses linked list (→ tree if > 8 nodes). Lookup uses equals() to find the correct key.

### Q: Why is initial capacity always a power of 2?
**A:** So `hash & (capacity - 1)` works as modulo (faster than `%`). Example: capacity=16, mask=15=1111. Only last 4 bits matter.

### Q: What is load factor?
**A:** Ratio of entries to capacity that triggers resizing. Default 0.75 = good balance between space and time. Higher = more collisions but less memory. Lower = fewer collisions but more memory.

### Q: Can we use a mutable object as HashMap key?
**A:** Technically yes, but EXTREMELY dangerous. If the object changes after being added, its hashCode changes, and it ends up in the wrong bucket — effectively lost.

### Q: HashMap vs Hashtable?
| | HashMap | Hashtable |
|-|---------|-----------|
| Thread-safe | No | Yes (synchronized) |
| Nulls | Allows null key/value | No nulls |
| Performance | Faster | Slower |
| Modern | Yes | Legacy (use ConcurrentHashMap) |

---

## Summary

```
┌──────────────────────────────────────────────────┐
│          HASHMAP INTERNALS CHEAT SHEET           │
├──────────────────────────────────────────────────┤
│                                                  │
│  STRUCTURE:                                      │
│  • Array of buckets (Node[])                     │
│  • Each bucket: linked list → tree (Java 8)     │
│  • Default capacity: 16, load factor: 0.75      │
│                                                  │
│  OPERATIONS:                                     │
│  • put: hash → index → insert/update            │
│  • get: hash → index → find by equals()         │
│  • Resize when size > capacity × loadFactor     │
│                                                  │
│  COLLISION:                                      │
│  • Same bucket via linked list                   │
│  • > 8 nodes → Red-Black Tree (O(log n))        │
│  • < 6 nodes → back to linked list              │
│                                                  │
│  CONTRACT:                                       │
│  • equals() == true → hashCode() must match      │
│  • Always override both together                 │
│                                                  │
│  HASHSET = HashMap with dummy values             │
│                                                  │
└──────────────────────────────────────────────────┘
```

---

[← HashMap & HashSet](./README.md) | [Problems →](./02-problems.md)
