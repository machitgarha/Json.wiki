In this page, I'll show you how to set [[elements|Glossary#element]], get elements and check if an element exists or not.

### Setting an element

You can set an element in the following ways:

```php
$json->set("status", "running");

// As of JSON 0.3.0
$json["status"] = "running";
```

### Getting an element

You can set an element in the following ways:

```php
$json = new JSON('{"status": "Running"}');

$json->get("status"); // Running

// As of JSON 0.3.0
$json["status"]; // Running
```

### Checking an element to be exist

You can check whether or not an element set and is not null:

```php
$json = new JSON('{"status": "Running"}');

$json->isset("status"); // true
$json->isset("status.current"); // false

// As of JSON 0.3.0
isset($json["status"]); // Running
```

### Unsetting an element

You can unset an element by setting it null:

```php
$json = new JSON('{"status": "Running"}');

$json->set("status", null);

// As of JSON 0.3.0
unset($json["status"]);

// As of JSON 0.3.4
$json->unset("status");

$json->isset("status"); // false
```

### How indexing works

When you use methods that is pointed out above, like `JSON::set()`, you must pass an index. [[An index|Glossary#index]] is a set of nested [[keys|Glossary#key]] joined by dots. This is how indexing works:

An index will be separated into a list of keys. The keys will be crawled recursively to reach the requested element. However, the methods works differently. 

#### JSON::set()

The keys will be caught, and if a key is not set, it will be set it to an empty array by default, then it follows the next key. Consider the following example:

```php
$json = new JSON([
    "apps" => []
]);

$json->set("apps.browsers.0", "Firefox");
```

##### Steps explanation:

1. Extracting keys from the index. The keys array: `["apps", "browsers", "0"]`.
2. The "apps" key exists, so crawl into it.
3. The "browsers" key doesn't exist in the current array (i.e. in the "apps"), so create a key with the value of an empty array, then crawl into it.
4. The "0" key doesn't exist in "apps.browsers", so create it and set it to "Firefox".

However, you can change this behavior. You can add an extra argument to the `JSON::set()`:

```php
// The default behavior, creates arrays when reaching an undefined key
$json->set("apps.browsers.0", "Firefox", JSON::TYPE_ARRAY);

// Creates objects when reaching an undefined key
$json->set("apps.browsers.0", "Firefox", JSON::TYPE_OBJECT);

// Raises an Exception when reaching an undefined key
$json->set("apps.browsers.0", "Firefox", JSON::STRICT_INDEXING);
```

#### JSON::get() and JSON::isSet()

The keys will be caught, and if a key is not set or is set to null:

1. `JSON::get()` will return null.
1. `JSON::isSet()` will return false.

```php
$json->set("versions.stable", [
    "0.2.0",
    "0.3.0"
]);

$json->get("versions.stable.1"); // 0.3.0
$json->get("versions.stable.2"); // null

$json->isSet("versions.stable.0"); // true
$json->isSet("versions.stable.3"); // false
```

### Escaped dots ![(As 0.3.2)](https://img.shields.io/badge/Since-0.3.2-brightgreen.svg)

Escaped dots help you to access keys including one or more dots. For instance, if you have a key named `data.json` and want to access it, you need to use a backslash before it to escape it, i.e. `data\.json`. See it in an example:

```php
$json = new JSON([
    "fileInfo" => [
        "data.json" => "Complex"
    ]
]);

$json->get("fileInfo.data\.json"); // Complex
```

### Notes and tips

- You can use fluent interface when using `JSON::set()`, for example:

    ```php
    $json
        ->set("user.name", "alan_johan")
        ->set("user.id", "1841")
        ->set("user.type", "normal");
    ```
