## Schemata

In DeveelDB a database defines one or more schema, that is a container for other database objects. The main purpose of a schema is to define a unique namespace for contained objects, and to transmit common configurations to the objects that it contains.

Anyway, not all the objects can be defined at schema-level: these kind of objects can be defined inside a schema:
* Tables
* Views
* Sequences
* Stored Triggers 
* Routines
* User-Defined Types

## Sequences

Sequences are progression of numbers that follow a defined configuration to generate the next element of the sequence. 

### Native Sequences

**DeveelDB** generates a sequence for each table that is created in the system: this kind of sequence cannot be modified externally, but it is possible to obtain its value, using the same statements and functions to obtain the values of any other sequence.
Native sequences are used by the system to obtain the latest and unique identifier for a column in a table: this value (the *row number*) is one of the components of the `ROWID` that uniquely identifies a row within a database.
Internally, **DeveelDB** uses a very low-level sequence to assign the unique identifiers of tables (the **table-id**): this is the other component of a `ROWID`. 

### Arbitrary Sequences

The most common type of sequence is the one that a user can create using the `CREATE SEQUENCE` statement. Users can define sequences with arbitrary parameters to control its behavior:
* An initial number of the sequence
* The maximum number reachable by the sequence before stop
* The minimum number of the sequence (in case of recursion)
* Whether or not the sequence must cycle, once reached the maxim number
* Whether or not the sequence should cache the last value

## Tables
### Tables
### Rows
### Columns

## Views

## Routines

### Procedures

### Functions

## Triggers

### Callback Triggers
### Stored Triggers

## Variables

## User-Defined Types