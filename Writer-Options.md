As of KON 1.0, each instance of the `KONWriter` class contains an instance of the `KONWriterOptions` class. This provides configuration options for various writer functions. Below is a list of available options.

* `CaseWriteMode` `NodeNameWriteMode`: Determines the case the writer will use when writing node names. Default value: `CaseWriteMode.KeepOriginal`.

* `CaseWriteMode` `KeyWriteMode`: Determines the case the writer will use when writing keys. Default value: `CaseWriteMode.KeepOriginal`.

* `CaseWriteMode` `ValueWriteMode`: Determines the case the writer will use when writing values. Default value: `CaseWriteMode.KeepOriginal`.

* `bool` `JSONInline`: Determines whether the parser will write JSON objects in a single line. Default value: `False`.

* `bool` `JSONArrayInline`: Determines whether the parser will write JSON arrays in a single line. Default value: `True`.
