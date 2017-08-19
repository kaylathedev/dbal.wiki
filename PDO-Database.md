For those who would like to use the PDO library, you may use the `PDODatabase` class.

To start, initialize the class, and pass in the connection string. You may also pass in the username, password, and an array of options.

````php
$connectionString = 'mysql:host=mysql.example.com;dbname=testdb';
$username = 'admin';
$password = 'My$ecretPa$$W0rd';

$db = new PDODatabase($connectionString, $username, $password);
````

That is similar to typing
````php
$connectionString = 'mysql:host=mysql.example.com;dbname=testdb';
$username = 'admin';
$password = 'My$ecretPa$$W0rd';

$pdo = new PDO($connectionString, $username, $password);
````

Refer to the [PDO documentation](http://php.net/manual/en/pdo.construct.php) for more information.