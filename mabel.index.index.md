## _safe_field_name (field_name)_ 
strip all the non-alphanums from a field name 
## _CLASS: IndexEntry (value, location, count)_ 
## _to_bin ()_ 
Convert a model to _bytes_ 
## _from_bin (buffer)_ 
Convert _bytes_ to a model 
## _CLASS: Index (index)_ 
A data index which speeds up reading data files.
 
The file format is fixed-length binary, the search algorithm is a classic binary search. 
## _build_index (dictset, column_name)_ 
Build an index from a dictset.
 
### Parameters 
 
- **dictset**   -  iterable of dictionaries   
The dictset to index 
- **column_name**   -  string   
The name of the index which will be indexed
 
### Returns 
 
- **io.BytesIO**   
## _search (search_term)_ 
Search the index for a value. Returns a list of row numbers, if the value is not found, the list is empty. 
## _CLASS: IndexBuilder (column_name)_ 
## _add (position, record)_ 
## _build ()_ 


_this file has been automatically generated_

This document is not the **truth**, if in doubt the code will tell you unambiguously what it does.