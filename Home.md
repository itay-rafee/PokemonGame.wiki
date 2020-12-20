# Pokimon Game 
**(Optional implementation of the classes in this project)**

![](https://i.ibb.co/3zRcF50/pokimon.jpg)


1. [Game Rules & implementation of the game through weighted directed graph](#game-rules)
2. [Init Position](#init-position)
3. [How is the algorithm performed?](#how-is-the-algorithm-performed)
4. [Agent can not catch pokemon & how to solve it](#agent-can-not-catch-pokemon--how-to-solve-it)
5. [Our average scores](#our-average-scores)

## Game Rules:
In the Pokemon game we have to manage a group of agents whose goal is to catch as many Pokemon as possible before time runs out.
The more Pokemon we catch, the more points we gain.
The game is played on a changing game board, depending on the stage we have chosen to play (there are 24 different stages, with increasing difficulty).
In movement on the board it is on a weighted directed graph, on which Pokemon are randomly scattered, which agents can catch by moving in close proximity to them on the graph.

A weighted directed graph is used to run and manage the game.
Therefore the DWGraph_Algo, DWGraph_DS classes attached to the 'src' folder in the project are used.

The game is managed using the JFrame interface. Displays the score, number of server calls (moves), time remaining and score of each agent.

In addition to accumulating as high a score as possible, a low number of calls per server is needed which is a maximum of 10 calls per second.

Therefore, in the thread defined in the class, a sleep of 100 milliseconds is performed.

In the login window the user interface is prompted to enter an ID number and then enter a game number in which he wants to play.  
After each game, the login window will reopen with the results of the previous game.
![](https://i.ibb.co/tBrRPTg/lst-Results.png)

## Init position:
At the beginning of the game we will first want to place the agents in a strategic position that will bring the biggest score to the first few seconds of the game so that the agent’s speed will increase and thus we will collect more Pokemon in less time.  
To do this we call the initAgantNearPok() function which sorts the Pokemon according to their value and places the agent one after the other next to the Pokemon with the largest value as the priority.  
That is, we will first perform a isConnection test on the graph, if it is a connected called directly to the initAgantNearPok() function, otherwise we will first find all the connected component of the graph by the findGroup() function then we will set one agent in each connected component so that each Pokemon in the graph can be reached. We will then divide the agents in proportion to the number of nodes in each connected element, also using initAgantNearPok() function, so that we can capture all the Pokemon in the graph evenly.  
### FindGroup() function:  
 To find all the connected elements in the graph we will send all the nodes of the graph one after the other to the function findGroup() In addition a hashSet is sent which will keep all the nodes which are in the same connected element of the sent node. Once the function receives the node it calls the isConnectedBFS () function which returns the nodes which are weakly connect, using the BFS algorithm, with the same node. We will then reverse the graph using flipedGraph () (same function as in GraphAlgo class) and call the isConnectedBFS () function again. Finally, we will compare the two groups of nodes that we received in the two readings of isConnectedBFS () and all the nodes that will be found in both groups are the same nodes that are on the same connected element and then the function will return them.  


## How is the algorithm performed?
The basis of the algorithm is managed under the nextNode function in Ex2 class.  
The method calculates the next vertex to which the agent approaches.  
For that method we used the isAvailableFruit() method in the Arena class
which marks a certain area in the graph as an area that only a specific agent
can access. The area is dynamic according to the Pokemon marked as the "fruit"
of the agent (As explained there).  
The implementation of the method is by iteration between all the Pokemons
in the game.  
If the agent is on the src vertex of a edge on which Pokemon is located
then the function returns the dest of that edge as the next vertex to which
the agent approaches. Otherwise, the function goes iterated over the rest of
the Pokemon and calculates the closest Pokemon to the agent with the
shortestPathDist() method (by the dijkstra algorithm) in DWGraph_Algo class
and marks the nearest Pokemon marked as available by the isAvailableFruit()
method implemented in the Arena class.  
Once such a Pokemon is found the method calculate the path from the agent
to the Pokemon and return the second vertex in the path
(since the agent is on the first vertex).  
Otherwise, since no Pokemon is found then the agent will move randomly until
a relevant Pokemon appears.  

Intuitive explanation of the dijkstra algorithm (source: Wikipedia.org):
```diff
 Algorithm loop:
   * As long as there are any unvisited vertices:
   * Mark the X vertex as visited. (current vertex. In the first iteration this is the vertex of the source S)
   * For each vertex Y which is a neighbor of X and we have not yet visited it:
        Y is updated so that its distance is equal to the minimum value between two values: between its current distance,
        and the weight of the edge connecting X and Y plus the distance between S and X.
   * Select a new vertex X as the vertex whose distance from the source S is the shortest (at this point) from all the
     vertices in the graph we have not yet visited.
 The algorithm ends when the new vertex X is the destination or (to find all the fastest paths) when we have visited all the vertices.
```

![](https://i.ibb.co/FBnGfjg/pok-Jar-Algo.png)

### Auxiliary functions for the algorithm:
* setFruit: The method marks the given Pokemon as the target Pokemon of the given agent. The implementation is by adding the Pokemon as a value to HashMap so that the agent number is the key.
* isAvailableFruit: The method checks if a Pokemon is in a marked area of a particular agent.
If the Pokemon is "in use" the method will return false. Otherwise the function returns true so that the agent can access the given Pokemon. The implementation of the function is by iterating between all the agents and checking if the given Pokemon is in a marked area (by a small distance) of each agent (the area is measured from the fruit of each agent).

## Agent can not "catch" Pokemon & how to solve it

In advanced stages when the agent runs fast and the edge he is running on does not weigh much, the agent cannot "catch" the Pokemon on that edge.  
This happens because the number of calls to the server is not frequent enough so that the server does not receive the information that the agent is close to this Pokemon to "catch" it.  
**How to solve this problem?**  
In the algorithm (in the nextNode function) when we run iteratively on the list of Pokemon (as we explained) we check whether the Pokemon that the agent is trying to "catch" is the same Pokemon that the agent tried to catch before.  
If so, the agent is probably unable to catch the Pokemon because of the problem we described above.  
Then the algorithm will temporarily accelerate the number of calls to the server until the next call to the nextNode function which will return the number of calls to the server to the default.  

### Auxiliary functions for implementing the solution to this problem:
* setAsPreviousPok: The method marks a given Pokemon as the last Pokemon the agent tried to access. Implementation is by adding the Pokemon to 'lastPos' HashMap.
* isPreviousPok: The method checks if the given Pokemon is the previous Pokemon that the agent tried to access. The previous Pokemon is stored inside HashMap by calling the setAsPreviousPok(CL_Pokemon p, CL_Agent a) method. Equality check is performed by a tiny distance between the previous Pokemon and the current Pokemon.

## Our average scores:  
![](https://i.ibb.co/G5wLWSp/scores.png)