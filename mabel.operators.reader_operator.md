## _CLASS: ReaderOperator ()_ 
Read through a dataset and emit each row as a new record. Includes optional functionality to stop after a set amount of time.
 
### Parameters 
 
- **time_out**   -  float (optional)   
The number of seconds to run before bailing, default is 1 year (non-leap) 
- **signal_format**   -  string (optional)   
The format of the detail in the exception. The default is '{cursor}' which is replaced with the reader cursor value at the time of the time_out. 
- **other values as per the inner_reader.**   
### Yields 
 
- **tuple**  
 
### Raises 
 
- **TimeExceeded**   
## _execute (data, context)_ 


***

This file has been automatically generated, it is not the **truth**.
If in doubt the code will tell you unambiguously what it does.