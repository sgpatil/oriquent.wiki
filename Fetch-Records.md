To fetch all records
```php
$users = User::all();
foreach($users as $user){
        echo $user->id;
        echo $user->name;
        echo $user->email;
    }
```
To fetch a single record
```php
$user = User::find(1);
```