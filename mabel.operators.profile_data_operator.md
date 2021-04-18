## _CLASS: ProfileDataOperator (schema, inner_writer)_ 
## _execute (data, context)_ 
## _finalize (context)_ 
## _redistribute_bins (bins, number_of_bins)_ 
Redistribute binned data into fewer bins
 
This results in items being put into incorrect bins, especially when the data is ordered. 
## _get_type (validators)_ 
Determine the data type so we can use the correct profiler 
## _date_from_epoch (seconds, form)_ 
Convert from milliseconds since epoch to a date string 
## _profile_numeric_data (collector, value)_ 
Profiler for numeric data, it collects:
 
- minimim value - maximum value - cummulative sum - mean - approximate distribution
 
This method take signle value at a time to build the profile 
## _profile_string_data (collector, value)_ 
Profiler for string data, it collects:
 
- minimim length - maximum length - unique values (capped upper limit)
 
This method take signle value at a time to build the profile 
## _short_form (num)_ 
## _enum_summary (dic)_ 


_this file has been automatically generated_