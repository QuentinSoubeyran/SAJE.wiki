The option fields is used to search on values that can take a single option from a list of valid values.

# type value
The type for an option field is `"Option"`

# Additional attributes
The field accepts the following additional attributes

+ `operator` (optional, "or", "and", listable): how to handle set-set comparison, defaults to OR
+ `multi_selection` (boolean, optional): whether this field accept multiple values from the user
+ `values` (Array of values): the list of valid values


# Behavior
This fields checks if the value found in the data object using the field's key is the (or one of the, if `multi_selection` is `true`) values specified by the user.

If the value of the JSON object is an Array or an Object, the comparison is more complicated. First, the option field will get the values contained in the json: if the value is an Array, those are the values inside the Array. If the json value is an Object, the key are ignored and only the value are used (see example).
Then:
+ if `multi_selection` is false, the field tests if the single valid value supplied by the user is contained in the json values
+ if  `multi_selection` is true, it computes the values that are both given by the user *and* present in the json. Then, the result of the comparison depends on the operator parameter:
    + if it is `"or"`, then if any values is both present and accepted by the user the object is accepted
    + if it is `"and"`, all values requested by the user must be present in the json

This is best understood in this table:

| value in JSON --> <br> user values   v| Single | Multiple
| ----------------- | ------ | --------
| `"multi_selection" = false` | json == user | user in json |
| `"multi_selection" = true` | json in user | Depends on operator<br><ul><li>OR: test if any user value is in the json</li><li>AND: test if all user values are in the json (and possibly more)</li></ul>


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