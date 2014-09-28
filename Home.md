**DeveelDB** is an _open-source_ and _free software_ library for creating and managing relational databases, which respect the SQL:99 model. It is originally intended as an embedded database system, that can be used to manage data from within a .NET or Mono compatible application, by simply referencing the library.

It provides **ACID transaction** (_serializable_) features, ensuring a stable data management within complex operations contexts.

_At the present moment_ is under development a server (daemon) application to dispatch **DeveelDB** within a network, making it not just an embedded database system.
Anyway, since its primary nature as embedded system, the application model of **DeveelDB** makes it _not requiring any socket connection, named pipe or other  network connection_ to issue commands to the database: this results in _almost zero latency_, _faster performances_, _more stability of data_ and _less security issues_.

In this wiki you will find useful, but sparse, information about the features of **DeveelDB**. For any issue not answered within these pages, please refer to us at db@deveel.com.

***

### A Practical Example

Let's have a quick look on how to use fast DeveelDB within your application, using ADO.NET Native client (provided in the kernel library _deveeldb.dll_, under the namespace _Deveel.Data.Client_)

``` c#

// Setting the 'Data Source' key to 'Memory' creates an in-memory
// database when the connection is opened. In this case we open a database named
// 'testdb', but if this is not specified an error will be thrown when opening the
// connection
var connectionString = "Data Source=Memory;User Name=SA;Password=abc1234;Database=testdb"
var connection = new DeveelDbConnection(connectionString);

// now we open the connection: since it's backend by the heap of the machine, the
// whole database system will be generated immediately.
connection.Open();

// Now we can alter the structure of the database, creating a table.
// NOTE: since no 'Schema' was specified in the connection string, the user is set to the
// 'APP' Schema, which is the default schema for the database (the table will be APP.test)
var command = connection.CreateCommand();
command.CommandText = "CREATE TABLE people (first_name VARCHAR, last_name VARCHAR, birth_date DATE, active BOOLEAN");
command.ExecuteNonQuery();

// Insert some data into the table using the 'named' parameter style
command = new DeveelDbCommand(connection);
command.CommandText = "INSERT INTO people SET first_name = :first_name, last_name = :last_name, birth_date = :date");
command.Parameters.Add(":first_name", "Antonello");
command.Parameters.Add(":last_name", "Provenzano");
command.Parameters.Add(":birth_date", new DateTime(1980, 06,04));
command.ExecuteNonQuery();

// Closes the connection, but doesn't dispose the memory block where the database is stored:  it is
// possible to re-open it in a later moment
connection.Close();

// Disposing the connection will delete the database from the memory
connection.Dispose();
```

In the previous example code we were working with in-memory databases, which are persisted in memory until the disposal of the connection. In fact, the connection creates and disposed the handler for the database.

To deal with file-based databases, the only thing you have to do is to change one parameter in the connection string: in fact, it is necessary to specify a folder path into the _Data Source_ to make the connection to handle a file-based system.

``` csharp
// The connection string tells the system to locate the base path at '.\databases'. Since no 'Path'
// key was specified (that is intended as the database path), the database 'testdb' will be saved in
// '.\databases\testdb', considering the name of the database as the name of the child folder to
// create/open
var connectionString = "Data Source=.\databases;User Name=SA;Password=abc1234;Database=testdb";
var connection = new DeveelDbConnection(connectionString);

// At this point, if the database 'testdb' was found at the path given, the connection
// will open a channel to the database in the file-system (loading existing data, persisting
// saved commits, etc), after authenticating against the saved user.
connection.Open();
...

// Disposing the connection this time will only dispose the database handle beneath
// but will persist the data into the file-system
connection.Dispose();
```
As you can see, the whole set of commands haven't changed, but the behavior of the connection is totally different. In fact, if the database doesn't physically exist in the local file-system at the location given, and the key _BootOrCreate_ is not specified (or set to `false`), an exception will be thrown.