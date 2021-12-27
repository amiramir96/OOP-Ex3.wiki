As mentioned in the README file (go check it out!), the project includes a Graphic User Interface allowing you to perform simple exams on the graph.  
## Start the GUI
In order to run the GUI, use the template:  
`python Ex3.py <graph path>`  
For example, for the command `python Ex3.py data\A1.json` you will get the following window:  
![main window](https://github.com/amiramir96/OOP-Ex3/blob/37365185a4c6a4d0e76e2d1d209206c3e543e624/wiki%20images/GUI_sample.jpg)
## Find center point  
Finding the center of the graph (the node with the minimal maximum distance with the other nodes) We just need to press the `CENTER` button.  
After pressing it the center will be calculated and painted green, and the min-max distance will be showen on the button.  

![center point example](https://github.com/amiramir96/OOP-Ex3/blob/e4b7fe0131f78d85d9e7abb5aa1920f5e333df19/wiki%20images/center_demo.jpg)

## Find shortest path  
To find the shortest path between 2 nodes simply choose your nodes by clicking on them and then press `SHORTEST PATH`, the distance will be showen on the button and the path will turn blue.  

Example: shortest path from 7 to 0  
![shortest path 7,1](https://github.com/amiramir96/OOP-Ex3/blob/e4b7fe0131f78d85d9e7abb5aa1920f5e333df19/wiki%20images/shortest_7_to_0.jpg)

## Find TSP 
The TSP function allows you to find the shortest route that goes throgh specific nodes in the graph (the algorithm is not optimal, but pretty good).  
To activate the algorithm, chose your node (at least 2) and press the `TSP` button. The overall distance of the path will be shoen on the button, and the path will turn blue.

Example: TSP for nodes 1,5,9  
![tsp example](https://github.com/amiramir96/OOP-Ex3/blob/e4b7fe0131f78d85d9e7abb5aa1920f5e333df19/wiki%20images/tsp_1_5_9.jpg)

## Reset 
If you misclicked, regret what you did or just what to start fresh- press the `RESET` button. This will bring you back to the main window.


Have Fun!