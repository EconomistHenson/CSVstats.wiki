#  CSVint
The basic cell containing a string representation is the simplest and most common. This datatype inherits from [CSVcell](./CSVcell).  It is important to remember that the object will created once for each column in the source CSV that is contains a string representing an integer value.  As the file is processed member functions will be used to process records data.  

##  Required Fields
There are only two values that are required when creating the object for the column.
###  posold
This is the column from the source dataframe. Typically, the source data frame will contain many more fields than is necessary for analysis.
###  posnew
This is the column for the target dataframe.  The basic process is that for every record the CSV data will go from one column to the other.
***
As each record is read, it will be necessary to invoke this function. 
### getold 
Upon reading the record and invoking the function, the following objects will be available depending on whether the getold method returned True or False.
#### newval 
If getold returns True and the string object newval will be a string representing the data in the field, other wise it is empty. 
#### datint 
This will be the integer value equivalent to the string otherwise NAN. Note that datint is calculated as a way of determining if a valid integer exists in the field.  It is also important to note that many situation where there is a decision to to include a field this may be important.

## Optional variations
There may be situations where there are some variations of this theme. However in the case of CSVint, it is somewhat limited.  

###  getnew
The subsequent fields are optional but still defined at the base level so as to encourage standardisation where they are use later on.  getnew at this stage is relative simple but has an option to return the integer value as that may be relevant to keeping the entire record.
