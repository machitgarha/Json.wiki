![(As 0.3.0)](https://img.shields.io/badge/Since-0.3.0-brightgreen.svg)

If you want to replace your current data with a new one, you can use `JSON::exchange()`. You should make a copy before exchanging data. For example:

```php
$oldJson = clone $json;

// Replace data with a new empty array
$json->exchange([]);
```

You can also use fluent interface, also:

```php
$json
    ->exchange([])
    ->set("time.hour", "19");
```