## _match_all (data)_ 
## _CLASS: FilterOperator (condition)_ 
Filters records, returns the record for matching records and returns 'None' for non-matching records.
 
The Filter Operator takes one configuration item at creation - a _Callable_ (function) which takes the data as a dictionary as it's only parameter and returns `True` to retain the record, or `False` to not pass the record through to the next Operator.
 
### Example 
 
~~~python
fo = FilterOperator(condition=lambda r   -  r.get('severity') == 'high')  

~~~
 
### Note 
 
- **The condition does not need to be lambda, it can be any _Callable_**   including methods. 
## _execute (data, context)_ 


_this file has been automatically generated_

This document is not the **truth**, if in doubt the code will tell you unambiguously what it does.