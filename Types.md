# Primitives
Since the Scratch VM is written in Javascript, a lot of the types mirror Javascript's implementation exactly.
- `number`: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number
- `string`: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String
- `bool`: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean

# Non primitives
- `list`: unlike Javascript, Python, or other languages, a `list` in Itchy is not a first class object. In other words, it can't be passed as a parameter or directly manipulatable. While it can be passed in as a parameter, the compiler will warn you that it will give you unexpected behaviour. Scratch will convert any `list`s into space separated `string`s. This means that something like `[1, 2, 3]` will be converted into `"1 2 3"`. 
- `function`: Itchy actually supports functions (not procedures!). This means that functions can return things. That said, it is also not a first class object - you cannot pass it in anything. 