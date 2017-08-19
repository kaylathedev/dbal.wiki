For those using a MySQL server, you may use `MySQLDatabase`

The database class expects the login information to be in a URL.

Example:

````php
$db = new MySQLDatabase('username:password@hostname:port/database');
````
or
````php
$db = new MySQLDatabase('admin:SecretPA$$w0rd@mysql.example.com/example-db');
````

Even this is acceptable!
````php
$db = new MySQLDatabase('15636772:ab2+kR9Ar=bLg},K~Qy@abc.my.website.example.com:3399/testdb7-alpha1');
````

## Alternate Method

If you would like to use the alternate method, then call each setter method as shown below

````php
$db = new MySQLDatabase();

$db->setHost('mysql.example.com');
$db->setUsername('admin');
$db->setPassword('secretPA$$w0rd');
$db->setDatabaseName('example-db');
````