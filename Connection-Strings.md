When using **DeveelDB** from the ADO.NET client, it is required to specify a string (compliant to the standard format), that specifies the basic configurations for the connection context.

Here below a list of the keys allowed in the connection string and their function.

### Mandatory Keys

* _Data Source_ - This is the location where it'possible to find the database system; in case of an in-memory database, this must be set to `Memory`; for file-based databases, this can be set as `local` (requires the `Path` key to be provided) or the path where the system root is located (eg. `.\databases`, `\var\databases`, `C:\databases`)
* _User Name_ - The name of the user to authenticate. In case the database is going to be created, this will be used as the name of the administrator of the database.
* _Password_ - The password (in clear-text) used to identify the user. In case the database is going to be created, this will be used as the password of the administrator of the database.

### Additional Keys

* _Host_
* _Port_
* _Database_
* _Schema_
* _Path_
* _Create_
* _Boot Or Create_
* _Parameter Style_
* _Verbose Column Names_
* _Row Cache Size_
* _Query Timeout_
* _Ignore Identifiers Case_
* _Strict Get Value_
