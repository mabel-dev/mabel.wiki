## _is_boolean ()_ 
## _is_cve ()_ 
## _is_date ()_ 
## _is_list ()_ 
## _is_null ()_ 
## _is_numeric ()_ 
## _is_string ()_ 
## _is_valid_enum ()_ 
## _other_validator ()_ 
## _CLASS: Schema (definition)_ 
Tests a dictionary against a schema to test for conformity. Schema definition is similar to - but not the same as - avro schemas
 
Paramaters: 
definition: dictionary or string 
A dictionary, a JSON string of a dictionary or the name of a JSON file containing a schema definition 
## _validate (subject, raise_exception)_ 
Test a dictionary against the Schema
 
### Parameters 
 
- **subject**   -  dictionary   
The dictionary to test for conformity 
- **raise_exception**   -  boolean (optional, default False)   
If True, when the subject doesn't conform to the schema a ValidationError is raised
 
### Returns 
 
- **boolean, True is subject conforms**  
 
### Raises 
 
- **ValidationError**   


_this file has been automatically generated_

This document is not the **truth**, if in doubt the code will tell you unambiguously what it does.