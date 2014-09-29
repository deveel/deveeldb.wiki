Using DeveelDB as an embedded SQL-99 database management system is a simple task and can be achieved by following the following steps.

## Obtain The Kernel Library

The DeveelDB kernel library is a standalone .NET module distributed under the Apache Pulic License (APL) 2.0, which makes it basically usable within commercial and non-commercial contexts. For further information about the limitations of the license, please refer to the [[Apache Official Website|http://www.apache.org/licenses/LICENSE-2.0.html]]

### NuGet

It is possible to dynamically reference the kernel library by using [NuGet](http://nuget.org) system.

Once selected your project, in the Package Management (PM) console type the following:

```PM> install-package deveeldb```

If you're using Visual Studio, right click on your project, select _Manage NuGet Packages_, then search for _deveeldb_ in the _Online_ feed channel. Click on _Install_.

### Sources

Alternatively to the previous approaches, it is also possible to download the sources of the project (hosted on GitHub) and compile them yourself.

To compile the project it is requested a version of **Visual Studio 10** (or higher), **MonoDevelop 2.6** (or higer).

**Note:** this approach is not recommended, while is strongly suggested to use one of the other options for obtaining the binary distributions of the library.

## Configure The System

Before you can use an embedded database, you must first create an instance of the database controller, which is a coordinator between the various instances of the databases in your application.

``` CSharp
var config = DbConfig.Default;
var controller = DbController.Create(config);
```

When creating a controller, it is necessary to pass the global configuration for the system: this will act as the fundamental configuration for all the instances of the databases opened or created with the controller.
When explicitly specified, a database can be created or opened with a different configuration, that will be merged with the parent one.

If no configuration is passed to the initialization, the default configuration will be applied.

## Create A Database

One the application has created or obtained an instance of `DbController`, it will be possible to use this to create a new database and starting operating with it.

``` CSharp
var dbSystem = controller.CreateDatabase("TestDb", "SA", "123456");
```

**NOTE:** Pay attention calling this method: if a database with the same name already exists in the system, an exception will be thrown. Use the method `DatabaseExists(String)` provided by `DbController` if not sure.
 
## Open A Database

If a database was already created withing the context of the application, it is possible to invoke the methods `StartDatabase` *or* `ConnectToDatabase` to access it.

### Starting A Database

The code show below explains how to start a new instance of a database *TestDb*, that was not already started within the current execution context (`DbController`).

``` CSharp
var dbSystem = controller.StartDatabase("TestDb");
```

Once this method is called, a reference to the database is hold by the context and a subsequent call to it will provoke an exception.

### Connecting To A Database

If an existing database was already started within the context of the application, it will be accessible using the method `ConnectToDatabase(String)' on the controller.

``` CSharp
var dbSystem = controller.ConnectToDatabase("TestDb");
```

## Querying A Database

Either creating, starting or connecting to a database will return an object of type `DbSystem`: this interface can be used to safely obtain instances of ADO.NET `IDbConnection` that can be used to interact with the underlying database.

``` CSharp
var dbConfig = new DbConfig();
var controller = DbController.Create(config);
var dbSystem = controller.StartDatabase("TestDb");

// To obtain a connection it is needed to provide authentication credentials
var connection = dbSystem.GetConnection("SA", "123456");
```

An overloaded method of `GetConnection` allows the specification of the schema to land the connection: if no schema is specified, the default schema set in the configuration tree will be used.

### Authenticated Connections

To be able to obtain an instance of `IDbConnection` it will be required to make an authentication towards the users registered within the database.
The first user registered is the creator of the database, which is assigned with the @SYSTEM role and has access to any statement. **Handle with care!**
Other users can be created with the `CREATE USER` statement and will have access to the database limited to their roles and grants.

### Full Usage Example

Summing up all together, this that follows is a working example on how to interact with the embedded system.

``` csharp
// Create a configuration for the controller (for the default values, refer to the specific guide)
var sysConfig = DbConfig.Default;
// Sets the base path of the system to 'C:\data\': all the databases will be placed under
// this path
sysConfig.BasePath("C:\data");
// set the system to use file-based storage
sysConfig.StorageSystem("file");
// Set a logger for events happening in the system (note: 'ConsoleLogger' is not
// provided by the kernel library)
sysConfig.LoggerType(typeof(ConsoleLogger));

// Creates the
var dbController = DbController.Create(dbConfig);

// now create a configuration specific for the database
var dbConfig = new DbConfig(sysConfig);
dbConfig.DatabasePath(".\test");

DbSystem dbSystem;
if (dbController.DatabaseExists(dbConfig, "testdb")) {
    dbSystem = dbController.StartDatabase(dbConfig,"testdb");
} else {
    dbSystem = dbController.CreateDatabase(dbConfig, "testdb", "SA", "abc1234"); 
}

using(var connection = dbSystem.GetConnection("SA", "abc1234")) {
    var command = connection.CreateCommand();
    command.CommandText = "CREATE USER 'antonello' SET PASSWORD '1234abc'";
    command.ExecuteNonQuery();

    command = connection.CreateCommand();
    command.CommandTest = "GRANT ALL ON SCHEMA 'APP' TO 'antonello'";
    command.ExecuteNonQuery();
}

using(var connection = dbSystem.GetConnection("antonello", "1234abc")) {
    var command = connection.CreateCommand();
    command.CommandText = "CREATE TABLE people (first_name VARCHAR(50), last_name VARCHAR, birth_date DATE)";
    command.ExecuteNonQuery();

    command = connection.CreateCommand();
    command.CommandText = "INSERT INTO people SET first_name = :first_name, last_name = last_name, birth_date = :birth_date";
    command.Parameters.Add(":first_name", "Antonello");
    command.Parameters.Add("last_name", "Provenzano");
    command.Parameters.Add(":birth_date", new DateTime(1980, 6, 4));
    command.ExecuteNonQuery();
}

dbSystem.Dispose();

```