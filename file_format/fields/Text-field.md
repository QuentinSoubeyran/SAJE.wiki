The Text field is used for sub-string search

# Type value
The value of the `"type"` attribute is `"Text"`

# Additional attributes
+ `"operator"` (optional, listable, "all", "any"): Specifies if all or any of the lines of the text field shoud be present in the json data. Defaults to `["Any", "All"]`
+ `"case"` (optional, listable, boolean): Whether the text search should be case-sensitive. defaults to `[false, true]`

# Behavior
The generated GUI allows to specify substring to search for. A single Text field supports multiple sub-string, on per line in the GUI.

The GUI also has a swicth to choose between "all substring must be present" and "any substring is good". By default, any substring will be enough to qualify the data object, but this is toggleable.

There is also an option for case-sensitiveness. By default, it can be toggled in the GUI, but this can be restrained by setting the value above.