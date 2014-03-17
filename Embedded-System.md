Using DeveelDB as an embedded SQL-99 database management system is a simple task and can be achieved by following the following steps.

## Obtain The Kernel Library

The DeveelDB kernel library is a standalone .NET module distributed under the Apache Pulic License (APL) 2.0, which makes it basically usable within commercial and non-commercial contexts. For further information about the limitations of the license, please refer to the [[Apache Official Website|http://www.apache.org/licenses/LICENSE-2.0.html]]

### Packaged Downloads

The compiled library can be obtained by downloading one of the packages freely distributed on [[GitHub Download Page|https://github.com/deveel/deveeldb/dowloads]].

### NuGet

It is also possible to dynamically reference the kernel library by using [[NuGet|http://nuget.org]] system.

Once selected your project, in the Package Management (PM) console type the following:

`PM> install-package deveeldb`

If you're using Visual Studio, right click on your project, select _Manage NuGet Packages_, then search for _deveeldb_ in the _Online_ feed channel. Click on _Install_.

### Sources

Alternatively to the previous approaches, it is also possible to download the sources of the project (hosted on GitHub) and compile them yourself.

To compile the project it is requested a version of **Visual Studio 10** (or higher), **MonoDevelop 2.6** (or higer).

**Note:** this approach is not recommended, while is strongly suggested to use one of the other options for obtaining the binary distributions of the library.

## Configure The System

Before you can use an embedded database, you must first create an instance of the database controller, which is a coordinator between the various instances of the databases in your application.

``` CSharp
var config = new DbConfig();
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

*NOTE:* Pay attention calling this method: if a database with the same name already exists in the system, an exception will be thrown. Use the method `DatabaseExists(String)` provided by `DbController` if not sure.
 
## Open A Database

## Query A Database