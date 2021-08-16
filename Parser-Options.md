As of KON 1.0, each instance of the `KONParser` class contains an instance of the `KONParserOptions` class. This class contains configuration for various parser functions. Below is a list of options.

* `KONParser.CaseReadMode` `NodeNameReadMode`: Determines how the parser will read the case of node names. Default value: `KONParser.CaseReadMode.KeepOriginal`

* `KONParser.CaseReadMode` `KeyReadMode`: Determines how the parser will read the case of keys. Default value: `KONParser.CaseReadMode.KeepOriginal`

* `KONParser.CaseReadMode` `ValueReadMode`: Determines how the parser will read the case of values. Default value: `KONParser.CaseReadMode.KeepOriginal`

* `bool` `AllowImplicitTyping`: Whether or not the parser should use [[implicit typing|Data Types]]. Default value: `True`.