File format
===========

The file format parsed by SAGE is a specific JSON file. All attributes described below are part attributes of the root JSON object

# Attribute "data"

This is the attribute that holds the data. It can be a JSON array *or* a JSON object, whose values *must* be JSON objects. The element in the array or in the object are the JSON object SAGE will search on. They can be arbitrary and don't necessarily all define the same keys.

However, if you want to search on a key, it is probably best the value of that key has the same type across all element of the database.

# Attribute "display_string" (optional)

This attributes can be a JSON array or a string. It defines how element of the dataset are displayed on the screen of SAGE.

It supports simple HTML formatting (the exact formatting supported is the formatting supported by [`tk-html-widgets'](https://pypi.org/project/tk-html-widgets/))

It also supports string formatting in a python sense: python's built-in `str.format` function is applied, using an element for the key-value pairs, so that you can actually display a specific element. All formatting supported by python's `str.format` mini-language is supported (since the code just calls the function)