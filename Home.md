[[images/titlebar.png]]

1. <a href="#intro">orientdb-laravel-5 Orientdb Laravel Eloquent Driver</a>
1. <a href="#requirement">Requirements</a>
1. <a href="#installation">How to install</a>
1. <a href="#troubleshooting">Troubleshooting</a>
1. <a href="#contribution">Contribution</a>

<a name="intro" />
## orientdb-laravel-5

orientdb-laravel-5 is an eloquent driver for Laravel 5. It is used to communicate Orientdb database with Laravel 5.

<a name="requirement" />
## Requirement

orientdb-laravel-5 requires following things:
* Orientdb 2.0 
* orientdb-php

<a name="installation" />
## Installation
Add the package to your `composer.json` and run `composer update`.

```json
{
    "require": {
        "sgpatil/orientdb-laravel-5": "dev-master"
    }
}
```

Add the service provider in `config/app.php`:

```php
Sgpatil\Orientdb\OrientdbServiceProvider::class,
```

This will register all the required classes for this package.

<a name="troubleshooting" />
## Troubleshooting

<a name="contribution" />
## Contribution