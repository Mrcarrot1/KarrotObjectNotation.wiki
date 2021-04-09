KON is a very simple system of representing data. All values are stored as strings of text.

KON parses line-by-line. This means that line breaks are significant characters and may not be omitted. Blank lines, however, are permitted.

KON data is conventionally stored in plaintext files with the extension `.kon`. This is, however, not mandatory, and any file extension may be used.

KON comments are marked by a line beginning with `//`. Comments must be placed on their own line and will be read as part of the line if they are not.

The general structure of a KON file is as follows:
```
//Every file contains one root node with any number of children
RootNode
{
    //A simple value for storing a string to be retrieved from a dictionary
    key1 = value1
    //A child node may represent a child object, set of values, etc.
    ChildNode
    {
        key1 = value1
        key2 = value2
    }
    //Arrays represent a list of strings
    Array
    [
        item1
        item2
    ]
}
```

For help with more specific syntax elements, see the individual pages on those elements.