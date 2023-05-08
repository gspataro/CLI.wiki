# Quick Start

## Requirements

- PHP 8.2

## Installation

```
composer require gspataro/cli
```

## Setup

First, we create the entry point for our script.

```php
<?php

use GSpataro\CLI;

// Initialize the commands collection
$commands = new CLI\CommandsCollection();

// Create a command called 'hi' that will print 'hello world' to the console
$commands->create('hi')
    ->setCallback(fn(CLI\Input $input, CLI\Output $output) => $output->print('Hello world!'));

// Initialize the handler by providing a collection of commands
$handler = new CLI\Handler($commands);
$handler->deploy();
```