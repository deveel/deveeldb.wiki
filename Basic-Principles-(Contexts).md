A **DeveelDB** database system is organized in several operative contexts that are important to define the scope of the operations, the lifetime of services and variables, the rights and access to resources.

These contexts have a definite hierarchy, according to the access level in a given operation.

1. [System Context](#the-system-context)
2. [Database Context](#the-database-context)
3. [Session/Transaction Context](#the-session-context)
4. [Query Context](#the-query-context)
5. [Code Block Context](#the-block-context)

The services and variables provided by a given context are inherited by the child contexts, which fallback to the parents when unable to resolve within their own scope.

For example, the definition of a certain *service* (eg. *the SQL Parser*) at the *System* level will be inherited by all the *Database* levels. 

A request for a *service* made by a context, will instantiate the service in the context's scope, and will dispose this instance when the scope is disposed. 
This means, for example, that a *database-specific* service (eg. *the storage system of the database*) can be registered at *system* level, but when the single database requests it, an instance of the storage system, specifically configured for the database, is instantiated in the database scope, and disposed when the database is closed (or deleted).

**NOTE**: when a parent context defines a service statically, by registering an instance of the service (eg. *the system functions provider*), the call from a child context (eg. the context of a query requesting a single system function) will not dispose the service at the disposal of the context (eg. at the execution of the query, the instance of the system functions provider is not disposed).

## The System Context

Before being able to interact with a new or existing **DeveelDB** system, a user must first create a context that has a knowledge of configurations, component: this will hold the state of the databases and system tables that will be used to form the relational model.

This context is a _container_ for databases, and shares with the database contexts the root configurations and the components (eg. _SQL Parser_, _Event Loggers_, _Spatial System_, etc.) defined.
