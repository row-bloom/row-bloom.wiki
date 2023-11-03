## Listing support

Taking into consideration the possibility of using the library for building and API exposing the capabilities of the application we the `RowBloom\RowBloom\Support` class.

The `Support` class will help you list all what is supported as a driver, option and data location.

```php
use RowBloom\RowBloom\Support;

/** @var Support */
$support = app()->get(Support::class);

$support->getDataLoaderDrivers();
$support->getInterpolatorDrivers();
$support->getRendererDrivers();

$support->getSupportedTableFileExtensions();

$support->getRendererOptionsSupport('driverName');
```

## Registering additional drivers

After calling `app()->make(RowBloomServiceProvider::class)->register()` you can extend the capabilities of the library and register first party, third party, and custom drivers using:

- `Support::registerDataLoaderDriver` (must implement: `RowBloom\RowBloom\Drivers\DataLoaderContract`).
- `Support::registerInterpolatorDriver` (must implement: `RowBloom\RowBloom\Drivers\InterpolatorContract`).
- `Support::registerRendererDriver` (must implement: `RowBloom\RowBloom\Drivers\RendererContract`).
