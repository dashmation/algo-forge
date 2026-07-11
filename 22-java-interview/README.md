# 22 — Java Interview Topics

> Java-specific concepts that come up in coding interviews and system design discussions.

[← LeetCode by Pattern](../21-leetcode-by-pattern/) | [Cheat Sheets →](../23-cheat-sheets/)

---

## Collections Framework

### Hierarchy
```
Iterable
  └── Collection
        ├── List: ArrayList, LinkedList, Vector
        ├── Set: HashSet, LinkedHashSet, TreeSet
        └── Queue: PriorityQueue, ArrayDeque
Map (separate): HashMap, LinkedHashMap, TreeMap, Hashtable, ConcurrentHashMap
```

### Choosing the Right Collection

| Need | Use | Why |
|------|-----|-----|
| Random access, dynamic size | ArrayList | O(1) get, O(1) amortized add |
| Frequent insert/delete at ends | LinkedList / ArrayDeque | O(1) at head/tail |
| Unique elements, fast lookup | HashSet | O(1) contains |
| Unique + sorted | TreeSet | O(log n) operations |
| Unique + insertion order | LinkedHashSet | O(1) + order |
| Key-value, fast lookup | HashMap | O(1) get/put |
| Key-value, sorted keys | TreeMap | O(log n), range queries |
| Key-value + insertion order | LinkedHashMap | O(1) + order, LRU cache |
| Thread-safe map | ConcurrentHashMap | Lock striping, high concurrency |
| Priority ordering | PriorityQueue | O(log n) insert/remove min |
| Stack | ArrayDeque | push/pop O(1) |
| Queue | ArrayDeque / LinkedList | offer/poll O(1) |

---

## HashMap Internals (Most Asked)

```
• Backed by array of Node<K,V>[] (buckets)
• Default capacity: 16, load factor: 0.75
• Index = hash(key) & (capacity - 1)
• Collision: linked list → Red-Black tree (> 8 nodes, Java 8+)
• Resize: doubles when size > capacity × loadFactor
• Key requirements: immutable, proper equals() + hashCode()
```

---

## equals() and hashCode()

```java
// Contract:
// 1. If a.equals(b) → a.hashCode() == b.hashCode() (MUST)
// 2. If hashCode differs → equals is false (MUST)
// 3. Same hashCode ≠ equals (collisions are OK)

@Override
public boolean equals(Object o) {
    if (this == o) return true;
    if (!(o instanceof MyClass other)) return false;
    return Objects.equals(field1, other.field1) && field2 == other.field2;
}

@Override
public int hashCode() {
    return Objects.hash(field1, field2);
}
```

---

## Comparable vs Comparator

```java
// Comparable: natural ordering (class implements it)
class Student implements Comparable<Student> {
    int age;
    public int compareTo(Student other) { return this.age - other.age; }
}
Collections.sort(students); // uses natural ordering

// Comparator: custom ordering (external)
students.sort((a, b) -> b.age - a.age);  // reverse by age
students.sort(Comparator.comparing(Student::getName)); // by name
students.sort(Comparator.comparingInt(Student::getAge)
                        .thenComparing(Student::getName)); // multi-field
```

---

## String Pool & Immutability

```java
String s1 = "hello";           // pool
String s2 = "hello";           // reuses from pool
String s3 = new String("hello"); // new heap object

s1 == s2;       // true (same pool reference)
s1 == s3;       // false (different objects)
s1.equals(s3);  // true (same content)

// WHY immutable?
// 1. Thread-safe without synchronization
// 2. String Pool can safely cache
// 3. hashCode can be cached (used as HashMap key)
// 4. Security (class loading, URLs)
```

---

## Generics

```java
// Type erasure: generics exist only at compile time
List<String> list = new ArrayList<>();
// At runtime it's just List (raw type)

// Bounded types
<T extends Comparable<T>> // T must implement Comparable
<? extends Number>        // any subclass of Number (producer)
<? super Integer>         // any superclass of Integer (consumer)

// PECS: Producer Extends, Consumer Super
```

---

## Exception Handling

```
Throwable
├── Error (don't catch: OutOfMemoryError, StackOverflowError)
└── Exception
    ├── Checked (must handle): IOException, SQLException
    └── RuntimeException (unchecked): NullPointerException, 
        ArrayIndexOutOfBoundsException, IllegalArgumentException

// Interview tip: Use specific exceptions, not generic Exception
// Custom exception:
class InsufficientFundsException extends RuntimeException {
    public InsufficientFundsException(String msg) { super(msg); }
}
```

---

## Multithreading Basics

```java
// Creating threads
Thread t = new Thread(() -> System.out.println("Hello"));
t.start();

// synchronized: one thread at a time
public synchronized void increment() { count++; }

// volatile: ensures visibility across threads
private volatile boolean running = true;

// Common interview topics:
// 1. Race condition: two threads modifying shared data
// 2. Deadlock: two threads waiting for each other's lock
// 3. Producer-Consumer: wait()/notify() or BlockingQueue
// 4. Thread pool: ExecutorService, Executors.newFixedThreadPool(n)
```

### ExecutorService

```java
ExecutorService executor = Executors.newFixedThreadPool(4);
Future<Integer> future = executor.submit(() -> computeResult());
int result = future.get(); // blocks until complete
executor.shutdown();
```

---

## Memory Model & Garbage Collection

```
JVM Memory:
┌─────────────────────────────────────┐
│  Method Area (class metadata, static)│
├─────────────────────────────────────┤
│  Heap (objects, arrays)              │
│  ├── Young Generation (Eden + S0/S1)│
│  └── Old Generation                 │
├─────────────────────────────────────┤
│  Stack (per thread: frames, locals)  │
├─────────────────────────────────────┤
│  Native Method Stack                 │
└─────────────────────────────────────┘

GC Types:
• Serial GC: single thread, small apps
• Parallel GC: multi-thread, throughput
• G1 GC: balanced, default since Java 9
• ZGC/Shenandoah: ultra-low pause
```

---

## Frequently Asked Java Questions

| Question | Key Answer |
|----------|-----------|
| String vs StringBuilder | Immutable vs mutable. SB for loops. |
| == vs equals() | == is reference, equals() is content |
| final vs finally vs finalize | keyword / exception block / GC (deprecated) |
| abstract vs interface | Can have state + single inheritance vs multiple contracts |
| ArrayList vs LinkedList | Random access vs insert/delete at ends |
| HashMap vs TreeMap | O(1) unordered vs O(log n) sorted |
| Checked vs Unchecked exceptions | Must handle vs runtime bugs |
| volatile vs synchronized | Visibility vs atomicity |
| Stack vs Heap memory | Thread-local frames vs shared objects |
| Why is String immutable? | Security, pool, threading, caching |
| What is autoboxing? | int ↔ Integer automatic conversion |
| Java pass by value? | Always. References are passed by value. |

---

## Java Streams (Interview Appropriate)

```java
// Filter + Map + Collect
List<String> result = names.stream()
    .filter(n -> n.length() > 3)
    .map(String::toUpperCase)
    .sorted()
    .collect(Collectors.toList());

// Reduce
int sum = numbers.stream().reduce(0, Integer::sum);

// GroupBy
Map<String, List<Employee>> byDept = employees.stream()
    .collect(Collectors.groupingBy(Employee::getDepartment));

// Interview use: show you know modern Java, but don't over-use in algorithm problems
```

---

## Java 17 Features Worth Knowing

```java
// Records (immutable data classes)
record Point(int x, int y) {}

// Pattern matching for instanceof
if (obj instanceof String s) { /* use s directly */ }

// Switch expressions
int result = switch (day) {
    case MON, TUE -> 1;
    case WED -> 2;
    default -> 0;
};

// Text blocks
String json = """
    {"name": "Java", "version": 17}
    """;

// Sealed classes
sealed interface Shape permits Circle, Rectangle {}
```

---

[← LeetCode by Pattern](../21-leetcode-by-pattern/) | [Cheat Sheets →](../23-cheat-sheets/)
