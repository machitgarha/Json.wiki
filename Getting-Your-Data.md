If you want to get your whole data, you can use `JSON::getData*()` methods.

### Getting data as JSON

You can get your data as a JSON string using these ways:

```php
$json->getData(JSON::TYPE_JSON);
$json->getDataAsJson();

// Pretty printed JSON
$json->getDataAsJson(JSON_PRETTY_PRINT);
```

In the latest example, we just used an option to print it in pretty style, that it is more human-readable. You should check the JSON constants [here](http://php.net/json.constant).

__Tip__: To print your data as JSON, there's no need to use previous methods. You can get help from echo directly:

```php
echo $json;
```

### Getting data as array

There are two methods to get your data as an array:

1. Getting data as an array recursively, means all sub-elements that is [countable](https://github.com/MAChitgarha/JSON/wiki/Glossary#countable), will be returned as an array.
2. Getting data as an array but don't convert countable sub-elements to array, and keep them as their default type.

```php
// Method 1
$json->getData(JSON::TYPE_ARRAY);
$json->getDataAsArray();

// Method 2
$json->getData(JSON::TYPE_ARRAY, false);
$json->getDataAsArray(false);
```

### Getting data as object

Like the previous section, there are two methods to get your data as an object:

1. Getting data as an object recursively, means all sub-elements that is countable, will be returned as an object.
2. Getting data as an object but don't convert countable sub-elements to object, and keep them as their default type.

```php
// Method 1
$json->getData(JSON::TYPE_OBJECT);
$json->getDataAsObject();

// Method 2
$json->getData(JSON::TYPE_OBJECT, false);
$json->getDataAsObject(false);
```

### Getting default data

You can get the data as-is, and don't do any conversions, except you did it manually.

```php
$json->getData(JSON::TYPE_DEFAULT);
```

![(Fixed in 0.3.1)](https://img.shields.io/badge/Fixed-0.3.1-seagreen.svg) __Note__: The data will __not__ be returned as JSON using this method but it will be returned as a countable. For example, if you pass your data as JSON, the following method will return it as the decoded JSON, not the JSON itself.