## The System Context

Before being able to interact with a new or existing **DeveelDB** system, a user must first create a context that has a knowledge of configurations, component: this will hold the state of the databases and system tables that will be used to form the relational model.

This context is a _container_ for databases, and shares with the database contexts the root configurations and the components (eg. _SQL Parser_, _Event Loggers_, _Spatial System_, etc.) defined.

### Creating a System Context

The construction of a `SystemContext` instance is a very simple call:

```cs
/// This constructor creates and instance of the class using the default configurations for the system
var systemContext = new SystemContext();

/// This overload of the constructor let to specify the custom configurations for the system
var config = new DbConfig();
...
var systemContext = new SystemContext(config);
```

When specifying a custom configuration, the system will use the predefined configuration key/value sets (see [[Configuration]] for reference)