# Commands

## CommandsCollection

The CommandsCollection class gives you two ways to register commands:

- The `create()` method
- The `register()` method

Let's start by instanciating our collection:

```php
use GSpataro\CLI\CommandsCollection;

$commandsCollection = new CommandsCollection();
```

### CommandsCollection::create

The create method will gives you an interactive way to create new commands.
This is usefull for small code bases because is the fastest way to add commands.

```php
$commandsCollection->create('hi')
    ->setCallback(fn(CLI\Input $input, CLI\Output $output) => $output->print('Hello world!'));
```

Now let's create a command that accepts some options. For this example we will create
a 'config' command with two options: key and value. The value option will be optional
so that if no value is provided the command will act as a getter for configurations.

```php
$command = $commandsCollection->create('config')
    ->setOptions([
        // Define an option named 'key' which is required
        'key' => [
            'type' => 'required'
        ],
        // Define an option named 'value' which is optional
        'value' => [
            'type' => 'optional'
        ]
    ])
    ->setCallback(function (CLI\Input $input, CLI\Output $output, string $key, ?string $value) {
        // Let's assume this configurations are stored elsewhere
        $configs = [
            'foo' => 'bar'
        ];

        if (is_null($value)) {
            $output->print("The value of {$key} is {$configs[$key]}.");
            return;
        }

        $configs[$key] = $value;

        $output->print("The new value of {$key} is {$value}.");
    });
```

If we want we can also add a description to our command that will be shown when the help command is called.

```php
// Remember the 'command' variable from the previous example?
$command->setDescription('This command will get or set configuration values.');
```

### CommandsCollection::register

If your commands are created as classes you can directly register them in the collection.
Let's recreate the same config command as before but this time it will be a class.

Here is the config command class:

```php
use GSpataro\CLI\Command;

class ConfigCommand extends Command
{
    protected string $name = 'config';
    protected ?string $description = 'This command will get or set configuration values.';

    // Here you can register your command options
    public function options(): array
    {
        $options = [];

        $options['key'] = [
            'type' => 'required'
        ];

        $options['value'] = [
            'type' => 'optional'
        ];

        return $options;
    }

    // This is the command main logic
    public function main(): void
    {
        // Let's get the key and value arguments
        $key = $this->argument('key');
        $value = $this->argument('value');

        // Let's assume this configurations are stored elsewhere
        $configs = [
            'foo' => 'bar'
        ];

        if (is_null($value)) {
            // Pay attention: the output object will now be accessible with $this
            $this->output->print("The value of {$key} is {$configs[$key]}.");
            return;
        }

        $configs[$key] = $value;

        $this->output->print("The new value of {$key} is {$value}.");
    }
}
```

And here is how we register it into the collection:

```php
$commandsCollection->register(new ConfigCommand());
```

## Commands Options

A command option can be of three types:

- required &rarr; _if this option is not provided the command will not run_
- optional &rarr; _if provided it will return the value, otherwise it will return `null`_
- novalue &rarr; _if provided it will return `(bool) false` otherwise it will return `null`_

Here is an example of definition of a complete command option:

```php
// Based on the option key of previous example
$option['key'] = [
    'shortname' => 'k',
    'type' => 'required',
    'description' => 'An option key'
];
```

As you can see an option is an associative array where the key is the long name of the option and the value
is an array containing this informations:

- shortname &rarr; _the shorthand for the option (optional)_
- type &rarr; _the type of option (optional | default: optional)_
- description &rarr; _the description that will be shown in the help command (optional)_

So here is an example of how to call the config command of the previous command by defining the option key like this:

```
example.php config --key=foo

# or

example.php config -k foo

# or

example.php config --key="multiple words"
```

If an option is provided multiple times it will return an array with all the values.

For example:

```
example.php config -k foo --value=bar1 --value=bar2
```

will return

```php
$value = [
    'bar1',
    'bar2
];
```