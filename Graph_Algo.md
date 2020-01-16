This class represents the algorithms that can be activated on the graph.         

**This class include the methods (the relevant):**
* init - graph type to algorithm graph type
* clearG - clear graph and set him (info- originak weight, weight- infinity, tag-0 not visited)
* init - load graph
* save - save graph
* isConnected - return if graph is connected or not

cases:

~ empty graph return true

~ graph with 1 vertex return true

* shortestPathDist - return shortest path distance between source to destination

cases:

~ vertex to himself return 0

~ not connected source to destination return infinity 

* shortestPath - return nodes vertex list of shortest path between source to destination

cases:

~ vertex to himself return this vertex

~ not connected source to destination return nothing

* TSP - get list of vertex that we want to go through them and return nodes vertex list of shortest path between source to destination with wanted vertex 

cases: 

~ no target vertex return null

~ 1 target vertex return this vertex

* copy