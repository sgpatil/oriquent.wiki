**One To One relationship**    

Suppose, we want User model to be associated with one Phone. To define this relationship, we place a phone method on the User model. The phone method should return the results of the hasOne method on the base Eloquent model class.    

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
    
Phone.php
    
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
    
