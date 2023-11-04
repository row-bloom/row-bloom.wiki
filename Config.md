## General config

To set config either call `overrideConfig` to set a new `Config` object or `tapConfig` to access the internal `Config` object in a fluent way.

```php
use RowBloom\RowBloom\Config;

$rowBloom->tapConfig(function (Config $config) {
    $config->chromePath = 'CHROME_PATH';
});
```

```php
use RowBloom\RowBloom\Config;

$rowBloom->setConfig(new Config(
    chromePath: 'CHROME_PATH',
));
```
