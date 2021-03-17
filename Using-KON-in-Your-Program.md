KON is relatively easy to use in a program.

Data can be read from files using the `KONParser` class.
Pass a string argument into `KONParser.Parse` to obtain the `KONNode` your KON file represents. The method `KONParser.TryParse` is also available.
Note that these are static functions and do not require an instance of the `KONParser` class to function.

A KONNode contains a number of collections. The Dictionary `Values` within a node contains all of the values in a node. Note that these may require conversion from string to other data types. The List `Children` contains all of a node's subnodes. The List `Arrays` contains all of the `KONArray`s within a node.

To write a KON node to a file, the `KONWriter` class is used. The most useful method in this class is `KONWriter.Write`, which takes a node and returns its string representation, which may be subsequently written to disk.