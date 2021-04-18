## _CLASS: BloomFilter (number_of_elements, fp_rate)_ 
## _get_size (number_of_elements, fp_rate)_ 
Calculate the size of the bitarray
 
### Parameters 
 
- **number_of_elements**   -  integer   
The number of items expected to be stored in filter 
- **fp_rate**   -  float (optional)   
False Positive rate (0 to 1), default 0.95
 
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
## _write_bloom_filter (bf, filename)_ 
## _read_bloom_filter (filename, number_of_elements)_ 


_this file has been automatically generated_