I am assuming that you have access to a MySQL server.

Import the `MySQLDatabase` class. Construct the class.
```php
use DBAL\Database\MySQLDatabase;

$db = new MySQLDatabase();
```

Set the username, password, and database name to the constructor. 
```php
$db->setHost('localhost');
$db->setUsername('admin');
$db->setPassword('secretPA$$w0rd');
$db->setDatabaseName('my_project')
```

We're going to populate some data into your database. Create a table for notes with the columns: id, created, color, and contents.

```sql
CREATE TABLE notes (
id int(11) NOT NULL auto_increment,
created INT(32),
color VARCHAR(16),
contents TEXT,
primary KEY (id));

INSERT INTO notes (created, color, contents)
VALUES
(67832, "blue", "Take out dogs"),
(67836, "red", "Make dinner"),
(67839, "red", "Wash dishes"),
(67862, "yellow", "Read the news");
```

You may start using your database! Go to the next tutorial to figure out how to **retrieve** data from it.

# [Next](Retrieving-Data)
