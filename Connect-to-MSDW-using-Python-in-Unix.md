Create a DSN definition in `$HOME/.odbc.ini`:
```
[msdwDatabase]
Driver=ODBC Driver 17 for SQL Server
Description=Connect to MSDW2 instance
Trace=No
Server=msdw2-mssql-prd.msnyuhealth.org
Database=omop
Trusted_Connection=yes
```

~~You may need to load the unixODBC module: `ml unixODBC`~~ (seems to actually cause problems)

A valid Kerberos ticket is required for authentication whenever this is used: `kinit username@MSSMCAMPUS.MSSM.EDU`
You may need to repeat this command again every few hours because the ticket expires.

Ensure the `pyodbc` module is installed in the Python environment. Test if you can connect using IPython:
```
import pyodbc

conn = pyodbc.connect('DSN=msdwDatabase')   # nothing if success; error message for failure
conn.close()
```
