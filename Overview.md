# Overview
- We implement the interface **GraphAlgoInterface.py** and **GraphInterface.py**, as the files **GraphAlgo.py** and **DiGraph.py**

- Adding the ability to plot graph, calculate Strongly connected components, and Shortest path

- Comparing the graph performance vs NetworkX library and The java implementation from Ex2, look for performance overview tab to see more.

### Algorithms

#### Shortest path
 - We use the **Dijkstra** algorithm to calculate the shortest path between any two given nodes on the graph.

#### Strongly connected component
 - we use the **BFS** algorithm we run the algorithms both way for the incoming and outgoing edges, 
and the nodes we see on both ends must be from the same SCC.

#### Strongly connected components
- in this case we run the algorithm above, on every node that is not yet in a SCC, A.k.a we mark each node to be "taken" by some scc,
and if its not yet "taken" then it can be in a new SCC.
