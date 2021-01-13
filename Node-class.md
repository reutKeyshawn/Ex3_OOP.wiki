This class represents a single vertex of the graph.
<br />

### Node class fields

* *key* - the identifier of each node.
* *tag* - for algorithms implementation.
* *pos* - position of the vertex.

### Node class methods

* **get_key() -> int:** getter for node_id
* **get_pos() -> tuple:** getter for pos
* **get_tag() -> int:** getter for tag (temporal marking an node). It used by algorithms.
* **set_tag(t):** setter for tag. Allows setting the "tag" value for temporal marking an node -<br />
  common practice for marking by algorithms.
* **set_pos(pos):** setter tor pos. Allows setting the position of the vertex.

*Constructor(key, pos)* - The constructor get key and position to the new vertex.
