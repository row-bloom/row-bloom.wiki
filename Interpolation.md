## Usage

Pick a driver using `setInterpolator`, and provide a template with `setTemplate` or `setTemplatePath`.

## Available drivers

- PHP `RowBloom\RowBloom\Interpolators\PhpInterpolator`.
- [Twig](https://github.com/row-bloom/twig-interpolator).
- Blade (todo).

## Extending

Implement `RowBloom\RowBloom\Interpolators\InterpolatorContract`. Check [Support page](https://github.com/row-bloom/row-bloom/wiki/Support) for more details

## Security

Make sure to choose the right driver for your application, especially if it's going to be publicly accessible. If you let users send `PHP` templates to your server, they can potentially do anything with it. In such cases, using `Twig` templates might be a safer option for untrusted users.

However, if your templates are being created by your in-house developers, drivers like `PhpInterpolator` could be a powerful choice.
