## __sql_like_fragment_to_regex (fragment)_ 
## __eq (x, y)_ 
## __neq (x, y)_ 
## __lt (x, y)_ 
## __gt (x, y)_ 
## __lte (x, y)_ 
## __gte (x, y)_ 
## __and (x, y)_ 
## __or (x, y)_ 
## __add (x, y)_ 
## __mul (x, y)_ 
## __div (x, y)_ 
## __sub (x, y)_ 
## __like (x, y)_ 
## __get_operand (operand, row)_ 
## __build_where_function (where_object)_ 
## _CLASS: SqlOperator (operator, left_operand, right_operand)_ 
## _CLASS: SqlReader (sql_statement)_ 
THIS IS EXPERIMENTAL
 
Use basic SQL queries to filter Reader.
 
### Parameters 
 
- **sql_statement**   -  string   kwargs: parameters to pass to the Reader
 
### Note 
 
- **`select` is taken from SQL SELECT**   `dataset` is taken from SQL FROM `where` is taken from SQL WHERE 


_this file has been automatically generated_