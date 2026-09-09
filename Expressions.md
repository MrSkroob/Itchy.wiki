# Literals
These are the building blocks. You cannot simplify them down any further. Things like `string`s, `number`s and `bool`eans and `table constructors`. Table constructors are defined as: `<tableconstructor> ::= "[" [<varlist1>] "]"`. Anything that can be evaluated into a literal also counts. Like function expressions: `adder(1, 1)`.

```
 [  1, 2, 3, 4,   ] 
"[" [<varlist1>] "]"

 [  1, "hello", foo(), 4  ] 
"[" [<varlist1>]         "]"

 [                ] 
"[" [<varlist1>] "]"
```

# Variable references