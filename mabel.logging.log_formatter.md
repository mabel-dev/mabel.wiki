## _CLASS: LogFormatter (orig_formatter)_ 
Remove sensitive data from records before saving to external logs. Note that the value is hashed using (SHA256) and only the first 8 characters of the hex-encoded hash are presented. This information allows values to be traced without disclosing the actual value.
 
The Sanitizer can only sanitize dictionaries, it doesn't sanitize strings, which could contain sensitive information We use the message id as a salt to further protect sensitive information.
 
Based On: https://github.com/joocer/cronicl/blob/main/cronicl/utils/sanitizer.py 
## _format (record)_ 
## _color_code (record)_ 
## _hash_it (value_to_hash)_ 
## _sanitize_record (record)_ 


_this file has been automatically generated_

This document is not the **truth**, if in doubt the code will tell you unambiguously what it does.