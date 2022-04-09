### [Home/](Home)How to read arena configurations

Kingdoms Arena uses a specially modified version of HJSON, a object notation system used for configurations. HJSON is a user interface for JSON.

HJSON has a file format designed to be human-readable and easy to understand. It is tree-structured and uses a key-value principle, meaning: Each entry has a key and a value. Curly brackets, **{** and **}**, indicate that it's a JSON object. JSON objects can have multiple key-value pairs. The value can also be a list of values, marked with square brackets, **[** and **]**. These JSON files will be read and inserted at the startup of the server/the plugin.<br>
```
{
  "key1": "value1",
  "object":
  {
    "key2": "value2",
    "pi": 3.14,
    ...
  },
  "array":
  [
    1,
    2,
    5,
    63.56,
    "apple",
    "tree",
    ...
  ],
  ...
}
```
`... means that more entries could be added`

The example above shows a JSON object that contains three entries named: "key1", "object" and "array". Each key has a value. The first entry has the key "key1" and the value "value1". A value encased by double quotes indicates that the value is a text. The key "pi", which is inside "object", has a floating point number as value. Numbers must not be encased by double quotes! JSON objects and arrays can contain multiple values. A entry must be ended with a comma if more entries follow.

_**Difference of a JSON object and array:** JSON objects contain key-value pairs while arrays only contain values._