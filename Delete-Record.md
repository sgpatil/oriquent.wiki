To delete a record
```php
$user = User::find(1);
$user->delete();
```
OR

```php
User::destroy(1);
```
Note : The value passed in destroy method should be primary key of table.