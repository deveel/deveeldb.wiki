## Creating a New Database

### Using the Code

The simplest way to create a database is by calling the `Database.New()` static method: this is intended to be used in a context of a single database.

In its easiest form, the method requires only the name of the database, the administrator name and password: at the end of the call you will have an object that represents the database.

``` csharp
var db = Database.New("testdb", "SA", "abc12345");
```

A more advanced version of this method requires a `IConfiguration` object instance, that contains the configurations needed by the database: when not passed, or if `null`, the database will use the default configurations.

``` csharp
var config = new Configuration();
config.SetValue("database.storageType", "jounaled");

var db = Database.New(config, "testdb", "SA", "abc12345");
```

A list of the built-in configuration keys is available at [[this link|Database Configuration]].

### Using ADO.NET

It is also possible to create a database specifying the option `BootOrCreate` in the connection string of the ADO.NET connection client provided into the library.

``` csharp
var connectionString = "Data Source=./testdb.db;User ID=SA;Password=abc12345;BootOrCreate=true";
var connection = new DeveelDbConnection(connectionString);

// at this point, the embedded connector will open or create the
// database at './testdb.db' file, using the 'single-file' storage
connection.Open();
```

## Opening an Existing Database

## Authenticating

Before any operation can be executed, the user must be authenticated: creating or opening a database is not enough for interacting with it. In fact, any operation is executed in an isolated context (transaction) that is wrapped into an authenticated session, that checks user rights (eg. *select from a certain table*, *delete data from a certain table*, *create objects into a given schema*, etc.).

### Using the Code

After opening or creating the database, the user must call the `CreateUserSession` method to obtain an authenticated session

``` csharp
var session = db.CreateUserSession("SA", "abc12345");
```

### Using ADO.NET

## Executing Statements

Once the user obtains an authenticated session it is possible to execute statements to interact with the database, modeling data (Data Modeling Language - DML), defining data (Data Definition Language - DDL), controlling access to data.


### Programmatic Statements

### SQL Compiled Statements

### ADO.NET Client (Not Supported in PCL)