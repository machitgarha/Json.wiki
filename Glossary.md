This is a list of some keywords that are used in any descriptions, including code comments, current wiki or the description of each release.

#### JSON string
A string that contains valid JSON data. The JSON string may contain countable or uncountable values.

#### Countable
A Countable either is an array or an object. It may also be placed inside a JSON string.

#### Key
A key is either a string or an integer than points to an element in a Countable.

#### Index
A set of nested keys (zero or more), separated by dots (i.e. just like JavaScript). A list of valid indexes would be:

```
""
"release.current"
"apps.browsers.0"
```