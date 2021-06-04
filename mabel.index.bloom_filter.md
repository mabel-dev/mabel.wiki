## _CLASS: BloomFilter (number_of_elements, fp_rate)_ 
Bloom Filters are a probabilistic approach to tracking items in a list. They use an array of booleans which are set according to hashes of the data items. Items are considered to be in the list if the booleans at the hashes are set, this results in a degree of false positives. This is factored into the calculation of the size of the boolean array and the number of hashes.
 
This is used in the profiler to track unique string values without having to store the values or hashes of the values (minor errors with this count is not expected to be a problem)
 
This is expected to be used to speed-up searches for data, with .bloom files created to quickly determine if a file probably has the value being looked for (not currently implemented) 
## _get_size (number_of_elements, fp_rate)_ 
Calculate the size of the bitarray
 
### Parameters 
 
- **number_of_elements**   -  integer   
The number of items expected to be stored in filter 
- **fp_rate**   -  float (optional)   
False Positive rate (0 to 1), default 0.05
 
### Returns 
 
- **integer**   
## _get_hash_count (filter_size, number_of_elements)_ 
Calculate the number of hashes to use to identify elements
 
### Parameters 
 
- **filter_size**   -  integer   
The size of the filter bit array 
- **number_of_elements**   -  integer   
The number of items expected to be stored in filter
 
### Returns 
 
- **integer**   
## _add (term)_ 
Add a value to the index 
## _write_bloom_filter (filename)_ 
Save the bloom filter to disk 
## _read_bloom_filter (filename)_ 
Read a bloom filter from disk 


_this file has been automatically generated_

This document is not the **truth**, if in doubt the code will tell you unambiguously what it does.