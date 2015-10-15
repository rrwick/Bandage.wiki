Bandage can output sequences to your computer's clipboard and to file.  The various options are found in the 'Output' menu in Bandage's main menu bar.

Bandage can save sequence files in FASTA format and graph files in [GFA format](https://github.com/pmelsted/GFA-spec/blob/master/GFA-spec.md).

### Copy selected node sequences to clipboard

This action will put the sequences for selected nodes in your computer's clipboard.  Each node sequence is given its own line, and there are no headers.

### Save selected node sequences to FASTA

This action will save a FASTA file containing the sequences for selected nodes.  Each node sequence gets a header which contains the node name, length and read depth.

### Copy selected path sequence to clipboard

This action will copy a path sequence to the clipboard.  It only works if the selected nodes form an unambiguous path through the graph.  See [[Graph paths]] for more information.

### Save selected path sequence to FASTA

This action will save a path sequence to a FASTA file.  The FASTA header will contain a comma-delimited list of the nodes in the path.  It only works if the selected nodes form an unambiguous path through the graph.  See [[Graph paths]] for more information.

### Specify exact path for copy/save

This action opens a window where you can specify more complex paths through the graph and then copy them to clipboard or save them to FASTA file.  See [[Graph paths]] for more information.

### Save entire graph to GFA

This action will save a GFA file of the entire graph.  Even nodes and edges that are not currently visible will be included in the file.  Nodes and edges that have been removed from the graph will not be included (see [[Editing graphs]]).

### Save visible graph to GFA

This action will save a GFA file of the nodes and edges currently visible in the graph.  Nodes and edges that have been hidden from the graph will not be included (see [[Editing graphs]]).

### Save entire graph to FASTA (both positive and negative nodes)

This action will save a FASTA file of all sequences in the graph – both positive node sequences and their reverse complement negative node sequences.  This file will not contain any information about the graph edges.

### Save entire graph to FASTA (only positive nodes)

This action will save a FASTA file of all positive node sequences in the graph but not their reverse complement negative node sequences.  This file will not contain any information about the graph edges.

### Web BLAST selected nodes

This action will open a browser to NCBI's BLAST web page, using the selected node sequences.  See [[BLAST searches]] for more information.