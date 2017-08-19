Welcome to the DBAL wiki!

# Usage
Use the `kaylathedev/dbal` package from composer. Look at the [versions](https://www.example.com/) page for a list of all stable and development versions.

Every class is in the `DBAL` namespace.

# Databases
A database is represented by a new instance of an AbstractDatabase.
Every database class extends `DBAL\Database\AbstractDatabase`. This allows the developer to use commonly used methods. The library can also use the implemented methods of the class such as `findAll` or `delete`.

If you use any of the [supported vendors](https://www.example.com/), you can use an existing class. If not, read this [page] to learn how to design a new database class.

# What now?
Look at the tutorials on the right for help on retrieving data, writing data to the database, and other stuff.
