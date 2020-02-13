The option fields is used to search on values that can take a single option from a list of valid values.

# type value
The type for an option field is `"Option"`

# Additional attributes
The field accepts the following additional attributes

+ `values` (Array of values): the list of valid values
+ `multi_selection` (boolena, optional): whether this field accept multiple values from the user

# Behavior
This fields checks if the value found in the data object using the field's key if the (or one of the, if `multi_selection` is `true`) values specified by the user.

# Example
Given the data
```json
{
    "data": [
        {
            "name": "data object 1",
            "dtype": "foo"
        },
        {
            "name": "data object 2",
            "dtype": "bar"
        },
        {
            "name": "data object 3",
            "dtype": "baz"
        }
    ]
}
```
and the field specification
```json
{
    "name": "type of the data object",
    "type": "Option",
    "key": "dtype",
    "values": ["foo", "bar"]
}
```

Then the user can choose between "foo" and "bar" in the GUI and get all data object where the value under "dtype" is exactly the selected value. If `"multi_option": true` is added in the field specification, then the user can ask for all object whose dtype is "foo" and/or "bar".

Since "baz" is not part of value, the user cannot get objects whose "dtype" is "baz", but this does *not* prevents those objects from existing.