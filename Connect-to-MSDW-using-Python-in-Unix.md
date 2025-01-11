Kerberos is not configured properly. Create your own `$HOME/krb5.conf` file:
```[logging]
 default = FILE:/var/log/krb5libs.log
 kdc = FILE:/var/log/krb5kdc.log
 admin_server = FILE:/var/log/kadmind.log

[libdefaults]
 default_realm = HPC.MSSM.EDU
 kdc_timesync = 1
 ccache_type = 4
 forwardable = true
 proxiable = true
 rdns = false

 dns_lookup_realm = true
 dns_lookup_kdc = true


[realms]
 MSSMCAMPUS.MSSM.EDU = {
   kdc = ldap-ad.mssmcampus.mssm.edu
   admin_server = ldap-ad.mssmcampus.mssm.edu
#  kdc = ldap-ad.mssmcampus.mssm.edu
#  admin_server = ldap-ad.mssmcampus.mssm.edu
  default_domain = MSSMCAMPUS.MSSM.EDU
 }
 HPC.MSSM.EDU = {
  kdc = gw04a.chimera.hpc.mssm.edu:88
  master_kdc = gw04a.chimera.hpc.mssm.edu:88
  admin_server = gw04a.chimera.hpc.mssm.edu:749
  default_domain = hpc.mssm.edu
 }
 MSNYUHEALTH.ORG = {
  kdc = msnyuhealth.org
  admin_server = msnyuhealth.org
#  kdc = ldap-ad.mssmcampus.mssm.edu
#  admin_server = ldap-ad.mssmcampus.mssm.edu
  default_domain = MSNYUHEALTH.ORG
 }


[domain_realm]
 mssmcampus.mssm.edu = MSSMCAMPUS.MSSM.EDU
 .mssmcampus.mssm.edu = MSSMCAMPUS.MSSM.EDU
 mssm.edu = MSSMCAMPUS.MSSM.EDU
 .mssm.edu = MSSMCAMPUS.MSSM.EDU
 hpc.mssm.edu = HPC.MSSM.EDU
 .hpc.mssm.edu = HPC.MSSM.EDU
 chimera.hpc.mssm.edu = HPC.MSSM.EDU
 .chimera.hpc.mssm.edu = HPC.MSSM.EDU
 gw04a.chimera.hpc.mssm.edu = HPC.MSSM.EDU
mountsinai.org = MSNYUHEALTH.ORG
.mountsinai.org = MSNYUHEALTH.ORG
msnyuhealth.org = MSNYUHEALTH.ORG
.msnyuhealth.org = MSNYUHEALTH.ORG



[appdefaults]
 pam = {
  debug = false
  ticket_lifetime = 36000
  renew_lifetime = 36000
  forwardable = true
  krb4_convert = false

 }
```

Indicate to applications that you want to use the above file. Consider adding this line to your `$HOME/bash_profile` if you want this to persist between logins:
```
export KRB5_CONFIG=$HOME/krb5.conf
```

Also need OpenSSL. Consider adding to your `$HOME/bash_profile` as well:
```
ml openssl
```

Create a DSN definition in `$HOME/.odbc.ini`:
```
[msdwDatabase]
Driver=/hpc/packages/minerva-centos7/msodbcsql17/17.6.1.1-1/opt/microsoft/msodbcsql17/lib64/libmsodbcsql-17.6.so.1.1
Description=Connect to MSDW2 instance
Trace=No
Server=MSDW_PRD.msnyuhealth.org
Database=omop
Trusted_Connection=yes
```

Ensure the `krb5` package is installed in your conda environment. If it isn't in the `defaults` channel, use the `conda-forge` channel.

A valid Kerberos ticket is required for authentication: `kinit username@MSSMCAMPUS.MSSM.EDU`
You may need to repeat this command again every few hours because the ticket expires.

Ensure the `pyodbc` module is installed in the Python environment. Test if you can connect using IPython:
```
import pyodbc

conn = pyodbc.connect('DSN=msdwDatabase')   # nothing if success; error message for failure
conn.close()
```