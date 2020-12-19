# Graph object.
To implement that idea we first need to creae a graph object, and for that we need to create a node object and an edge object.

## node
node object represent a node in graph with his neighbors and location.
to create a node, type:

`node_data node = new node_data(int id);`

## edge
edge object represent an edge between two nodes. therefor it need to hold two nodes and a weight.
to create edge object, type:

`edge_data edge = new edge_data(int source node, int destination node, double weight of the edge);`

## directed weighted graph
now when we have nodes and edges we can create a graph. 
to creat one type:

`DWGraph_DS grap = new DWGraph_DS();`
after we have graph we can add nodes and creates edges like this:

add node: `graph.addNode(node_data n);`

create an edge: `graph.connect(int node1, int node2, double weight of the node);`

This are the basic method to start a graph. one can see more at the supplied javaDoc or just by cloning the project and start playing with it. 

After we created the graph object we can create a graph_algorithms object to performs some chosen algorithms on the graph.

# Graph algorithms object

this object contain some method which can give back the info whether a graph is connected or to give the shortest path between two nodes.

## creation 

to do so we need to create an object of graph algorithm and initialize it with a grpah.

`DWGraph_Algo graphAlgo = new DWGraph_Algo();`

`graphAlgo.init(DWGraph_DS graph);`

now when we create this object we can perform our algorithms like this:

`graphAlgo.isonnected();`

`graphAlgo.shortestPathDist(int source_node, int destination_node);`
