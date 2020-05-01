The file format parsed by SAGE is a specific JSON file. All files should be valid JSON files. If you are not familiar with the JSON format, you can learn more about it on [its website](https://www.json.org/)

# JSON files
Each json file will specify a dataset and will be loaded into its own tab. You can open a file several time if you need independant search tabs for the same file.

> When a file is opened, the resulting internal database is buffered, to avoid duplicating data when you open several tabs from the same file. This means that if you update your file, you will have to close and re-open SAJE to see the changes

A file must be a valid JSON file. Then, the structure expected by SAJE is as follows. Remember JSON objects are not ordered
- root JSON object
    + `version` (mandatory !): the version of SAJE this file is for
    + `name` (optional): the name of the GUI tab for tha file
    + `display_string` (optional, display_string object): how to display element of the data
    + `fields` (nested Array of Object): search fields on the data
    + `data` (Array or Object of arbitrary objects): the data

> **NOTE**
>
> Do not include the "." character or numbers in keys in JSON aimed at SAJE. This will mess with nested keys syntax.

## Version
This must be a string of the for `"0.1.1"`. This is the version of the SAJE format the file was created for. Since major version upgrades in SAJE are likely to break format compatibility, this is used to give a better error when opening a file that is not compatible with the current version.

You can find the version of SAJE in the windows title.

## Display string
This attribute defines how SAJE will render searched element on-screen. If omitted, SAJE will juste use the python built-in [`json.dumps()`](https://docs.python.org/3.5/library/json.html#basic-usage) to render the json objects in `data` as simple strings.

More information is available at [Display string](Display-string).

## Fields
This attributes provides two things:
- how to search on the data
- The layout of the search GUI

More information is available at [Fields](Fields).

## Data
This is the actual data. The attribute should be an Array (or an Object) which values are JSON Object. Using an object instead of an Array allows to name each element of the data by an actual name instead of a number, which might help in debugging (SAJE will tell you which object cause problems, if any).

Elements of `data` are called data objects.

Other than that, there are no restrinctions on how the data objects looks like. They are not required to be homogenous, to define the same keys, to have values of similar type or whatever. However, search fields do expect specific types, so restrictions may apply if a key-value is searched on.