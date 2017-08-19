A memory database will store all of its data in variables. There are no strict data types, and work similar to PHP's associative arrays. It also has the advantages of being saved as a JSON file or sent over the network.

To start, import `DBAL\Database\MemoryDatabase`, and construct it. Pass the name of the primary key to the constructor.

The primary key is the field that is always unique. Examples are `id`, `customer_id`, and `student_id`.

```php
use DBAL\Database\MemoryDatabase;

$db = new MemoryDatabase('id');
```

In this tutorial, we will be using `id` as the primary key.

The database has a very specific structure; similar to MySQL. There are tables. In the tables, you have records. The records contain the data you want. Each record has multiple fields and value. Refer to [this guide](Database Structure) for pictures and a better explanation.
