## _CLASS: Groups (dictset, column, dedupe)_ 
Group By functionality for Iterables of Dictionaries 
### Parameters 
 
- **dictset**   -  Iterable of dictionaries   
The dataset to perform the Group By on 
- **column**   -  string   
The name of the field to group by 
- **dedupe**   -  bool   
Remove duplicate values from the groups 
### Returns 
 
- **Groups**   
### Warning 
 
- **The 'Groups' object holds the entire dataset in memory so is unsuitable**   for large datasets. 
## _count (group)_ 
Count the number of items in groups 
### Parameters 
 
- **group**   -  string (optional)   
If provided, return the count of just this group 
### Returns 
 
- **if a group is provided, return an integer**   if no group is provided, return a dictionary 
## _aggregate (column, method)_ 
Applies an aggregation function by group. 
### Parameters 
 
- **column**   -  string   
The name of the field to aggregate on 
- **method**   -  callable   
The function to aggregate with 
### Returns 
 
- **dictionary**   
### Examples 
 
~~~python
maxes = grouped.aggregate('age', max)  
means = grouped.aggregate('age', maths.mean)
~~~
 
## _apply (method)_ 
Apply a function to all groups 
### Parameters 
 
- **method**   -  callable   
The function to apply to the groups 
### Returns 
 
- **dictionary**   
## _CLASS: SubGroup (values)_ 


***

This file has been automatically generated, it is not the **truth**.
If in doubt the code will tell you unambiguously what it does.