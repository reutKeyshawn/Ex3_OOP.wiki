## Node class

This class represents a single vertex of the graph.
<br />

**Node class fields**

* *key* - the identifier of each node.
* *tag* - for algorithms implementation.
* *pos* - position of the vertex.

**Node class methods**

* *get_key():* getter for node_id
* *get_pos():* getter for pos
* *get_tag():* getter for tag
* *set_tag(t):* setter for tag. Allows setting the "tag" value for temporal marking an node -<br /> common practice for marking by algorithms.
* *set_pos(pos):* setter tor pos. Allows setting the position of the vertex.

*Constructor(key, pos)* - The constructor get key and position to the new vertex.
