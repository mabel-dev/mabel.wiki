## _CLASS: Flow ()_ 
Flow represents Directed Acyclic Graphs which are used to describe data pipelines. 
## _add_operator (name, operator)_ 
Add a step to the DAG
 
### Parameters 
 
- **name**   -  string   
The name of the step, must be unique 
- **Operator**   -  BaseOperator   
The Operator 
## _link_operators (source_operator, target_operator)_ 
Link steps in a flow.
 
### Parameters 
 
- **source_operator**   -  string   
The name of the source step 
- **target_operator**   -  string   
The name of the target step 
## _get_outgoing_links (name)_ 
Get the names of outgoing links from a given step.
 
Paramters: 
name: string 
The name of the step to search from 
## _get_exit_points ()_ 
Get steps in the flow with no outgoing steps. 
## _get_entry_points ()_ 
Get steps in the flow with no incoming steps. 
## _is_acyclic ()_ 
## _get_operator (name)_ 
Get the Operator class by name.
 
### Parameters 
 
- **name**   -  string   
The name of the step 
## _merge (assimilatee)_ 
Merge a flow into the current flow.
 
### Parameters 
 
- **assimilatee**   -  Flow   
The flow to assimilate into the current flows 
## _attach_writers (writers)_ 


_this file has been automatically generated_

This document is not the **truth**, if in doubt the code will tell you unambiguously what it does.