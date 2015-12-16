there are two namespaces in the kernel library of deveeldb:

- Deveel.Data.Sql.Compile
- Deveel.Data.Sql.Parser

the *.Compile namespace includes a general contract to implement SQL compilers and it's a generic interface,
that is invoked by the system to compile text into SQL Statement
(implementations of IStatement interface in Deveel.Data.Sql.Statements)

instead the Deveel.Data.Sql.Parser is the default implementation of the SQL compiler based on Irony
Irony maps to ISqlNode instances, that are AST nodes
some of these nodes are SqlStatementNode, which are ISqlVisitableNode instances

the StatementBuilder class, that is an instance of ISqlNodeVisitor _visits_ those statement AST nodes to reconstruct and instance of IStatement
the statements are those in Deveel.Data.Sql.Statements namespace, and are the commands to interact with the underlying platforms
the statements are those in Deveel.Data.Sql.Statements namespace, and are the commands to interact with the underlying platform