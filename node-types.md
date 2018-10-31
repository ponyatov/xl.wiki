## [[Node]] types

Internally, XL parses source input into a parse tree containing only 8 node types.

* Four node types represent [[Leaf]]s in the parse tree:

 1. [[Integer]] nodes represents **integer numbers** such as `123`.
 2. [[Real]] nodes represent **floating-point numbers** such as `3.1415`.
 3. [[Text]] nodes represent **textual data** such as `"ABC"`
 4. [[Name]] nodes represent **names and symbols** such as `ABC` or `<<`

* Four other node types represent [[Inner]] nodes in the parse tree:

 5. [[Infix]] nodes represent notations such as `A+B` or `A and B`, separated by a name or symbol which defines the operation
 6. [[Prefix]] nodes represent notations such as `+A` or `sin A`, where the first one defines the operation
 7. [[Postfix]] nodes represent notations such as `3%` or `5 km`, where the second one defines the operation
 8. [[Block]] nodes represent notations such as `(A)`, `[A]` or `{A}`.

* [[Block]] nodes are used to represent **indentation** in the source code.
* [[Infix]] nodes are used to represent **line breaks** in the source code.
