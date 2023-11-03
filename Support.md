## Listing support

When I was building an application to consume this library, I found it useful to get lists of what is supported by `RowBloom` as drivers, file extensions, and options per rendering driver... So here comes `RowBloom\RowBloom\Support` class.

```php
use RowBloom\RowBloom\Support;

/** @var Support */
$support = app()->get(Support::class);

$support->getDataLoaderDrivers();
$support->getInterpolatorDrivers();
$support->getRendererDrivers();

$support->getSupportedTableFileExtensions();

$support->getRendererOptionsSupport('driverName');

// ...
```

## Registering additional drivers

After calling `app()->make(RowBloomServiceProvider::class)->register()` you can extend the capabilities of the library and register first party, third party, and custom drivers using:

- `Support::registerDataLoaderDriver` (must implement: `RowBloom\RowBloom\Drivers\DataLoaderContract`).
- `Support::registerInterpolatorDriver` (must implement: `RowBloom\RowBloom\Drivers\InterpolatorContract`).
- `Support::registerRendererDriver` (must implement: `RowBloom\RowBloom\Drivers\RendererContract`).
