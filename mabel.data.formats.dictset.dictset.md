## _join (left, right, column, join_type)_ 
Iterates over the left dictset, matching records fron the right dictset. Dictsets provided to this method are expected to be bounded.
 
INNER_JOIN, the default, will discard records unless they appear in both tables, LEFT_JOIN will keep all the records fron the left table and add records for the right table if a match is found.
 
It is recommended that the left table be the larger of the two tables as the right table is loaded into memory to perform the matching and look ups.
 
### Parameters 
 
- **left**   -  iterable of dictionaries   
The 'left' dictset 
- **right**   -  iterable of dictionaries   
The 'right' dictset 
- **column**   -  string   
The name of column shared by both dictsets to join on 
- **join_type**   -  string (optional, default INNER_JOIN)   
The type of join, 'INNER_JOIN' or 'LEFT'
 
### Yields 
 
- **dictionary**   
## _union ()_ 
Append the records from a set of lists together, doesn't ensure columns align.
 
### Parameters 
 
- **args**   -  list of iterables of dictionaries   
The lists of dictionaries to concatenate
 
### Yields 
 
- **dictionary**   
## _create_index (dictset, index_column)_ 
Create an index of a file to speed up look-ups, it is expected that the value in the index_column is unique but this is not enforced.
 
### Parameters 
 
- **dictset**   -  iterable of dictionaries   
The dictset to process 
- **index_column**   -  string   
the column in the dictset to index on
 
### Returns 
 
- **dictionary**   
## _select_from (dictset, columns, where)_ 
Scan a dictset, filtering rows and selecting columns.
 
### Parameters 
 
- **dictset**   -  iterable of dictionaries   
The dictset to process 
- **columns**   -  list of strings   
The list of column names to return 
- **where**   -  callable (optional)   
The function to apply to filter records, we return the rows that evaluate to True, default returns all records
 
### Yields 
 
- **dictionary**   
## _set_column (dictset, column_name, setter)_ 
Performs set_value on each row in a set.
 
### Parameters 
 
- **dictset**   -  iterable of dictionaries   
The dictset to process 
- **column_name**   -  string   
The column to create or update 
- **setter**   -  callable or any   
A function or constant to update the column with
 
### Yields 
 
- **dictionary**   
## _drop_duplicates (dictset, cache_size)_ 
### Note 
 
- **THIS MAY NOT DO WHAT YOU EXPECT IT TO.**  
 
Removes duplicate records from a dictset, as it able to run against an unbounded (infinite) set, it may not fully deduplicate a set. The larger the cache_size the more likely the duplication will be correct however, this is at the expense of memory.
 
### Parameters 
 
- **dictset**   -  iterable of dictionaries   
The dictset to process 
- **cache_size**   -  integer (optional)   
the number of records to cache, default 10,000
 
### Yields 
 
- **dictionary**   
## _limit (dictset, limit)_ 
Returns up to 'limit' number of records.
 
### Parameters 
 
- **dictset**   -  iterable of dictionaries   
The dictset to process 
- **limit**   -  integer   
the maximum number of records to return
 
### Yields 
 
- **dictionary**   
## _dictsets_match (dictset_1, dictset_2)_ 
Tests if two dictsets match regardless of the order of the order of the records in the dictset. Return is True if the sets match.
 
Note that this will exhaust a generator.
 
### Parameters 
 
- **dictset_1**   -  iterable of dictionaries   
The first dictset to match 
- **dictset_2**   -  iterable of dictionaries   
The second dictset to match
 
### Returns 
 
- **boolean**   
## _page_dictset (dictset, page_size)_ 
Enables paging through a dictset by returning a page of records at a time.
 
### Parameters 
 
- **dictset**   -  iterable of dictionaries   
The dictset to process 
- **page_size**   -  integer   
The number of records per page
 
### Yields 
 
- **dictionary**   
## _sort (dictset, column, cache_size, descending)_ 
### Note 
 
- **THIS DOES NOT SORT THE ENTIRE DICTSET.**  
 
Sorts a dictset by a column. As it able to run an unbounded dataset it may not correctly order a set completely. The larger the cache_size the more likely the set will be ordered correctly, at the cost of memory.
 
This method works best with partially sorted data, for randomized data and a small cache, the effect of sorting is poor; for partially sorted data, and/or a large cache, the performance is better.
 
Note that if this method is placed in a pipeline, it will need to process cache_size number of records before it will emit any records.
 
### Parameters 
 
- **dictset**   -  iterable of dictionaries   
The dictset to process 
- **column**   -  string   
The field to order by 
- **cache_size**   -  integer   
The number of records to cache 
- **descending**   -  boolean (optional)   
Order greatest first, default True
 
### Yields 
 
- **dictionary**   
## _to_pandas (dictset)_ 
Load an iterable of dictionaries into a pandas dataframe.
 
### Parameters 
 
- **dictset**   -  iterable of dictionaries   
The dictset to load
 
### Returns 
 
- **pandas dataframe**   
## _extract_column (dictset, column)_ 
Extract the values from column into a list
 
### Parameters 
 
- **dictset**   -  iterable of dictionaries   
The dictset to extract values from 
- **column**   -  string   
The name of the column to extract the values of
 
### Returns 
 
- **list**   
## _group_by (dictset, column, dedupe)_ 
Create a Groups object
 
### Parameters 
 
- **dictset**   -  iterable of dictionaries   
The dictset to group 
- **column**   -  string   
The name of the column to group by
 
### Returns 
 
- **mabel.formats.Groups**   
## _jsonify (list_of_json_strings)_ 
Convert a list of strings to a list of dictionaries
 
### Parameters 
 
- **list_of_json_strings**   -  iterable of strings   
The JSON formatted strings to parse to dictionaries
 
### Yields 
 
- **dictionary**   
## _pass_thru_counter (dictset)_ 
Count the number of records in a dictset that passes through this function.
 
The result is returned as an exception when the set is exhausted.
 
### Parameters 
 
- **dictset**   -  iterable of dictionaries   
The dictset to count
 
### Raises 
 
- **Exception with the number of records in the message**   


***

This file has been automatically generated, it is not the **truth**.
If in doubt the code will tell you unambiguously what it does.