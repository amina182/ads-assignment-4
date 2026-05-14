Assignment 4: Graph Traversal and Representation System 

A. Project Overview 
- 
 This project demonstrates the implementation of graph data structures and graph traversal algorithms in Java.
 
The system uses an adjacency list representation to store graph connections efficiently.

The project includes:
- Vertex class
- Edge class
- Graph class 
- BFS traversal 
- DFS traversal 
- Experimental performance analysis 

Description of graph structure 
-
A graph is a non-linear data structure consisting of vertices (nodes) and edges (connections between nodes). Graphs are used to represent relationships between objects.

In this project, the graph is implemented using an adjacency list representation, where each vertex stores a list of its neighboring vertices.

Graphs are commonly used in:
- Social networks
- GPS navigation systems
- Computer networks
- Recommendation systems
- Artificial intelligence

Explanation of vertices and edges
-
Vertices are the nodes of the graph that represent objects or locations. Each vertex has a unique identifier.

Edges are connections between vertices. They represent relationships or paths between nodes. 

In this project, the graph uses undirected edges, meaning connections work in both directions.

Overview of BFS and DFS
-
- Breadth-First Search (BFS)

BFS explores the graph level by level. It visits all neighboring vertices before moving deeper into the graph.
BFS uses a Queue data structure.

- Depth-First Search (DFS)

DFS explores one branch deeply before backtracking.
DFS uses recursion or a Stack data structure.

B. Class Descriptions
-

Vertex Class
-

The Vertex class represents a graph node.

Responsibilities:
- Store vertex ID
- Provide getter methods
- Represent vertex as text

Main Components:

- id
- Constructor
- getId()
- toString()

Edge Class
-

The Edge class represents a connection between two vertices.

Responsibilities:
- Store source vertex
- Store destination vertex
- Provide getter methods

Main Components:
- source
- destination
- Constructor
- Getters
- toString()

Graph Class
-

The Graph class stores the graph structure and traversal algorithms.

Responsibilities:
- Add vertices
- Add edges
- Store adjacency list
- Perform BFS traversal
- Perform DFS traversal

Main Methods:
- addVertex()
- addEdge()
- printGraph()
- bfs()
- dfs()

Explanation of Adjacency List Representation
- 

An adjacency list stores a list of neighbors for every vertex.

Example:

0 → 1 2

1 → 0 3

2 → 0

3 → 1

Advantages:
- Memory efficient
- Fast traversal
- Easy edge insertion
- Suitable for sparse graphs

C. Algorithm Descriptions
- 

Breadth-First Search (BFS), step-by-step explanation:
-
- Start from the selected vertex
- Mark it as visited
- Add it to the queue
- Remove vertex from queue
- Visit all unvisited neighbors
- Add neighbors to queue
- Repeat until queue becomes empty

BFS Use Cases:
-
- Shortest path search
- GPS navigation
- Social network analysis
- Web crawling

BFS Time Complexity: O(V+E)
-


Where:
- V = number of vertices
- E = number of edges

Depth-First Search (DFS), step-by-step explanation:
-
- Start from selected vertex
- Mark vertex as visited
- Visit one neighbor deeply
- Continue recursively
- Backtrack when no unvisited neighbors remain

DFS Use Cases:
-

- Maze solving
- Cycle detection
- Topological sorting
- Path finding

DFS Time Complexity : O(V+E)
-


D. Experimental Results
-
Execution Time Comparison Table
-
| Graph Size           | BFS Time (ns) | DFS Time (ns) |
|----------------------|---------------|---------------|
| 10     vertices      | 294000        | 84333         |
| 30        vertices   | 354125        | 166083        |
| 100         vertices | 601625        | 644417        | 

Observations and Patterns
-

- Execution time increases when graph size increases.
- DFS was slightly faster in most experiments.
- Both algorithms followed the expected complexity:
O(V+E)

- BFS explores level by level, while DFS explores deeply.
- Traversal order depends on graph structure and edge connections.
- BFS is preferred for shortest path problems.
- DFS is preferred for recursive exploration and cycle detection.

Analysis Questions:
-
1. How does graph size affect BFS and DFS performance?

      - As the number of vertices and edges increases, both BFS and DFS take more time because they have more nodes to visit and process. The larger the graph, the slower both algorithms become.
2. Which traversal is faster in your experiments?

      - DFS was slightly faster in most of my results, but the difference between BFS and DFS was not very large and sometimes changes depending on the graph.
3. Do results match the expected complexity O(V + E)?

      - Yes, the results match O(V + E) because when the graph size increases, the execution time of both BFS and DFS also increases in a similar pattern.
4. How does graph structure affect traversal order?

      - Graph structure affects the order of visiting nodes. BFS visits nodes level by level, while DFS goes deep into one path first. The adjacency list order also changes the traversal sequence.
5. When is BFS preferred over DFS?

      - BFS is preferred when we need the shortest path in an unweighted graph or when we want to explore nodes level by level, like in social networks or navigation systems.
6. What are the limitations of DFS?

      - DFS can go very deep into one path, which may not be efficient. It can also use more memory due to recursion and is not suitable for finding the shortest path in unweighted graphs.








E. Screenshots
-
![screen1](docs/screenshots/screen1.png)
![screen2](docs/screenshots/screen2.png)
![screen3](docs/screenshots/screen3.png)

F. Reflection Section
-
This assignment helped me understand how graph traversal algorithms work and how graphs can be represented using adjacency lists. I learned that graphs are very useful for representing relationships between objects and solving real-world problems such as navigation systems and social networks.

I also learned the differences between BFS and DFS:
- BFS explores graphs level by level and is useful for shortest path problems, 
- while DFS explores deeply and is useful for recursive searching and cycle detection. 

One of the main challenges during implementation was correctly handling visited vertices to avoid infinite loops. 