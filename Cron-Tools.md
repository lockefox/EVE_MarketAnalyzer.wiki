## Dependencies ##
Cron utilities use `MySQLdb` rather than `pypyodbc`.  This is because of ARM/MySQL compatibility.

To get the SQL connection started.  Please copy `init.ini` to `init_local.ini` (untracked) and fill out the following sections:
> `[GLOBALS]  
>
> `db_schema =  `
>
> `db_host =  `
>
> `db_user =  `
>
> `db_pw =  `
>
> `db_port =  `
>

