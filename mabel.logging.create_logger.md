## _CLASS: LEVELS ()_ 
Proxy the Logging levels so we can just reference these without having to import Logging everywhere.
 
LEVEL       | PURPOSE                                                        | Format ----------- | -------------------------------------------------------------- | ---------------------------------- DEBUG       | Information for engineers to observe inner state and flow      | Format as desired INFO        | Information recording user and system events                   | Messages should be JSON formatted WARNING     | Undesirable but workable event has happened                    | Messages should be informative ERROR       | A problem has happened that stopped a minor part of the system | Messages should be instructive AUDIT       | Information relating to proving activities happened            | Messages should be JSON formatted ALERT       | Intervention is required                                       | Messages should be instructive 
## _set_log_name (log_name)_ 
## _get_logger ()_ 
Use Python's native logging - we created a named logger so we can make sure only the logs related to our jobs are included (other modules also use the Python's logging module). 


_this file has been automatically generated_