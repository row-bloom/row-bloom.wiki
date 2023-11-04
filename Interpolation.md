## Usage

Pick a driver using `setInterpolator`, and provide a template with `setTemplate` or `setTemplatePath`.

```php
use RowBloom\RowBloom\Interpolators\PhpInterpolator;

$rowBloom->setInterpolator('PHP');
$rowBloom->setInterpolator(PhpInterpolator::NAME);
$rowBloom->setInterpolator(PhpInterpolator::class);
$rowBloom->setInterpolator(new PhpInterpolator);
```

```php
use RowBloom\RowBloom\Types\Css;

$rowBloom->setTemplate('p {font-weight: bold;}');
$rowBloom->setTemplate(Css::fromString('p {font-weight: bold;}'));
```

```php
use RowBloom\RowBloom\Fs\File;

$rowBloom->setTemplatePath('./templates/foo.css');
$rowBloom->setTemplatePath(File::fromPath('./templates/foo.css'));
```

## Available drivers

- PHP `RowBloom\RowBloom\Interpolators\PhpInterpolator`.
- [Twig](https://github.com/row-bloom/twig-interpolator).
- Blade (todo).

## Extending

You can use your own implementation of `RowBloom\RowBloom\Interpolators\InterpolatorContract`, and either register it at the beginning of the process using `RowBloom\RowBloom\Support::registerInterpolatorDriver` which is the recommended way or pass either the class name or instance using `setInterpolator`.

Check the [Support page](https://github.com/row-bloom/row-bloom/wiki/Support) for more details.

### `InterpolatorContract`

...

## Security ⚠️

Make sure to choose the right driver for your application, especially if it's going to be publicly accessible. If you let users send `PHP` templates to your server, they can potentially do anything with it. In such cases, using `Twig` templates might be a safer option for untrusted users.

However, if your templates are being created by your in-house developers, drivers like `PhpInterpolator` could be a powerful choice.
