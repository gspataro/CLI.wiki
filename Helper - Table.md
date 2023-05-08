# Helper - Table

If you love rows and columns the table helper is the one for you.

## Quick Start

Here is how you can quickly create and render a table:

```php
use GSpataro\CLI\Output;
use function GSpataro\CLI\Functions\row;

$table = new CLI\Helper\Table(new Output());

$table->setRows(
    row(['Composer Name', 'Birthday', 'Death'], 'heading'),
    row(['Ludwig Van Beethoven', '16-12-1770', '26-03-1827']),
    row(['Sergej Vasil\'evic Rachmaninov', '01-04-1873', '28-03-1943'])
);

$table->render();
```

## Row methods

There are two ways of adding rows to the table. The first method, seen in the first example,
is the ```setRows()``` method which will overwrite the table structure completely.

If you want to add rows sequencially you can use the ```addRow()``` method:

```php
$table->addRow(['Wolfgang Amadeus Mozart', '27-01-1756', '05-12-1791']);
```

If you want to add a separator (empty row) you can use the ```addSeparator()``` method:

```php
$table->addSeparator();
```

## Table Style

The table helper comes with some customization options.

### Padding

To customize the distance between table columns you can use the ```setPadding()``` method:

```php
// default is 5
$table->setPadding(10);
```

To customize the character used for padding use the ```setPaddingCharacter()``` method:

```php
// default is white space
$table->setPaddingCharacter('.')
```

### Row and Cols Styles

If you noticed in the first example the ```row()``` function (more about that in the next chapter)
accepted a second optional parameter after the array of columns. This is the ```$style``` parameter.
In the case of a row, the style will be applied to all the row (padding characters included). For columns,
instead, the style will be applied only to the current row.

The default styles are:

- heading &rarr; _bold_
- row &rarr; _no style_

You can override existing styles or define new ones using the ```setStyle()``` method:

```php
// override heading style to have green background
$table->setStyle('heading', '{bg_green}');
```

The styles defined are the same for both rows and cols.

## Functions

As shown in the first example the CLI component offers some functions to simplify the creation of tables.

The first one is the ```row()``` function which will help you in the creation of table rows:

```php
row(['col1', 'col2', 'col3'], 'style');

// this function is the equivalent of:

['style' => ['col1', 'col2', 'col3']]
```

The second one is the ```col()``` function. You don't always need this function but it's useful
if you want to apply a style to a specific column

```php
col('value', 'style');

// this function is the equivalent of:

['style' => 'value']
```