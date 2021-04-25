## _true (x)_ 
## _CLASS: Filters (filters)_ 
A class to supporting filtering data.
 
### Parameters 
 
- **filters**   -  list of tuples   
Each tuple has format: (`key`, `op`, `value`). When run the filter will extract the `key` field from the dictionary and compare to the `value` using the operator `op`. Multiple filters are treated as AND, there is no OR at this time. The supported `op` values are: `=` or `==`, `!=`, `<`, `>`, `<=`, `>=`, `in`, `!in` (not in) and `like`. If the `op` is `in` or `!in`, the `value` must be a collection such as a _list_, a _set_ or a _tuple_. `like` performs similar to the SQL operator, `%` is a multi-character wildcard and `_` is a single character wildcard.
 
### Examples 
 
~~~python
filters = Filters([('name', '==', 'john')])  
filters = Filters([('name', '!=', 'john'),('name', '!=', 'tom')])
~~~
 
## _test_record (record)_ 
Tests a value against the filters
 
### Parameters 
 
- **record**   -  dictionary   
The record to test
 
### Returns 
 
- **boolean**   
## _filter_dictset (dictset)_ 
Tests each entry in a Iterable against the filters
 
### Parameters 
 
- **dictset**   -  iterable of dictionaries   
The dictset to process
 
### Yields 
 
- **dictionary**   


_this file has been automatically generated_