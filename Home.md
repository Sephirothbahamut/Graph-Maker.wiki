Welcome to the Graph-Maker wiki!
The download section is [here](Download).
Example of current functionalities [here](https://youtu.be/-M9-SNcKVjU).

Graph Maker is a program focused on graphs visualization and algorithms testing on graphs.
It can be used in command line only mode or with a window. The command line takes care of directly written scripts or running scripts contained in files. The scripts directly affect the graph visualization when the window is open.

The skeleton of the program is completed, cli and gui are still under development, but in the current state it's already fully usable.

About the Graph Data Structure:
The graph on which the program is based can be used as a data structure in other programs.
The Graph class itself is an interface to interact with nodes and arcs, handling memory usage internally.
Each Node and Arc can have a set of custom user variables, for which the user can decide name and value; while the Graph can offer Shared Node and Shared Arc variables. When a shared node variable is created, all nodes will have that variable, and each node will have a custom value for it. All this can be used in scripts.

CLI commands:
* "s": lets you enter a script in the CLI. All the inputted lines are executed upon writing a line with only "$$". Each script is independent, and cannot access previous scripts global variables or functions.
* "sf": lets you enter a relative or absolute path to a script file.
* "w": opens the graphical window.
* "q": terminates the program.

Window controls and shortcut:
* n: enter add node mode. Hold ctrl to not leave add node mode after you place a node. Hold alt to disable the forced alignment to grid.
* a: enter add arc mode. Hold ctrl to not leave add arc mode after you place an arc. Click on a node and release on another node while on add arc mode to create a new arc.
* select nodes dragging a rectangle on clicking on a node. Hold ctrl to select multiple nodes individually without deselecting previously selected nodes.
* del: removes selected nodes and arcs
* alt: shows all shared and private variables for each arc and node.
* hold alt while dragging selected nodes to disable forced grid alignment.


More information about scripts [here](Scripts):
