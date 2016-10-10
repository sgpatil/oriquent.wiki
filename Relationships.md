**One To One relationship**    

Suppose, we want User model to be associated with one Phone. To define this relationship, we place a phone method on the User model. The phone method should return the results of the hasOne method on the base Eloquent model class.    

Step 1 : Migration
    php artisan orient:make create_users_table --create=users
    php artisan orient:make create_phones_table --create=phones

Step 2 : Open migration file

20XX_XX_XX_XXXXXX_create_users_table.php

`<?php`

`use Illuminate\Support\Facades\Schema;`
`use Sgpatil\Orientdb\Schema\Blueprint;`
`use Sgpatil\Orientdb\Migrations\Migration;`

`class CreateUsersTable extends Migration`
`{`
    `/**`
     `* Run the migrations.`
     `*`
     `* @return void`
     `*/`
    `public function up()`
    `{`
        `Schema::create('users', function (Blueprint $table) {`
            `$table->increments('id');`
            `$table->string('name');`
            `$table->string('email');`
            `$table->string('password');`
        `});`
    `}`

    `/**`
     `* Reverse the migrations.`
     `*`
     `* @return void`
     `*/`
    `public function down()`
    `{`
        `Schema::drop('users');`
    `}`
`}`
User.php    
    
    <?php
    namespace App;
    class User extends \Orientdb
    {
        protected $fillable = ['name', 'email'];
        
        public function has_phone()
        {
            return $this->hasOne('App\Phone', 'Has');
        }
    }
    ?>
    
Phone.php
    
    <?php
    namespace App;
    
    class Phone extends \Orientdb
    {
        protected $fillable = ['code', 'number'];
        
    }
    ?>

Creating relationship
        
    $user =   User::create(['name'=>"Sumit", 'email' => "demo@email.com"]); // Create User node
    $phone = new Phone(['code' => 963, 'number' => '98555533']); // Create Phone node
    $relation = $user->has_phone()->save($phone); // Creating relationship
    
