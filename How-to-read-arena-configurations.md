The following pages will teach you how arena configurations work and how you can create your own. Arenas configurations are stored as JSON files. 

## About JSON

JSON is a file format designed to be human-readable and easy to understand. It is tree-structured and uses a attribute-value priniple, meaning: Each entry has a attribute and a value. Curly brackets, **{** and **}**, indicate that it's a JSON object. JSON objects can have multiple attribute-value pairs. The value can also be a list of values, marked with square brackets, **[** and **]**. These JSON files will be read and inserted at the startup of the server/the plugin.<br>
```
{
  "attribute": "value",
  "object":
  {
    "attribute2": "value2",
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

The example above shows a JSON object that contains three entries named: "attribute", "object" and "array". Each attribute has a value. The first entry has the attribute "attribute" and the value "value". A value encased by double quotes indicates that the value is a text. The attribute "pi", which is inside "object", has a floating point number as value. Numbers must not be encased by double quotes! JSON objects and arrays can contain multiple values. A entry must be ended with a comma if more entries follow.

_**Difference of a JSON object and array:** JSON objects contain attribute-value pairs while arrays only contain values._