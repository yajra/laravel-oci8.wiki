###Installation

Open your terminal / command prompt:
- change directory to your project `cd /path/to/laravel`
- execute `composer require yajra/laravel-oci8:~4.0`

Once Composer has installed or updated your packages you need to register the service provider. Open up `config/app.php` and find the `providers` key and add:

```php
Yajra\Oci8\Oci8ServiceProvider::class
```

### Configuration (OPTIONAL)

Finally you can optionally publish a configuration file by running the following Artisan command. If config file is not publish, the package will automatically use what is declared on your .env file database configuartion.
```
$ php artisan vendor:publish --tag=oracle
```

> Note: For [Laravel Lumen configuration](http://lumen.laravel.com/docs/configuration#configuration-files), make sure you have a `config/database.php` file on your project and append the configuration below:

```php
'oracle' => array(
    'driver' => 'oracle',
    'host' => 'oracle.host',
    'port' => '1521',
    'database' => 'xe',
    'username' => 'hr',
    'password' => 'hr',
    'charset' => 'AL32UTF8',
    'prefix' => '',
)
```

> If your database uses SERVICE NAME alias, use the config below:
```php
'oracle' => array(
    'driver' => 'oracle',
    'host' => 'oracle.host',
    'port' => '1521',
    'database' => 'xe',
    'service_name' => 'sid_alias',
    'username' => 'hr',
    'password' => 'hr',
    'charset' => '',
    'prefix' => '',
)
```

And run your laravel installation...