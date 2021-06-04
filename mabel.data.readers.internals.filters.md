## _true (x)_ 
## _evaluate (predicate, record)_ 
This is the evaluation routine for the Filter class.
 
Implements a DNF (Disjunctive Normal Form) interpretter. Predicates in the same list are joined with an AND (*all()*) and predicates in adjacent lists are joined with an OR (*any()*). This allows for non-trivial filters to be written with just _tuples_ and _lists_.
 
The predicates are in _tuples_ in the form (`key`, `op`, `value`) where the `key` is the value looked up from the record, the `op` is the operator and the `value` is a literal. 
## _get_indexable_filter_columns (predicate)_ 
Returns all of the columns in a filter which the operation benefits from an index
 
This creates an list of tuples of (field,value) that we can feed to the index search. 
## _CLASS: Filters (filters)_ 
A class to supporting filtering data.
 
### Parameters 
 
- **filters**   -  list of tuples   
Each tuple has format: (`key`, `op`, `value`). When run the filter will extract the `key` field from the dictionary and compare to the `value` using the operator `op`. Multiple filters are treated as AND, lists of ANDs are treated as ORs. The supported `op` values are: `=` or `==`, `!=`, `<`, `>`, `<=`, `>=`, `in`, `!in` (not in), `contains`, `!contains` (does not contain) and `like`. If the `op` is `in` or `!in`, the `value` must be a collection such as a _list_, a _set_ or a _tuple_. `like` performs similar to the SQL operator, `%` is a multi-character wildcard and `_` is a single character wildcard.
 
### Examples 
 
~~~python
filters = Filters([('name', '==', 'john')])  
filters = Filters([('name', '!=', 'john'),('name', '!=', 'tom')])
~~~
 
## _filter_dictset (dictset)_ 
Tests each entry in a Iterable against the filters
 
### Parameters 
 
- **dictset**   -  iterable of dictionaries   
The dictset to process
 
### Yields 
 
- **dictionary**   


_this file has been automatically generated_

This document is not the **truth**, if in doubt the code will tell you unambiguously what it does.