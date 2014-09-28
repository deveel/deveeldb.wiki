When using **DeveelDB** from the ADO.NET client, it is required to specify a string (compliant to the standard format), that specifies the basic configurations for the connection context.

Some examples:

```
Data Source=Memory;User=SA;Password=abc124;Max Cache=54098;Database=testdb;
```
```
Data Source=.\data;User=SA;Password=&abc124;Database Name=test;
```
```
Data Source=local;Path=.\data;User=SA;Password=abc124;Database=test;BootOrCreate=true;
```

Here below a list of the keys allowed in the connection string and their function.

### Mandatory Keys

* **_Data Source_** - This is the location where it'possible to find the database system; in case of an in-memory database, this must be set to `Memory`; for file-based databases, this can be set as `local` (requires the _Path_ key to be provided) or the path where the system root is located (eg. `.\databases`, `\var\databases`, `C:\databases`); for network shared databases, this can be set as `remote` (requires the _Host_ key to be specified) or the address of the machine where the database server is listening (eg. `127.0.0.1`, `deveeldb.myhost.com`, `145.90.10.23:7689`).
* **_User Name_** - The name of the user to authenticate. In case the database is going to be created, this will be used as the name of the administrator of the database.
* **_Password_** - The password (in clear-text) used to identify the user. In case the database is going to be created, this will be used as the password of the administrator of the database.

### Additional Keys

* **_Host_** - The value of this key must be set if value of _Data Source_ is `remote`, and it is the address where the network database system is listening for connections. 
* **_Port_** - This is optional in all cases. Specifies the number of the port on which the database server is listening (default is 6669).
* **_Database_** - Specified the name of the database to connect to and it's optional only in an network connection. For `Memory` and `Local` connections this will be required.
* **_Schema_** - The default schema against which all queries from the user will be resolved against. For example, if set to 'my_schema', a query like `SELECT * FROM people` will resolve the table _people_ as _my_schema.people_ (default is _APP_)
* _Path_
* _Create_
* _Boot Or Create_
* _Parameter Style_
* _Verbose Column Names_
* _Row Cache Size_
* _Query Timeout_
* _Ignore Identifiers Case_
* _Row Cache Size_
* _Max Cache Size_