# String Fundamentals

> In Java, strings are immutable objects backed by character arrays. Understanding this is critical for interviews.

[← Strings](./README.md) | [Techniques & Problems →](./02-techniques-and-problems.md)

---

## Table of Contents

1. [ELI10: What Is a String?](#eli10-what-is-a-string)
2. [Real-Life Analogy](#real-life-analogy)
3. [Java String Internals](#java-string-internals)
4. [String Pool](#string-pool)
5. [String vs StringBuilder vs StringBuffer](#string-vs-stringbuilder-vs-stringbuffer)
6. [Common Operations & Their Complexity](#common-operations--their-complexity)
7. [Character Operations](#character-operations)
8. [Common Interview Questions About Strings](#common-interview-questions-about-strings)
9. [Summary](#summary)

---

## ELI10: What Is a String?

A string is just a sequence of characters — letters, numbers, symbols. "Hello" is a string of 5 characters.

In Java, once you create a string, **you cannot change it**. If you "modify" a string, Java actually creates a brand new string. The old one still exists in memory until garbage collected.

---

## Real-Life Analogy

Think of a string like a **printed sign**.

- You can **read** it (access characters)
- You can **copy** it and modify the copy
- But you **cannot erase letters** on the original sign
- To "change" it, you print a **new sign**

This is **immutability** — the core concept of Java Strings.

---

## Java String Internals

### Memory Representation

```java
String s = "Hello";
```

```
Stack:                    Heap:
┌─────┐                  ┌───────────────────────┐
│  s  ────────────────────→ String Object         │
└─────┘                  │  value: char[]         │
                         │  ┌───┬───┬───┬───┬───┐│
                         │  │ H │ e │ l │ l │ o ││
                         │  └───┴───┴───┴───┴───┘│
                         │  hash: 0 (calculated   │
                         │         lazily)        │
                         └───────────────────────┘
```

**Note:** Since Java 9, strings use `byte[]` internally (compact strings) instead of `char[]` for ASCII-only strings (saves memory).

### Immutability in Action

```java
String s = "Hello";
s.concat(" World");  // Returns NEW string, original unchanged!
System.out.println(s); // Still "Hello"!

// Correct way:
s = s.concat(" World"); // Now s points to new string "Hello World"
```

### Why Immutable?

| Reason | Explanation |
|--------|-------------|
| Thread safety | Can be shared between threads without locks |
| String Pool | Same literal can be reused (saves memory) |
| Security | Used in class loading, network connections — must not change |
| Hashing | hashCode can be cached (used in HashMap keys) |

---

## String Pool

Java maintains a **String Pool** (in heap, since Java 7) to avoid creating duplicate string objects.

```java
String s1 = "Hello";       // Goes into pool
String s2 = "Hello";       // Reuses same object from pool
String s3 = new String("Hello"); // New object on heap (NOT from pool)

System.out.println(s1 == s2);     // true  (same reference)
System.out.println(s1 == s3);     // false (different objects)
System.out.println(s1.equals(s3)); // true  (same content)
```

```
String Pool (Heap):        Heap:
┌─────────────────┐       ┌─────────────────┐
│  "Hello" ←──── s1, s2   │ new String ← s3 │
└─────────────────┘       │ value: "Hello"   │
                          └─────────────────┘
```

### Interview Rule
**Always use `.equals()` for string comparison, never `==`.**

`==` compares references (memory addresses). `.equals()` compares content.

---

## String vs StringBuilder vs StringBuffer

| Feature | String | StringBuilder | StringBuffer |
|---------|--------|---------------|--------------|
| Mutability | Immutable | Mutable | Mutable |
| Thread-safe | Yes (immutable) | No | Yes (synchronized) |
| Performance | Slow for concatenation | Fast | Slower than StringBuilder |
| Use when | Small, fixed strings | Building strings in loops | Multi-threaded string building |

### The O(n²) Trap

```java
// BAD — O(n²) because each + creates a new String
String result = "";
for (int i = 0; i < n; i++) {
    result += i; // Creates new string each iteration!
}
// "0" → "01" → "012" → ... copies grow each time

// GOOD — O(n) with StringBuilder
StringBuilder sb = new StringBuilder();
for (int i = 0; i < n; i++) {
    sb.append(i); // Modifies internal buffer
}
String result = sb.toString();
```

**Why O(n²)?** Each `+=` copies the entire existing string plus the new character. Total work: 1 + 2 + 3 + ... + n = n(n+1)/2 = O(n²).

### StringBuilder Common Operations

```java
StringBuilder sb = new StringBuilder();
sb.append("Hello");           // Add to end
sb.insert(0, "Say ");         // Insert at position
sb.delete(0, 4);              // Delete range [start, end)
sb.reverse();                 // Reverse in place
sb.charAt(0);                 // Get character
sb.setCharAt(0, 'h');         // Set character
sb.length();                  // Current length
sb.toString();                // Convert to String
```

---

## Common Operations & Their Complexity

| Operation | Method | Time |
|-----------|--------|------|
| Get length | `s.length()` | O(1) |
| Get char at index | `s.charAt(i)` | O(1) |
| Substring | `s.substring(start, end)` | O(n) since Java 7u6 |
| Concatenation | `s1 + s2` | O(n + m) |
| Compare | `s1.equals(s2)` | O(n) |
| Search | `s.indexOf("abc")` | O(n × m) |
| Replace | `s.replace('a', 'b')` | O(n) |
| Split | `s.split(",")` | O(n) |
| Trim | `s.trim()` | O(n) |
| To char array | `s.toCharArray()` | O(n) |
| Contains | `s.contains("abc")` | O(n × m) |

### Important Java String Methods

```java
String s = "Hello World";

// Basics
s.length();              // 11
s.charAt(0);             // 'H'
s.isEmpty();             // false
s.isBlank();             // false (Java 11+, checks whitespace)

// Comparison
s.equals("Hello World"); // true
s.equalsIgnoreCase("hello world"); // true
s.compareTo("Apple");    // positive (H > A)

// Searching
s.indexOf('o');          // 4 (first occurrence)
s.lastIndexOf('o');      // 7
s.contains("World");     // true
s.startsWith("He");      // true
s.endsWith("ld");        // true

// Transformation (all return NEW strings)
s.toLowerCase();         // "hello world"
s.toUpperCase();         // "HELLO WORLD"
s.trim();                // removes leading/trailing whitespace
s.strip();               // Java 11+, Unicode-aware trim
s.replace('l', 'L');     // "HeLLo WorLd"
s.substring(0, 5);       // "Hello"
s.split(" ");            // ["Hello", "World"]

// Conversion
String.valueOf(42);      // "42"
Integer.parseInt("42");  // 42
s.toCharArray();         // char[] {'H','e','l','l','o',...}
```

---

## Character Operations

Characters are essential for string problems. Know these:

```java
char c = 'A';

// Checks
Character.isLetter(c);       // true
Character.isDigit(c);        // false
Character.isLetterOrDigit(c); // true
Character.isWhitespace(' '); // true
Character.isUpperCase(c);    // true
Character.isLowerCase(c);    // false

// Conversions
Character.toLowerCase('A');  // 'a'
Character.toUpperCase('a');  // 'A'

// ASCII tricks (faster than Character methods in interviews)
int val = c - 'A';          // 0 (position in alphabet)
char letter = (char)('a' + 2); // 'c'
boolean isUpper = c >= 'A' && c <= 'Z';
boolean isLower = c >= 'a' && c <= 'z';
boolean isDigit = c >= '0' && c <= '9';

// Frequency array using ASCII
int[] freq = new int[26];  // for lowercase letters
freq[c - 'a']++;           // increment count for character c
```

---

## Common Interview Questions About Strings

### Q: Why are Strings immutable in Java?
**A:** Security (used in class loading, URLs), thread safety (no synchronization needed), String Pool optimization (safe to share), and caching (hashCode computed once).

### Q: What is the String Pool?
**A:** A special memory region where Java stores one copy of each string literal. When you write `"Hello"` twice, both variables point to the same object.

### Q: `String s = "abc"` vs `String s = new String("abc")`?
**A:** The first checks the pool and reuses existing object. The second always creates a new object on the heap (the literal "abc" is also put in the pool, so up to 2 objects created).

### Q: How many objects created by `String s = new String("abc")`?
**A:** Up to 2 — one in the pool ("abc" literal) and one on the heap (new String). If "abc" already exists in pool, then just 1 new object.

### Q: When to use StringBuilder vs String?
**A:** Use StringBuilder when building strings in loops or doing many modifications. Use String for fixed/small strings. In interviews, always use StringBuilder for string building.

---

## Summary

```
┌──────────────────────────────────────────────────┐
│           STRING FUNDAMENTALS                     │
├──────────────────────────────────────────────────┤
│                                                  │
│  CORE FACTS:                                     │
│  • Strings are IMMUTABLE in Java                 │
│  • Every modification creates a NEW string       │
│  • Use StringBuilder in loops (avoid O(n²))      │
│  • Use .equals() not == for comparison           │
│                                                  │
│  COMPLEXITY:                                     │
│  • Access char: O(1)                             │
│  • Concatenation: O(n+m)                         │
│  • Substring: O(n) since Java 7u6               │
│  • Compare: O(n)                                 │
│                                                  │
│  INTERVIEW ESSENTIALS:                           │
│  • String Pool — literal reuse                   │
│  • char arithmetic: 'a'-'a'=0, 'z'-'a'=25      │
│  • int[26] for frequency counting                │
│  • StringBuilder for building                    │
│  • .toCharArray() for manipulation               │
│                                                  │
└──────────────────────────────────────────────────┘
```

---

[← Strings](./README.md) | [Techniques & Problems →](./02-techniques-and-problems.md)
