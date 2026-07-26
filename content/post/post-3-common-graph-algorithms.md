
# Prim's Algorithm
Prim's algorithm is to find minimum-spanning-tree.

Core Steps:
0, `in_mst[i]`: records whether a vertex i is added in MST.
   `distance[i]`: records the distance of vertex `i` to current MST (when it's not in MST yet). The `distance to MST` is defined as the mininum distance btw this vertex and each vertex in MST. It's the minimum weight of edges that connect this vertex and vertexes in MST. Note this distance is the key difference from the Dijkstra's algorithm. 
1, Find the cloest vertex to current MST, and add it in MST. Usually an additial priroity queue is used to help find the closest vertex.
2, Update distance of remaining vertexes by iterating over each outgoing edge of the newly added vertex.
3, Repeat until all vertexes are added.

# Kruskal's Algorithm

Kruskal's algorithm solves the same problem as Prim's, except it works by manipulating edges intead of vertexes.

0,
1, Sort all edges by weights in increasing order.
2, Pick an edge one by one from lowest to highest:
    if this edge does not create a circle with current MST, add it to the MST; otherwise, skip this edge.
3, Repeat until `n-1` edges are added.

The union-find/disjoint set methoid is usually used to check whether an edge creates a circle.

# Dijkstra's Algorithm
Dijkstra's algorithm is to find single-source shortest path in a graph, this algorithm requires all edges have non-negative weights. In contrast, Bellman-Ford algorithm is to find single-source shortest path as well, but has no non-negativity requirements on edge weights.

Dikstra's algorithm iterates over outing edges of current vertex while Bellman-Ford over all edges each relaxation.

# Bellman-Ford Algorithm

# Floyd's Algorithm

# A* Algorithm