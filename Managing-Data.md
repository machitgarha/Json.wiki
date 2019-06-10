### Replacing data completely ![(As 0.3.0)](https://img.shields.io/badge/Since-0.3.0-brightgreen.svg)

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

__Note:__ Prior to 0.3.4, this method has some inconsistencies. Use 0.3.4 or above, instead.

### Converting data to object ![(As 0.3.4)](https://img.shields.io/badge/Since-0.3.4-brightgreen.svg)

This method may have less use cases; however, you can convert your data to object completely. That said, all indexed arrays inside data will be converted to objects.

```php
$json->toFullObject()->getData();
// Same as:
// $json->getDataAsObject();
```