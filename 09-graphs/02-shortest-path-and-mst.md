# Shortest Path & Minimum Spanning Tree

> Finding optimal routes and minimum-cost networks in weighted graphs.

[← Fundamentals](./01-fundamentals-and-traversal.md) | [Sorting →](../10-sorting/)

---

## Table of Contents

1. [Dijkstra's Algorithm](#dijkstras-algorithm)
2. [Bellman-Ford Algorithm](#bellman-ford)
3. [Floyd-Warshall Algorithm](#floyd-warshall)
4. [Minimum Spanning Tree — Kruskal's](#kruskals-mst)
5. [Minimum Spanning Tree — Prim's](#prims-mst)
6. [Algorithm Selection Guide](#algorithm-selection-guide)

---

## Dijkstra's Algorithm

### When to Use
Shortest path from **one source** to all other nodes. **No negative weights.**

### Intuition
Greedy: always expand the closest unvisited node. Like filling water from a source — it reaches closer nodes first.

### Implementation

```java
public int[] dijkstra(List<List<int[]>> graph, int source) {
    int n = graph.size();
    int[] dist = new int[n];
    Arrays.fill(dist, Integer.MAX_VALUE);
    dist[source] = 0;
    
    // Min-heap: {distance, node}
    PriorityQueue<int[]> pq = new PriorityQueue<>((a, b) -> a[0] - b[0]);
    pq.offer(new int[]{0, source});
    
    while (!pq.isEmpty()) {
        int[] curr = pq.poll();
        int d = curr[0], u = curr[1];
        
        if (d > dist[u]) continue; // skip outdated entry
        
        for (int[] edge : graph.get(u)) {
            int v = edge[0], weight = edge[1];
            if (dist[u] + weight < dist[v]) {
                dist[v] = dist[u] + weight;
                pq.offer(new int[]{dist[v], v});
            }
        }
    }
    
    return dist;
}
```

### Visualization

```
Graph:
  A --1-- B --2-- C
  |              /
  4            1
  |          /
  D ---3--- E

Dijkstra from A:
Step 1: dist = [A:0, B:∞, C:∞, D:∞, E:∞]
        Process A: update B=1, D=4
Step 2: dist = [A:0, B:1, C:∞, D:4, E:∞]
        Process B(closest): update C=3
Step 3: dist = [A:0, B:1, C:3, D:4, E:∞]
        Process C: update E=4
Step 4: dist = [A:0, B:1, C:3, D:4, E:4]
        Process D: update E=min(4, 4+3)=4 (no change)
Final:  [A:0, B:1, C:3, D:4, E:4]
```

### Complexity
- Time: O((V + E) log V) with binary heap
- Space: O(V + E)

### Network Delay Time (LeetCode 743)

```java
public int networkDelayTime(int[][] times, int n, int k) {
    List<List<int[]>> graph = new ArrayList<>();
    for (int i = 0; i <= n; i++) graph.add(new ArrayList<>());
    for (int[] t : times) graph.get(t[0]).add(new int[]{t[1], t[2]});
    
    int[] dist = dijkstra(graph, k); // reuse above method
    
    int maxDist = 0;
    for (int i = 1; i <= n; i++) {
        if (dist[i] == Integer.MAX_VALUE) return -1;
        maxDist = Math.max(maxDist, dist[i]);
    }
    return maxDist;
}
```

---

## Bellman-Ford

### When to Use
Shortest path from one source. **Handles negative weights.** Can detect negative cycles.

### Algorithm
Relax ALL edges V-1 times. If you can still relax on the Vth iteration → negative cycle.

```java
public int[] bellmanFord(int[][] edges, int n, int source) {
    int[] dist = new int[n];
    Arrays.fill(dist, Integer.MAX_VALUE);
    dist[source] = 0;
    
    // Relax all edges V-1 times
    for (int i = 0; i < n - 1; i++) {
        for (int[] edge : edges) {
            int u = edge[0], v = edge[1], w = edge[2];
            if (dist[u] != Integer.MAX_VALUE && dist[u] + w < dist[v]) {
                dist[v] = dist[u] + w;
            }
        }
    }
    
    // Check for negative cycle (Vth iteration)
    for (int[] edge : edges) {
        int u = edge[0], v = edge[1], w = edge[2];
        if (dist[u] != Integer.MAX_VALUE && dist[u] + w < dist[v]) {
            throw new RuntimeException("Negative cycle detected!");
        }
    }
    
    return dist;
}
```

### Cheapest Flights Within K Stops (LeetCode 787)

```java
public int findCheapestPrice(int n, int[][] flights, int src, int dst, int k) {
    int[] dist = new int[n];
    Arrays.fill(dist, Integer.MAX_VALUE);
    dist[src] = 0;
    
    // Bellman-Ford with at most k+1 relaxations
    for (int i = 0; i <= k; i++) {
        int[] temp = dist.clone(); // use previous iteration's values
        for (int[] flight : flights) {
            int u = flight[0], v = flight[1], w = flight[2];
            if (dist[u] != Integer.MAX_VALUE && dist[u] + w < temp[v]) {
                temp[v] = dist[u] + w;
            }
        }
        dist = temp;
    }
    
    return dist[dst] == Integer.MAX_VALUE ? -1 : dist[dst];
}
```

### Complexity
- Time: O(V × E)
- Space: O(V)

---

## Floyd-Warshall

### When to Use
**All pairs** shortest path. Small graphs (V ≤ 400).

### Algorithm
Dynamic programming: for each intermediate node k, check if going through k improves the path from i to j.

```java
public int[][] floydWarshall(int[][] graph, int n) {
    int[][] dist = new int[n][n];
    
    // Initialize
    for (int i = 0; i < n; i++) {
        Arrays.fill(dist[i], Integer.MAX_VALUE / 2);
        dist[i][i] = 0;
    }
    for (int[] edge : graph) {
        dist[edge[0]][edge[1]] = edge[2];
    }
    
    // DP: try each node as intermediate
    for (int k = 0; k < n; k++) {
        for (int i = 0; i < n; i++) {
            for (int j = 0; j < n; j++) {
                dist[i][j] = Math.min(dist[i][j], dist[i][k] + dist[k][j]);
            }
        }
    }
    
    return dist;
}
```

### Complexity
- Time: O(V³)
- Space: O(V²)

---

## Kruskal's MST

### When to Use
Minimum Spanning Tree — connect all nodes with minimum total edge weight.

### Algorithm
Sort edges by weight. Add edges greedily (smallest first) if they don't form a cycle (use Union-Find).

```java
public int kruskalMST(int n, int[][] edges) {
    // Sort edges by weight
    Arrays.sort(edges, (a, b) -> a[2] - b[2]);
    
    UnionFind uf = new UnionFind(n);
    int totalWeight = 0;
    int edgesUsed = 0;
    
    for (int[] edge : edges) {
        int u = edge[0], v = edge[1], w = edge[2];
        if (uf.union(u, v)) { // no cycle
            totalWeight += w;
            edgesUsed++;
            if (edgesUsed == n - 1) break; // MST complete
        }
    }
    
    return edgesUsed == n - 1 ? totalWeight : -1; // -1 if not connected
}
```

### Min Cost to Connect All Points (LeetCode 1584)

```java
public int minCostConnectPoints(int[][] points) {
    int n = points.length;
    List<int[]> edges = new ArrayList<>();
    
    // Generate all edges with Manhattan distance
    for (int i = 0; i < n; i++) {
        for (int j = i + 1; j < n; j++) {
            int dist = Math.abs(points[i][0] - points[j][0]) + 
                       Math.abs(points[i][1] - points[j][1]);
            edges.add(new int[]{i, j, dist});
        }
    }
    
    edges.sort((a, b) -> a[2] - b[2]);
    
    UnionFind uf = new UnionFind(n);
    int cost = 0;
    for (int[] edge : edges) {
        if (uf.union(edge[0], edge[1])) {
            cost += edge[2];
        }
    }
    return cost;
}
```

---

## Prim's MST

### Algorithm
Start from any node. Always add the cheapest edge connecting the MST to a non-MST node.

```java
public int primMST(List<List<int[]>> graph, int n) {
    boolean[] inMST = new boolean[n];
    PriorityQueue<int[]> pq = new PriorityQueue<>((a, b) -> a[1] - b[1]); // {node, weight}
    pq.offer(new int[]{0, 0}); // start from node 0
    
    int totalWeight = 0;
    int nodesAdded = 0;
    
    while (!pq.isEmpty() && nodesAdded < n) {
        int[] curr = pq.poll();
        int node = curr[0], weight = curr[1];
        
        if (inMST[node]) continue;
        inMST[node] = true;
        totalWeight += weight;
        nodesAdded++;
        
        for (int[] edge : graph.get(node)) {
            if (!inMST[edge[0]]) {
                pq.offer(new int[]{edge[0], edge[1]});
            }
        }
    }
    
    return totalWeight;
}
```

---

## Algorithm Selection Guide

```
┌──────────────────────────────────────────────────────────┐
│          GRAPH ALGORITHM SELECTION                         │
├──────────────────────────────────────────────────────────┤
│                                                          │
│  SHORTEST PATH:                                          │
│  • Unweighted → BFS                                     │
│  • Weighted, no negative → Dijkstra                     │
│  • Negative weights → Bellman-Ford                      │
│  • All pairs → Floyd-Warshall                           │
│  • K stops limit → Modified Bellman-Ford                │
│                                                          │
│  MST (connect all nodes cheaply):                        │
│  • Sparse graph → Kruskal (sort edges + Union-Find)     │
│  • Dense graph → Prim (priority queue)                  │
│                                                          │
│  CONNECTED COMPONENTS:                                   │
│  • Static → DFS/BFS/Union-Find                          │
│  • Dynamic (adding edges) → Union-Find                  │
│                                                          │
│  CYCLE DETECTION:                                        │
│  • Undirected → Union-Find or DFS                       │
│  • Directed → DFS with coloring (white/gray/black)      │
│                                                          │
│  ORDERING:                                               │
│  • Task dependencies → Topological Sort                 │
│                                                          │
└──────────────────────────────────────────────────────────┘
```

---

[← Fundamentals](./01-fundamentals-and-traversal.md) | [Sorting →](../10-sorting/)
