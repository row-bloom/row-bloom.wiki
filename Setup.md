## Installation

```bash
composer require row-bloom/row-bloom
```

## Requirements

- PHP >= 8.1

## Register and boot

Call at the entry point of your application:

```php
use RowBloom\RowBloom\RowBloomServiceProvider;

app()->make(RowBloomServiceProvider::class)->register();
app()->make(RowBloomServiceProvider::class)->boot();
```

### In Laravel

```php
<?php

namespace App\Providers;

use Illuminate\Support\ServiceProvider;
use RowBloom\RowBloom\RowBloomServiceProvider;
use RowBloom\RowBloom\Support;
use RowBloom\TwigInterpolator\TwigInterpolator;

class AppServiceProvider extends ServiceProvider
{
    public function register(): void
    {
        app()->singleton(RowBloomServiceProvider::class);
        app()->get(RowBloomServiceProvider::class)->register();
    }

    public function boot(): void
    {
        app()->get(RowBloomServiceProvider::class)->boot();

        /** @var support */
        $support = app()->get(Support::class);

        $support->registerInterpolatorDriver(TwigInterpolator::NAME, TwigInterpolator::class);
    }
}

```
