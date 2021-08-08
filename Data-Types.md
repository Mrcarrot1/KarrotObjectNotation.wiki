As of KON 1.0(currently available only in prerelease), multiple data types are supported.

NOTE: This syntax may change before release. Check this page after the full release of 1.0 to ensure that you are using the correct syntax.

KON's supported data types are:
* `int`    (%)
* `uint`   (%^)
* `long`   (&)
* `ulong`  (&^)
* `float`  (!)
* `double` (#)
* `bool`   (@)
* `string` ($)
* `null`


KON supports two different methods of declaring values with numeric or boolean types. The first is implicit, in which the parser will choose the data type it thinks is best for the given value. The second is explicit, in which the user declares what data type should be used. Each type has a one-or-two-character identifier, listed above. To declare a value's type, simply put the type identifier at the beginning of the key. Note that the parser will strip this identifier from the key before adding it to the `KONNode` object.

In the code, some changes have been made to support multiple data types. While nodes and arrays used to have string values, they now have `KONValue<T>` values. To use a value with its correct type, first convert it from the `IKONValue` object used in the list or dictionary, and then either use the Value property of the `KONValue<T>` object.

To add an item to a node or array, the same methods as before may be used for string values. However, for any other data types, you must instead pass a `new KONValue<T>(value)`.