## Usage

We provide two ways to add data:

### 1. `addTable`

A table is an array of associative arrays. `addTable` accepts both `array` and `RowBloom\RowBloom\Types\Table` types as input.

```php
$rowBloom->addTable([
    ['title' => 'Title1', 'body' => 'body1'],
    ['title' => 'Title2', 'body' => 'body2'],
]);
```

```php
use RowBloom\RowBloom\Types\Table;

$rowBloom->addTable(Table::fromArray([
    ['title' => 'Title3', 'body' => 'body3'],
    ['title' => 'Title4', 'body' => 'body4'],
]));
```

### 2. `addTableLocation`

A table location is a string that identifies a data resource. `addTableLocation` accepts both `string` and `RowBloom\RowBloom\Types\TableLocation` types as input.

```php
$rowBloom->addTableLocation('~/foo.json');
```

```php
use RowBloom\RowBloom\Types\TableLocation;

$rowBloom->addTable(TableLocation::make('/var/downloads/x_data'));
```

> A driver will be picked automatically for each table location.

## Available drivers

- [Spreadsheet](https://github.com/row-bloom/spreadsheet-data-loader).
- JSON.
- Folder.
- CSV (todo).
- Db (todo).

The officially supported file extensions are: `xlsx`, `xls`, `xml`, `ods`, `slk`, `gnumeric`, `html`, `csv`, `json`.

> The library currently supports only local file system drivers.

## Extending

Implement `RowBloom\RowBloom\DataLoaders\DataLoaderContract`.

Check [Support page](https://github.com/row-bloom/row-bloom/wiki/Support) for more details

### `DataLoaderContract`

...
