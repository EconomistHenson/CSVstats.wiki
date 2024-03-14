#  CSVint
This is the root cell object. All other cell objects will descend from this object. The cell object contains the following objects.   




##  Required Fields
There are only two values that are required.
###  posold
This is the column from the source dataframe. Typically, the source data frame will contain many more fields than is necessary for analysis.
###  posnew
This is the colum for the target dataframe.  The basic process is that for every record the CSV data will go from one column to the other.

##  Optional Fields
The subsequent fields are optional but still defined at the base level so as to encourage standardization where they are use later on.
### newname 
This is name of the column that the data is being extracted to.  It is not necessary to the extraction process but will make it easier to debug.
### oldname
This will be the name of the column that the field of the column of the data that hit is being extracted to.
### newvalue
Will more complex fields, it is necessary to actually process the data to some degree in order to decide whether to extract the record.  An example is where the data for one particular year is required.  Once the data has been extracted, the analyst may want to save it for future
processing.  This can be very much the case with date data
