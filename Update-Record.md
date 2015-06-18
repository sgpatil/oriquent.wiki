To update a record
```php
$user = User::find(1);
$user->name = "New Name";
$user->save();
```

you can also update a record by performing query against any condition.
```php
    $user = User::where('email', "some@example.com")
            ->update(['name' => "SomeName"]);
```
The update method expects an array of column and value pairs representing the columns that should be updated.
