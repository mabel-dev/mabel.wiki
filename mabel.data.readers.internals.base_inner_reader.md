## _zstd_reader (stream, rows, all_rows)_ 
Read zstandard compressed files 
## _lzma_reader (stream, rows, all_rows)_ 
Read LZMA compressed files 
## _parquet_reader (stream, rows, all_rows)_ 
Read parquet formatted files 
## _text_reader (stream, rows, all_rows)_ 
Default reader, assumes text format 
## _CLASS: BaseInnerReader ()_ 
## _step_back_a_day ()_ 
Steps back a day so data can be read from a previous day 
## _get_blobs_at_path (prefix)_ 
## _get_blob_stream (blob)_ 
Return a filelike object 
## _get_records (blob_name, rows)_ 
Handle the different file formats.
 
Handling here allows the blob stores to be pretty dumb, they just need to be able to store and recall blobs.
 
### Parameters 
 
- **blob_name**   -  string   
The name of the blob to read records from 
- **rows**   -  list of integers (optional)   
The row numbers of the blob to retrieve records from, the default (None) is all of the rows. An empty set returns an empty Iterable from this method
 
### Returns 
 
- **Iterable of the rows**   
## _get_list_of_blobs ()_ 


_this file has been automatically generated_

This document is not the **truth**, if in doubt the code will tell you unambiguously what it does.