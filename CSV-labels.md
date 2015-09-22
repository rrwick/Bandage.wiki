It is possible to use a CSV file to import additional data to display on the graph.

The CSV file must have the following format:
* Two or more columns, where the first column contains node names and the other columns contain data to display.
* A header row containing labels for each column.

The node name column can accept node names in a few different formats.  They can be the full node headers that Bandage uses when saving nodes to file (e.g. NODE_1+_length_6070_cov_43.3434) or simply the node name itself (e.g. 1+).  If the node's directionality is not given (with a '+' or '-'), the positive node will be assumed.

Here is are two valid examples of node label CSV files:

Node name,First base,Last base
NODE_1+_length_6070_cov_43.3434,T,C
NODE_2+_length_9792_cov_41.771,T,T
NODE_3+_length_5869_cov_43.038,T,C
NODE_4+_length_123_cov_119.957,T,G

Name,Double length,Half length
1,12140,3035
2,19584,4896
3,11738,2934.5
4,246,61.5