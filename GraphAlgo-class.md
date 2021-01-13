This class implements graphAlgoInterface interface.<br />
It represents a directed weighted graph Theory algorithms.
<br />

### GraphAlgo fields:

* *graph* - the graph on which the algorithm works on.

### GraphAlgo methods:

* **def get_graph() -> GraphInterface:** Returns the graph.
* **def shortest_path(id1: int, id2: int) -> (float, list):** Return the distance of the path (infinite if None),<br />
  and a list of the nodes ids that 
  the path goes through (empty list if None).<br />
  using [Dijkstra's algorithm](https://en.wikipedia.org/wiki/Dijkstra%27s_algorithm).
* **def connected_component(id1: int) -> list:** Finds the Strongly Connected Component(SCC) that given node id1 is a part of.<br />
  return a list of nodes in the SCC (empty list if the graph is None or if id1 isn't in the graph).<br />
  using [BFS's algorithms](https://en.wikipedia.org/wiki/Breadth-first_search).
* **def connected_components() -> list[list]:** Finds all the Strongly Connected Component(SCC) in the graph.<br />
  Return a list of all SCC in the graph (empty list if the graph is None)..<br />
  using [BFS's algorithms](https://en.wikipedia.org/wiki/Breadth-first_search).
* **def load_from_json(self, file_name: str) -> bool:**  Loads a graph from a given file in a [JSON format](https://en.wikipedia.org/wiki/JSON). Returns 
  True if the loading was successful, False if not.
* **def save_to_json(self, file_name: str) -> bool:** Saves the graph in [JSON format](https://en.wikipedia.org/wiki/JSON) to a given file. Returns 
  True if the loading was successful, False if not.
* **def plot_graph(self) -> None:** Plots the graph. using [matplotlib](https://en.wikipedia.org/wiki/Matplotlib) library.

*constructor(graph)* - The constructor get [DiGraph](https://github.com/reutKeyshawn/Ex3_OOP/wiki/DiGraph-class).