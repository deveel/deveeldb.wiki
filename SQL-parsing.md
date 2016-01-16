## SQL Compilation

Like most of the components of DeveelDB, also the SQL compilation is a modular service, that can be replaced at system building. Tha aim of the compiler is to transform text input in the SQL form into objects (SQL Statements or PL/SQL blocks) that can be executed against the system, to define or alter data and extract.

By default, the library provides a default compiler that is based on the [Irony](https://github.com/Alxandr/Irony), located under the Deveel.Data.Sql.Parser namespace (commonly not public).

### Compilation Results

One and the most common result of SQL text compilation is an object of type `Deveel.Data.Sql.Statements.IStatement`, that is a single command to the system (eg. `CREATE TABLE ...` statement compiles into `CreateTableStatement` objetc).

Statements can also be part of a containment block (e.g a PL/SQL block, the body of function, the body of a trigger, etc.): each block creates an isolated state against which the single statement is executed.

### The Intermediate State of Parsing

As said, the default implementation of the SQL Compiler in DeveelDB is based on Irony: to achieve the result, the tool uses an AST approach to parsing, instantiating node objects (derived by `Deveel.Data.Sql.Parser.ISqlNode`), defining the atomic language elements that can be used by the compiler to construct statements in a later stage.

Statement nodes implement the `ISqlVisitableNode` contract, that is intended to delegate the construction of the final statement object to the node.