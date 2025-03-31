From login node:
1. Ensure `.odbc.ini` and `testsql.py` are in place (contents described below).
2. Obtain authentication token: `kinit <username>@MSSMCAMPUS.MSSM.EDU`
3. From within a Python environment which has `pyodbc`, try `python testsql.py`. If successful, it should print the version number of SQL Server which hosts MSDW.

From a compute node:
1. Ensure `.odbc.ini`, `odbcinst.ini` and `testsql.py` are in place (contents described below).
1. Load UnixODBC and MS ODBC Driver: `ml unixODBC msodbcsql17`
2. Ensure a Conda environment with `krb5` and `pyodbc` packages is active. Alternatively, there are instructions below on how to build `krb5` from source (without Conda) and install it via `modulefiles`.
3. Point `unixODBC` to the right driver config file:
```
unset ODBCINSTINI
export ODBCSYSINI=$HOME
```
4. Obtain authentication token: `KRB5_CONFIG=/hpc/users/<username>/krb5.conf KRB5_TRACE=/dev/stdout kinit <username>@MSSMCAMPUS.MSSM.EDU`
5. Test:
```
KRB5_CONFIG=/hpc/users/sawana02/krb5.conf python testsql.py
```


***

`odbcinst.ini` should be in `$HOME`:
```
[ODBC Driver 17 for SQL Server]
Description=Microsoft ODBC Driver 17 for SQL Server
Driver=/hpc/packages/minerva-centos7/msodbcsql17/17.6.1.1-1/opt/microsoft/msodbcsql17/lib64/libmsodbcsql-17.6.so.1.1
```


`.odbc.ini` should be in `$HOME`:
```
[MSDWDSN]
Driver=ODBC Driver 17 for SQL Server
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


***


Building somewhere and installing `krb5` from source:
1. Build and install in `work` folder:
```
git clone https://github.com/krb5/krb5.git
cd krb5/src
autoreconf --verbose
./configure --prefix=/
make
make install DESTDIR=/sc/arion/work/<username>/krb5
```
2. Create a modulefile `/hpc/users/<username>/modulefiles/krb5/custom.lua`:
```
whatis("Version: custom")

local krb5_home = "/sc/arion/work/<username>/krb5"

prepend_path( "PATH", pathJoin( krb5_home, "bin"))
prepend_path( "LD_LIBRARY_PATH", pathJoin( krb5_home, "lib"))
prepend_path( "INCLUDE", pathJoin( krb5_home, "include"))
prepend_path( "MANPATH", pathJoin( krb5_home, "share/man"))
```
and a `/hpc/users/<username>/modulefiles/krb5/.modulerc`

```
#%Module1.0

module-version krb5/custom default
```
3. Add `module use -a $HOME/modulefiles` to `$HOME/bash_profile`.
4. `ml krb5/custom`


[Connecting to MSDW from DataGrip](https://github.com/Nadkarni-Lab/wiki/wiki/07-Configure-DataGrip-to-access-MSDW)

[Connecting to MSDW using Python/Unix](https://github.com/Nadkarni-Lab/wiki/wiki/Connect-to-MSDW-using-Python-in-Unix)