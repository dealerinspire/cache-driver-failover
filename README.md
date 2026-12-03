## Dealer Inspire - Cache Driver Failover

### Usage

Install the package:
```
composer require dealerinspire/cache-driver-failover
```

Register the service provider in `config/app.php`:
```php
...
'providers' => [
    ...
    /*
     * Package Service Providers...
     */
    DealerInspire\AppCache\AppCacheProvider::class,
    ...
],
...
```

Configuration:

You do not need to publish a configuration for this package. The app_cache configuration
automatically merged into your `config/cache.php` configuration. If you wish to change the
`app_cache_driver` configuration, simply add the following to your `config/cache.php`:
```php
...
'app_cache_driver' => 'value',
...
```

Add the following .env variables:
```bash
APP_CACHE_DRIVER=redis
APP_REDIS_HOST=
APP_REDIS_PASSWORD=
APP_REDIS_PORT=6379
APP_REDIS_CACHE_DB=0
```

Use the package in your project:
```php
public function __construct(AppCacheContract $cache)
{
    $this->cache = $cache;
}
```
Type-hint the `DealerInspire\AppCache\AppCacheContract` into your class to begin using.

### Laravel Notes

Version 3.x requires Laravel 13 and PHP 8.3 or later, because `AppCache` implements the Laravel 13
cache contract, which adds `touch()`. Use 2.x on Laravel 9 through 12.

The cache duration constants in `AppCacheContract` are in seconds.
