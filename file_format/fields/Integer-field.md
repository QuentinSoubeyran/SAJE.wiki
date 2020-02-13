The Integer field is used to search on integer values

# Type value
The value of the `"type"` attribute is `"Integer"`

# Additional attributes
The field accepts the following additional attributes:

+ `"min"` (optional, integer): the minimum value of the search value entered by the user
+ `"max"` (optional, integer): the maximum value of the search value entered by the user
+ `"comparison"` (optional, see below): the comparison to do between the data value and the value supplied by the user
+ `"listed"` (optional, Array of integer): the defauts options proposed to the user

The `comparison` attributes defaults to an equality. It can be any comparison, either expressed as a symbol (`"<"`, `"<="`, `"="`, `"!="`, `">"`, `">="`) or as a keyword (`"lt"`, `"leq"`, `"eq"`, `"neq"`, `"geq"`, `"gt"`).

# Behavior
This fields compare a value found in the data object to a value entered by the user. The entered value is forced to be between `min` and `max` if specified. If `listed` is specified, a drop-down menu with default options is proposed to the user. The user is always free to manually enter other values.

The comparison is done between the data value (on the left side of the operator) and the user value (on the right side of the operator).

For instance, if the JSON specifies `"comparison": "<="` and the user supplies the value 5 through the GUI, the output will be all data object with a value smaller or equal than 5.

# Planned improvement

A comparison option of `"gui"` is planned to let the user choose the comparison mode through the GUI.