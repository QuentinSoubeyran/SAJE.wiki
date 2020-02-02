The `display_string` attribute in JSON files describes how to display data element on-screen

# Type
The `display_string` is optional. If omitted, SAJE will juste use the python built-in [`json.dumps()`](https://docs.python.org/3.5/library/json.html#basic-usage) to render the json objects in `data` as simple strings.

`display_string` can be either a json Array of String, or a String. If it is an array, all the strings in it will be concatenated to get a single string. No newline are added in-between, you have to add them yourself. This is just a utility features to have somewhat readable files.

# HTML support
The display string supports simple HTML formatting. The exact HTML tags supported are those supported by [`tk-html-widgets'](https://pypi.org/project/tk-html-widgets/). Refer to their documentation for info.

To format text, we advise using the simple tags (such as `<h1>`, `<b>`, `<i>`) and to use `<mark>` for more advanced styling.

# String completion
The display string can take values from the data object using python's built-in [`str.format()`](https://docs.python.org/3.7/library/stdtypes.html#str.format) method. This means the complete format minilanguage is supported.

If your data objects have nested keys, because some values are Arrays or Objects, use the dot (".") character to designate a nested key. For instance, having the following data object,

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

a display string of `"{sub_object.sub_key} and {sub_array.1}"` would result in the display `"value and value_2"`. Note Arrays starts at 0. Any level of nested keys works.

# Futur features
Having part of the display string be conditonal on the existence of a key in the data object is a planned feature