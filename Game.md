#Game structure
To give our game the abillity to run and fullfile his purpose we need to use some more objects to accomplished it.

First we have the util package to help us convert location of each component on the graph to <x, y, z> location on the frame that will appear.

## Arena

After we gor our util package we need an game area to play on, and fo this purpose we create the Arena. The Arena holds a list of pokemon's and a list of agent's that currently are on the graph, and the graph itself. The Arena has also the game service which tells the Arena what graph to place, based on the info from the chosen level.

Note: Arena is **static** class. you can use the method of it without creatin an object.

To create an Arena, do this:

`Arena arena = new Arena();`
`arena.setGraph(DWGraph_DS graph);`
`arena.setGame(game_service);`

## CL_Agent

This class create an ocject who represent an agent to play with. moreover, CL_Agent has a method which is the main logically method to calculate the next node.

Creating an agent:

`CL_Agent agent = new CL_Agent(DWGraph_DS graph, int start_node);`

After we create one, thre are many method we can use to extract or insert new info to the agent.

### findNearPokaPath

This is the main method in an agent. we use it to find the next node to go, based on the info there is on the graph.

This method go threw all the availaible pokemons and for each one it call's to ShortestPath from DWGraph_Algo. By doing this we find which pokemon we should go and waht the path to it. More on this, notice that the calculation for best pokemon not based only on weight, but also on the value of file:/C:/Users/Amit%20Hajaj/IdeaProjects/Ex2/src/api/DWGraph_DS.javathe pokemon there.

## CL_Pokemon

This class represent a pokemon on the graph and the arena. To create one, do this:

`CL_Pokemon pok = new CL_Pokemon(Point_3D location, int type, double value, double speed, edge_data edge);`

type means the direction of the edge the pokemon sit on. 

speed allways set to 1 at the start.

The rest of the class is mainlly getters ans setters.

## myFrame
This class extends JFrame and it is the frame that holds the GUI for the game. The main work on the GUI is on myPanel.
To creat one, do this:

`myFrame frame = new myFrame(String frame name on top);`


## myPanel

Here the main work for the GUI part of the game is performed. This class extends JPanel.
Most of this class method is draw method's that each one draw's different part of the game.(graph, pokemon's, agent's and game details).
Most of them are private except the paint one because we use it in the middle of the game to refresh the panel with the new information.


## running the game

To do this, we have the Ex2 class that run's the game. It start with two question box'es for the user ID and the level to play.
Note: Only 9 digits user ID is accepted, an only 0-23 level is accepted. 


