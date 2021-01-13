This class implements graphInterface interface.<br />
It represents a directed weighted graph.
<br />

### DiGraph fields:

* *nodes* - A dictionary that contains all the vertexes in the graph.
* *outEdges* - A dictionary that contains all the edges that started from keys.
* *inEdges* - A dictionary that contains all the edges that ended with keys.
* *edgesCount* - Number the edges in the graph.
* *mc* - Current version of this graph - mode counter.

### DiGraph methods:

* **v_size() -> int:**  Returns the number of vertices in this graph.
* **e_size(self) -> int:**  Returns the number of edges in this graph.
* **get_all_v(self) -> dict:** Returns a dictionary of all the nodes in the Graph.<br />
  Each node is represented using a pair (node_id, node_data).
* **all_in_edges_of_node(self, id1: int) -> dict:** Returns a dictionary of all the nodes connected to (into) node_id (id1).<br />
  Each node is represented using a pair (other_node_id, weight).
* **all_out_edges_of_node(self, id1: int) -> dict:** Return a dictionary of all the nodes connected from node_id (id1).<br />
  Each node is represented using a pair (other_node_id, weight).
* **get_mc(self) -> int:** Returns the current version of this graph, the number of the changes made to the graph (mode-counter). 
* **add_node(self, node_id: int, pos: tuple) -> bool:** Adds a node to the graph with given key (node_id) wnd given position (pos).<br />
  Returns True if the node was added successfully, False if not.
* **add_edge(self, id1: int, id2: int, weight: float) -> bool:** Adds a weighted edge from id1 node to id2 node with given weight to the graph.<br />
  Returns True if the edge was added successfully, False if not.
* **remove_node(self, node_id: int) -> bool:** Removes a node with the given node_id from the graph. <br />
  Returns True if the node was removed successfully, False if not.
* **remove_edge(self, node_id1: int, node_id2: int) -> bool:** Removes an edge from the graph that connected between node_id1 to node_id2. <br />
  Returns True if the edge was removed successfully, False if not.
