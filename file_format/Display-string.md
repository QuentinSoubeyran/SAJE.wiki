The `display_string` attribute in JSON files describes how to display data element on-screen

# Type
The `display_string` is optional. If omitted, SAJE will juste use the python built-in [`json.dumps()`](https://docs.python.org/3.5/library/json.html#basic-usage) to render the json objects in `data` as simple strings.

`display_string` is a recursive type. It can be:
+ a string
+ a json array of display_strings
+ a display_string object (see below)

# HTML support
The display string supports simple HTML formatting. The exact HTML tags supported are those supported by [`tk-html-widgets'](https://pypi.org/project/tk-html-widgets/). Refer to their documentation for info.

To format text, we advise using the simple tags (such as `<h1>`, `<b>`, `<i>`) and to use `<mark>` for more advanced styling.

# Strings
When the display_string is a string, it is formatted using the json object being displayed, using python's built-in [`str.format()`](https://docs.python.org/3.7/library/stdtypes.html#str.format) method. This means the complete format minilanguage is supported.

If your data objects have nested keys, because some values are Arrays or Objects, use the dot (".") character to designate a nested key.

## Example
For instance, having the following data object:
```json
{
    "sub_object": {
        "sub_key": "value"
    },
    "sub_array": [
        "value_1",
        "value_2"
    ]
}
```

with a display string of `"{sub_object.sub_key} and {sub_array.1}"` would result in the display `"value and value_2"`. Note Arrays starts at 0. Any level of nested keys works.

# Arrays
If the display_string is an array of display_strings, their final results are concatenated. There are no implicit separators between the display_strings, so you must includes newline yourself if you use an array for each line, to make things easier.

## Example
For instance, given the following data object:
```json
{
    "sub_object": {
        "sub_key": "value"
    },
    "sub_array": [
        "value_1",
        "value_2"
    ]
}
```

The display_string
```json
{
    "display_string": [
        "{sub_object.sub_key}",
        "{sub_array.0}"
    ]
}
```
will yield `"valuevalue_1"`, because there are no separation between lines. If you want to obtain
```
value
value_1
```
the first line of the display string must specify the line break like so: `"{sub_object.sub_key}\n"`

## Object

Certain json-object are valid display_strings, and specify a specific behavior. Those object are detected using a set of keys that must be define in the object.

### Table display_string
This object allows to change the returned string based on the value of a key in the data. It is basically an "if" operator.

It uses the following keys:
+ `"key"`: the key of the json value to switch on, in the displayed json object
+ `"table"`: a json-object, that maps the values found under `"key"` to the display_string to use for that key.

The object under `"table"` *must* map the empy string `""` to a display_string. It is used as the default.
When asked to display an object, the table display_string retrieves the value found in the displayed object under the key `key`. Then, it searches its own `table` to find the display_string attached to that value, and delegate the rendering to that display_string.
If `key` is not found in the displayed json, or the value found is not mapped to anything in `table`, the rendering is delegated to the display_string mapped to `""` in `table`

#### Example
Let us use the data:
```json
"data": [
    {
        "name": "object 1",
        "big": "true"
    },
    {
        "name": "object 2",
        "big": "false"
    }
]
```

And use the following display_string:
```json
"display_string":
    {
        "key": "big",
        "table": {
            "true": "<b>{name}</b>",
            "": "{name}"
        }
    }
```

Then the first object will be displayed in bold font, while the second will be in normal font. Notice that the "false" value is not mapped to anything in "table", so the default "" is used.

### Forall display_string
The forall iterates on json object or arrays, and concatenates the rendering of sub_objects. If it is set to iterate on a json-object, it only passes to its sub-display_string the value, and not the key.

It uses the following keywords:
+ `"forall"`: the key to iterate on in the displayed json object
+ `"separator"` (optional): the string to use as separator between the sub-json rendering
+ `"display_string"`: how to render each sub-json

If the sub-elements are arrays, you can access their values using the `"{0}"`, with the index in curly-brackets.
If the sub-elements are plain json values (string or boolean), the key is "value".

#### Example
Given the data:
```json
"data": [
    {
        "keywords": ["big", "blue", "banana"]
    },
    {
        "keywords": ["small", "panda"]
    }
]
```
And the display_string
```json
"display_string": {
    "forall": "keywords",
    "separator": " ",
    "display_string": "{value}"
}
```

The results will be "big blue banana" and "small panda". Notice that since the arrays contain plain value, the key used is "value".