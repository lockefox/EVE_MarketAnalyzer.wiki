## Introduction ##
`table_backup.py` is a script to help synchronize tables between hosts.  Where masters can be backed up, prod versions can be automated, and dev versions distributed.  

Script is designed to be run as CLI and cron.  

### Setup ###
`table_backup.py` relies entirely on [[ODBC connections|dependencies#odbc]].  [[ODBC connections|dependencies#odbc]] will need to be defined for every table connection.  Also, all [[ODBC connections|dependencies#odbc]] need to have their schemas explicitly defined.  

Also, please note that SQL create statements are not 100% portable.  Custom versions will need to be written for platform.  Otherwise, all other query logic should be platform agnostic (only tested on MySQL/SQLite).

EG:
* MySQL: [snapshot_evecentral.mysql](https://github.com/lockefox/EVE_MarketAnalyzer/blob/master/SQL/snapshot_evecentral.mysql)
* SQLite: [snapshot_evecentral.sqlite](https://github.com/lockefox/EVE_MarketAnalyzer/blob/master/SQL/snapshot_evecentral.sqlite)

### Arguments ###
* `--config=`: a config name defined in [archive_config.json](https://github.com/lockefox/EVE_MarketAnalyzer/blob/master/utility_scripts/archive_config.json)
* `--debug`: enable debug printing.  Useful for validating read/write tables configured correctly.  Also asks for user input before executing read/delete commands

### ini configs ###
* `default_run_arg`: default `--config=` name
* `erase_delay`: seconds available to cancel an erase command before executing
* `write_mod`: how many records will be written at once.  Used to help break up commits and make it easier for debug

## Configurations ##
    "prod_export": {    #--config=
        "export_import":"export",    #mode (IMPORT not supported yet)
        "tables_to_run": {    #list of tables to backup
            "snapshot_evecentral": {  #table config name
                "table_name":"snapshot_evecentral",
                ##TODO: "date_str":"price_date"
                "ODBC_DSN":"remote_ec",  #source ODBC
                "create":"snapshot_evecentral.sqlite", #file with create statement (platform dependent)
                "query":"locationID=30000142",  #filter query
                "date_range":90,  #maximum date range
                "sub_date_range":5  #stepping range (to avoid OMGWTFBBQ RAM usage
            }
        },
        "destination_DSN":"sqlite_connector",
        "clean_up_READ":0,  #delete contents in SOURCE once backup complete (written values)
        "clean_up_WRITE":0  #delete contents in DESTINATION once backup complete (values before date_range)
    }

## Examples ##
### Copy from remote host to local MYSQL ###
    "datasci_export":{
        "export_import":"export",
        "tables_to_run": {
            "snapshot_evecentral": {
                "table_name":"snapshot_evecentral",
                "ODBC_DSN":"remote_ec",
                "create":"snapshot_evecentral.sql",
                "query":"locationID IN (30000142,30002053,30002187,30002659)",
                "date_range":90,
                "sub_date_range":5
            }
        },
        "destination_DSN":"evemarketdata",
        "clean_up_READ":0,
        "clean_up_WRITE":0
    }
* `destination_DSN` = local ODBC connection
* `ODBC_DSN` = remote ODBC connection
* `query` = all systems required for [special_zoomin.r](https://gist.github.com/lockefox/46efaaf77bb4eb253132)

### Backup Remote to Local SQLite Archive ###
    "datasci_backup":{
        "export_import":"export",
        "tables_to_run": {
            "snapshot_evecentral": {
                "table_name":"snapshot_evecentral",
                "ODBC_DSN":"remote_ec",
                "create":"snapshot_evecentral.sqlite",
                "query":"locationID IN (30000142,30002053,30002187,30002659)",
                "date_range":90,
                "sub_date_range":5
            },
            "crest_markethistory": {
                "table_name":"crest_markethistory",
                "ODBC_DSN":"evemarketdata",
                "create":"crest_markethistory.sqlite",
                "query":"regionID IN (10000002,10000043,10000030,10000032,10000042,11000031)",
                "date_range":400,
                "sub_date_range":50
            }
        },
        "destination_DSN":"backup2",
        "clean_up_READ":0,
        "clean_up_WRITE":0
    },

### Import from SQLite backup to MySQL ###
    "datasci_import":{
        "export_import":"export",
        "tables_to_run": {
            "snapshot_evecentral": {
                "table_name":"snapshot_evecentral",
                "ODBC_DSN":"backup2",
                "create":"snapshot_evecentral.sql",
                "query":"locationID IN (30000142,30002053,30002187,30002659)",
                "date_range":90,
                "sub_date_range":5
            }
        },
        "destination_DSN":"evemarketdata",
        "clean_up_READ":0,
        "clean_up_WRITE":0
    },
