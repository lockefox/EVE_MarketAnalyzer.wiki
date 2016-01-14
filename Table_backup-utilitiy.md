## Introduction ##
`table_backup.py` is a script to help synchronize tables between hosts.  Where masters can be backed up, prod versions can be automated, and dev versions distributed.  

### Setup ###
`table_backup.py` relies entirely on [[ODBC connections|dependencies#ODBC]].  [[ODBC connections|dependencies#ODBC]] will need to be defined for every table connection.  Also, all [[ODBC connections|dependencies#ODBC]] need to have their schemas explicitly defined.  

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

### Backup Remote to SQLite Archive ###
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
