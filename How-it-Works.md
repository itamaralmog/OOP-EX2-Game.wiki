# How it Works

   1. How the project actually works?
   2. What each department is used for in the project?

## How the project actually works?
The project works by integrating the classes related to the graph and the game arena as a whole that will create the game together.
For the game to work together with the display and the algorithm needs to combine all the classes together.
## What each department is used for in the project?
The graph of the project actually uses additional departments to build it.
First class from which the graph is constructed is a class class NodeData.
This class represents the nodes of the graph.
The second class the graph uses is a class EdgeData.
This class has a representation of the edge in the graph including its weight and source node and target node.
In the third class, everything concentrates and creates the graph in the class DWGraph_DS.
This department has everything to do with graph connecting nodes deleting nodes and edges.
To implement algorithms on the graph there is the class DWGraph_Algo.
This class has functions for the shortest way in the graph from node to node and there is a copy of a graph,there is also saving and uploading a graph from a format json.
After all these classes come the classes that are starting to realize the game itself like a class Arena.
This department basically creates an arena of the game where there is everything needed to play the Pokémon agents and the graph.
The Pokémon department has everything there is to know about the Pokémon, and the agent's department has everything it know about the agent and also to update it.
The Arena class has the update of the Pokemon rib and the range of the graph for the frame.
The classes related to the display are assisted by the arena class and other classes that create points on display depending on the range required.
Plus there's the algorithm that works through some of the departments I mentioned The bulk of the algorithm is the short way method that found in the DWGraph_Algo. 