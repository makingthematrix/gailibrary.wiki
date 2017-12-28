Another thing I rely on heavily in GAI are graphs. Graphs can be either spatial, or state diagrams. A spatial graph is more or less a map of the terrain the player and NPCs are located on. The nodes in the graph correspond to points in the 2D or 3D geometry of the game, and often they are used to calculate the closest path between two places, visibility between two points, or they are destinations of NPCs’ movements. A state diagram is a more abstract entity which help in decision-making. Nodes in the state diagrams may contain tokens. An event in the world may result in transporting a token from one node to another. Then, in another iteration, a function may check the state of the graph and compute a different result because of that change.
I plan to create a set of utility methods and traits working on spatial graphs (pathfinding, distance computation, etc) and another set for graphs used as state diagrams.

A graph consists of nodes and edges. Each node has an id, unique within the graph, but shared among other graphs. We assume that nodes with the same id in different graphs correspond to different characteristics of the same object. We can, for example, ask the position graph about the node closest to the NPC and a node closest to the player and then we can use their ids to ask the out-of-sight graph if NPC and the player see each other.

Lots of graphs methods return ids or pairs of ids (edges) as sets. Then we can perform operations on such sets: A + B (union), A – B (substraction), A * B (the common part), and A xor B (union without the common part). From what I've seen so far in the Rust standard library, I would probably want to stay away from it and code all this by myself. But maybe I'll find something nice on crates.io. 

Another useful feature in graphs is pathfinding. Given two ids the A* algoritthm may find the shortest path between them. The result is stored in a hashtable, so all consecutive calls will simply use it.

Usually edges has weight = 1.0, but it can be changed. 

A graph can be created from a set of edges:
```
new Graph(edges: Set<(NodeId, NodeId)>, directed: Boolean)
```
A separate set of nodes is not necessary, because we assume the graph is connected. If the directed flag is set to true, the constructor will create inverted edges if necessary, otherwise only those from the set will be used.

Or you can use a builder:
```
new GraphBuilder.add(NodeId).connect(NodeId).use(NodeId).chain(NodeId).build()
```
A spatial graph is a special kind of graph whose nodes, apart from the ids, have also points. Two different nodes in a spatial graph cannot have points which are equal. 
This means an optimization is possible: If all points were created by a, uhm, PointFactory, it could remember points by their positions and for the same position return the same point, which then would be equal by reference. Not sure if it’s worth, though.