# Bit Manipulation

> Working directly with the binary representation of numbers for clever, efficient solutions.

[← Recursion](./02-recursion.md) | [Arrays →](../01-arrays/)

---

## Table of Contents

1. [ELI10: What Is Bit Manipulation?](#eli10-what-is-bit-manipulation)
2. [Real-Life Analogy](#real-life-analogy)
3. [Why Bit Manipulation Exists](#why-bit-manipulation-exists)
4. [Where It's Used in Real Software](#where-its-used-in-real-software)
5. [Binary Number System Refresher](#binary-number-system-refresher)
6. [Bitwise Operators](#bitwise-operators)
7. [Common Bit Tricks](#common-bit-tricks)
8. [Classic Problems](#classic-problems)
9. [Interview Tips](#interview-tips)
10. [Practice Problems](#practice-problems)
11. [Summary](#summary)

---

## ELI10: What Is Bit Manipulation?

Computers store everything as 0s and 1s (bits). Normally, we work with numbers like 5, 10, 42. But sometimes, it's faster and cleverer to work directly with their binary form.

```
Number 5 in binary: 0 0 0 0 0 1 0 1
Number 3 in binary: 0 0 0 0 0 0 1 1
```

Bit manipulation = doing math directly on these 0s and 1s.

It's like knowing a secret shortcut that makes certain problems trivially easy.

---

## Real-Life Analogy

**Light switches in a room:**

Imagine 8 light switches on a panel. Each switch is either ON (1) or OFF (0).

```
Switch:     8  7  6  5  4  3  2  1
State:      0  0  1  0  0  1  1  0
            OFF OFF ON OFF OFF ON ON OFF
```

- **AND** (&): Both switches must be ON for result to be ON
- **OR** (|): At least one switch must be ON
- **XOR** (^): Exactly one switch must be ON (not both)
- **NOT** (~): Flip all switches
- **Shift** (<<, >>): Slide all switches left or right

---

## Why Bit Manipulation Exists

1. **Speed** — Bit operations are the fastest operations a CPU can do (single clock cycle)
2. **Space** — Can store 32/64 boolean values in a single int/long
3. **Clever solutions** — Some problems have elegant bit-based solutions (XOR trick for finding unique element)
4. **Interview favorite** — Shows deep understanding of how computers work

---

## Where It's Used in Real Software

| Use Case | How Bits Are Used |
|----------|-------------------|
| Permissions (Unix file: rwx) | Each permission is a bit flag |
| Network subnet masks | AND with IP address |
| Feature flags | Each bit = one feature toggle |
| Graphics/Colors | RGB values manipulated with shifts |
| Cryptography | XOR is fundamental to encryption |
| Compression | Huffman coding works at bit level |
| Game state | Chessboard positions stored as 64-bit numbers |
| Bloom filters | Bit arrays for probabilistic set membership |

---

## Binary Number System Refresher

### Decimal to Binary

```
Decimal 13:
13 ÷ 2 = 6 remainder 1  ↑
 6 ÷ 2 = 3 remainder 0  ↑
 3 ÷ 2 = 1 remainder 1  ↑
 1 ÷ 2 = 0 remainder 1  ↑

Read remainders bottom-up: 1101

Verify: 1×8 + 1×4 + 0×2 + 1×1 = 8 + 4 + 0 + 1 = 13 ✓
```

### Powers of 2 — Memorize These

```
2⁰ = 1        (binary: 0000 0001)
2¹ = 2        (binary: 0000 0010)
2² = 4        (binary: 0000 0100)
2³ = 8        (binary: 0000 1000)
2⁴ = 16       (binary: 0001 0000)
2⁵ = 32       (binary: 0010 0000)
2⁶ = 64       (binary: 0100 0000)
2⁷ = 128      (binary: 1000 0000)
2⁸ = 256
2⁹ = 512
2¹⁰ = 1024    (~1 thousand)
2²⁰ = 1048576 (~1 million)
2³⁰ ≈ 1 billion
2³¹ - 1 = Integer.MAX_VALUE (2,147,483,647)
```

### Two's Complement (Negative Numbers)

Java uses **two's complement** for negative numbers:
- Flip all bits, then add 1

```
 5 in binary: 0000 0101
-5 in binary: 1111 1011
              (flip all → 1111 1010, add 1 → 1111 1011)
```

**Key insight:** The leftmost bit is the sign bit (0 = positive, 1 = negative).

---

## Bitwise Operators

### AND (&) — Both bits must be 1

```
  5 = 0101
& 3 = 0011
---------
  1 = 0001

Only the rightmost bit is 1 in BOTH numbers.
```

**Use cases:** Check if a bit is set, clear bits, masking.

---

### OR (|) — At least one bit must be 1

```
  5 = 0101
| 3 = 0011
---------
  7 = 0111

Any position where EITHER has 1.
```

**Use cases:** Set a bit, combine flags.

---

### XOR (^) — Exactly one bit must be 1

```
  5 = 0101
^ 3 = 0011
---------
  6 = 0110

Positions where bits DIFFER.
```

**Use cases:** Toggle bits, find unique element, swap without temp.

**XOR Properties (CRITICAL for interviews):**
```
a ^ 0 = a        (XOR with 0 gives same number)
a ^ a = 0        (XOR with itself gives 0)
a ^ b ^ a = b    (XOR is self-inverse)
a ^ b = b ^ a    (commutative)
(a ^ b) ^ c = a ^ (b ^ c)  (associative)
```

---

### NOT (~) — Flip all bits

```
  5 = 0000 0101
~ 5 = 1111 1010  (which is -6 in two's complement)

Rule: ~n = -(n+1)
```

---

### Left Shift (<<) — Shift bits left, fill with 0

```
5 << 1:
  0101 → 1010 = 10    (5 × 2 = 10)

5 << 2:
  0101 → 10100 = 20   (5 × 4 = 20)

Left shift by k = multiply by 2^k
```

---

### Right Shift (>>) — Shift bits right

```
20 >> 1:
  10100 → 01010 = 10   (20 ÷ 2 = 10)

20 >> 2:
  10100 → 00101 = 5    (20 ÷ 4 = 5)

Right shift by k = divide by 2^k (floor)
```

**Note:** `>>` preserves sign (arithmetic shift). `>>>` fills with 0 (logical shift).

---

### Operator Summary Table

| Operator | Name | Result bit = 1 when... |
|----------|------|------------------------|
| & | AND | Both input bits are 1 |
| \| | OR | At least one input bit is 1 |
| ^ | XOR | Exactly one input bit is 1 |
| ~ | NOT | Input bit is 0 |
| << | Left Shift | Multiply by 2^k |
| >> | Right Shift | Divide by 2^k (preserves sign) |
| >>> | Unsigned Right Shift | Divide by 2^k (fills with 0) |

---

## Common Bit Tricks

### 1. Check if number is even/odd

```java
// Last bit is 0 → even, 1 → odd
boolean isOdd = (n & 1) == 1;
boolean isEven = (n & 1) == 0;

// Why? Any odd number's last bit is 1:
// 3 = 011, 5 = 101, 7 = 111
// Any even number's last bit is 0:
// 2 = 010, 4 = 100, 6 = 110
```

### 2. Check if number is power of 2

```java
// Power of 2 has exactly ONE bit set: 1, 2, 4, 8, 16...
// 8  = 1000
// 7  = 0111
// 8 & 7 = 0000 → It's a power of 2!

boolean isPowerOf2 = n > 0 && (n & (n - 1)) == 0;
```

**Visualization:**
```
n = 16:  10000
n-1 = 15: 01111
n & (n-1): 00000 → Power of 2 ✓

n = 12:  1100
n-1 = 11: 1011
n & (n-1): 1000 → NOT power of 2 ✗
```

### 3. Count set bits (number of 1s)

```java
public int countSetBits(int n) {
    int count = 0;
    while (n != 0) {
        n = n & (n - 1); // removes the lowest set bit
        count++;
    }
    return count;
}
// Also available as: Integer.bitCount(n)
```

**How `n & (n-1)` removes lowest set bit:**
```
n = 12:     1100
n-1 = 11:   1011
n & (n-1):  1000  ← rightmost 1 removed!

n = 8:      1000
n-1 = 7:    0111
n & (n-1):  0000  ← rightmost 1 removed!
```

### 4. Get/Set/Clear a specific bit

```java
// Get bit at position i (0-indexed from right)
boolean getBit = ((n >> i) & 1) == 1;

// Set bit at position i (make it 1)
int setBit = n | (1 << i);

// Clear bit at position i (make it 0)
int clearBit = n & ~(1 << i);

// Toggle bit at position i (flip it)
int toggleBit = n ^ (1 << i);
```

**Visualization (n = 13 = 1101, i = 1):**
```
Get bit 1:   1101 >> 1 = 0110, & 1 = 0 (bit 1 is 0)
Set bit 1:   1101 | 0010 = 1111 = 15
Clear bit 2: 1101 & ~(0100) = 1101 & 1011 = 1001 = 9
Toggle bit 0: 1101 ^ 0001 = 1100 = 12
```

### 5. Swap two numbers without temp variable

```java
a = a ^ b;
b = a ^ b;  // (a^b)^b = a
a = a ^ b;  // (a^b)^a = b
```

### 6. Find the only non-duplicate (Single Number)

```java
// Given array where every element appears twice EXCEPT one.
// XOR all elements. Pairs cancel out, leaving the single one.
public int singleNumber(int[] nums) {
    int result = 0;
    for (int num : nums) {
        result ^= num;
    }
    return result;
}

// Example: [4, 1, 2, 1, 2]
// 4 ^ 1 ^ 2 ^ 1 ^ 2
// = 4 ^ (1^1) ^ (2^2)
// = 4 ^ 0 ^ 0
// = 4
```

---

## Classic Problems

### Problem 1: Single Number (LeetCode 136)

**Problem:** Every element appears twice except one. Find it.

```java
public int singleNumber(int[] nums) {
    int result = 0;
    for (int num : nums) {
        result ^= num; // pairs cancel out
    }
    return result;
}
// Time: O(n), Space: O(1)
```

---

### Problem 2: Number of 1 Bits (LeetCode 191)

**Problem:** Count the number of 1 bits in an integer.

```java
public int hammingWeight(int n) {
    int count = 0;
    while (n != 0) {
        n &= (n - 1); // remove lowest set bit
        count++;
    }
    return count;
}
// Time: O(number of set bits), Space: O(1)
```

---

### Problem 3: Reverse Bits (LeetCode 190)

**Problem:** Reverse all 32 bits of a number.

```java
public int reverseBits(int n) {
    int result = 0;
    for (int i = 0; i < 32; i++) {
        result <<= 1;        // make room for next bit
        result |= (n & 1);   // add last bit of n to result
        n >>= 1;             // remove last bit from n
    }
    return result;
}
```

**Dry run (simplified 8-bit: n = 0000 1011 = 11):**
```
i=0: result=0, n&1=1, result=1, n=0000 0101
i=1: result=10, n&1=1, result=11, n=0000 0010
i=2: result=110, n&1=0, result=110, n=0000 0001
i=3: result=1100, n&1=1, result=1101, n=0000 0000
... (remaining bits are 0)
Final: 1101 0000 = 208
```

---

### Problem 4: Power of Two (LeetCode 231)

```java
public boolean isPowerOfTwo(int n) {
    return n > 0 && (n & (n - 1)) == 0;
}
```

---

### Problem 5: Missing Number (LeetCode 268)

**Problem:** Array contains n distinct numbers from 0 to n. Find the missing one.

```java
// XOR approach — O(n) time, O(1) space
public int missingNumber(int[] nums) {
    int xor = nums.length; // start with n
    for (int i = 0; i < nums.length; i++) {
        xor ^= i ^ nums[i]; // XOR with index and value
    }
    return xor;
}

// Why it works:
// [0,1,3] (missing 2), n=3
// xor = 3 ^ (0^0) ^ (1^1) ^ (2^3)
// = 3 ^ 0 ^ 0 ^ 2 ^ 3
// = (3^3) ^ (0^0) ^ (1^1) ^ 2
// = 0 ^ 0 ^ 0 ^ 2
// = 2 ✓
```

---

### Problem 6: Subsets using Bits (LeetCode 78)

**Insight:** For n elements, there are 2ⁿ subsets. Each subset can be represented by a binary number where bit i indicates whether element i is included.

```java
public List<List<Integer>> subsets(int[] nums) {
    List<List<Integer>> result = new ArrayList<>();
    int n = nums.length;
    
    // Iterate from 0 to 2^n - 1
    for (int mask = 0; mask < (1 << n); mask++) {
        List<Integer> subset = new ArrayList<>();
        for (int i = 0; i < n; i++) {
            if ((mask & (1 << i)) != 0) { // bit i is set
                subset.add(nums[i]);
            }
        }
        result.add(subset);
    }
    return result;
}

// For nums = [a, b, c]:
// mask = 000 → []
// mask = 001 → [a]
// mask = 010 → [b]
// mask = 011 → [a, b]
// mask = 100 → [c]
// mask = 101 → [a, c]
// mask = 110 → [b, c]
// mask = 111 → [a, b, c]
```

---

## Interview Tips

1. **XOR is your best friend** — Whenever you see "find the element that appears once/odd times," think XOR.
2. **n & (n-1) removes the lowest set bit** — Use for counting bits and checking power of 2.
3. **Know the limits:**
   - `int` = 32 bits → range: -2³¹ to 2³¹-1
   - `long` = 64 bits → range: -2⁶³ to 2⁶³-1
4. **Mention bit manipulation proactively** — It shows you think about efficiency.
5. **Watch for overflow** — Shifting left by 31+ positions on int is undefined behavior in some languages (Java wraps).
6. **Don't force it** — Only use bits when it makes the solution cleaner or faster.

---

## Practice Problems

| # | Problem | Concept |
|---|---------|---------|
| 1 | Single Number (LC 136) | XOR |
| 2 | Number of 1 Bits (LC 191) | n & (n-1) |
| 3 | Power of Two (LC 231) | n & (n-1) |
| 4 | Reverse Bits (LC 190) | Bit extraction |
| 5 | Missing Number (LC 268) | XOR |
| 6 | Counting Bits (LC 338) | DP + bits |
| 7 | Subsets (LC 78) | Bit masking |
| 8 | Single Number II (LC 137) | Bit counting |
| 9 | Bitwise AND of Range (LC 201) | Common prefix |
| 10 | Total Hamming Distance (LC 477) | Bit by bit |

---

## Summary

```
┌──────────────────────────────────────────────────┐
│           BIT MANIPULATION CHEAT SHEET           │
├──────────────────────────────────────────────────┤
│                                                  │
│  OPERATORS:                                      │
│  & (AND)  — both 1 → 1                          │
│  | (OR)   — at least one 1 → 1                  │
│  ^ (XOR)  — exactly one 1 → 1                   │
│  ~ (NOT)  — flip all bits                        │
│  << (left shift)  — multiply by 2^k             │
│  >> (right shift) — divide by 2^k               │
│                                                  │
│  KEY TRICKS:                                     │
│  • n & 1       → check odd/even                 │
│  • n & (n-1)   → remove lowest set bit          │
│  • n & (n-1)==0 → check power of 2              │
│  • a ^ a = 0   → pairs cancel                   │
│  • a ^ 0 = a   → identity                       │
│  • 1 << i      → bit mask for position i        │
│                                                  │
│  INTERVIEW SIGNALS:                              │
│  • "Find unique element" → XOR                   │
│  • "Count bits" → n & (n-1) loop                │
│  • "All subsets" → bit masking                   │
│  • "Power of 2" → n & (n-1) == 0               │
│  • "Missing number" → XOR                        │
│                                                  │
└──────────────────────────────────────────────────┘
```

---

[← Recursion](./02-recursion.md) | [Arrays →](../01-arrays/)
