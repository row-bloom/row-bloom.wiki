## Usage

Pick a driver using `setRenderer`, and optionally provide css with `addCss` or `addCssPath`.

```php
use RowBloom\ChromePhpRenderer\ChromePhpRenderer;

$rowBloom->setRenderer('Chrome');
$rowBloom->setRenderer(ChromePhpRenderer::NAME);
$rowBloom->setRenderer(ChromePhpRenderer::class);
$rowBloom->setRenderer(new ChromePhpRenderer);
```

```php
use RowBloom\RowBloom\Types\Html;

$rowBloom->setTemplate('<p>template code</p>');
$rowBloom->setTemplate(Html::fromString('<p>template code</p>'));
```

```php
use RowBloom\RowBloom\Fs\File;

$rowBloom->setTemplatePath('./templates/foo.php');
$rowBloom->setTemplatePath(File::fromPath('./templates/foo.php'));
```

## Available drivers

- [Chrome php](https://github.com/row-bloom/chrome-php-renderer).
- [mPDF](https://github.com/row-bloom/mpdf-renderer).
- [Browsershot](https://github.com/row-bloom/browsershot-renderer).
- HTML `RowBloom\RowBloom\Renderers\HtmlRenderer`.

## Options

Each renderer has its own way of handling **margin**, **header**, **footer**, **paper size**, and more. This package tries to act as a wrapper and give the same output from the same options regardless of the rendering library.

> The hard part to implement

We focus on the options that are available in the browser print UI.

![browser print options](./browser_print_options.png)

### Options support

| Option                | type            | default  | Html | mPDF | Chrome php & Browsershot |
| --------------------- | --------------- | -------- | ---- | ---- | ------------------------ |
| `perPage`             | `int`           | `null`   | ✔️ | ✔️ | ✔️                     |
| `displayHeaderFooter` | `bool`          | `true`   | ❌   | ✔️ | ✔️                     |
| `rawHeader`           | `string`        | `null`   | ❌   | ✔️ | ✔️                     |
| `rawFooter`           | `string`        | `null`   | ❌   | ✔️ | ✔️                     |
| `printBackground`     | `bool`          | `false`  | ❌   | ❌   | ✔️                     |
| `preferCssPageSize`   | `bool`          | `false`  | ❌   | ❌   | ✔️                     |
| `landscape`           | `bool`          | `false`  | ❌   | ✔️ | ✔️                     |
| `format`              | `PaperFormat`   | `null`   | ❌   | ✔️ | ✔️                     |
| `width`               | `string`        | `null`   | ❌   | ✔️ | ✔️                     |
| `height`              | `string`        | `null`   | ❌   | ✔️ | ✔️                     |
| `margin`              | `array\|string` | `'1 in'` | ❌   | ✔️ | ✔️                     |
| `metadataTitle`       | `string`        | `null`   | ❌   | ✔️ | ❌                       |
| `metadataAuthor`      | `string`        | `null`   | ❌   | ✔️ | ❌                       |
| `metadataCreator`     | `string`        | `null`   | ❌   | ✔️ | ❌                       |
| `metadataSubject`     | `string`        | `null`   | ❌   | ✔️ | ❌                       |
| `metadataKeywords`    | `string`        | `null`   | ❌   | ✔️ | ❌                       |

To set options either call `overrideOptions` to set a new `Options` object or `tapOptions` to access the internal `Options` object in a fluent way.

```php
use RowBloom\RowBloom\Options;
use RowBloom\RowBloom\Types\Table;

$rowBloom->tapOptions(function (Options $options) {
    $options->perPage = 2;
    $options->landscape = false;
    $options->format = PaperFormat::FORMAT_A4;
    $options->displayHeaderFooter = true;
    $options->margin = '1 in';
});
```

```php
use RowBloom\RowBloom\Options;
use RowBloom\RowBloom\Types\Table;

$rowBloom->setOptions(new Options(
    perPage: 2,
    landscape: false,
    format: PaperFormat::FORMAT_A4,
    displayHeaderFooter: true,
    margin: '1 in',
));
```

## Extending

You can use your own implementation of `RowBloom\RowBloom\Renderers\RendererContract`, and either register it at the beginning of the process using `RowBloom\RowBloom\Support::registerRendererDriver` which is the recommended way or pass either the class name or instance using `setRenderer`.

Check the [Support page](https://github.com/row-bloom/row-bloom/wiki/Support) for more details.

### `RendererContract`

...
