This is a list of some keywords that are used in any descriptions, either in PHPDoc comments or in the current wiki, or in releases descriptions.

__Note__: These keywords may not be complete, nor there may be some misusing cases. So, if you found some, please let me know.

### JSON string
A string that contains valid JSON data, see [here](http://json-schema.org/).

### Countable
A countable type is an array or an object, including indexed and associative arrays, [anonymous classes](http://php.net/manual/en/language.oop5.anonymous.php) and objects implementing [Countable](http://php.net/countable) or not.

### Element
Every value exists in the data that is not null.

### Key
A key is the index (simple definition of the index, not what is defined below) of an element. It could not be nested, and it must not contain dots.

### Index
An index is a set of nested keys (zero or more), separated by dots (i.e. like JavaScript). A list of valid indexes can be:

```
""
"release.current"
"apps.browsers.0"
```
