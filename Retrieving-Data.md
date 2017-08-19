*This tutorial assumes that you have a database instance. In this tutorial, we'll call it `$db`.*

Your database instance `$db` implements these methods that can read the database.

- `find`
- `findAll`
- `count`
- `has`

All of these methods use the `DBAL\Condition` class. The condition tells the database what the developer is looking for.

## Find
"Attempts to find one record. If it's found, it returns it. Otherwise, it returns nothing."

The `find` method accepts 2 parameters. The first parameter is the table name. The second parameter is the condition.

...

First, import the condition class.
