## _select_record_fields (record, fields)_ 
Selects a subset of fields from a dictionary. If the field is not present in the dictionary it defaults to None.
 
### Parameters 
 
- **record**   -  dictionary   
The dictionary to select from 
- **fields**   -  list of strings   
The list of the field names to select
 
### Returns 
 
- **dictionary**   
## _order (record)_ 
Sort a dictionary by its keys.
 
### Parameters 
 
- **record**   -  dictionary   
The dictionary to sort
 
### Returns 
 
- **dictionary**   
## _set_value (record, field_name, setter)_ 
Sets the value of a column to either a fixed value or as the result of a function which recieves the row as a parameter.
 
### Parameters 
 
- **record**   -  dictionary   
The dictionary to update 
- **field_name**   -  string   
The field to create or update 
- **setter**   -  callable or any   
A function or constant to update the field with
 
### Returns 
 
- **dictionary**   


_this file has been automatically generated_

This document is not the **truth**, if in doubt the code will tell you unambiguously what it does.