As of KON 1.0(currently only available in prerelease), the library supports parsing from and writing to JSON files.

To read from a JSON string, the methods `KONParser.Parse` and `KONParser.TryParse` are available. These output `KONNode`s, which may be used in exactly the same way as nodes read from KON. This includes writing to either KON or JSON.

To write to a JSON string, the method `KONWriter.Write` is available. It outputs a JSON string. This method may be used with a node read from either KON or JSON.