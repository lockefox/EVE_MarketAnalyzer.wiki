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
