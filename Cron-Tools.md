## Dependencies ##
Cron utilities use `MySQLdb` rather than `pypyodbc`.  This is because of ARM/MySQL compatibility.

To get the SQL connection started.  Please copy `init.ini` to `init_local.ini` (untracked) and fill out the following sections to match your sql config.

    [GLOBALS]  
    db_schema =  
    db_host =  
    db_user =  
    db_pw =  
    db_port =  

Additionally, cron scripts include [critical-failure emails](http://stackoverflow.com/questions/10147455/how-to-send-an-email-with-gmail-as-provider-using-python).  Fill out the following to be alerted:

    [LOGGING]  
    ;NOTE: DO NOT COMMIT ACCOUNT SECRETS.  USE init_local.ini for secret info  
    email_source =   
    email_recipients =   
    email_username =   
    email_secret =   
    email_server =   
    email_port =   
All cron utilities assume a connection-per-table.  

Module dependencies:
* MySQLdb
* requests
* platform

## cron_evecentral ##

#### Args: ####
* `--locationid=` default=Jita, used to set which system to take prices from.  Script can translate locationID from region/system/station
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

## cron_zkb ##

#### Args ####
* `--debug` turn on debug prints

#### Dependencies ####
NONE

#### Tables ####
* [kill_crestinfo](https://github.com/lockefox/EVE_MarketAnalyzer/blob/master/SQL/kill_crestinfo.mysql) tracks killID/CRESThashes
* [kill_fits](https://github.com/lockefox/EVE_MarketAnalyzer/blob/master/SQL/kill_fits.mysql) tracks fits for kills
* [kill_locations](https://github.com/lockefox/EVE_MarketAnalyzer/blob/master/SQL/kill_location.mysql) tracks xyz locations (after Parallax/BIAB)
* [kill_losses](https://github.com/lockefox/EVE_MarketAnalyzer/blob/master/SQL/kill_losses.mysql) summary table, tracks losses
* [kill_participants](https://github.com/lockefox/EVE_MarketAnalyzer/blob/master/SQL/kill_participants.mysql) tracks all killers/losers

#### Notes ####
Needs to run on a short-cron (~15mins).  Runs off [redisq endpoint](redisq.zkillboard.com) which churns out the latest kills uploaded to zkb.  Script is smart enough to avoid collisions, but **MUST RUN ON LINUX** for PID locking.