# Linked List Fundamentals

> A chain of nodes where each node points to the next. No contiguous memory needed.

[← Linked List](./README.md) | [Problems →](./02-problems.md)

---

## Table of Contents

1. [ELI10: What Is a Linked List?](#eli10-what-is-a-linked-list)
2. [Real-Life Analogy](#real-life-analogy)
3. [Types of Linked Lists](#types-of-linked-lists)
4. [Singly Linked List](#singly-linked-list)
5. [Doubly Linked List](#doubly-linked-list)
6. [Circular Linked List](#circular-linked-list)
7. [Java's LinkedList Class](#javas-linkedlist-class)
8. [When to Use / Not Use](#when-to-use--not-use)
9. [Summary](#summary)

---

## ELI10: What Is a Linked List?

Imagine a treasure hunt where each clue tells you where the NEXT clue is. You can't jump to clue #5 directly — you must follow clue 1 → 2 → 3 → 4 → 5.

Each "clue" is a **node** that holds:
1. Some **data** (the treasure info)
2. A **pointer** to the next clue (next node)

---

## Real-Life Analogy

| Analogy | Linked List Concept |
|---------|-------------------|
| Train cars coupled together | Each car (node) links to next |
| Scavenger hunt clues | Each clue points to next location |
| Conga line | Each person holds the next person's shoulders |
| Music playlist | Each song has "next song" reference |

---

## Types of Linked Lists

```
SINGLY LINKED LIST:
[data|next] → [data|next] → [data|next] → null

DOUBLY LINKED LIST:
null ← [prev|data|next] ↔ [prev|data|next] ↔ [prev|data|next] → null

CIRCULAR SINGLY:
[data|next] → [data|next] → [data|next] ─┐
     ↑                                     │
     └─────────────────────────────────────┘

CIRCULAR DOUBLY:
┌─ [prev|data|next] ↔ [prev|data|next] ↔ [prev|data|next] ─┐
└────────────────────────────────────────────────────────────┘
```

---

## Singly Linked List

### Node Definition

```java
class ListNode {
    int val;
    ListNode next;
    
    ListNode(int val) {
        this.val = val;
        this.next = null;
    }
}
```

### Memory Visualization

```
Stack:          Heap:
┌──────┐       ┌─────────────┐    ┌─────────────┐    ┌─────────────┐
│ head ────────→│ val: 1      │    │ val: 2      │    │ val: 3      │
└──────┘       │ next: ──────────→│ next: ──────────→│ next: null  │
               └─────────────┘    └─────────────┘    └─────────────┘
```

### Operations

#### Insert at Head — O(1)

```java
public ListNode insertAtHead(ListNode head, int val) {
    ListNode newNode = new ListNode(val);
    newNode.next = head;  // new node points to old head
    return newNode;       // new node IS the new head
}
```

```
Before: head → [1] → [2] → [3] → null
Insert 0 at head:
        newNode → [0] → [1] → [2] → [3] → null
        head = newNode
After:  head → [0] → [1] → [2] → [3] → null
```

#### Insert at Tail — O(n)

```java
public ListNode insertAtTail(ListNode head, int val) {
    ListNode newNode = new ListNode(val);
    if (head == null) return newNode;
    
    ListNode curr = head;
    while (curr.next != null) {  // traverse to last node
        curr = curr.next;
    }
    curr.next = newNode;
    return head;
}
```

#### Delete a Node — O(n)

```java
public ListNode deleteNode(ListNode head, int val) {
    // Edge case: delete head
    if (head == null) return null;
    if (head.val == val) return head.next;
    
    ListNode curr = head;
    while (curr.next != null && curr.next.val != val) {
        curr = curr.next;
    }
    
    if (curr.next != null) {
        curr.next = curr.next.next;  // skip the target node
    }
    return head;
}
```

```
Delete node with val=2:
Before: [1] → [2] → [3] → null
              curr.next = target
After:  [1] → [3] → null  (skipped [2])
```

#### Search — O(n)

```java
public boolean search(ListNode head, int target) {
    ListNode curr = head;
    while (curr != null) {
        if (curr.val == target) return true;
        curr = curr.next;
    }
    return false;
}
```

#### Traverse — O(n)

```java
public void printList(ListNode head) {
    ListNode curr = head;
    while (curr != null) {
        System.out.print(curr.val + " → ");
        curr = curr.next;
    }
    System.out.println("null");
}
```

---

## Doubly Linked List

### Node Definition

```java
class DoublyListNode {
    int val;
    DoublyListNode prev;
    DoublyListNode next;
    
    DoublyListNode(int val) {
        this.val = val;
    }
}
```

### Visualization

```
null ← [prev|1|next] ↔ [prev|2|next] ↔ [prev|3|next] → null
        head                                    tail
```

### Advantages Over Singly Linked List

| Operation | Singly | Doubly |
|-----------|--------|--------|
| Delete given node | O(n) — need prev | O(1) — has prev |
| Traverse backward | Impossible | O(n) |
| Insert before node | O(n) — need prev | O(1) — has prev |

### Insert in Doubly Linked List

```java
public void insertAfter(DoublyListNode node, int val) {
    DoublyListNode newNode = new DoublyListNode(val);
    newNode.next = node.next;
    newNode.prev = node;
    
    if (node.next != null) {
        node.next.prev = newNode;
    }
    node.next = newNode;
}
```

### Delete in Doubly Linked List — O(1)

```java
public void deleteNode(DoublyListNode node) {
    if (node.prev != null) node.prev.next = node.next;
    if (node.next != null) node.next.prev = node.prev;
}
```

**Use case:** LRU Cache — need O(1) removal from middle of list.

---

## Circular Linked List

### When Last Node Points Back to Head

```java
// Check if list is circular
public boolean isCircular(ListNode head) {
    if (head == null) return true;
    ListNode curr = head.next;
    while (curr != null && curr != head) {
        curr = curr.next;
    }
    return curr == head;
}
```

**Use cases:**
- Round-robin scheduling
- Circular buffers
- Josephus problem
- Playlist repeat

---

## Java's LinkedList Class

Java's `java.util.LinkedList` is a **doubly linked list** that implements both `List` and `Deque`:

```java
LinkedList<Integer> list = new LinkedList<>();

// List operations
list.add(1);           // add at end — O(1)
list.add(0, 99);       // add at index — O(n)
list.get(2);           // access by index — O(n)
list.remove(0);        // remove by index — O(n)

// Deque operations (O(1))
list.addFirst(1);      // push to front
list.addLast(2);       // push to back
list.removeFirst();    // pop from front
list.removeLast();     // pop from back
list.peekFirst();      // view front
list.peekLast();       // view back
```

**Interview note:** In interviews, you'll work with custom `ListNode` class, not `java.util.LinkedList`.

---

## When to Use / Not Use

### Use Linked List When:
- Frequent insertions/deletions at known positions
- Don't need random access
- Size is unpredictable
- Implementing other structures (stack, queue, LRU cache)

### Don't Use When:
- Need random access by index → Array
- Memory is limited (pointer overhead) → Array
- Cache performance matters → Array
- Simple iteration only → Array/ArrayList

---

## The Dummy Node Trick

Many linked list problems become simpler with a **dummy head node**:

```java
// Without dummy — must handle head separately
public ListNode removeElements(ListNode head, int val) {
    while (head != null && head.val == val) head = head.next;
    // ... handle rest
}

// With dummy — uniform handling
public ListNode removeElements(ListNode head, int val) {
    ListNode dummy = new ListNode(0);
    dummy.next = head;
    ListNode curr = dummy;
    
    while (curr.next != null) {
        if (curr.next.val == val) {
            curr.next = curr.next.next;
        } else {
            curr = curr.next;
        }
    }
    return dummy.next; // real head
}
```

**Interview tip:** Whenever the head might change, use a dummy node.

---

## Summary

```
┌──────────────────────────────────────────────────┐
│          LINKED LIST FUNDAMENTALS                 │
├──────────────────────────────────────────────────┤
│                                                  │
│  TYPES:                                          │
│  • Singly: node → next (one direction)           │
│  • Doubly: prev ← node → next (both directions) │
│  • Circular: tail → head (loops back)            │
│                                                  │
│  COMPLEXITY:                                     │
│  • Access: O(n) — must traverse                  │
│  • Insert/Delete at head: O(1)                   │
│  • Insert/Delete at position: O(n) to find       │
│  • Search: O(n)                                  │
│                                                  │
│  INTERVIEW ESSENTIALS:                           │
│  • Dummy node for edge cases                     │
│  • Two pointers (slow/fast) for cycle/midpoint   │
│  • Draw diagrams before coding                   │
│  • Handle null/single node cases                 │
│                                                  │
└──────────────────────────────────────────────────┘
```

---

[← Linked List](./README.md) | [Problems →](./02-problems.md)
