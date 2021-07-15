## _CLASS: Reader ()_ 
Reads records from a data store, opinionated toward Google Cloud Storage but a filesystem reader is available to assist with local development.
 
The Reader will iterate over a set of files and return them to the caller as a single stream of records. The files can be read from a single folder or can be matched over a set of date/time formatted folder names. This is useful to read over a set of logs. The date range is provided as part of the call; this is essentially a way to partition the data by date/time.
 
The reader can filter records to return a subset, for JSON formatted data the records can be converted to dictionaries before filtering. JSON data can also be used to select columns, so not all read data is returned.
 
The reader does not support aggregations, calculations or grouping of data, it is a log reader and returns log entries. The reader can convert a set into _Pandas_ dataframe, or the _dictset_ helper library can perform some activities on the set in a more memory efficient manner.
 
### Note 
 
- **Different _inner_readers_ may take or require additional parameters. This**   class has a decorator which helps to ensure it is called correctly.
 
### Parameters 
 
- **select**   -  list of strings (optional)   
A list of the names of the columns to return from the dataset, the default is all columns 
- **dataset**   -  string   
The path to the data 
- **where**   -  callable (optional)   
**TO BE DEPRECATED** A method (function or lambda expression) to filter the returned records, where the function returns True the record is returned, False the record is skipped. The default is all records 
- **filters**   -  List of tuples (optional)   
Rows which do not match the filter predicate will be removed from scanned data. Default is no filtering. Each tuple has format: (`key`, `op`, `value`) and compares the key with the value. The supported op are: `=` or `==`, `!=`,  `<`, `>`, `<=`, `>=`, `in`, `!in` (not in), `contains` and `!contains` (doesn't contain) and `like`. If the `op` is `in` or `!in`, the `value` must be a _list_. `like` performs similar to the SQL operator `%` is a multicharacter wildcard and `_` is a single character wildcard. If a field is indexed, it will be used only for '==' and 'in' and 'contains' operations. 
- **inner_reader**   -  BaseReader (optional)   
The reader class to perform the data access Operators, the default is GoogleCloudStorageReader 
- **row_format**   -  string (optional)   
Controls how the data is interpretted. 'json' will parse to a dictionary before _select_ or _where_ is applied, 'text' will just return the line that has been read, 'block' will return the content of a file as a record. the default is 'json'. 
- **start_date**   -  datetime (optional)   
The starting date of the range to read over - if used with _date_range_, this value will be preferred, default is today 
- **end_date**   -  datetime (optional)   
The end date of the range to read over - if used with _date_range_, this value will be preferred, default is today 
- **thread_count**   -  integer (optional)   
**BETA** Use multiple threads to read data files, the default is to not use additional threads, the maximum number of threads is 8 
- **step_back_days**   -  integer (optional)   
**TO BE DEPRICATED** The number of days to look back if data for the current date is not available. (use freshness_limit instead) 
- **freshness_limit**   -  string (optional)   
a time delta string (e.g. 6h30m = 6hours and 30 minutes) which incidates the maximum age of a dataset before it is no longer considered fresh. Where the 'time' of a dataset cannot be determined, it will be treated as midnight (00:00) for the date. 
- **fork_processes**   -  boolean (alpha)   
**ALPHA** Create parallel processes to read data files 
- **as_at**   -  datetime (alpha)   
**ALPHA** Time travel 
- **cursor**   -  dictionary (or string)   
Resume read from a given point (assumes other parameters are the same). If a JSON string is provided, it will converted to a dictionary. 
- **cache_indexes**   -  boolean   
Cache indexes to speed up secondary access, default is False (do not use cache)
 
### Yields 
 
- **dictionary (string if data format is 'text')**  
 
### Raises 
 
- **TypeError**   
Reader _select_ parameter must be a list 
- **TypeError**   
Reader _where_ parameter must be Callable or None 
- **TypeError**   
Data format unsupported 
- **InvalidCombinationError**   
Forking and Threading can not be used at the same time 
## _read_line ()_ 
Read the next line from the _Reader_.
 
### Returns 
 
- **dictionary (or string)**   
## _to_pandas ()_ 
Load the contents of the _Reader_ to a _Pandas_ DataFrame.
 
### Returns 
 
- **Pandas DataFrame**   


***

This file has been automatically generated, it is not the **truth**.
If in doubt the code will tell you unambiguously what it does.