**DeveelDB** is an _open-source_ and _free software_ library for creating and managing relational databases, which respect the SQL:99 model. It is originally intended as an embedded database system, that can be used to manage data from within a .NET or Mono compatible application, by simply referencing the library.

It provides **ACID transaction** (_serializable_) features, ensuring a stable data management within complex operations contexts.

_At the present moment_ is under development a server (daemon) application to dispatch **DeveelDB** within a network, making it not just an embedded database system.
Anyway, since its primary nature as embedded system, the application model of **DeveelDB** makes it _not requiring any socket connection, named pipe or other  network connection_ to issue commands to the database: this results in _almost zero latency_, _faster performances_, _more stability of data_ and _less security issues_.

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

```

In this wiki you will find useful, but sparse, information about the features of **DeveelDB**. For any issue not answered within these pages, please refer to us at db@deveel.com.