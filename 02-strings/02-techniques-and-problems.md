# String Techniques & Problems

> The patterns and problems that appear in every string-related interview question.

[← Fundamentals](./01-fundamentals.md) | [HashMap & HashSet →](../03-hashmap-hashset/)

---

## Table of Contents

1. [Palindrome Problems](#1-palindrome-problems)
2. [Anagram Problems](#2-anagram-problems)
3. [Reverse Problems](#3-reverse-problems)
4. [Sliding Window on Strings](#4-sliding-window-on-strings)
5. [Pattern Matching (KMP)](#5-pattern-matching-kmp)
6. [String to Integer (atoi)](#6-string-to-integer-atoi)
7. [Longest Common Prefix](#7-longest-common-prefix)
8. [Interview Tips](#interview-tips)

---

## 1. Palindrome Problems

### What is a Palindrome?
A string that reads the same forwards and backwards: "racecar", "madam", "aba".

### Check if String is Palindrome — Two Pointer

```java
public boolean isPalindrome(String s) {
    int left = 0, right = s.length() - 1;
    
    while (left < right) {
        if (s.charAt(left) != s.charAt(right)) {
            return false;
        }
        left++;
        right--;
    }
    return true;
}
```

**Visualization:**
```
"racecar"
 L     R   'r' == 'r' ✓
  L   R    'a' == 'a' ✓
   L R     'c' == 'c' ✓
    LR     L meets R → palindrome!
```

### Valid Palindrome (LeetCode 125) — Ignore non-alphanumeric

```java
public boolean isPalindrome(String s) {
    int left = 0, right = s.length() - 1;
    
    while (left < right) {
        // Skip non-alphanumeric characters
        while (left < right && !Character.isLetterOrDigit(s.charAt(left))) left++;
        while (left < right && !Character.isLetterOrDigit(s.charAt(right))) right--;
        
        if (Character.toLowerCase(s.charAt(left)) != Character.toLowerCase(s.charAt(right))) {
            return false;
        }
        left++;
        right--;
    }
    return true;
}
```

### Longest Palindromic Substring (LeetCode 5) — Expand Around Center

**Intuition:** Every palindrome has a center. Expand outward from each possible center.

```
"babad"

Center at 'b'(0):  b → can't expand
Center at 'a'(1):  a → bab ✓ (length 3)
Center at 'b'(2):  b → aba ✓ (length 3)
Center at 'a'(3):  a → bad (no)
Center at 'd'(4):  d → can't expand

Also check even-length centers (between chars):
Between b,a: "ba" → not palindrome
Between a,b: "ab" → not palindrome
...
```

```java
public String longestPalindrome(String s) {
    if (s.length() < 2) return s;
    
    int start = 0, maxLen = 1;
    
    for (int i = 0; i < s.length(); i++) {
        // Odd-length palindromes (center is one char)
        int len1 = expandAroundCenter(s, i, i);
        // Even-length palindromes (center is between two chars)
        int len2 = expandAroundCenter(s, i, i + 1);
        
        int len = Math.max(len1, len2);
        if (len > maxLen) {
            maxLen = len;
            start = i - (len - 1) / 2;
        }
    }
    
    return s.substring(start, start + maxLen);
}

private int expandAroundCenter(String s, int left, int right) {
    while (left >= 0 && right < s.length() && s.charAt(left) == s.charAt(right)) {
        left--;
        right++;
    }
    return right - left - 1; // length of palindrome
}
```

**Complexity:** Time O(n²), Space O(1)

---

## 2. Anagram Problems

### What is an Anagram?
Two strings with exactly the same character frequencies: "listen" ↔ "silent", "anagram" ↔ "nagaram"

### Check if Two Strings are Anagrams (LeetCode 242)

```java
// Approach 1: Frequency Array — O(n) time, O(1) space
public boolean isAnagram(String s, String t) {
    if (s.length() != t.length()) return false;
    
    int[] count = new int[26];
    
    for (int i = 0; i < s.length(); i++) {
        count[s.charAt(i) - 'a']++;
        count[t.charAt(i) - 'a']--;
    }
    
    for (int c : count) {
        if (c != 0) return false;
    }
    return true;
}
```

**Visualization:**
```
s = "anagram", t = "nagaram"

After processing:
count['a'-'a'] = 3 - 3 = 0
count['n'-'a'] = 1 - 1 = 0
count['g'-'a'] = 1 - 1 = 0
count['r'-'a'] = 1 - 1 = 0
count['m'-'a'] = 1 - 1 = 0
All zeros → anagram ✓
```

### Group Anagrams (LeetCode 49)

**Problem:** Group strings that are anagrams of each other.

```
Input:  ["eat","tea","tan","ate","nat","bat"]
Output: [["eat","tea","ate"], ["tan","nat"], ["bat"]]
```

**Key insight:** Anagrams have the same sorted characters.

```java
public List<List<String>> groupAnagrams(String[] strs) {
    Map<String, List<String>> map = new HashMap<>();
    
    for (String s : strs) {
        char[] chars = s.toCharArray();
        Arrays.sort(chars);
        String key = new String(chars); // sorted version as key
        
        map.computeIfAbsent(key, k -> new ArrayList<>()).add(s);
    }
    
    return new ArrayList<>(map.values());
}
```

**Alternative key (faster for short strings):** Use character count as key.

```java
// O(n * k) where k is max string length (avoids O(k log k) sort)
private String getKey(String s) {
    int[] count = new int[26];
    for (char c : s.toCharArray()) count[c - 'a']++;
    return Arrays.toString(count); // e.g., "[1,0,0,...,1,0,...]"
}
```

---

## 3. Reverse Problems

### Reverse String (LeetCode 344)

```java
public void reverseString(char[] s) {
    int left = 0, right = s.length - 1;
    while (left < right) {
        char temp = s[left];
        s[left] = s[right];
        s[right] = temp;
        left++;
        right--;
    }
}
```

### Reverse Words in a String (LeetCode 151)

```
Input:  "  the sky  is blue  "
Output: "blue is sky the"
```

**Approach:** Split by spaces, reverse the order, join.

```java
public String reverseWords(String s) {
    String[] words = s.trim().split("\\s+"); // split by 1+ spaces
    
    StringBuilder sb = new StringBuilder();
    for (int i = words.length - 1; i >= 0; i--) {
        sb.append(words[i]);
        if (i > 0) sb.append(' ');
    }
    return sb.toString();
}
```

**O(1) space approach (in-place with char array):**
1. Reverse entire string
2. Reverse each word individually
3. Clean up extra spaces

```java
public String reverseWords(String s) {
    char[] arr = s.toCharArray();
    int n = arr.length;
    
    // Step 1: Reverse entire string
    reverse(arr, 0, n - 1);
    
    // Step 2: Reverse each word
    int start = 0;
    for (int i = 0; i <= n; i++) {
        if (i == n || arr[i] == ' ') {
            reverse(arr, start, i - 1);
            start = i + 1;
        }
    }
    
    // Step 3: Clean spaces (compact)
    return cleanSpaces(arr);
}

private void reverse(char[] arr, int l, int r) {
    while (l < r) {
        char tmp = arr[l]; arr[l] = arr[r]; arr[r] = tmp;
        l++; r--;
    }
}
```

---

## 4. Sliding Window on Strings

### Longest Substring Without Repeating Characters (LeetCode 3)

**Problem:** Find length of longest substring without repeating characters.

```
Input:  "abcabcbb"
Output: 3 ("abc")
```

**Visualization:**
```
"abcabcbb"
 ___         window: "abc", length=3
  ___        found 'a' again! shrink from left
   ___       window: "bca", length=3
    ___      window: "cab", length=3
     ___     found 'b' again! shrink
      __     window: "cb", length=2
       _     window: "b", length=1

Max = 3
```

```java
public int lengthOfLongestSubstring(String s) {
    Map<Character, Integer> lastSeen = new HashMap<>();
    int maxLen = 0;
    int left = 0;
    
    for (int right = 0; right < s.length(); right++) {
        char c = s.charAt(right);
        
        // If character seen before and is within current window
        if (lastSeen.containsKey(c) && lastSeen.get(c) >= left) {
            left = lastSeen.get(c) + 1; // shrink window past duplicate
        }
        
        lastSeen.put(c, right);
        maxLen = Math.max(maxLen, right - left + 1);
    }
    
    return maxLen;
}
```

**Complexity:** Time O(n), Space O(min(n, 26)) for lowercase

### Minimum Window Substring (LeetCode 76) — Hard

**Problem:** Find smallest substring of `s` containing all characters of `t`.

```
Input:  s = "ADOBECODEBANC", t = "ABC"
Output: "BANC"
```

```java
public String minWindow(String s, String t) {
    if (s.length() < t.length()) return "";
    
    // Count characters needed
    Map<Character, Integer> need = new HashMap<>();
    for (char c : t.toCharArray()) {
        need.put(c, need.getOrDefault(c, 0) + 1);
    }
    
    int required = need.size(); // distinct chars needed
    int formed = 0;             // distinct chars with enough count
    Map<Character, Integer> window = new HashMap<>();
    
    int left = 0;
    int minLen = Integer.MAX_VALUE;
    int minStart = 0;
    
    for (int right = 0; right < s.length(); right++) {
        char c = s.charAt(right);
        window.put(c, window.getOrDefault(c, 0) + 1);
        
        // Check if current char's count matches requirement
        if (need.containsKey(c) && window.get(c).intValue() == need.get(c).intValue()) {
            formed++;
        }
        
        // Shrink window while valid
        while (formed == required) {
            if (right - left + 1 < minLen) {
                minLen = right - left + 1;
                minStart = left;
            }
            
            char leftChar = s.charAt(left);
            window.put(leftChar, window.get(leftChar) - 1);
            if (need.containsKey(leftChar) && 
                window.get(leftChar) < need.get(leftChar)) {
                formed--;
            }
            left++;
        }
    }
    
    return minLen == Integer.MAX_VALUE ? "" : s.substring(minStart, minStart + minLen);
}
```

**Complexity:** Time O(|s| + |t|), Space O(|s| + |t|)

---

## 5. Pattern Matching (KMP)

### Problem
Find all occurrences of a pattern in a text efficiently.

### Naive Approach — O(n × m)

```java
public int strStr(String haystack, String needle) {
    for (int i = 0; i <= haystack.length() - needle.length(); i++) {
        if (haystack.substring(i, i + needle.length()).equals(needle)) {
            return i;
        }
    }
    return -1;
}
```

### KMP Algorithm — O(n + m)

**Intuition:** When a mismatch occurs, don't restart from the beginning. Use information about the pattern to skip ahead.

**LPS Array** (Longest Proper Prefix which is also Suffix):

```
Pattern: "AABAACAABAA"
LPS:     [0,1,0,1,2,0,1,2,3,4,5]

For "AABAA": longest prefix that is also suffix = "AA" → length 2
```

```java
public int strStr(String text, String pattern) {
    if (pattern.isEmpty()) return 0;
    
    int[] lps = buildLPS(pattern);
    int i = 0, j = 0; // i for text, j for pattern
    
    while (i < text.length()) {
        if (text.charAt(i) == pattern.charAt(j)) {
            i++;
            j++;
            if (j == pattern.length()) {
                return i - j; // found match!
            }
        } else {
            if (j != 0) {
                j = lps[j - 1]; // don't restart, jump to LPS position
            } else {
                i++;
            }
        }
    }
    return -1;
}

private int[] buildLPS(String pattern) {
    int[] lps = new int[pattern.length()];
    int len = 0; // length of previous longest prefix suffix
    int i = 1;
    
    while (i < pattern.length()) {
        if (pattern.charAt(i) == pattern.charAt(len)) {
            len++;
            lps[i] = len;
            i++;
        } else {
            if (len != 0) {
                len = lps[len - 1]; // try shorter prefix
            } else {
                lps[i] = 0;
                i++;
            }
        }
    }
    return lps;
}
```

**When to use KMP in interviews:** When asked "implement strStr()" and the interviewer wants better than O(n×m). Usually, the naive approach is accepted for interviews, but mentioning KMP shows depth.

---

## 6. String to Integer (atoi)

**LeetCode 8 — Medium**

**Problem:** Convert string to integer, handling whitespace, signs, overflow.

```java
public int myAtoi(String s) {
    int i = 0, n = s.length();
    
    // Step 1: Skip whitespace
    while (i < n && s.charAt(i) == ' ') i++;
    
    if (i == n) return 0;
    
    // Step 2: Handle sign
    int sign = 1;
    if (s.charAt(i) == '+' || s.charAt(i) == '-') {
        sign = s.charAt(i) == '-' ? -1 : 1;
        i++;
    }
    
    // Step 3: Convert digits, handle overflow
    int result = 0;
    while (i < n && Character.isDigit(s.charAt(i))) {
        int digit = s.charAt(i) - '0';
        
        // Check overflow BEFORE multiplying
        if (result > (Integer.MAX_VALUE - digit) / 10) {
            return sign == 1 ? Integer.MAX_VALUE : Integer.MIN_VALUE;
        }
        
        result = result * 10 + digit;
        i++;
    }
    
    return result * sign;
}
```

**Key Edge Cases:**
- Leading whitespace: "   42" → 42
- Signs: "-42" → -42, "+42" → 42
- Non-digit chars: "4193 with words" → 4193
- Overflow: "2147483648" → 2147483647 (Integer.MAX_VALUE)
- Empty/invalid: "words" → 0

---

## 7. Longest Common Prefix

**LeetCode 14 — Easy**

```java
public String longestCommonPrefix(String[] strs) {
    if (strs.length == 0) return "";
    
    String prefix = strs[0];
    
    for (int i = 1; i < strs.length; i++) {
        // Shrink prefix until it matches start of current string
        while (strs[i].indexOf(prefix) != 0) {
            prefix = prefix.substring(0, prefix.length() - 1);
            if (prefix.isEmpty()) return "";
        }
    }
    
    return prefix;
}
```

**Alternative: Vertical scanning (compare character by character)**

```java
public String longestCommonPrefix(String[] strs) {
    if (strs.length == 0) return "";
    
    for (int i = 0; i < strs[0].length(); i++) {
        char c = strs[0].charAt(i);
        for (int j = 1; j < strs.length; j++) {
            if (i >= strs[j].length() || strs[j].charAt(i) != c) {
                return strs[0].substring(0, i);
            }
        }
    }
    return strs[0];
}
```

---

## Interview Tips

1. **Always clarify character set** — ASCII only? Unicode? Lowercase only?
2. **StringBuilder in loops** — Never concatenate with `+` in a loop.
3. **`int[26]` vs HashMap** — For lowercase letters, use array (faster). For Unicode, use HashMap.
4. **Watch for off-by-one** — `substring(start, end)` is exclusive of end.
5. **Immutability awareness** — String methods return new strings; they don't modify the original.
6. **Common patterns:**
   - Palindrome → Two pointer (outside in) or Expand from center
   - Anagram → Frequency count (array or HashMap)
   - Substring problems → Sliding window
   - Reversal → Two pointer swap

---

## Problem Summary

| Problem | Pattern | Key Insight |
|---------|---------|-------------|
| Valid Palindrome | Two Pointer | Skip non-alphanumeric, compare |
| Longest Palindromic Substring | Expand from Center | O(n²) time, O(1) space |
| Valid Anagram | Frequency Array | Count chars, all should cancel |
| Group Anagrams | HashMap + Sort | Sorted string as key |
| Longest Substring No Repeat | Sliding Window + HashMap | Track last seen position |
| Minimum Window Substring | Sliding Window + Count | Shrink when valid |
| String to Integer | Edge Cases | Overflow check before multiply |
| Implement strStr() | KMP / Naive | LPS array for O(n+m) |

---

[← Fundamentals](./01-fundamentals.md) | [HashMap & HashSet →](../03-hashmap-hashset/)
