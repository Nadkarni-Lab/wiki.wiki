From login node:
1. Ensure `.odbc.ini` and `testsql.py` are in place (contents described below).
2. Obtain authentication token: `kinit <username>@MSSMCAMPUS.MSSM.EDU`
3. From within a Python environment which has `pyodbc`, try `python testsql.py`. If successful, it should print the version number of SQL Server which hosts MSDW.

From a compute node:
1. Load UnixODBC and MS ODBC Driver: `ml unixODBC msodbcsql17`
2. Ensure a Conda environment with `krb5` and `pyodbc` packages is active.
3. Point `unixODBC` to the right driver config file:
```
unset ODBCINSTINI
export ODBCSYSINI=/hpc/packages/minerva-centos7/msodbcsql17/17.6.1.1-1/opt/microsoft/msodbcsql17/etc
```
4. Obtain authentication token: `KRB5_CONFIG=/hpc/users/<username>/krb5.conf KRB5_TRACE=/dev/stdout kinit <username>@MSSMCAMPUS.MSSM.EDU`
5. Test:
```
KRB5_CONFIG=/hpc/users/sawana02/krb5.conf ./testsql.py msdw2-mssql-prd.msnyuhealth.org omop
```


***


`.odbc.ini` should be in the home folder:
```
[MSDWDSN]
Driver=ODBC Driver 17 for SQL Server # (for login node)
#Driver=Microsoft ODBC Driver 17 for SQL Server # (for compute node)
Description=Connect to MSDW2 instance
Trace=No
Server=msdw2-mssql-prd.msnyuhealth.org
Database=omop
Trusted_Connection=yes
```

`testsql.py`:
```
import sys
import re
import pyodbc


try:
    cnxn = pyodbc.connect(DSN='MSDWDSN')
    cursor = cnxn.cursor()
except pyodbc.Error as ex:
    msg = ex.args[1]
    if re.search('No Kerberos', msg):
        print('You must login using kinit before using this script.')
        exit(1)
    else:
        raise

cursor.execute("SELECT @@version;")
row = cursor.fetchone()
while row:
    print(row[0])
    row = cursor.fetchone()
print('success')
cnxn.close()
```