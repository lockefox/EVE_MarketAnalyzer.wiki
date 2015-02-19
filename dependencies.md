EVE_MarketAnalyzer is designed to be platform independent... but requires some cajoling to get started.

General development is done in Win7x64, but should be reasonably easy to implement on any x86 platform

## General Dependencies ##
* [Python 2.7](https://www.python.org/download/releases/2.7.7/)
* [MySQL](http://dev.mysql.com/downloads/mysql/5.1.html) most scripts are DB agnostic, but we dev in mysql
* [[ODBC|dependencies#ODBC]]
* [EVE SDE](https://www.fuzzwork.co.uk/dump/) MySQL used, but platform should be flexible
* [R 3.1.1](http://cran.r-project.org/bin/windows/base/old/3.1.1/)

## Python Module Dependencies ##
* [pypyODBC](https://code.google.com/p/pypyodbc/)  
    * NOTE: [[ODBC|dependencies#ODBC]] setup instructions
* [pywin](http://sourceforge.net/projects/pywin32/)
* [rpy2](http://www.lfd.uci.edu/~gohlke/pythonlibs/#rpy2)  
    * NOTE: [[rpy2|dependencies#RPY2]] has some config issues
* [requests](http://docs.python-requests.org/en/latest/)
* [Numpy 1.9.0 (for 2.7 x64)](http://www.lfd.uci.edu/~gohlke/pythonlibs/#numpy)
* [Scipy 0.14.0 (for 2.7 x64)](http://www.lfd.uci.edu/~gohlke/pythonlibs/#scipy)
* [Pandas](http://pandas.pydata.org/)
* [mysqldb](http://mysql-python.sourceforge.net/) for CRON scripts & ARM/pi compatibility (should be deprecated eventually)

## R Dependencies ##
* [Quantmod](www.quantmod.com)
* data.table
* jsonlite
* RODBC

[[RPY2|dependencies#RPY2]] doesn't play nice with 3.1.2.  Please use 3.1.1 or earlier

## Database Setup ##
Scripts are set up to use a dual-schema method.  Most scripts will have (at least) 2 connections, one connected to the SDE for EVE data lookup, and a second for storing the actual data.  

[MySQL Workbench](http://www.mysql.com/products/workbench/) is strongly encouraged for SQL development

### Schema Setup ###
* SDE: [release].[rev].[build] just like [Fuzzworks archive](https://www.fuzzwork.co.uk/dump/) names
    * EX: `proteus-1.0-109795`
* Prosper: `evemarketdata`

All tables should be created by scripts on first runs.  Only schema needs to be configured ahead of time

### Other MySQL optimizations ###
* [MySQL Workbench](http://www.mysql.com/products/workbench/)
* [innodb_file_per_table](https://rtcamp.com/tutorials/mysql/enable-innodb-file-per-table/)

