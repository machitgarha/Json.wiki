You can prepare you JSON data by creating an instance of the JSON class. The data must be either a JSON string, an array or an object:

```php
// As a JSON string
$json = new JSON('{"instance": "JSON"}');

// As an array
$json = new JSON([
    "instance" => "JSON"
]);

// As an object, either anonymous classes or standard classes (stdClass)
$json = new JSON(new class {
    public $instance = "JSON";
});