## Configurations ##
    "prod_export": {
        "export_import":"export",
        "tables_to_run": {
            "snapshot_evecentral": {
                "table_name":"snapshot_evecentral",
                "ODBC_DSN":"remote_ec",
                "create":"snapshot_evecentral.sqlite",
                "query":"locationID=30000142",
                "date_range":90,
                "sub_date_range":5
            }
        },
        "destination_DSN":"sqlite_connector",
        "clean_up_READ":0,
        "clean_up_WRITE":0
    }
