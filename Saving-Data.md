*This tutorial assumes that you have a database instance. In this tutorial, we'll call it `$db`.*

Your database instance `$db` implements these methods that can write to the database.

- `create`
- `update`
- `delete`

Just like with the methods from [the retrieving data tutorial](https://github.com/kaylathedev/dbal/wiki/Retrieving-Data), both the `update` and `delete` methods use the `DBAL\Condition` class. The condition tells the database what the developer is looking for.

## Create
"Attempts to insert one record into the database."

The `create` method accepts 2 parameters. The first parameter is the table name. The second parameter is the record you want to create.

### Example

    /* This is the record that we want to create. */
    $data = [
        'first_name' => 'Barack',
        'last_name' => 'Obama',
        'president_number' => 44
        'birth_place' => 'Kenya'
    ]
    /* We are inserting $data into the table that is named "presidents". */
    $db->create('presidents', $data);

In this example, the record is an array of fields and its values. It then inserts a new record into your database.
The record has a `first_name` that is "Barack", and a `last_name` that is "Obama".

## Update
"Updates every row that matches the given condition."

The `update` method also accepts 3 parameters. The first parameter is the table name. The second parameter is the new data. The third parameter is a condition.

**NOTE:** *If you don't know how to use conditions, read the "[retrieving data tutorial](https://github.com/kaylathedev/dbal/wiki/Retrieving-Data)".*

### Example

    /* OH NOES! We messed up! We need to update the database to reflect Obama's real birthplace. */
    $data = [
        'birth_place' => 'Hawaii, USA'
    ];
    $condition = Condition::equals('president_number', 44);
    $db->update('presidents', $data, $condition);

It looks in the presidents table. Then it will find every row that matches `$condition`. Lastly, it will update every row to have the same values as `$data`.

## Delete
"Deletes every row that matches the given condition."

The `delete` method accepts 2 parameters. The first parameter is (of course) the table name. The second parameter is the condition.

### Example

    /* We don't want Obama or anyone with the last name of Obama. So let's remove them from our database. */
    $condition = Condition::equals('last_name', 'Obama');
    $db->delete('presidents', $condition);

This will delete every record that has a last_name of "Obama". In this case, it will remove Barack Obama's record.

---

## Epilogue

If you want to find/update/delete everything, then don't provide a condition.
Instead of writing...

    $db->delete('table_name', $condition);

just write...

    $db->delete('table_name'); /* Keep in mind, this line of code will DELETE EVERYTHING! */
