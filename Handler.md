# Handler

The Handler class is the hearth of the CLI component.

## Customizing Manpage

See [Helper - Manpage: Customizing Manpage](Helper%20-%20Manpage.md#customizing-manpage)

## Customizing Header

The header is a line of text that will be printed before the execution of any command.
To add an header you have to use the `setHeader()` method:

```php
use GSpataro\CLI\Handler;
use GSpataro\CLI\CommandsCollection;

$commandsCollection = new CommandsCollection();

// register commands...

$handler = new Handler($commandsCollection);
$handler->setHeader('Welcome to MyApplication!');
$handler->deploy();
```