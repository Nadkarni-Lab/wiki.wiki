Create the temptable on the database. As an example:
```
CREATE TABLE ##temptable (col1 varchar(15))
```

Establish and setup a database connection:
```
import pyodbc
conn = pyodbc.connect('DSN=CaboodleDatabase')
cursor = conn.cursor()
cursor.fast_executemany = True
```

Then set up and execute the query. Assume `df` is the dataframe, and the datatypes are compatible with the columns of the temptable. In this example, the dataframe contains a single column with strings:
```
sql = "CREATE TABLE ##temptable (col1 VARCHAR(20));"
cursor.execute(sql)
cursor.commit()
sql = "INSERT INTO ##temptable (col1) VALUES (?)"
cursor.executemany(sql, list(df.itertuples(index=False, name=None)))
cursor.commit()
```

Close the database connection. Note that the temptable is dropped when the connection is closed.
```
conn.close()
```