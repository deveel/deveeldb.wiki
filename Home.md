**DeveelDB** is an _open-source_ and _free software_ library for creating and managing relational databases, which respect the SQL:99 model. It is originally intended as an embedded database system, that can be used to manage data from within a .NET or Mono compatible application, by simply referencing the library.

It provides **ACID transaction** (_serializable_) features, ensuring a stable data management within complex operations contexts.

_At the present moment_ is under development a server (daemon) application to dispatch **DeveelDB** within a network, making it not just an embedded database system.
Anyway, since its primary nature as embedded system, the application model of **DeveelDB** makes it _not requiring any socket connection, named pipe or other  network connection_ to issue commands to the database: this results in _almost zero latency_, _faster performances_, _more stability of data_ and _less security issues_.

***

In this wiki you will find useful, but sparse, information about the features of **DeveelDB**. For any issue not answered within these pages, please refer to us at db@deveel.com.