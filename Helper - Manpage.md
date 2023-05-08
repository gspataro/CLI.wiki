# Helper - Manpage

The Manpage helper is responsible of printing the output of the 'help' command.
To customize the output you have to override this helper and register it into the handler.

## Customizing Manpage

### Translating Manpage

If you want to translate the help command you can instanciate the Manpage helper,
translate it and register it into the handler.

```php
use GSpataro\CLI\Input;
use GSpataro\CLI\Output;
use GSpataro\CLI\Handler;
use GSpataro\CLI\Helper\Manpage;
use GSpataro\CLI\CommandsCollection;

$input = new Input();
$output = new Output();
$commandsCollection = new CommandsCollection();

// define commands...

$manpage = new Manpage($commandsCollection, $input, $output);
$manpage->setLocale([
    [
            'usage' => 'Utilizzo',
            'command' => 'comando',
            'option' => 'opzione',
            'available_commands' => 'Comandi disponibili',
            'required' => 'richiesto',
            'list_available_commands' => 'Elenca comandi disponibili'
        ]
]);

$handler = new Handler();
$handler->setManpage($manpage);
$handler->deploy();
```

### Customize Output

To customize the output of manpage you can override the manpage class and `render()` method and
register it to the handler like the example before,