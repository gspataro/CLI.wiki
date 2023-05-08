# Helper - Prompt

The prompt helper is useful for interactive applications that need user input during execution.

## Quick Start

```php
use GSpataro\CLI\Input;
use GSpataro\CLI\Output;
use GSpataro\CLI\Helper\Prompt;

$prompt = new CLI\Helper\Prompt(new CLI\Input(), new CLI\Output());

// user input: 'Vincenzo Bellini'
$name = $prompt->single('Enter your name:');

// it will print: 'Vincenzo Bellini'
echo $name;
```

## Type of Prompts

### Single Prompt

The single prompt is the one we've seen in the quick start example, so let's move on.

### Multiple Prompt

A multiple prompt accepts multiple user inputs defined by a separator:

```php
// user input: 'music, cars, computers'
$hobbies = $prompt->multiple('Enter your hobbies (separated by ", "):');

// output will be:
[
    'music',
    'cars',
    'computers'
]
```

The second parameter of this method will be the separator:

```php
// user input: 'music|cars|computers'
$hobbies = $prompt->multiple('Enter your hobbies (separated by "|"):', '|');

// output will be:
[
    'music',
    'cars',
    'computers'
]
```

### Hidden Prompt

If you need the user to enter some secret data then the `conceal()` method is the way to go:

```php
// user input: 'secret' (it will be hidden)
$password = $prompt->conceal('Enter your password:');

// output will be: secret
```

### Confirmation Prompt

The `confirm()` method will create a prompt that accepts yes and no (and also YES, y, Y, NO, n and N):

```php
// user input: 'yes'
$permission = $prompt->confirm('Are you sure?');

// output will be: true
```

You can also customize the accepted answers by providing an associative array as the 'acceptedAnswers' parameter
where the key is the answer and the value is a boolean representing the true/false response:

```php
// user input: 'si'
$permission = $prompt->confirm(
    message: 'Are you sure?',
    acceptedAnswers: [
        'si' => true
        'no' => false
    ]
);

// output will be: true
```

By default the validation is case insensitive, if you want the case sensitive version you have to pass the $caseSensitive parameter
and set it to `true`.

If the user fails the validation of the input

### Choice Prompt

The `choice()` method will create a list of choices from an array for the user to choose from:

```php
// user input: 3
$composer = $prompt->choice('Choose your favourite composer:', [
    'Bach',
    'Mozart',
    'Beethoven',
    'All of them'
]);

// output will be: 3
```

You can also use associative arrays:

```php
// user input: D
$composer = $prompt->choice('Choose your favourite composer:', [
    'A' => 'Bach',
    'B' => 'Mozart',
    'C' => 'Beethoven',
    'D' => 'All of them'
]);

// output will be: D
```