# Helper - Stopwatch

The stopwatch helper is useful to calculate the duration of a process.

## Quick Start

```php
use GSpataro\CLI\Helper\Stopwatch;

$stopwatch = new Stopwatch();

// it will return the current microtime
$stopwatch->start();
sleep(3);

// it will return the elapsed time from start in seconds
// without resetting the stopwatch

// output: 3 (rounded)
$stopwatch->step();
sleep (3);

// it will return the elapsed time from start in seconds
// and it will reset the stopwatch

// output: 6 (rounded)
$stopwatch->stop();
```