The scripting language is AngelScript. I've chose it because of the high similarity to C++. AngelScript documentation can be found [here](http://www.angelcode.com/angelscript/sdk/docs/manual/index.html).
Documentation for the equivalents to C++ STL containers usage in scripts can be found [here](http://sami-vuorela.github.io/aatc/versions/v_2_31_0/page_manual_usage_script_interface.html).

To interface with Graphs there are various hidden iterators that can be used through "reset" and "next" functions.
Before iterating for the first time reset should always be called; it brings the iterator back. This iteration is used to access each node from the graph, access each neighbour node from each node, and access each arc connected to each node.

The interfaces to Graph Maker's graph are (some to be added in future):
* `graph`, `node` and `arc` classes. Do NOT try to instantiate them or delete any of them. Use graph functions to add or remove arcs and nodes.
* `g` is a global variable that represents the graph.

### For the graph class:
* `node@ graph::node_reset()`: resets the iterator positin for all nodes in a graph and returns the first node.
* `node@ graph::node_next()`: returns the node at current iterator position and moves the iterator forwards. Returns null when the iterator reached the end of the list.
* `node@ graph::add_node()`: creates a new node and returns it.
* `arc@ graph::add_arc(node from, node to, bool directed = false, bool merge = true)`: creates a new arc from node from to node to. If directed is true the arc will be directed, else it will be bidirectional. If merge is true the arc will be merged with a pre-existing arc between the same node. If both are directed with different directions, they will become a non directed arc.
* `bool graph::remove_node(node n)`: removes a node. Returns false on failure.
* `bool graph::remove_arc(arc a)`: removes an arc. Returns false on failure.
### shared variables:
* `bool graph::shr_chk(string var_name)`: checks if a shared variable named var_name exists for nodes.
* `void graph::shr_set(string var_name, double def = 0)`: creates a new shared variable for all nodes with a default value. If the variable already exists the value is overwritten for all existing nodes and new nodes will have the new default value when created.
* `void graph::shr_del(string var_name)`: deletes a shared variable from all nodes.
* `bool graph::shr_arc_chk(string var_name)`: same as `shr_chk` but for arcs.
* `void graph::shr_arc_set(string var_name, double def = 0)`: same as `shr_set` but for arcs.
* `void graph::shr_arc_del(string var_name)`: same as `shr_del` but for arcs.