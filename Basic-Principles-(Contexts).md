## Basic Principles: Operative Contexts

A **DeveelDB** database system is organized in several operative contexts that are important to define the scope of the operations, the lifetime of services and variables, the rights and access to resources.

These contexts have a definite hierarchy, according to the access level in a given operation.

1. [System Context](#the-system-context)
2. [Database Context](#the-database-context)
3. [Session/Transaction Context](#the-session-context)
4. [Query Context](#the-query-context)
5. [Code Block Context](#the-block-context)

### The System Context

Before being able to interact with a new or existing **DeveelDB** system, a user must first create a context that has a knowledge of configurations, component: this will hold the state of the databases and system tables that will be used to form the relational model.

This context is a _container_ for databases, and shares with the database contexts the root configurations and the components (eg. _SQL Parser_, _Event Loggers_, _Spatial System_, etc.) defined.
