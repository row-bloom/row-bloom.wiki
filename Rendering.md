## Usage

Pick a driver using `setRenderer`, and optionally provide css with `addCss` or `addCssPath`.

## Available drivers

- [Chrome php](https://github.com/row-bloom/chrome-php-renderer).
- [mPDF](https://github.com/row-bloom/mpdf-renderer).
- [Browsershot](https://github.com/row-bloom/browsershot-renderer).
- HTML `RowBloom\RowBloom\Renderers\HtmlRenderer`.

## Options

Each renderer has its own way of handling **margin**, **header**, **footer**, **paper size**, and more. This package tries to act as a wrapper and give the same output from the same options regardless of the rendering library.

> The hard part to implement

The main options are the ones offered by the browser print UI.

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
|                       |                 |          |      |      |                          |

## Extending

Implement `RowBloom\RowBloom\Renderers\RendererContract`. Check [Support page](https://github.com/row-bloom/row-bloom/wiki/Support) for more details
