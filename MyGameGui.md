This class open a window for the game and his possibilities - play manualy or automaticly.

The goal of the game:

The mice should eat as much cheese and cookies as possible in limited time.

Cheese can be eaten from hige vertex to low vertex (for example 8-->7).

cookie can be eaten from hlow vertex to high vertex (for example 7-->8).


**variables:**

graph gr- the graph.

Logger_KML kml- kml object.

ArrayList<node_fruit> fruits -list for fruits.

ArrayList<node_robot> robots -list for robots.

to the window scale-
	double minx 
	double miny
	double maxx 
	double maxy .

double x- x of click.

double y- y of click.

boolean RobotClicked - if robot clicked or not (for manual game).

long t1 - game time.

double score - game score.

int numRob - num of game robots.


**This class include the methods (the relevant):**

* constractors

* get\set methods

* initGui - arranges the window scale

* initFruit - get string of fruit and entering to the fruits list

*initRobots - get string of robot and entering to the robots list

* initInfoGame - get string of info game and save this.score and this.numRob

* paint - paint the game

vertex - black circle

edges - red lines

direction - green circle

weight (time to cross the edge) -  blue number

mice cheese and cookie
 

