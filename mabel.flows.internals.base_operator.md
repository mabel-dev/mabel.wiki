## _CLASS: BaseOperator ()_ 
All Operators should inherit from this class, it will help ensure a common structure to Operator classes and provide some common functionality and interfaces.
 
This Base Operator is relatively complex but serves to simplify the implementation of functional Operators so engineers can focus on handling data, not getting a pipeline to work.
 
You are expected to override the execute method with the logic of the Operator, this should return None, if the pipeline should terminate at this Operator (for example, if the Operator filters records), return a tuple of (data, context), or a generator/list of (data, context).
 
### Parameters 
 
- **retry_count**   -  integer (optional)   
The number of times to attempt a Operator before aborting, this defaults to 2 and is limited between 1 and 5 
- **retry_wait**   -  integer (optional)   
The number of seconds to wait between retries, this defaults to 5 and is limited between 1 and 300 
- **rolling_failure_window**   -  integer (optional)   
The number of previous Operators to remember the success/failure of, when >50% of the Operators in this window are failures, the job aborts. This defaults to 10 and is limited between 1 (single failure aborts) and 100 
## _sigterm ()_ 
Create a termination signal - SIGTERM, when the data record is this, we do any closure activities.
 
Change this each cycle to reduce the chances of it being sent accidently (it shouldn't but what could happen is the payload is saved from one job and fed to another) 
## _execute (data, context)_ 
YOU MUST OVERRIDE THIS METHOD
 
This is where the main logic for the Operator is implemented.
 
### Parameters 
 
- **data**   -  Dictionary (or Any)   
The data to be processed, the Base Operator is opinionated for the data to be a dictionary, but any data type will work 
- **context**   -  Dictionary   
Information to support the exeuction of the Operator
 
### Returns 
 
- **None**   
Do not continue further through the flow 
- **Tuple (data, context)**   
The data to pass to the next Operator 
- **Iterable(data, context)**   
Run the next Operator multiple times 
## _finalize (context)_ 
Any code to finalize an operator should be implemented here.
 
This should return the context to pass along 
## _read_sensors ()_ 
Format data about the transformation, this can be overridden but it should include this information 
## _version ()_ 
DO NOT OVERRIDE THIS METHOD.
 
The version of the Operator code, this is intended to facilitate reproducability and auditability of the pipeline. The version is the last 8 characters of the hash of the source code of the 'execute' method. This removes the need for the developer to remember to increment a version variable.
 
Hashing isn't security sensitive here, it's to identify changes rather than protect information. 
## _error_writer (record)_ 


_this file has been automatically generated_

This document is not the **truth**, if in doubt the code will tell you unambiguously what it does.