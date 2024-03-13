# Introduction

The first wiki provided an overview.  This wiki will focus more on the internal details and explain some of the rational. The first key point is that this focuses on the extraction process.  As CSV is a text format, then the output of this process should be the desired CSV cells which are then saved, and passed on to the transformation process.  However, it may well be necessary to do some additional processing during the extraction process to determine if the record should be saved.  For example if there is decades of data in an administrative database, then the extraction process may need to read the date fields so as to decide if the record should be included. 

## Context of the use of the package

This package provides support for the extraction of data from a larger less refined database to the smaller database.  These databases will be in the text file.  As the purpose is to support statistical analysis the goal is to maintain the packages in as usable a format, which is CSV.  

## CSVcell
This is the root cell object. All other cell objects will descend from this object. The cell object contains the following objects. There are only two values that are required.
### posold
This is the column from the source dataframe. Typically, the source data frame will contain many more fields than is necessary for analysis.

### CSVnewname


        # position of column in source database
        self.posold = colold
        # position in database to be created
        self.posnew = colnew
        # name of column in old database
        self.oldname = ""
        # default return value
        self.newval = ""



## CSVdate
There is likely no format that is more difficult to process than the 



 