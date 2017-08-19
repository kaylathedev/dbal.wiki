The `Condition` class is used for being specific with your databases.

The database class provides methods to find, update, and delete data. But, to avoid finding/updating/deleting everything, you can create a new `Condition`.

Refer to this block of code. Assume that the `$db` (database) is already setup.

````php
use DBAL\Database\MySQLDatabase;
use DBAL\Condition;

$db = new MySQLDatabase();

$user = $db->find('users', Condition::equals('username', 'hitchhiker42'));
````

This code will find only one user IF their username is equal to hitchhiker42. If there's more than one, it ignores them. It runs the same query as the SQL statement below.

````sql
SELECT *
FROM users
WHERE username = "hitchhiker42"
LIMIT 1
````

*Note: The MySQLDatabase uses parameterized queries, in which the `hitchhiker42` will actually be a `?`. But that's not important here.*

# Simple Operators
There are many types of conditions like `and`, `lessThan`, and `equals`.

### `==` Equals
Returns data, if a field is equal to something.

````php
Condition::equals('title', 'Company goes out of business!'); // Only matches that specific title
````

### `!=` Not Equals
Returns data, if a field is NOT equal to something.

````php
Condition::notEquals('email', ''); // Only matches when the email is not empty.
````

### `<` Less Than
Returns data, if a field is less than something.

````php
Condition::lessThan('id', 6); // Only matches when the id is less than six.
````

### `>` Greater Than
Returns data, if a field is more than something.

````php
Condition::greaterThan('id', 6); // Only matches when the id is greater than six.
````

### `<=` Less Than or Equal
Returns data, if a field is less than or equal to something.

````php
Condition::lessThanOrEquals('birth_year', 2000); // Only matches when the birth year is less than OR equal to 2000.
````

### `>=`  Greater Than or Equal
Returns data, if a field is more than or equal to something.

````php
Condition::greaterThanOrEquals('copyright_date', 1976; // Only matches when the copyright date is greater than OR equal to 1976.
````

# Complicated Operators

### `or` Disjunction
Returns data, if at least one condition is true.

````php
$hasGoodIncome = Condition::greaterThan('yearly_income', 40000); // if income is more than 40 thousand
$hasSupportiveFamily = Condition::equals('family_support', true); // if there is family support

$willSurvive = Condition::combineOr($hasGoodIncome, $hasSupportiveFamily); // this will match people who will survive financially
````

The above code is similar to writing, `(yearly_income > 40000) OR (family_support == true)`

### `and` Conjunction
Returns data, only if BOTH conditions are true

````php
$hasInsurance = Condition::notEquals('insurance_company', ''); // if the insurance field contains something
$isOfLegalAge = Condition::greaterThanOrEqualTo('age', 16); // if the person is 16 or older

$mayDrive = Condition::combineAnd($hasInsurance, $isOfLegalAge); // this will match people who can drive
````
The above code is similar to writing, `(insurance_company != '') and (age >= 16)`

### RegEx
Returns data, only if the data matches the regular expression

````php
Condition::regex('comment', '(?!(000|666|9))\d{3}-(?!00)\d{2}-(?!0000)\d{4}');
````

### Multiple Conditions
You can combine multiple conditions by using the combineMany methods.

To combine many `AND` conditions, use `combineManyAnd`

````php
$conditions = [];
$conditions[] = Condition::notEquals('insurance_company', ''); // if the person has insurance
$conditions[] = Condition::greaterThanOrEqualTo('age', 16); // if the person is 16 or older
$conditions[] = Condition::equalTo('blood_alcohol_level', 0); // if the person is sober

$mayDrive = Condition::combineManyAnd($conditions); // this will match people who can drive
````
The above code is similar to writing, `(insurance_company != '') and (age >= 16) and (blood_alcohol_level == 0)`

To combine many `OR` conditions, you may use `combineManyOr`
