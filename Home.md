Welcome to the Graph-Maker wiki!
The download section is [here](Download).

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

More information about scripts [here](Scripts):
