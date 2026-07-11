# HashMap & HashSet — Problems & Patterns

> The patterns that turn O(n²) into O(n) using constant-time lookups.

[← Internals](./01-internals.md) | [Linked List →](../04-linked-list/)

---

## Table of Contents

1. [Pattern 1: Complement Lookup (Two Sum)](#pattern-1-complement-lookup)
2. [Pattern 2: Frequency Counting](#pattern-2-frequency-counting)
3. [Pattern 3: Seen/Visited Tracking](#pattern-3-seenvisited-tracking)
4. [Pattern 4: Grouping (Group By)](#pattern-4-grouping)
5. [Pattern 5: Subarray Sum](#pattern-5-subarray-sum)
6. [Pattern 6: LRU Cache](#pattern-6-lru-cache)
7. [Interview Tips](#interview-tips)

---

## Pattern 1: Complement Lookup

**When to use:** "Find two/three elements that satisfy a condition."

### Two Sum (LeetCode 1)

```java
public int[] twoSum(int[] nums, int target) {
    Map<Integer, Integer> map = new HashMap<>(); // value → index
    
    for (int i = 0; i < nums.length; i++) {
        int complement = target - nums[i];
        if (map.containsKey(complement)) {
            return new int[]{map.get(complement), i};
        }
        map.put(nums[i], i);
    }
    return new int[]{};
}
// Time: O(n), Space: O(n)
```

### Four Sum II (LeetCode 454)

**Problem:** Given four arrays, count tuples (i,j,k,l) where A[i]+B[j]+C[k]+D[l]=0.

```java
public int fourSumCount(int[] A, int[] B, int[] C, int[] D) {
    Map<Integer, Integer> sumAB = new HashMap<>();
    
    // Store all sums of A[i]+B[j]
    for (int a : A) {
        for (int b : B) {
            sumAB.merge(a + b, 1, Integer::sum);
        }
    }
    
    // For each C[k]+D[l], check if -(C[k]+D[l]) exists in sumAB
    int count = 0;
    for (int c : C) {
        for (int d : D) {
            count += sumAB.getOrDefault(-(c + d), 0);
        }
    }
    return count;
}
// Time: O(n²), Space: O(n²) — much better than brute force O(n⁴)
```

---

## Pattern 2: Frequency Counting

**When to use:** "Count occurrences", "Most frequent", "Appear exactly K times."

### Top K Frequent Elements (LeetCode 347)

```java
public int[] topKFrequent(int[] nums, int k) {
    // Step 1: Count frequencies
    Map<Integer, Integer> freq = new HashMap<>();
    for (int num : nums) {
        freq.merge(num, 1, Integer::sum);
    }
    
    // Step 2: Bucket sort by frequency
    // Index = frequency, value = list of numbers with that frequency
    List<Integer>[] buckets = new List[nums.length + 1];
    for (var entry : freq.entrySet()) {
        int f = entry.getValue();
        if (buckets[f] == null) buckets[f] = new ArrayList<>();
        buckets[f].add(entry.getKey());
    }
    
    // Step 3: Collect top k from highest frequency
    int[] result = new int[k];
    int idx = 0;
    for (int i = buckets.length - 1; i >= 0 && idx < k; i--) {
        if (buckets[i] != null) {
            for (int num : buckets[i]) {
                result[idx++] = num;
                if (idx == k) break;
            }
        }
    }
    return result;
}
// Time: O(n), Space: O(n)
```

**Visualization:**
```
nums = [1,1,1,2,2,3], k=2

Frequencies: {1:3, 2:2, 3:1}

Buckets:
Index:  0    1    2    3    4    5    6
Value:  []   [3]  [2]  [1]  []   []   []

Top 2: scan from right → [1, 2]
```

### First Unique Character (LeetCode 387)

```java
public int firstUniqChar(String s) {
    int[] count = new int[26]; // frequency array (faster than HashMap for 26 chars)
    
    for (char c : s.toCharArray()) {
        count[c - 'a']++;
    }
    
    for (int i = 0; i < s.length(); i++) {
        if (count[s.charAt(i) - 'a'] == 1) return i;
    }
    return -1;
}
```

---

## Pattern 3: Seen/Visited Tracking

**When to use:** "Contains duplicate", "First repeated", "Check if previously encountered."

### Contains Duplicate (LeetCode 217)

```java
public boolean containsDuplicate(int[] nums) {
    Set<Integer> seen = new HashSet<>();
    for (int num : nums) {
        if (!seen.add(num)) return true; // add returns false if already present
    }
    return false;
}
```

### Longest Consecutive Sequence (LeetCode 128)

**Problem:** Find length of longest consecutive element sequence. Must be O(n).

```
Input:  [100, 4, 200, 1, 3, 2]
Output: 4 (sequence: [1, 2, 3, 4])
```

**Intuition:** Only start counting from the BEGINNING of a sequence (no predecessor).

```java
public int longestConsecutive(int[] nums) {
    Set<Integer> set = new HashSet<>();
    for (int num : nums) set.add(num);
    
    int maxLen = 0;
    
    for (int num : set) {
        // Only start counting if this is the START of a sequence
        if (!set.contains(num - 1)) {
            int current = num;
            int length = 1;
            
            while (set.contains(current + 1)) {
                current++;
                length++;
            }
            
            maxLen = Math.max(maxLen, length);
        }
    }
    
    return maxLen;
}
// Time: O(n) — each element visited at most twice
// Space: O(n)
```

**Visualization:**
```
Set: {100, 4, 200, 1, 3, 2}

num=100: 99 not in set → start! 100, 101? No. Length=1
num=4:   3 in set → NOT a start, skip
num=200: 199 not in set → start! 200, 201? No. Length=1
num=1:   0 not in set → start! 1→2→3→4→5? No. Length=4 ✓
num=3:   2 in set → NOT a start, skip
num=2:   1 in set → NOT a start, skip

Answer: 4
```

---

## Pattern 4: Grouping

**When to use:** "Group by property", "Partition into categories."

### Group Anagrams (LeetCode 49)

```java
public List<List<String>> groupAnagrams(String[] strs) {
    Map<String, List<String>> map = new HashMap<>();
    
    for (String s : strs) {
        char[] chars = s.toCharArray();
        Arrays.sort(chars);
        String key = new String(chars);
        
        map.computeIfAbsent(key, k -> new ArrayList<>()).add(s);
    }
    
    return new ArrayList<>(map.values());
}
```

### Isomorphic Strings (LeetCode 205)

**Problem:** Two strings are isomorphic if characters in s can be replaced to get t (one-to-one mapping).

```java
public boolean isIsomorphic(String s, String t) {
    Map<Character, Character> sToT = new HashMap<>();
    Map<Character, Character> tToS = new HashMap<>();
    
    for (int i = 0; i < s.length(); i++) {
        char sc = s.charAt(i), tc = t.charAt(i);
        
        if (sToT.containsKey(sc) && sToT.get(sc) != tc) return false;
        if (tToS.containsKey(tc) && tToS.get(tc) != sc) return false;
        
        sToT.put(sc, tc);
        tToS.put(tc, sc);
    }
    return true;
}
```

---

## Pattern 5: Subarray Sum

**When to use:** "Subarray with sum K", "Count subarrays with property X."

### Subarray Sum Equals K (LeetCode 560)

**Problem:** Count subarrays that sum to K.

**Key insight:** If `prefixSum[j] - prefixSum[i] = K`, then subarray [i+1, j] sums to K. Use HashMap to count prefix sums.

```
Array: [1, 2, 3, -1, 2], K=3

Prefix sums: [1, 3, 6, 5, 7]

At each prefix sum, check: "How many times have I seen (currentSum - K)?"
Each such occurrence = one valid subarray.
```

```java
public int subarraySum(int[] nums, int k) {
    Map<Integer, Integer> prefixCount = new HashMap<>();
    prefixCount.put(0, 1); // base case: empty prefix has sum 0
    
    int sum = 0, count = 0;
    
    for (int num : nums) {
        sum += num;
        
        // How many earlier prefix sums equal (sum - k)?
        count += prefixCount.getOrDefault(sum - k, 0);
        
        // Record this prefix sum
        prefixCount.merge(sum, 1, Integer::sum);
    }
    
    return count;
}
// Time: O(n), Space: O(n)
```

**Dry Run:**
```
nums = [1, 2, 3], k = 3
prefixCount = {0: 1}

i=0: sum=1, check sum-k=1-3=-2 → 0. Store {0:1, 1:1}. count=0
i=1: sum=3, check sum-k=3-3=0 → 1! Store {0:1, 1:1, 3:1}. count=1
i=2: sum=6, check sum-k=6-3=3 → 1! Store {0:1, 1:1, 3:1, 6:1}. count=2

Answer: 2 (subarrays [1,2] and [3])
```

---

## Pattern 6: LRU Cache

**LeetCode 146 — Medium (Very Common Interview Question)**

**Problem:** Design a cache with O(1) get and put, that evicts the least recently used item when full.

**Data Structure:** HashMap (O(1) lookup) + Doubly Linked List (O(1) removal/insertion at ends)

```
┌─────────────────────────────────────────┐
│  HashMap: key → node pointer             │
│                                          │
│  Doubly Linked List:                     │
│  HEAD ↔ [most recent] ↔ ... ↔ [least recent] ↔ TAIL
│                                          │
│  get(key): move to front                 │
│  put(key): add to front, evict from tail │
└─────────────────────────────────────────┘
```

```java
class LRUCache {
    private final int capacity;
    private final Map<Integer, Node> map;
    private final Node head, tail; // dummy nodes
    
    class Node {
        int key, val;
        Node prev, next;
        Node(int key, int val) { this.key = key; this.val = val; }
    }
    
    public LRUCache(int capacity) {
        this.capacity = capacity;
        this.map = new HashMap<>();
        this.head = new Node(0, 0); // dummy head
        this.tail = new Node(0, 0); // dummy tail
        head.next = tail;
        tail.prev = head;
    }
    
    public int get(int key) {
        if (!map.containsKey(key)) return -1;
        
        Node node = map.get(key);
        removeNode(node);      // remove from current position
        addToFront(node);      // move to front (most recent)
        return node.val;
    }
    
    public void put(int key, int value) {
        if (map.containsKey(key)) {
            Node node = map.get(key);
            node.val = value;
            removeNode(node);
            addToFront(node);
        } else {
            if (map.size() == capacity) {
                // Evict least recently used (tail.prev)
                Node lru = tail.prev;
                removeNode(lru);
                map.remove(lru.key);
            }
            Node newNode = new Node(key, value);
            map.put(key, newNode);
            addToFront(newNode);
        }
    }
    
    private void addToFront(Node node) {
        node.next = head.next;
        node.prev = head;
        head.next.prev = node;
        head.next = node;
    }
    
    private void removeNode(Node node) {
        node.prev.next = node.next;
        node.next.prev = node.prev;
    }
}
```

**Alternative (simpler for interviews):** Use `LinkedHashMap`:

```java
class LRUCache extends LinkedHashMap<Integer, Integer> {
    private final int capacity;
    
    public LRUCache(int capacity) {
        super(capacity, 0.75f, true); // accessOrder=true
        this.capacity = capacity;
    }
    
    public int get(int key) {
        return super.getOrDefault(key, -1);
    }
    
    @Override
    protected boolean removeEldestEntry(Map.Entry<Integer, Integer> eldest) {
        return size() > capacity;
    }
}
```

---

## Interview Tips

1. **"Can I use extra space?"** — If yes, HashMap is usually the answer for O(n) solutions.
2. **HashMap = O(n²) → O(n) converter** — Anytime you see nested loops for finding pairs, think HashMap.
3. **Frequency array vs HashMap:**
   - 26 lowercase letters → `int[26]` (faster, less overhead)
   - Any integers/objects → HashMap
4. **Common HashMap methods:**
   ```java
   map.getOrDefault(key, defaultValue);
   map.putIfAbsent(key, value);
   map.computeIfAbsent(key, k -> new ArrayList<>());
   map.merge(key, 1, Integer::sum);  // increment counter
   map.entrySet(), map.keySet(), map.values();
   ```
5. **HashSet for existence check** — When you only care about presence, not value.
6. **Prefix sum + HashMap** — The combo for "count subarrays with sum K."

---

## Problem Pattern Matching

```
┌─────────────────────────────────────────────────────┐
│  "Which HashMap pattern?"                            │
├─────────────────────────────────────────────────────┤
│                                                     │
│  "Find pair with sum X"      → Complement lookup     │
│  "Count frequency / top K"   → Frequency counting   │
│  "Check if seen before"      → HashSet tracking     │
│  "Group similar items"       → HashMap grouping     │
│  "Subarray with sum K"       → Prefix sum + HashMap │
│  "Constant time + eviction"  → LRU Cache           │
│  "Consecutive sequence"      → HashSet + start check│
│  "Two strings related?"      → Character mapping    │
│                                                     │
└─────────────────────────────────────────────────────┘
```

---

[← Internals](./01-internals.md) | [Linked List →](../04-linked-list/)
