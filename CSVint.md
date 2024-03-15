#  CSVint
The basic cell containing a string representation is the simplest and most common. This datatype inherits from [CSVcell](./CSVcell).  It is important to remember that the object will created once for each column in the source CSV that is contains a string representing an integer value.  As the file is processed member functions will be used to process records data.  

##  Required Fields
There are only two values that are required when creating the object for the column.
###  posold
This is the column from the source dataframe. Typically, the source data frame will contain many more fields than is necessary for analysis.
###  posnew
This is the column for the target dataframe.  The basic process is that for every record the CSV data will go from one column to the other.
***
As each record is read 
### getnew - this method should be run as each record is read.  The following objects will be available depending on whether the getnew method returns True or False.
#### newval - if getnew returns True newval will be a string representing the data in the field, other wise it is empty. 
#### datint - this will be the integer value equivalent to the string otherwise NAN. Note that datint is calculated as a way of determining if a valid integer exists in the field.  It is also important to note that many situation where there is a decision to to include a field this may be important.

## Optional variations
If False newval will be an empty string and datint 


##  Optional Fields
The subsequent fields are optional but still defined at the base level so as to encourage standardisation where they are use later on.

***
Once the object has been created it will be necessary to process one record at a time. Each time a new record is loaded getold will be executed and possibly getnew.  Depending on the outcome of the operation certain object members will be set to the appropriate values. 

## getold

Will strip the string data and test if it contains a vali  This must be run once for each record.  It 

### newname 
This is name of the column that the data is being extracted to.  It is not necessary to the extraction process but will make it easier to debug.
### oldname
This will be the name of the column that the field of the column of the data that hit is being extracted to.
### newvalue
With more complex fields, it is necessary to actually process the data to some degree in order to decide whether to extract the record.  An example is where the data for one particular year is required.  Once the data has been extracted, the analyst may want to save it for future
processing.  This can be very much the case with date data

### getnew

There may be cases where the routines are not be used to move data directly into a smaller CSV file, this may required obtaining the vlues
This may well be the case when the actual values are necessary to determine whether the record kept.