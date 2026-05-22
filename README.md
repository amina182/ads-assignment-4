Bonus Task — Dijkstra’s Algorithm
-

Overview of Dijkstra’s Algorithm
-

Dijkstra’s Algorithm is a shortest path algorithm used in weighted graphs. The algorithm finds the minimum distance from one starting vertex to all other vertices in the graph.


Unlike BFS and DFS:

- BFS and DFS only traverse or explore the graph
- Dijkstra’s Algorithm calculates the shortest possible path between nodes

This algorithm is commonly used in:
- GPS navigation systems
- Google Maps
- Network routing
- Transportation systems
- Artificial intelligence
- Robotics

Weighted Graph Structure
-

To implement Dijkstra’s Algorithm, the graph was extended to support weighted edges.

Previously, the graph only stored connections between vertices:

0 → 1

After modification, each edge also stores a weight:

0 → 1 (4)

The number in parentheses represents the distance or cost between vertices.

Modifications Made for Bonus Task
-
Edge Class Modification
-

The Edge class was updated to include:

*private int weight;*

Responsibilities of the updated Edge class:
- Store source vertex
- Store destination vertex
- Store edge weight

Additional methods:
- getWeight()
- updated toString()

Graph Structure Modification
-
Previously, the adjacency list stored only neighboring vertices:

*Map<Integer, List<Integer>>*

For Dijkstra’s Algorithm, the adjacency list was updated to store weighted edges:

*Map<Integer, List<Edge>>*

This allows the graph to store:
- neighbor vertex
- edge weight

addEdge() Method Update
-
The addEdge() method was modified to include weights:

*addEdge(int from, int to, int weight)*

Now each edge stores:
- source
- destination
- weight

How Dijkstra’s Algorithm Works
-
The algorithm works by repeatedly selecting the closest unvisited vertex and updating the shortest distances to its neighboring vertices.

Step-by-Step Explanation:
-

*Step 1 — Initialize Distances*

An array called distance[] is created.

Initially:
- all distances are set to infinity
- the starting vertex distance is set to 0

Example:

Vertex 0 = 0

Vertex 1 = ∞

Vertex 2 = ∞

Vertex 3 = ∞

*Step 2 — Mark Vertices as Unvisited*

A boolean array called visited[] stores whether a vertex has already been processed.

Initially:
- all vertices are unvisited

*Step 3 — Find Closest Unvisited Vertex*

The algorithm searches for:
- the smallest distance
- among unvisited vertices

That vertex becomes the current vertex.

*Step 4 — Update Neighbor Distances*

For every neighboring vertex, the algorithm checks:

distance[cuurent] + weight < distance[neighbor]

If the new path is shorter:
- the distance is updated

*Step 5 — Repeat*

The algorithm repeats until:
- all vertices become visited

Dijkstra Algorithm Implementation Details
-
The implementation uses:
- arrays
- loops
- adjacency list with weights

Distance Array
-
*int[] distance*

Stores shortest known distance to every vertex.

Visited Array
-
*boolean[] visited*

Prevents processing the same vertex multiple times.

Complexity Analysis
-
Without using a priority queue:

O(V²)
-

Where:
- V = number of vertices

Reason:
- the algorithm repeatedly searches for the minimum distance vertex using loops

Advantages of Dijkstra’s Algorithm
-

- Finds shortest paths efficiently
- Works well for weighted graphs
- Useful in real-world navigation systems
- Guarantees optimal shortest path

Limitations of Dijkstra’s Algorithm
-

- Does not work correctly with negative edge weights
- Slower for very large graphs without priority queue
- Requires weighted graphs

Dijkstra Experimental Results
-

| Graph Size           | Dijkstra Time (ns) |
|----------------------|--------------------|
| 10     vertices      | 123833             |
| 30        vertices   | 179000             |
| 100         vertices | 746916             |


Observations
-
- Execution time increased as graph size increased.
- Dijkstra’s Algorithm was slower than BFS and DFS because it calculates shortest distances.
- Weighted edges increased processing complexity.
- The algorithm successfully found shortest paths between vertices.

Screenshots
-
![screen4](docs/screenshots/screen4.png)
![screen5](docs/screenshots/screen5.png)
![screen6](docs/screenshots/screen6.png)
![screen7](docs/screenshots/screen7.png)

Conclusion About Bonus Task
-
The bonus task improved my understanding of weighted graphs and shortest path algorithms. Implementing Dijkstra’s Algorithm helped me understand how shortest distances are calculated dynamically and updated during traversal.  