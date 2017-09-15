## Max Key Lenth is too Long
```
[Illuminate\Database\QueryException]                                         
  SQLSTATE[42000]: Syntax error or access violation: 1071 Specified key was t  
  oo long; max key length is 767 bytes (SQL: alter table `users` add unique `  
  users_email_unique`(`email`))                                                
                                                                               

                                                                               
  [PDOException]                                                               
  SQLSTATE[42000]: Syntax error or access violation: 1071 Specified key was t  
  oo long; max key length is 767 bytes
```
This has to do with the character set that is being used. Keys can only be a certain length in bytes, 767 in this case. Different character sets use have different storage requirements. ASCII uses 1 byte for each character, UTF8 uses 3 bytes, and UTF8mb4 uses 4 bytes. Additionally, more bytes are required to know how much storage is needed.
This error is common when using UTF8mb4 due to the resource requirements.

### Solution
There is more than one way to dealing with this error. You can change Laravel's character set from UTF8mb4 to UTF8 in the `config/database.php` file. The below is an example of changing MariaDB/MySQL:
```php
        'mysql' => [
            'driver' => 'mysql',
            'host' => env('DB_HOST', '127.0.0.1'),
            'port' => env('DB_PORT', '3306'),
            'database' => env('DB_DATABASE', 'forge'),
            'username' => env('DB_USERNAME', 'forge'),
            'password' => env('DB_PASSWORD', ''),
            'unix_socket' => env('DB_SOCKET', ''),
            'charset' => 'utf8',
            'collation' => 'utf8_general_ci',
            'prefix' => '',
            'strict' => true,
            'engine' => null,
        ],
```
Another way is tell Laravel what the max key length is edit the `app/Providers/AppServiceProvider.php` by adding the following line to the `boot()` method:
```php
Schema::defaultStringLength(191);
```
If starting a new application, the file will look like this:
```php
<?php

namespace App\Providers;

use Illuminate\Support\ServiceProvider;

class AppServiceProvider extends ServiceProvider
{
    /**
     * Bootstrap any application services.
     *
     * @return void
     */
    public function boot()
    {
        //
    }

    /**
     * Register any application services.
     *
     * @return void
     */
    public function register()
    {
        //
    }
}
```
The last method is to make changes to the MariaDB/MySQL. This method only works with MariaDB 10.0+ and InnoDB 5.6+.
```
innodb_large_prefix=on
innodb_file_format=on
innodb_large_prefix=on
innodb_file_format=Barracuda
```