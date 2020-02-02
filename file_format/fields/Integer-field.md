The Integer field is used to search on integer values

# Type value
The value of the `"type"` attribute is `"Integer"`

# Additional attributes
The field accepts the following additional attributes:

+ `"min"` (optional, integer): the minimum value of the search value entered by the user
+ `"max"` (optional, integer): the maximum value of the search value entered by the user
+ `"lower_bound"` (option, boolean): whether the check should be a lower bound check instead of an equality
+ `"upper_bound"` (option, boolean): whether the check should be an upper bound check instead of an equality
+ `"listed"` (optional, Array of integer): the defauts options proposed to the user

# Behavior
This fields compare a value found in the data object to a value entered by the user. The entered value is forced to be between `min` and `max` if specified. If `listed` is specified, a drop-down menu with default options is proposed to the user. The user is always free to manually enter other values.

The comparison is by default an equality, `lower_bound` and `upper_bound` can be used to change the comparison to equal-or-higher (`lower_bound` is true) or equal-or-lower (`upper_bound`).

For clarification, the field test if the user value is an upper/lower-bound, so:
+ `lower_bound` results is user_value <= data_object value
+ `upper_bound` results is user_value >= data_object value

Setting both options to true falls back to the default behavior.