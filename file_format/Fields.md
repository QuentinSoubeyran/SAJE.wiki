The `fields` attribute provide both the layout of the search GUI and how to search on the data

# Type
The `fields` attribute must be a nested list of JSON object. That is, it is a list, and values can recursively be a nested list of JSON object, or a JSON object.

The lists will describe the UI, while the finals objects (down the list arborescence) will specify the search fields.

# Layout
The way list works is by switching how search fields element are concatenated to each other. When you define a field, the program will create a GUI for it, and those GUI will be glued together on the left part of the screen.

If you just list all fields, the GUI will be but on top of each other, the first at the top of the screen, the last at the bottom.

Each time you nest a list, the program switches from gluing from top-to-bottom to left-to-right (and vice-versa), builds the nested list first and use the results.

For instance, a simple list `[{field_1}, {field_2}, {field_3}, {field_4}]` (the detail of each field have been simplified) will result in a GUI that schematically look like this:

```
---------
|Field 1|
---------
|Field 2|
---------
|Field 3|
---------
|Field 4|
---------
```

If you nest the first and second field together, they will be glued side-by-side, then the result will be inserted in its place in the bigger list.
That is, `[[{field_1}, {field_2}], {field_3}, {field_4}]` will result in

```
------------------
|Field 1|Field 2|
------------------
|Field 3|
------------------
|Field 4|
------------------
```

If you use a 3rd nested level, it will glue top-bottom, etc...
That is, `[[[{field_1}, [{field_2}], {field_3}], {field_4}]` will result in

```
--------------------
--------|
|Field 1|
--------|  |Field 3|
|Field 2|
--------|
--------------------
|Field 4|
--------------------
```

This can go on into arbitrary levels, but it is probably less useful past the 3rd level

# Field specification
Fields are specified by JSON object. They all share some common attributes, and then each type can use specific attributes to modify their behavior. The GUI will always adapt to best reflect this behavior.

The common keys are:
- JSON field object
    + `name` (string): the name of the field, used internally and displayed on-screen
    + `modes` (string or list of string, Optional) the list of UI modes in which to show this search field
    + `type` (string): the type of the field
    + `key` (string): the key to find the data object's value this field will operate on
    + `optional` (optional boolean): whether this field should always be used for the search or can be ignored by the user
    + additional attributes specific to the type

## Name
The name is used internally to identity the field and is displayed on-screen. It must be unique.

## Type
This specifies what the field actually does. Refer to the documentation of each field (see sidebar) to find the string that should be there for each type

## Key
This is the key in the *data object* that the field will use to get a value to compare. It follows the same notation as the display string for nested key, namely a dot (".") to separate nested keys.

## Optional
This define if the field should be forced to be given a value to compare on. Otherwise, the use is free to not supply a value to that field in the GUI and the field is not used for the research.

This attribute is optional and defaults to true, meaning the field may not be used by the end user.

## Type-specific additional values
Each specific field will accept more values to configure it. For most values, you can give an array with several values. If you do, the GUI will show a dropdown and the user can choose which behavior to apply.

For instance, the Text field has a `"case"` value that specifies if it should be case-sensitive or not. You can set it as `false`, to force it to be case-insensitive, you can set it to `true`, to always match case, or you can set it to `[false, true]` to let the user switch, with the first value (`false`) being the default.

When a value can be replaced by a list of value, it will be specified as "listable" in the field documentation. See the sidebar for the possible fields.