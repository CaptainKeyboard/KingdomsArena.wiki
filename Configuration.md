The following pages will teach you how arena configurations work and how you can create your own. Configurations use the JSON format.

## About JSON

Arenas are configurated through JSON files. JSON is a file format designed to be human-readable and easy to understand. It is tree-structured and uses a attribute-value priniple, meaning: Each entry has a attribute and a value. This can look like this: { "version": 2.13 } . The curly brackets indicate that it's a JSON object. JSON objects can have multiple attribute-value pairs, e.g. { "version": 3.14, "taste": "sour" }. The value can also be a list of values, marked with square brackets, e.g. { "numbers": [1, 4, 2, 9, 6] }. These JSON files will be read and inserted at the startup of the server/the plugin.