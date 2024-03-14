# Welcome to the CSVstats wiki!
This is a collection of Python objects layered on top of the CVS module.  It is intended for analysts who would like to be able to use Python as part of an ETL cycle with administrative or survey data.  All the Python features used are fairly standard, which should allow the work to be reviewed for privacy issues.  The Python routines should perform reasonably well with small to medium data sets.

An object oriented approach is taken.  The initial building block is the actual CSV cell.  This object feeds into a data row.  The rows then feed into the data frame.  Inheritance is used to support many types of cell.  This wiki is intended to provide an overview. Click on visible links for more detail. Pydocs will be used to provide detailed documentation in the course where the relative simple objects are not clear.  When reading the documentation it is important to keep in mind that the administrative or survey data will almost always be processed one record at a time.  The typical extraction process will copy the contents from a large administrative data base and copy the data cell into a much small extract file for further transformation at the next stage of the process.

## CSVcell

This is basic object.  It will contain the cell position of the source data and copy target column in the output file.  Note that there are many different CSVcell types that inherit from this basic object.

###  CSVint
A cell with the single number is the most basic data item found in an administrative data. 

###  CSVdate

This object has two additional functions.  First it translates the date into an integer and second it extracts the year, month and date.

### CSVgeo

This object extracts basic objects.

## CSVrow

This could be thought of as a database record.

## CSVdata

This is a list of records.  This data can be flushed to an external file if it gets too large.





