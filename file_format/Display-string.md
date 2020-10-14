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
When the display_string is a string, it is formatted using python's built-in [`str.format()`](https://docs.python.org/3.7/library/stdtypes.html#str.format) method, where the key-value are provided by the json object being displayed. This means the complete format minilanguage is supported.

If your data objects have nested keys, because some values are Arrays or Objects, use the dot (".") character to designate a nested key. Array uses integer as keys, starting a `0`.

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
The display string
```
"{sub_object.sub_key} and {sub_array.1}"
```
will access the values inside the object, and display:
```
"value and value_2"
```

> Any level of nested keys works.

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
will yield `"valuevalue_1"` (because there are no separation between lines). If you want to obtain
```
value
value_1
```
the display string must specify the line break at the end of the first line, like so:
```json
{
    "display_string": [
        "{sub_object.sub_key}\n",
        "{sub_array.0}"
    ]
}
```

# Object

Certain json-object are valid display_strings, and have a more advanced behavior than simple formatting or concatenation. They allow a more programmatic or dynamic displaying of objects.

Granted, you *could* have a field for displaying the data object in eeach of them, and use formatting in the display_string to access it. But this waste space and can lead to huge files that are hard to maintain.

When the display_string is a json object, SAJE looks at the keys defined in the objet to infer what it should do. In the documentation of each object display_string below, you will find which keys are used to infer that the object is of the documented type.

## HasKey display string
This object allows rendering only if a key is found in the json object.

It uses the following keys:
+ `"has_key"`: key that is tested on the json. Ony if the key is there (or not) is tested
+ `"yes"`: display string to use to render the whole json object if it has the key specified in `"has_key"`
+ `"no"` (Optional): the display string to use to render the whole json object if it doesn't have the key


## JsonType display string
This object allows different rendering based on the json that is passed to it.

If uses the following keys:
+ `"if_json_type"`: key to analyze the type of
+ `"json_value"`: the display string to use if the json object to display is a json value
+ `"json_array"`: the display string to use if the json obkect to display is a json array
+ `"json_object"`: the display string to use if the json obkect to display is a json object



## Table display_string
This object allows to change the returned string based on the value of a key in the data. Thinks of it as an "if" operator, or a "switch" block.

It uses the following keys:
+ `"key"`: the key of the json value to switch on, in the displayed json object
+ `"table"`: a json-object, that maps the values found under `"key"` to the display_string to use for that key.

The object under `"table"` *must* map the empy string `""` to a display_string. It is used as the default.

When asked to display a data object, the table display_string retrieves the value under the key `key` in the data object. Then, it searches its own `table` to find the display_string matching that value, and delegate the rendering of the data object to that display_string.

If `key` is not found in the displayed data object, or the value found is not mapped to anything in `table`, the rendering is delegated to the display_string mapped to `""` in `table`

### Example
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

## Forall display_string
The forall iterates on json object or arrays found in the data object, and concatenates the rendering of sub_objects. If it iterates on a json-object, it only passes to its sub-display_string the value, and not the key - so the key is lost for rendering purposes.

It uses the following keywords:
+ `"forall"`: the key to iterate on in the displayed json object
+ `"display_string"`: how to render each sub-json
+ `"separator"` (optional): the string to use as separator between the sub-json rendering

If the sub-elements are arrays, you can access their values using the `"{0}"` in `display_string`, with the index in curly-brackets.
If the sub-elements are plain json values (string or boolean), the key is "value".

### Example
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

The results will be "big blue banana" and "small panda". Notice that since the arrays contain plain value, the key used is "value". If you have nested arrays, use the index:

```json
"data": [
    {
        "keywords": [["fruit", "people"], ["banana", "john"]]
    }
]
```
is displayed by
```json
"display_string": {
    "forall": "keywords",
    "separator": " has the value ",
    "display_string": "{0}"
}
```
as `fruit has the value banana`. If you used `"{1}"` as the display_string instead, the second value of the array would be used each time, and you would get `people has the value john`.

If you sub-elements are json object, then you can use standard display_string to display them: go back at the start of this documentation, and everything will work on the sub-object.