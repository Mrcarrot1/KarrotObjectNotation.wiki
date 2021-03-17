The node, represented by an instance of the `KONNode` class, is the basic unit of KON syntax. A node represents an object or container for objects.

All valid KON files contain a single root node. Any node may contain any number of nodes, arrays, or fields.

The syntax for a node is very simple:

```
NodeTitle
{
    //Node contents
}
```
Please note that KON parses line-by-line, so the common practice in many C-like languages of placing the opening brace ({) on the same line as the name will not work and will cause errors.