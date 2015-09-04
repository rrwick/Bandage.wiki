The 'Colour by contiguity' colour scheme allows you to choose a node and then view which nodes in a graph are likely to be contiguous with it.  In this context, 'contiguous' mean that the nodes' sequences are likely to have originated from the same piece of DNA.

### Logic

Bandage uses the following logic to determine contiguity: For a node (A) to be contiguous with another node (B) one of the two following statements must be true: one of the edges connected to node A leads unambigu- ously to node B, across all possible paths. Or the opposite scenario: one of the edges connected to node B leads unambiguously to node A, across all possible paths.

### Example
<p align="center">
  <img src="http://rrwick.github.io/Bandage/images/wiki/contiguity_example.png" alt="Contiguity example">
</p>
