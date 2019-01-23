Iteration over an [[element|Glossary#element]] can be done easily using the `JSON::iterate()` method:

```php
$json->set("commands", [
    "start",
    "stop",
    "restart",
    "status"
]);

echo "Available commands:", PHP_EOL;
foreach ($json->iterate("commands") as $i => $commandName)
    echo "    ", $i + 1, ". ", $commandName, PHP_EOL;
```

The output will be:

```
Available commands:
    1. start
    2. stop
    3. restart
    4. status
```

### Counting a countable element ![(0.3.0)](https://img.shields.io/badge/Since-0.3.0-brightgreen.svg)

You may want to check whether an element is [[countable|Glossary#countable]] (i.e. iterable) or not. Also, you may want to know how many elements exist in a countable element. Consider the example above, we want to improve it:

```php
// Check if the index is countable
if ($json->isCountable("commands")) {
    // Get the number of elements in the index
    $commandsCount = $json->count("commands");

    echo "There are $commandsCount commands available:", PHP_EOL;
    foreach ($json->iterate("commands") as $i => $commandName)
        echo "    ", $i + 1, ". ", $commandName, PHP_EOL;
}
```

The output will be:

```
There are 4 commands available:
    1. start
    2. stop
    3. restart
    4. status
```