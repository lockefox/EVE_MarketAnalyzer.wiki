## Dependencies ##
Cron utilities use `MySQLdb` rather than `pypyodbc`.  This is because of ARM/MySQL compatibility.

To get the SQL connection started.  Please copy `init.ini` to `init_local.ini` (untracked) and fill out the following sections to match your sql config.

    [GLOBALS]  
    db_schema =  
    db_host =  
    db_user =  
    db_pw =  
    db_port =  

All cron utilities assume a connection-per-table.  

Module dependencies:
* MySQLdb
* requests
* platform

## cron_evecentral ##

#### Args: ####
* `--locatioonid=` default=Jita, used to set which system to take prices from.  Script can translate locationID from region/system/station
* `--debug` used to turn on debug printing
* `--table_override=` used to override table location.  Will need table already configured
* `--optimize_table` [TODO] executes an "optimize table" command on the table

#### Dependencies ####
* [query_allScrapedItems.mysql](https://github.com/lockefox/EVE_MarketAnalyzer/blob/master/SQL/query_allScrapedItems.mysql) can be tuned with `evecentral_query` in `init.ini`

#### Tables ####
* [snapshot_evecentral](https://github.com/lockefox/EVE_MarketAnalyzer/blob/master/SQL/snapshot_evecentral.mysql)

#### Notes ####
* expect 20GB/locationID/year for 1hr price resolution
* Be sure to fill out `[LOGGING]` in `init_local.ini` for [email alerts](http://stackoverflow.com/questions/10147455/how-to-send-an-email-with-gmail-as-provider-using-python) of critical errors **DO NOT COMMIT SECRETS** 
