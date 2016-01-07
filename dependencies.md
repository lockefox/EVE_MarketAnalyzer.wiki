EVE_MarketAnalyzer is designed to be platform independent... but requires some cajoling to get started.

General development is done in Win7x64, but should be reasonably easy to implement on any x86 platform

## General Dependencies ##
* [Python 2.7](https://www.python.org/download/releases/2.7.7/)
* [MySQL](http://dev.mysql.com/downloads/mysql/5.1.html) most scripts are DB agnostic, but we dev in mysql
* [[ODBC|dependencies#odbc]]
* [EVE SDE](https://www.fuzzwork.co.uk/dump/) MySQL used, but platform should be flexible
* [R 3.1.1](http://cran.r-project.org/bin/windows/base/old/3.1.1/)

## Python Module Dependencies ##
* [pypyODBC](https://code.google.com/p/pypyodbc/)  
    * NOTE: [[ODBC|dependencies#odbc]] setup instructions
* [pywin](http://sourceforge.net/projects/pywin32/)
* [rpy2](http://www.lfd.uci.edu/~gohlke/pythonlibs/#rpy2)  
    * NOTE: [[rpy2|dependencies#rpy2]] has some config issues
* [requests](http://docs.python-requests.org/en/latest/)
* [Numpy 1.9.0 (for 2.7 x64)](http://www.lfd.uci.edu/~gohlke/pythonlibs/#numpy)
* [Scipy 0.14.0 (for 2.7 x64)](http://www.lfd.uci.edu/~gohlke/pythonlibs/#scipy)
* [Pandas 0.15.1 (for 2.7 x64)](https://pypi.python.org/pypi/pandas/0.15.1/#downloads)
* [mysqldb](http://mysql-python.sourceforge.net/) for CRON scripts & ARM/pi compatibility (should be deprecated eventually)

## R Dependencies ##
* [quantmod](www.quantmod.com)
* data.table
* jsonlite
* RODBC

[[rpy2|dependencies#rpy2]] doesn't play nice with 3.1.2.  Please use 3.1.1 or earlier

Install needed R libraries BEFORE trying to use anything that uses [[rpy2|dependencies#rpy2]]

## Database Setup ##
Scripts are set up to use a dual-schema method.  Most scripts will have (at least) 2 connections, one connected to the SDE for EVE data lookup, and a second for storing the actual data.  

[MySQL Workbench](http://www.mysql.com/products/workbench/) is strongly encouraged for SQL development

#### Schema Setup ####
* SDE: [release].[rev].[build] just like [Fuzzworks archive](https://www.fuzzwork.co.uk/dump/) names
    * EX: `proteus-1.0-109795`
* Prosper: `evemarketdata`

All tables should be created by scripts on first runs.  Only schema needs to be configured ahead of time

#### Other MySQL optimizations ####
* [MySQL Workbench](http://www.mysql.com/products/workbench/)
* [innodb_file_per_table](https://rtcamp.com/tutorials/mysql/enable-innodb-file-per-table/)

## ODBC ##
ODBC is a DB connector that allows scripts to be DB-agnostic.  Though we develop using MySQL, most of the scripts are flexible enough to use any standard DB system using ODBC as the middle man who handles all the nuance.

#### Windows Setup ####
1. Download [MySQL ODBC Driver](http://dev.mysql.com/downloads/connector/odbc/)
2. Configure [Windows ODBC handler](http://dev.mysql.com/doc/connector-odbc/en/connector-odbc-configuration-dsn-windows.html)
3. Make sure `init.ini` or `init_local.ini` files have the connection info and ODBC connector info correct

#### Linux Setup ####
TODO

#### Default ODBC Connectors ####
![](http://i.imgur.com/8X9q8Pw.png)
![](http://i.imgur.com/whl7vez.png)
##### GENERAL CONNECTOR #####
![](http://i.imgur.com/Cs4Fy9G.png)
##### R CONNECTOR ####
![](http://i.imgur.com/xJiuIUz.png)

## RPY2 ##
rpy is a finicky connector between python and R.  It allows a mostly-painless connection to use R as a plotting engine, but is a royal PITA to set up.  

TODO - debug process goes here