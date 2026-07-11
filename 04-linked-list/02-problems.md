# Linked List Problems & Patterns

> The classic problems that test your pointer manipulation skills.

[← Fundamentals](./01-fundamentals.md) | [Stack →](../05-stack/)

---

## Table of Contents

1. [Reverse a Linked List](#1-reverse-a-linked-list)
2. [Detect Cycle (Floyd's Algorithm)](#2-detect-cycle)
3. [Find Middle Node](#3-find-middle-node)
4. [Merge Two Sorted Lists](#4-merge-two-sorted-lists)
5. [Remove Nth Node From End](#5-remove-nth-node-from-end)
6. [Palindrome Linked List](#6-palindrome-linked-list)
7. [Intersection of Two Lists](#7-intersection-of-two-lists)
8. [Reorder List](#8-reorder-list)
9. [Add Two Numbers](#9-add-two-numbers)
10. [Pattern Summary](#pattern-summary)

---

## 1. Reverse a Linked List

**LeetCode 206 — Easy (But CRITICAL — must solve in your sleep)**

### Visualization

```
Original:  1 → 2 → 3 → 4 → 5 → null

Step 1:    null ← 1    2 → 3 → 4 → 5 → null
           prev  curr  next

Step 2:    null ← 1 ← 2    3 → 4 → 5 → null
                  prev curr next

Step 3:    null ← 1 ← 2 ← 3    4 → 5 → null
                       prev curr next

Step 4:    null ← 1 ← 2 ← 3 ← 4    5 → null
                            prev curr next

Step 5:    null ← 1 ← 2 ← 3 ← 4 ← 5
                                 prev curr=null → STOP

Result:    5 → 4 → 3 → 2 → 1 → null
```

### Iterative — O(n) time, O(1) space

```java
public ListNode reverseList(ListNode head) {
    ListNode prev = null;
    ListNode curr = head;
    
    while (curr != null) {
        ListNode next = curr.next;  // save next
        curr.next = prev;           // reverse pointer
        prev = curr;                // advance prev
        curr = next;                // advance curr
    }
    
    return prev; // prev is new head
}
```

### Recursive — O(n) time, O(n) space

```java
public ListNode reverseList(ListNode head) {
    if (head == null || head.next == null) return head;
    
    ListNode newHead = reverseList(head.next); // reverse the rest
    head.next.next = head;  // make next node point back to me
    head.next = null;       // remove my forward pointer
    
    return newHead;
}
```

### Reverse Between Positions (LeetCode 92)

```java
public ListNode reverseBetween(ListNode head, int left, int right) {
    ListNode dummy = new ListNode(0);
    dummy.next = head;
    ListNode prev = dummy;
    
    // Move to position before left
    for (int i = 1; i < left; i++) prev = prev.next;
    
    // Reverse from left to right
    ListNode curr = prev.next;
    for (int i = 0; i < right - left; i++) {
        ListNode next = curr.next;
        curr.next = next.next;
        next.next = prev.next;
        prev.next = next;
    }
    
    return dummy.next;
}
```

---

## 2. Detect Cycle

**LeetCode 141/142 — Floyd's Cycle Detection (Tortoise and Hare)**

### ELI10
Imagine two runners on a circular track. The fast runner (2 steps) will eventually lap the slow runner (1 step). If there's no loop, the fast runner reaches the end.

### Visualization

```
1 → 2 → 3 → 4 → 5
              ↑       ↓
              8 ← 7 ← 6

Slow: 1, 2, 3, 4, 5, 6, 7, 8, 3, 4, 5...
Fast: 1, 3, 5, 7, 3, 5, 7, 3, 5...

They meet at node 5 (or 7, depending on start)
```

### Detect if Cycle Exists (LeetCode 141)

```java
public boolean hasCycle(ListNode head) {
    ListNode slow = head, fast = head;
    
    while (fast != null && fast.next != null) {
        slow = slow.next;       // 1 step
        fast = fast.next.next;  // 2 steps
        
        if (slow == fast) return true; // they met → cycle!
    }
    
    return false; // fast reached end → no cycle
}
```

### Find Cycle Start (LeetCode 142)

**Mathematical proof:** After meeting, move one pointer to head. Both move 1 step. They meet at cycle start.

```java
public ListNode detectCycle(ListNode head) {
    ListNode slow = head, fast = head;
    
    // Phase 1: Detect cycle
    while (fast != null && fast.next != null) {
        slow = slow.next;
        fast = fast.next.next;
        
        if (slow == fast) {
            // Phase 2: Find start
            ListNode start = head;
            while (start != slow) {
                start = start.next;
                slow = slow.next;
            }
            return start; // cycle begins here
        }
    }
    
    return null; // no cycle
}
```

---

## 3. Find Middle Node

**LeetCode 876 — Easy**

**Trick:** Slow pointer moves 1 step, fast moves 2 steps. When fast reaches end, slow is at middle.

```
1 → 2 → 3 → 4 → 5
S       
F

1 → 2 → 3 → 4 → 5
    S       
        F

1 → 2 → 3 → 4 → 5
        S           ← MIDDLE
                F (at end)
```

```java
public ListNode middleNode(ListNode head) {
    ListNode slow = head, fast = head;
    
    while (fast != null && fast.next != null) {
        slow = slow.next;
        fast = fast.next.next;
    }
    
    return slow; // for even length, returns second middle
}
```

---

## 4. Merge Two Sorted Lists

**LeetCode 21 — Easy**

### Visualization

```
l1: 1 → 3 → 5
l2: 2 → 4 → 6

Compare heads, take smaller:
Result: 1 → 2 → 3 → 4 → 5 → 6
```

```java
public ListNode mergeTwoLists(ListNode l1, ListNode l2) {
    ListNode dummy = new ListNode(0);
    ListNode curr = dummy;
    
    while (l1 != null && l2 != null) {
        if (l1.val <= l2.val) {
            curr.next = l1;
            l1 = l1.next;
        } else {
            curr.next = l2;
            l2 = l2.next;
        }
        curr = curr.next;
    }
    
    curr.next = (l1 != null) ? l1 : l2; // attach remaining
    return dummy.next;
}
```

**Time:** O(n + m), **Space:** O(1)

---

## 5. Remove Nth Node From End

**LeetCode 19 — Medium**

**Trick:** Use two pointers spaced `n` apart. When fast reaches end, slow is at the target.

```
Remove 2nd from end: [1, 2, 3, 4, 5] → [1, 2, 3, 5]

    fast moves n+1 steps ahead first:
    dummy → 1 → 2 → 3 → 4 → 5 → null
    S                   F
    
    Then both move together until fast=null:
    dummy → 1 → 2 → 3 → 4 → 5 → null
                   S              F
    
    slow.next = slow.next.next (skip node 4)
```

```java
public ListNode removeNthFromEnd(ListNode head, int n) {
    ListNode dummy = new ListNode(0);
    dummy.next = head;
    ListNode fast = dummy, slow = dummy;
    
    // Move fast n+1 steps ahead
    for (int i = 0; i <= n; i++) {
        fast = fast.next;
    }
    
    // Move both until fast reaches end
    while (fast != null) {
        slow = slow.next;
        fast = fast.next;
    }
    
    slow.next = slow.next.next; // delete target
    return dummy.next;
}
```

---

## 6. Palindrome Linked List

**LeetCode 234 — Easy**

**Approach:** Find middle → Reverse second half → Compare both halves.

```java
public boolean isPalindrome(ListNode head) {
    // Step 1: Find middle
    ListNode slow = head, fast = head;
    while (fast != null && fast.next != null) {
        slow = slow.next;
        fast = fast.next.next;
    }
    
    // Step 2: Reverse second half
    ListNode secondHalf = reverse(slow);
    
    // Step 3: Compare
    ListNode firstHalf = head;
    while (secondHalf != null) {
        if (firstHalf.val != secondHalf.val) return false;
        firstHalf = firstHalf.next;
        secondHalf = secondHalf.next;
    }
    
    return true;
}

private ListNode reverse(ListNode head) {
    ListNode prev = null;
    while (head != null) {
        ListNode next = head.next;
        head.next = prev;
        prev = head;
        head = next;
    }
    return prev;
}
```

**Time:** O(n), **Space:** O(1)

---

## 7. Intersection of Two Lists

**LeetCode 160 — Easy**

**Trick:** Two pointers traversing both lists. When one reaches end, redirect to other list's head. They meet at intersection.

```
A:     a1 → a2 ┐
                → c1 → c2 → c3
B: b1 → b2 → b3 ┘

Pointer A path: a1 → a2 → c1 → c2 → c3 → b1 → b2 → b3 → c1
Pointer B path: b1 → b2 → b3 → c1 → c2 → c3 → a1 → a2 → c1
                                                           ↑ MEET!
```

```java
public ListNode getIntersectionNode(ListNode headA, ListNode headB) {
    ListNode a = headA, b = headB;
    
    while (a != b) {
        a = (a == null) ? headB : a.next;
        b = (b == null) ? headA : b.next;
    }
    
    return a; // either intersection node or null
}
```

**Why it works:** Both pointers travel the same total distance (lenA + lenB), so they align at the intersection.

---

## 8. Reorder List

**LeetCode 143 — Medium**

**Problem:** L0 → L1 → ... → Ln becomes L0 → Ln → L1 → Ln-1 → L2 → Ln-2 → ...

**Approach:** Find middle → Reverse second half → Merge alternating.

```java
public void reorderList(ListNode head) {
    if (head == null || head.next == null) return;
    
    // Step 1: Find middle
    ListNode slow = head, fast = head;
    while (fast.next != null && fast.next.next != null) {
        slow = slow.next;
        fast = fast.next.next;
    }
    
    // Step 2: Reverse second half
    ListNode second = reverse(slow.next);
    slow.next = null; // cut first half
    
    // Step 3: Merge alternating
    ListNode first = head;
    while (second != null) {
        ListNode tmp1 = first.next, tmp2 = second.next;
        first.next = second;
        second.next = tmp1;
        first = tmp1;
        second = tmp2;
    }
}
```

---

## 9. Add Two Numbers

**LeetCode 2 — Medium**

**Problem:** Numbers stored in reverse order in linked lists. Add them.

```
l1: 2 → 4 → 3  (represents 342)
l2: 5 → 6 → 4  (represents 465)
Out: 7 → 0 → 8  (represents 807)
```

```java
public ListNode addTwoNumbers(ListNode l1, ListNode l2) {
    ListNode dummy = new ListNode(0);
    ListNode curr = dummy;
    int carry = 0;
    
    while (l1 != null || l2 != null || carry != 0) {
        int sum = carry;
        if (l1 != null) { sum += l1.val; l1 = l1.next; }
        if (l2 != null) { sum += l2.val; l2 = l2.next; }
        
        carry = sum / 10;
        curr.next = new ListNode(sum % 10);
        curr = curr.next;
    }
    
    return dummy.next;
}
```

---

## 10. Pattern Summary

```
┌──────────────────────────────────────────────────────────┐
│           LINKED LIST PATTERNS                            │
├──────────────────────────────────────────────────────────┤
│                                                          │
│  REVERSE:                                                │
│  • Iterative: prev/curr/next three-pointer dance         │
│  • Recursive: reverse rest, then fix current             │
│                                                          │
│  TWO POINTERS (SLOW/FAST):                               │
│  • Find middle: slow=1, fast=2                           │
│  • Detect cycle: slow=1, fast=2 → they meet             │
│  • Kth from end: fast goes K ahead first                 │
│                                                          │
│  DUMMY NODE:                                             │
│  • When head might change                                │
│  • When building a new list                              │
│  • Merge operations                                      │
│                                                          │
│  COMMON COMBOS:                                          │
│  • Find middle + Reverse + Compare = Palindrome          │
│  • Find middle + Reverse + Merge = Reorder               │
│  • Two list traverse + redirect = Intersection           │
│                                                          │
│  EDGE CASES: null, single node, two nodes, cycle         │
│                                                          │
└──────────────────────────────────────────────────────────┘
```

---

[← Fundamentals](./01-fundamentals.md) | [Stack →](../05-stack/)
