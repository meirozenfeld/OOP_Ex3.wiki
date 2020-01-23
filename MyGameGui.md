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

* initRobots - get string of robot and entering to the robots list

* initInfoGame - get string of info game and save this.score and this.numRob

* paint - paint the game

vertex - black circle

edges - red lines

direction - green circle

weight (time to cross the edge) -  blue number

mice cheese and cookies.

* smartPosition -  help method to position robots in a smart place (how many fruits on edge)
and also connecting between fruit to edge by distance between vertex and distance between fruit to source and dest.

* manual -
This method calculate the user's mouse click compares to the location of the robots and their destination.

press on "play" on the menubar and then choose "manual game"

then a senario window will open: choose a number between 0-23 (0 for example)

![](http://www.up2me.co.il/imgs/89409798.png)
 
then instructions window:

![](http://www.up2me.co.il/imgs/4916274.png)

senario game:

![](http://www.up2me.co.il/imgs/47692091.png)


now you have to click the mouse you wand to move (click 1 time)
and then you have to click on the destination point (only neighbors)

when the time end: (game over window)

![](http://www.up2me.co.il/imgs/97834143.png)







* automatic - 

This method passing all robots and fruits and checking which fruit is closestto some robot with shortestPathDist method.
Then the method save the shortest path to the robot and take him to the next edge.


press on "play" on the menubar and then choose "automatic game"

then a senario window will open: choose a number between 0-23 (0 for example)

![](http://www.up2me.co.il/imgs/89409798.png)

now the game will start and the mice will eat the cheese and cookies automatically and efficiently:

![](http://www.up2me.co.il/imgs/80902681.png)





when the time end: (game over window)

![](http://www.up2me.co.il/imgs/78758187.png)





* GameServerInfo - (Game options on menubar)

This option shows the details of the game on the online server.

variables:

int gpCount - how many games i played

int level - my max level

int myGrade []=new int [24]- my best scores on every senario

int moveArr [] =new int [24] - requested move

Hashtable<Integer, Integer> allGrade=new Hashtable<Integer, Integer>() - key=id, value=senario (value not used) grade of all who pass me

int myPlace []= new int [24] - my place compared the other students


![](http://www.up2me.co.il/imgs/1762448.png)