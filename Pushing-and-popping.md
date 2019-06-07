![(As 0.3.3)](https://img.shields.io/badge/Since-0.3.3-brightgreen.svg)

Just like `array_push()` and `array_pop()`, you can push a new element to the data or pop the last element from it. Let's see both of them in an example:

```php
$json = new JSON();

$json->push("new");
echo $json, PHP_EOL;

$json->exchange([
    7 => "elephant"
]);

// Push two new elements
$json
    ->push("tiger")
    ->push("lion");
echo $json, PHP_EOL;

// A really stupid code, clearing the data
while ($json->count() !== 0)
    $json->pop();
echo $json;
```

The output of the code will be:

```
["new"]
{"7":"elephant","8":"tiger","9":"lion"}
[]
```

You might noted that, in the second echo, the numeric keys is generated starting from the biggest numeric key that exists in the data. This is the default behaviour of `array_push()`.