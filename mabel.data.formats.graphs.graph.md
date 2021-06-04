## _CLASS: Graph ()_ 
Directed Graph. 
## _save (graph_path)_ 
Persist a graph to storage. It saves nodes and edges to separate files.
 
### Parameters 
 
- **graph_path**   -  string   
The folder ?to save the node and edge files to 
## _add_edge (source, target, relationship)_ 
Add edge to the graph
 
### Note 
 
- **This does not create nodes if they don't already exist**  
 
### Parameters 
 
- **source**   -  string   
The source node 
- **target**   -  string   
The target node 
- **relationship**   -  string   
The relationship between the source and target nodes 
## _add_node (nid, attributes)_ 
Add node to the graph
 
### Parameters 
 
- **nid**   -  string   
The Node ID for the node (unique) 
- **attributes**   -  dictionary (optional)   
The attributes of the node 
## _nodes (data)_ 
The nodes which comprise the graph
 
### Parameters 
 
- **data**   -  boolean (optional)   
if True return the details of the nodes, if False just return the list of node IDs
 
### Returns 
 
- **List**   
## _edges ()_ 
The edges which comprise the graph
 
### Returns 
 
- **Generator of Tuples of (Source, Target and Relationship)**   
## _breadth_first_search (source, depth)_ 
Search a tree for nodes we can walk to from a given node.
 
### Parameters 
 
- **source**   -  string   
The node to walk from 
- **depth**   -  integer   
The maximum distance to walk from source 
### Returns 
 
## _outgoing_edges (source)_ 
Get the list of edges traversable from a given node.
 
### Parameters 
 
- **source**   -  string   
The node to get the outgoing edges for
 
### Returns 
 
- **Set of Tuples (Source, Target, Relationship)**   
## _ingoing_edges (target)_ 
Get the list of edges which can traverse to a given node.
 
### Parameters 
 
- **target**   -  string   
The node to get the incoming edges for
 
### Returns 
 
- **Set of Tuples (Source, Target, Relationship)**   
## _copy ()_ 
## _to_networkx ()_ 
Convert a Diablo graph to a NetworkX graph 
## _epitomize ()_ 
Summarize a Graph by reducing to only the node_types and relationships 


_this file has been automatically generated_

This document is not the **truth**, if in doubt the code will tell you unambiguously what it does.