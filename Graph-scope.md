Before drawing a graph, you can choose the scope to be drawn using the 'Scope' drop down menu in the 'Graph drawing' section of the main Bandage window.

### Entire graph

Choosing the 'Entire graph' scope will result in the entire graph being drawn to the screen.  If the style is 'Single', this will be every positive node, and if the style is 'Double', this will every positive and every negative node (see [[single vs double node style|Single vs double node style]]).
<p align="center">
  <img src="http://rrwick.github.io/Bandage/images/wiki/entire_graph.png" alt="Entire graph">
</p>
The 'Entire graph' scope is appropriate for smaller assembly graphs (up to about 1000 nodes).  However, for very large assembly graphs, the 'Entire graph' scope may result in long layout times and slow graphical performance.  For more information, see [[working with very large graphs|Working with very large graphs]].

### Around nodes
If you happen to know the node name(s) for areas of the graph for which you are interested, you can used the 'Around nodes' scope.  For this scope, you can specify one or more node names (separated by commas) in the 'Node(s)' text box, and Bandage will only draw the graph around those nodes.  The 'Distance' option allow you to specify how far to extend the graph (measured in nodes).
<p align="center">
  <img src="http://rrwick.github.io/Bandage/images/wiki/around_nodes.gif" alt="Around nodes">
</p>
By changing 'Match' from 'Exact' to 'Partial', it is possible to find any nodes that contain strings you enter.  This can be especially useful for cases where some nodes have prefixes, as is the case for Trinity graphs (see [[assembler differences|Assembler differences]]).
<p align="center">
  <img src="http://rrwick.github.io/Bandage/images/wiki/partial_node_match.png" alt="Partial node name match">
</p>

### Around BLAST hits

The 'Around BLAST hits' scope works similarly to the 'Around nodes' scope, except that instead of using user-specified node names, it draw the graph around BLAST hits.  It is therefore necessary to first conduct a BLAST search before the drawing the graph with this scope (see [[BLAST searches|BLAST searches]]).
<p align="center">
  <img src="http://rrwick.github.io/Bandage/images/wiki/around_blast.gif" alt="Around BLAST hits">
</p>