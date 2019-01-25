Let's jump in. You can create your first instance by:

```php
use MAChitgarha\Component\JSON;

$json = new JSON();
```

The default data is an empty array. However, you can pass your data in JSON format or as a native array or object:

```php
$json = new JSON('{"operatingSystem": "CentOS"}');
```

Now, you have prepared your data. It's the time to handle it. Consider you have changed your OS to Ubuntu, and you want to change that value:

```php
$json->set("operatingSystem", "Ubuntu");
```

You can also get the value you have set by:

```php
echo $json->get("operatingSystem"); // Ubuntu
```

You can also use JavaScript-like indexing. For example, you can set your browsers using:

```php
$json->set("apps.browsers", [
    "Firefox",
    "Chromium"
]);
```

What the code does is to set "app" key to an empty array, and in it, set "browsers" key to your specified array. Now, how to get your browsers list? It's easy:

```php
echo "Browsers:", PHP_EOL;
foreach ($json->iterate("apps.browsers") as $key => $browser)
    echo $key + 1, ". ", $browser, PHP_EOL;
```

The output should be:

```
Browsers:
1. Firefox
2. Chromium
```

Furthurmore, you check which an index exists or not:

```php
$json->isSet("apps.ides"); // false
```

Now, the time to get our processed data. It's possible to get is as a JSON string, an array or an object:

```php
// As a JSON string
$json->getDataAsJson();

// As an array
$json->getDataAsArray();

// As an object
$json->getDataAsObject();
```

Also, it's possible to get it as JSON in a pretty style:

```php
$json->getDataAsJson(JSON_PRETTY_PRINT);
```

That's it. If you want to learn `JSON` class completely, and know all of its features, see the [[Guide]].