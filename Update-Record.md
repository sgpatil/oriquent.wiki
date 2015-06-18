To update a record
```php
$user = User::find(1);
$user->name = "New Name";
$user->save();
```