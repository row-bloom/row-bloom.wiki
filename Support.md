## Listing support

Taking into consideration the possibility of using the library for building an API and exposing the capabilities of the application we made the `RowBloom\RowBloom\Support` class.

The `Support` class will help you list all what is supported as a drivers, options and data locations.

```php
use RowBloom\RowBloom\Support;

/** @var Support */
$support = app()->get(Support::class);

$support->getDataLoaderDrivers();
// Output example:
[
  "Folder" => "RowBloom\RowBloom\DataLoaders\FolderDataLoader",
  "JSON" => "RowBloom\RowBloom\DataLoaders\JsonDataLoader",
  "Spreadsheet" => "RowBloom\SpreadsheetDataLoader\SpreadsheetDataLoader",
]

$support->getInterpolatorDrivers();
// Output example:
[
  "PHP" => "RowBloom\RowBloom\Interpolators\PhpInterpolator",
  "Twig" => "RowBloom\TwigInterpolator\TwigInterpolator",
]

$support->getRendererDrivers();
// Output example:
[
  "HTML" => "RowBloom\RowBloom\Renderers\HtmlRenderer",
  "Browsershot" => "RowBloom\BrowsershotRenderer\BrowsershotRenderer",
  "Chrome" => "RowBloom\ChromePhpRenderer\ChromePhpRenderer",
  "mPDF" => "RowBloom\MpdfRenderer\MpdfRenderer",
]

$support->getSupportedTableFileExtensions();
// Output example:
[
  "json" => true,
  "xlsx" => true,
  "xlsm" => true,
  "xltx" => true,
  "xltm" => true,
  "xls" => true,
  "xlt" => true,
  "ods" => true,
  "ots" => true,
  "slk" => true,
  "xml" => true,
  "gnumeric" => true,
  "htm" => true,
  "html" => true,
  "csv" => true,
]

$support->getRendererOptionsSupport('Chrome');
// Output example:
[
  "displayHeaderFooter" => true,
  "rawHeader" => true,
  "rawFooter" => true,
  "printBackground" => true,
  "preferCssPageSize" => true,
  "landscape" => true,
  "format" => true,
  "width" => true,
  "height" => true,
  "margin" => true,
  "metadataTitle" => false,
  "metadataAuthor" => false,
  "metadataCreator" => false,
  "metadataSubject" => false,
  "metadataKeywords" => false,
]
```

## Interacting with the support registry

You can do the following right after registering and booting `RowBloomServiceProvider`.

You can extend the capabilities of the library and register first party, third party, and custom drivers using:

- `Support::registerDataLoaderDriver`.
- `Support::registerInterpolatorDriver`.
- `Support::registerRendererDriver`.

You can list the registered drivers using:

- `Support::getDataLoaderDrivers`.
- `Support::getInterpolatorDrivers`.
- `Support::getRendererDrivers`.

You can remove drivers from the support registry using:

- `Support::removeDataLoaderDriver`.
- `Support::removeInterpolatorDriver`.
- `Support::removeRendererDriver`.

If needed, You can check if a driver is registered using:

- `Support::hasDataLoaderDriver`.
- `Support::hasInterpolatorDriver`.
- `Support::hasRendererDriver`.

> It is recommended to register/remove drivers in the early steps of your application bootstrap
