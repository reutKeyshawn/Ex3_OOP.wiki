This class represents the graph. 
It implements graphInterface interface.

##  DiGraph fields:

* nodes: a dict that contains all the vertexes in the graph.

* outEdges: a dict that contains all the edges that started from keys

* inEdges: a dict that contains all the edges that ended with keys

* edgesCount = counts the number of edges in the graph. (it updates according to some methods)

* mc: current version of this graph - mod count

##  DiGraph methods:

* v_size(self) -> int:  returns the number of vertices in this graph.

* e_size(self) -> int:  returns the number of edges in this graph.

* get_all_v(self) -> dict: return a dictionary of all the nodes in the Graph, each node is       
  represented using a pair (node_id, node_data)

* all_in_edges_of_node(self, id1: int) -> dict: return a dictionary of all the nodes connected 
  to (into) node_id , each node is represented using a pair (other_node_id, weight)

* all_out_edges_of_node(self, id1: int) -> dict: return a dictionary of all the nodes 
  connected from node_id , each node is represented using a pair (other_node_id, weight)

* get_mc(self) -> int: returns the current version of this graph, on every change in the graph 
  state - the MC should be increased

* add_edge(self, id1: int, id2: int, weight: float) -> bool: adds an edge to the graph.returns 
  True if the edge was added successfully, False o.w.

* add_node(self, node_id: int, pos: tuple = None) -> bool: adds a node to the graph.
  Returns True if the node was added successfully, False o.w.

* remove_node(self, node_id: int) -> bool: removes a node from the graph. 
  Returns True if the node was removed successfully, False o.w.

* remove_edge(self, node_id1: int, node_id2: int) -> bool: removes an edge from the graph.
  Returns True if the edge was removed successfully, False o.w.
