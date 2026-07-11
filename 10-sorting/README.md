# 10 — Sorting

> Understanding sorting algorithms isn't about memorizing code — it's about understanding trade-offs.

[← Graphs](../09-graphs/) | [Searching →](../11-searching/)

---

## Sorting Algorithms Comparison

| Algorithm | Best | Average | Worst | Space | Stable | In-place |
|-----------|------|---------|-------|-------|--------|----------|
| Bubble | O(n) | O(n²) | O(n²) | O(1) | Yes | Yes |
| Selection | O(n²) | O(n²) | O(n²) | O(1) | No | Yes |
| Insertion | O(n) | O(n²) | O(n²) | O(1) | Yes | Yes |
| Merge | O(n log n) | O(n log n) | O(n log n) | O(n) | Yes | No |
| Quick | O(n log n) | O(n log n) | O(n²) | O(log n) | No | Yes |
| Heap | O(n log n) | O(n log n) | O(n log n) | O(1) | No | Yes |
| Counting | O(n+k) | O(n+k) | O(n+k) | O(k) | Yes | No |
| Radix | O(d·n) | O(d·n) | O(d·n) | O(n+k) | Yes | No |
| Bucket | O(n+k) | O(n+k) | O(n²) | O(n) | Yes | No |

**Interview focus:** Know Merge Sort and Quick Sort deeply. Know when to use Counting/Radix.

**Java's Arrays.sort():** Uses dual-pivot QuickSort for primitives, TimSort (merge+insertion) for objects.

---

## What You Need to Know

| Priority | Algorithm | Why |
|----------|-----------|-----|
| Must know | Merge Sort | Divide & conquer, stable, O(n log n) guaranteed |
| Must know | Quick Sort | In-place, fastest average, partition concept |
| Understand | Heap Sort | Uses heap data structure |
| Understand | Counting Sort | O(n) for bounded integers |
| Recognize | Insertion Sort | Best for nearly sorted, used inside TimSort |
| Recognize | Bucket/Radix | Non-comparison O(n) sorting |

---

## Key Algorithms

### Merge Sort — O(n log n) time, O(n) space, Stable

```java
public void mergeSort(int[] arr, int left, int right) {
    if (left >= right) return;
    
    int mid = left + (right - left) / 2;
    mergeSort(arr, left, mid);
    mergeSort(arr, mid + 1, right);
    merge(arr, left, mid, right);
}

private void merge(int[] arr, int left, int mid, int right) {
    int[] temp = new int[right - left + 1];
    int i = left, j = mid + 1, k = 0;
    
    while (i <= mid && j <= right) {
        if (arr[i] <= arr[j]) temp[k++] = arr[i++];
        else temp[k++] = arr[j++];
    }
    while (i <= mid) temp[k++] = arr[i++];
    while (j <= right) temp[k++] = arr[j++];
    
    System.arraycopy(temp, 0, arr, left, temp.length);
}
```

```
Visualization:
[38, 27, 43, 3, 9, 82, 10]
      /                \
[38, 27, 43]      [3, 9, 82, 10]
  /      \          /        \
[38] [27, 43]   [3, 9]    [82, 10]
      /   \      /   \      /    \
    [27] [43]  [3]  [9]  [82]  [10]
      \   /      \  /       \   /
    [27, 43]    [3, 9]    [10, 82]
       \         /             |
    [27, 38, 43]    [3, 9, 10, 82]
            \            /
    [3, 9, 10, 27, 38, 43, 82]
```

---

### Quick Sort — O(n log n) avg, O(n²) worst, In-place

```java
public void quickSort(int[] arr, int low, int high) {
    if (low >= high) return;
    
    int pivotIndex = partition(arr, low, high);
    quickSort(arr, low, pivotIndex - 1);
    quickSort(arr, pivotIndex + 1, high);
}

private int partition(int[] arr, int low, int high) {
    int pivot = arr[high]; // choose last element as pivot
    int i = low - 1;       // boundary of "less than pivot" region
    
    for (int j = low; j < high; j++) {
        if (arr[j] < pivot) {
            i++;
            swap(arr, i, j);
        }
    }
    swap(arr, i + 1, high); // put pivot in correct position
    return i + 1;
}
```

```
Partition visualization (pivot = 4):
[7, 2, 1, 6, 8, 5, 3, 4]
                         ^pivot

i=-1, scan j:
j=0: 7>4, skip
j=1: 2<4, swap arr[0],arr[1] → [2, 7, 1, 6, 8, 5, 3, 4], i=0
j=2: 1<4, swap arr[1],arr[2] → [2, 1, 7, 6, 8, 5, 3, 4], i=1
j=3: 6>4, skip
j=4: 8>4, skip
j=5: 5>4, skip
j=6: 3<4, swap arr[2],arr[6] → [2, 1, 3, 6, 8, 5, 7, 4], i=2

Put pivot at i+1: swap arr[3],arr[7] → [2, 1, 3, 4, 8, 5, 7, 6]
                                              ^pivot in final position!
```

---

### Counting Sort — O(n + k), Non-comparison

```java
public void countingSort(int[] arr) {
    int max = Arrays.stream(arr).max().orElse(0);
    int[] count = new int[max + 1];
    
    for (int num : arr) count[num]++;
    
    int index = 0;
    for (int i = 0; i <= max; i++) {
        while (count[i]-- > 0) {
            arr[index++] = i;
        }
    }
}
```

**Use when:** Values are bounded integers (e.g., ages 0-150, grades 0-100).

---

### Heap Sort — O(n log n), In-place

```java
public void heapSort(int[] arr) {
    int n = arr.length;
    
    // Build max-heap
    for (int i = n / 2 - 1; i >= 0; i--) {
        heapify(arr, n, i);
    }
    
    // Extract elements from heap one by one
    for (int i = n - 1; i > 0; i--) {
        swap(arr, 0, i);     // move max to end
        heapify(arr, i, 0);  // restore heap on reduced array
    }
}

private void heapify(int[] arr, int n, int i) {
    int largest = i;
    int left = 2 * i + 1, right = 2 * i + 2;
    
    if (left < n && arr[left] > arr[largest]) largest = left;
    if (right < n && arr[right] > arr[largest]) largest = right;
    
    if (largest != i) {
        swap(arr, i, largest);
        heapify(arr, n, largest);
    }
}
```

---

## Interview Decision Guide

```
┌──────────────────────────────────────────────────┐
│  "Which sort should I use?"                       │
├──────────────────────────────────────────────────┤
│                                                  │
│  Need stable sort?          → Merge Sort         │
│  Need in-place?             → Quick Sort/Heap    │
│  Nearly sorted data?        → Insertion Sort     │
│  Small range integers?      → Counting Sort      │
│  Need guaranteed O(n log n)?→ Merge/Heap Sort    │
│  General purpose?           → Arrays.sort()      │
│                                                  │
│  In interviews:                                  │
│  • Usually just use Arrays.sort()                │
│  • Know WHY it's O(n log n)                      │
│  • Understand partition (Quick Select problems)  │
│                                                  │
└──────────────────────────────────────────────────┘
```

---

[← Graphs](../09-graphs/) | [Searching →](../11-searching/)
