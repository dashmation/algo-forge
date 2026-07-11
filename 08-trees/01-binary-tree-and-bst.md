# Binary Tree & BST

> Every tree problem boils down to: "What order do I visit nodes, and what do I do at each node?"

[← Trees](./README.md) | [Advanced Trees →](./02-advanced-trees.md)

---

## Table of Contents

1. [ELI10](#eli10)
2. [Tree Terminology](#tree-terminology)
3. [Binary Tree Traversals](#binary-tree-traversals)
4. [BFS (Level Order)](#bfs-level-order)
5. [Binary Search Tree (BST)](#binary-search-tree)
6. [Classic Problems](#classic-problems)
7. [Interview Tips](#interview-tips)
8. [Summary](#summary)

---

## ELI10

A tree is like a family tree. There's one ancestor at the top (root), and each person can have children. No loops — you can't be your own grandparent.

A Binary Tree = each person has at most 2 children (left and right).

A BST = the left child is always smaller, right child is always larger. This makes searching super fast.

---

## Tree Terminology

```
            1          ← Root (no parent)
          /   \
         2     3       ← Internal nodes (have children)
        / \     \
       4   5     6     ← 4 and 6 are leaves (no children)
      /
     7                 ← Leaf

Depth of node 5: 2 (edges from root to node)
Height of tree: 3 (edges from root to deepest leaf)
```

| Term | Meaning |
|------|---------|
| Root | Top node, no parent |
| Leaf | Node with no children |
| Edge | Connection between parent and child |
| Depth | Distance from root to node |
| Height | Distance from node to deepest leaf |
| Level | All nodes at same depth |
| Subtree | A node and all its descendants |

### Node Definition

```java
class TreeNode {
    int val;
    TreeNode left;
    TreeNode right;
    
    TreeNode(int val) {
        this.val = val;
    }
}
```

---

## Binary Tree Traversals

### The Big Four

```
        1
       / \
      2   3
     / \
    4   5

Inorder   (Left, Root, Right):  4, 2, 5, 1, 3
Preorder  (Root, Left, Right):  1, 2, 4, 5, 3
Postorder (Left, Right, Root):  4, 5, 2, 3, 1
Level Order (BFS):              1, 2, 3, 4, 5
```

### Inorder (LNR) — Gives sorted order for BST

```java
// Recursive
public void inorder(TreeNode root, List<Integer> result) {
    if (root == null) return;
    inorder(root.left, result);   // L
    result.add(root.val);          // N (process node)
    inorder(root.right, result);  // R
}

// Iterative (using stack)
public List<Integer> inorderIterative(TreeNode root) {
    List<Integer> result = new ArrayList<>();
    Deque<TreeNode> stack = new ArrayDeque<>();
    TreeNode curr = root;
    
    while (curr != null || !stack.isEmpty()) {
        // Go as far left as possible
        while (curr != null) {
            stack.push(curr);
            curr = curr.left;
        }
        curr = stack.pop();
        result.add(curr.val);
        curr = curr.right;
    }
    return result;
}
```

### Preorder (NLR) — Used for serialization

```java
public void preorder(TreeNode root, List<Integer> result) {
    if (root == null) return;
    result.add(root.val);          // N
    preorder(root.left, result);   // L
    preorder(root.right, result);  // R
}
```

### Postorder (LRN) — Used for deletion, calculating size

```java
public void postorder(TreeNode root, List<Integer> result) {
    if (root == null) return;
    postorder(root.left, result);  // L
    postorder(root.right, result); // R
    result.add(root.val);          // N
}
```

### Memory Trick

```
In-order:   L N R  (Left, Node, Right) — "in" the middle
Pre-order:  N L R  (Node first) — "pre" means before
Post-order: L R N  (Node last) — "post" means after
```

---

## BFS (Level Order)

```java
public List<List<Integer>> levelOrder(TreeNode root) {
    List<List<Integer>> result = new ArrayList<>();
    if (root == null) return result;
    
    Queue<TreeNode> queue = new LinkedList<>();
    queue.offer(root);
    
    while (!queue.isEmpty()) {
        int levelSize = queue.size(); // KEY: capture level size
        List<Integer> level = new ArrayList<>();
        
        for (int i = 0; i < levelSize; i++) {
            TreeNode node = queue.poll();
            level.add(node.val);
            if (node.left != null) queue.offer(node.left);
            if (node.right != null) queue.offer(node.right);
        }
        result.add(level);
    }
    return result;
}
```

**Visualization:**
```
        3
       / \
      9   20
         /  \
        15   7

Queue processing:
Level 0: [3]        → result: [[3]]
Level 1: [9, 20]    → result: [[3], [9, 20]]
Level 2: [15, 7]    → result: [[3], [9, 20], [15, 7]]
```

---

## Binary Search Tree

### Property
For every node: **all left descendants < node < all right descendants**

```
        8
       / \
      3   10
     / \    \
    1   6    14
       / \   /
      4   7 13

Inorder: 1, 3, 4, 6, 7, 8, 10, 13, 14 (SORTED!)
```

### Search — O(log n) average, O(n) worst

```java
public TreeNode search(TreeNode root, int target) {
    if (root == null || root.val == target) return root;
    if (target < root.val) return search(root.left, target);
    return search(root.right, target);
}
```

### Insert — O(log n) average

```java
public TreeNode insert(TreeNode root, int val) {
    if (root == null) return new TreeNode(val);
    if (val < root.val) root.left = insert(root.left, val);
    else root.right = insert(root.right, val);
    return root;
}
```

### Delete — O(log n) average

```java
public TreeNode delete(TreeNode root, int key) {
    if (root == null) return null;
    
    if (key < root.val) {
        root.left = delete(root.left, key);
    } else if (key > root.val) {
        root.right = delete(root.right, key);
    } else {
        // Found the node to delete
        if (root.left == null) return root.right;
        if (root.right == null) return root.left;
        
        // Node has two children: replace with inorder successor
        TreeNode successor = findMin(root.right);
        root.val = successor.val;
        root.right = delete(root.right, successor.val);
    }
    return root;
}

private TreeNode findMin(TreeNode node) {
    while (node.left != null) node = node.left;
    return node;
}
```

### Validate BST (LeetCode 98)

```java
public boolean isValidBST(TreeNode root) {
    return validate(root, Long.MIN_VALUE, Long.MAX_VALUE);
}

private boolean validate(TreeNode node, long min, long max) {
    if (node == null) return true;
    if (node.val <= min || node.val >= max) return false;
    return validate(node.left, min, node.val) &&
           validate(node.right, node.val, max);
}
```

---

## Classic Problems

### 1. Maximum Depth (LeetCode 104)

```java
public int maxDepth(TreeNode root) {
    if (root == null) return 0;
    return 1 + Math.max(maxDepth(root.left), maxDepth(root.right));
}
```

### 2. Invert Binary Tree (LeetCode 226)

```java
public TreeNode invertTree(TreeNode root) {
    if (root == null) return null;
    TreeNode temp = root.left;
    root.left = invertTree(root.right);
    root.right = invertTree(temp);
    return root;
}
```

### 3. Lowest Common Ancestor (LeetCode 236)

```java
public TreeNode lowestCommonAncestor(TreeNode root, TreeNode p, TreeNode q) {
    if (root == null || root == p || root == q) return root;
    
    TreeNode left = lowestCommonAncestor(root.left, p, q);
    TreeNode right = lowestCommonAncestor(root.right, p, q);
    
    if (left != null && right != null) return root; // split point = LCA
    return left != null ? left : right;
}
```

### 4. Diameter of Binary Tree (LeetCode 543)

```java
private int diameter = 0;

public int diameterOfBinaryTree(TreeNode root) {
    height(root);
    return diameter;
}

private int height(TreeNode node) {
    if (node == null) return 0;
    int left = height(node.left);
    int right = height(node.right);
    diameter = Math.max(diameter, left + right); // update diameter
    return 1 + Math.max(left, right);
}
```

### 5. Same Tree / Symmetric Tree (LeetCode 100/101)

```java
public boolean isSameTree(TreeNode p, TreeNode q) {
    if (p == null && q == null) return true;
    if (p == null || q == null) return false;
    return p.val == q.val && 
           isSameTree(p.left, q.left) && 
           isSameTree(p.right, q.right);
}

public boolean isSymmetric(TreeNode root) {
    return isMirror(root.left, root.right);
}

private boolean isMirror(TreeNode t1, TreeNode t2) {
    if (t1 == null && t2 == null) return true;
    if (t1 == null || t2 == null) return false;
    return t1.val == t2.val && 
           isMirror(t1.left, t2.right) && 
           isMirror(t1.right, t2.left);
}
```

### 6. Path Sum (LeetCode 112/113)

```java
// Has path with target sum?
public boolean hasPathSum(TreeNode root, int targetSum) {
    if (root == null) return false;
    if (root.left == null && root.right == null) return root.val == targetSum;
    return hasPathSum(root.left, targetSum - root.val) ||
           hasPathSum(root.right, targetSum - root.val);
}
```

### 7. Serialize and Deserialize (LeetCode 297)

```java
public String serialize(TreeNode root) {
    if (root == null) return "null";
    return root.val + "," + serialize(root.left) + "," + serialize(root.right);
}

public TreeNode deserialize(String data) {
    Queue<String> queue = new LinkedList<>(Arrays.asList(data.split(",")));
    return buildTree(queue);
}

private TreeNode buildTree(Queue<String> queue) {
    String val = queue.poll();
    if (val.equals("null")) return null;
    TreeNode node = new TreeNode(Integer.parseInt(val));
    node.left = buildTree(queue);
    node.right = buildTree(queue);
    return node;
}
```

---

## Interview Tips

1. **DFS vs BFS:** Use DFS (recursion) for most tree problems. Use BFS for level-order.
2. **Recursive template:** Base case (null check) → recurse left → recurse right → combine
3. **Global variable trick:** Use class-level variable for diameter/max-path problems
4. **BST property:** Inorder traversal = sorted. Use this for validation.
5. **Common edge cases:** null root, single node, skewed tree (linked list)

---

## Summary

```
┌──────────────────────────────────────────────────┐
│            TREE CHEAT SHEET                       │
├──────────────────────────────────────────────────┤
│                                                  │
│  TRAVERSALS:                                     │
│  • Inorder (L,N,R): sorted for BST              │
│  • Preorder (N,L,R): serialize/copy              │
│  • Postorder (L,R,N): delete/size                │
│  • Level order: BFS with queue                   │
│                                                  │
│  BST:                                            │
│  • Search/Insert/Delete: O(log n) avg            │
│  • Validate: pass min/max range down             │
│  • Inorder = sorted                              │
│                                                  │
│  PATTERNS:                                       │
│  • Height/Depth → recursive max                  │
│  • LCA → find split point                        │
│  • Path sum → subtract as you go down            │
│  • Serialize → preorder with null markers        │
│                                                  │
└──────────────────────────────────────────────────┘
```

---

[← Trees](./README.md) | [Advanced Trees →](./02-advanced-trees.md)
