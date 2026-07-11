# Graph Fundamentals & Traversal

> Graphs = Nodes + Edges. Master DFS, BFS, Topological Sort, and Union-Find.

[← Graphs](./README.md) | [Shortest Path & MST →](./02-shortest-path-and-mst.md)

---

## Table of Contents

1. [ELI10](#eli10)
2. [Graph Terminology](#graph-terminology)
3. [Representation](#representation)
4. [DFS (Depth-First Search)](#dfs)
5. [BFS (Breadth-First Search)](#bfs)
6. [Topological Sort](#topological-sort)
7. [Union-Find (Disjoint Set)](#union-find)
8. [Classic Problems](#classic-problems)
9. [Summary](#summary)

---

## ELI10

A graph is like a map of cities (nodes) connected by roads (edges). Unlike trees, graphs can have cycles (you can drive in circles), multiple paths between cities, and roads that only go one way (directed).

---

## Graph Terminology

```
Undirected Graph:          Directed Graph (DAG):
    A --- B                    A → B
    |   / |                    ↓   ↓
    |  /  |                    C → D
    C --- D                    

Weighted Graph:
    A --5-- B
    |       |
    2       3
    |       |
    C --1-- D
```

| Term | Meaning |
|------|---------|
| Vertex (V) / Node | An entity |
| Edge (E) | Connection between two vertices |
| Directed | Edges have direction (A→B ≠ B→A) |
| Undirected | Edges go both ways |
| Weighted | Edges have costs/distances |
| Degree | Number of edges connected to a node |
| Path | Sequence of vertices connected by edges |
| Cycle | Path that starts and ends at same vertex |
| DAG | Directed Acyclic Graph (no cycles) |
| Connected | Every vertex reachable from every other |

---

## Representation

### Adjacency List (Most Common in Interviews)

```java
// Using List of Lists
List<List<Integer>> graph = new ArrayList<>();
for (int i = 0; i < n; i++) graph.add(new ArrayList<>());
graph.get(0).add(1); // edge 0 → 1
graph.get(0).add(2); // edge 0 → 2

// Using HashMap (for labeled nodes)
Map<Integer, List<Integer>> graph = new HashMap<>();
graph.computeIfAbsent(0, k -> new ArrayList<>()).add(1);

// Weighted graph
List<List<int[]>> graph = new ArrayList<>(); // int[] = {neighbor, weight}
graph.get(0).add(new int[]{1, 5}); // edge 0→1 with weight 5
```

### Adjacency Matrix

```java
int[][] matrix = new int[n][n];
matrix[0][1] = 1; // edge from 0 to 1
// For weighted: matrix[0][1] = 5 (weight 5)
```

### When to Use Which

| | Adjacency List | Adjacency Matrix |
|-|---------------|-----------------|
| Space | O(V + E) | O(V²) |
| Check edge exists | O(degree) | O(1) |
| Find all neighbors | O(degree) | O(V) |
| Best for | Sparse graphs (most interview problems) | Dense graphs, quick edge check |

---

## DFS

### Intuition
Go as deep as possible, then backtrack. Like exploring a maze — follow one path to the end, then come back and try another.

### Template

```java
// Recursive DFS
public void dfs(List<List<Integer>> graph, int node, boolean[] visited) {
    visited[node] = true;
    // Process node
    
    for (int neighbor : graph.get(node)) {
        if (!visited[neighbor]) {
            dfs(graph, neighbor, visited);
        }
    }
}

// Iterative DFS (using stack)
public void dfsIterative(List<List<Integer>> graph, int start) {
    boolean[] visited = new boolean[graph.size()];
    Deque<Integer> stack = new ArrayDeque<>();
    stack.push(start);
    
    while (!stack.isEmpty()) {
        int node = stack.pop();
        if (visited[node]) continue;
        visited[node] = true;
        // Process node
        
        for (int neighbor : graph.get(node)) {
            if (!visited[neighbor]) {
                stack.push(neighbor);
            }
        }
    }
}
```

### DFS on Grid (Number of Islands — LeetCode 200)

```java
public int numIslands(char[][] grid) {
    int count = 0;
    for (int i = 0; i < grid.length; i++) {
        for (int j = 0; j < grid[0].length; j++) {
            if (grid[i][j] == '1') {
                dfs(grid, i, j);
                count++;
            }
        }
    }
    return count;
}

private void dfs(char[][] grid, int r, int c) {
    if (r < 0 || r >= grid.length || c < 0 || c >= grid[0].length || grid[r][c] == '0')
        return;
    
    grid[r][c] = '0'; // mark visited
    dfs(grid, r + 1, c);
    dfs(grid, r - 1, c);
    dfs(grid, r, c + 1);
    dfs(grid, r, c - 1);
}
```

---

## BFS

### Intuition
Explore level by level. Like ripples in a pond — closest nodes first.

### Template

```java
public void bfs(List<List<Integer>> graph, int start) {
    boolean[] visited = new boolean[graph.size()];
    Queue<Integer> queue = new LinkedList<>();
    
    queue.offer(start);
    visited[start] = true;
    int distance = 0;
    
    while (!queue.isEmpty()) {
        int size = queue.size(); // process one level
        for (int i = 0; i < size; i++) {
            int node = queue.poll();
            // Process node at distance 'distance'
            
            for (int neighbor : graph.get(node)) {
                if (!visited[neighbor]) {
                    visited[neighbor] = true;
                    queue.offer(neighbor);
                }
            }
        }
        distance++;
    }
}
```

### BFS = Shortest Path in Unweighted Graph

```java
// Shortest path from source to all nodes
public int[] shortestPath(List<List<Integer>> graph, int source) {
    int[] dist = new int[graph.size()];
    Arrays.fill(dist, -1);
    dist[source] = 0;
    
    Queue<Integer> queue = new LinkedList<>();
    queue.offer(source);
    
    while (!queue.isEmpty()) {
        int node = queue.poll();
        for (int neighbor : graph.get(node)) {
            if (dist[neighbor] == -1) {
                dist[neighbor] = dist[node] + 1;
                queue.offer(neighbor);
            }
        }
    }
    return dist;
}
```

---

## Topological Sort

### What
Linear ordering of vertices in a DAG such that for every edge u→v, u comes before v.

### When to Use
- Course scheduling (prerequisites)
- Build system dependencies
- Task ordering

### Kahn's Algorithm (BFS-based)

```java
public List<Integer> topologicalSort(int numCourses, int[][] prerequisites) {
    List<List<Integer>> graph = new ArrayList<>();
    int[] inDegree = new int[numCourses];
    
    for (int i = 0; i < numCourses; i++) graph.add(new ArrayList<>());
    
    for (int[] pre : prerequisites) {
        graph.get(pre[1]).add(pre[0]); // pre[1] → pre[0]
        inDegree[pre[0]]++;
    }
    
    // Start with nodes having no prerequisites
    Queue<Integer> queue = new LinkedList<>();
    for (int i = 0; i < numCourses; i++) {
        if (inDegree[i] == 0) queue.offer(i);
    }
    
    List<Integer> order = new ArrayList<>();
    while (!queue.isEmpty()) {
        int node = queue.poll();
        order.add(node);
        
        for (int neighbor : graph.get(node)) {
            inDegree[neighbor]--;
            if (inDegree[neighbor] == 0) {
                queue.offer(neighbor);
            }
        }
    }
    
    // If order.size() != numCourses → cycle exists!
    return order.size() == numCourses ? order : new ArrayList<>();
}
```

### Course Schedule (LeetCode 207)

```java
public boolean canFinish(int numCourses, int[][] prerequisites) {
    return topologicalSort(numCourses, prerequisites).size() == numCourses;
}
```

---

## Union-Find

### What
Data structure to track connected components. Supports: "Are A and B connected?" and "Connect A and B" in near O(1).

### Implementation with Path Compression & Union by Rank

```java
class UnionFind {
    int[] parent;
    int[] rank;
    int components;
    
    public UnionFind(int n) {
        parent = new int[n];
        rank = new int[n];
        components = n;
        for (int i = 0; i < n; i++) parent[i] = i;
    }
    
    // Find root with path compression
    public int find(int x) {
        if (parent[x] != x) {
            parent[x] = find(parent[x]); // path compression
        }
        return parent[x];
    }
    
    // Union by rank
    public boolean union(int x, int y) {
        int rootX = find(x), rootY = find(y);
        if (rootX == rootY) return false; // already connected
        
        if (rank[rootX] < rank[rootY]) parent[rootX] = rootY;
        else if (rank[rootX] > rank[rootY]) parent[rootY] = rootX;
        else { parent[rootY] = rootX; rank[rootX]++; }
        
        components--;
        return true;
    }
    
    public boolean connected(int x, int y) {
        return find(x) == find(y);
    }
}
```

### Use Cases
- Number of connected components
- Detect cycle in undirected graph
- Kruskal's MST
- Account merge, friend circles

---

## Classic Problems

### Clone Graph (LeetCode 133)

```java
public Node cloneGraph(Node node) {
    if (node == null) return null;
    Map<Node, Node> map = new HashMap<>();
    return dfs(node, map);
}

private Node dfs(Node node, Map<Node, Node> map) {
    if (map.containsKey(node)) return map.get(node);
    
    Node clone = new Node(node.val);
    map.put(node, clone);
    
    for (Node neighbor : node.neighbors) {
        clone.neighbors.add(dfs(neighbor, map));
    }
    return clone;
}
```

### Pacific Atlantic Water Flow (LeetCode 417)

```java
public List<List<Integer>> pacificAtlantic(int[][] heights) {
    int m = heights.length, n = heights[0].length;
    boolean[][] pacific = new boolean[m][n];
    boolean[][] atlantic = new boolean[m][n];
    
    // DFS from ocean borders inward
    for (int i = 0; i < m; i++) {
        dfs(heights, pacific, i, 0, 0);
        dfs(heights, atlantic, i, n - 1, 0);
    }
    for (int j = 0; j < n; j++) {
        dfs(heights, pacific, 0, j, 0);
        dfs(heights, atlantic, m - 1, j, 0);
    }
    
    List<List<Integer>> result = new ArrayList<>();
    for (int i = 0; i < m; i++)
        for (int j = 0; j < n; j++)
            if (pacific[i][j] && atlantic[i][j])
                result.add(Arrays.asList(i, j));
    return result;
}

private void dfs(int[][] heights, boolean[][] visited, int r, int c, int prevHeight) {
    if (r < 0 || r >= heights.length || c < 0 || c >= heights[0].length) return;
    if (visited[r][c] || heights[r][c] < prevHeight) return;
    
    visited[r][c] = true;
    int[][] dirs = {{0,1},{0,-1},{1,0},{-1,0}};
    for (int[] d : dirs) dfs(heights, visited, r+d[0], c+d[1], heights[r][c]);
}
```

---

## Summary

```
┌──────────────────────────────────────────────────┐
│          GRAPH FUNDAMENTALS CHEAT SHEET          │
├──────────────────────────────────────────────────┤
│                                                  │
│  REPRESENTATION:                                 │
│  • Adjacency List (interview default)            │
│  • List<List<Integer>> or Map<Integer,List>      │
│                                                  │
│  TRAVERSAL:                                      │
│  • DFS: stack/recursion, go deep first           │
│  • BFS: queue, level by level, shortest path     │
│                                                  │
│  TOPOLOGICAL SORT (DAGs):                        │
│  • Kahn's: BFS with in-degree                   │
│  • "Can I finish all courses?" → topo sort      │
│                                                  │
│  UNION-FIND:                                     │
│  • "Are X and Y connected?" in O(1)             │
│  • Path compression + union by rank              │
│                                                  │
│  SIGNALS:                                        │
│  • "Connected components" → DFS/BFS/Union-Find  │
│  • "Shortest path unweighted" → BFS             │
│  • "Dependencies/ordering" → Topological Sort   │
│  • "Cycle detection" → DFS coloring / Union-Find│
│                                                  │
└──────────────────────────────────────────────────┘
```

---

[← Graphs](./README.md) | [Shortest Path & MST →](./02-shortest-path-and-mst.md)
