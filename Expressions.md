# Primitives
A primitive is any of the following: `number, bool, string, var`.

# Types
Itchy has a few types.
- `number`: decimals, negative numbers, positive numbers, etc.
- `bool`: booleans. `true` and `false`.
- `string`: a *string* of characters. For example, "hello world!" is a string. 
- `var`: Itchy's `any` type. That said, there's a slight difference: `any` and `list` are not compatible. In Scratch, `list`s are converted into space separated `string`s, which is strange behaviour. 
- `list`: unlike Python, a `list` is not first class. This means you can only store primitives.
- `@message("hello world"), @sprite("sprite 1"), @costume("costume 1"), @sound("sound")`: these are used by the language server to provide autocompletion suggestions. It looks through your workspace under the `costumes`, `sounds` folders; and list of sprites. You can also consider these enums (though if you're not using the LSP, these are as good as regular strings). Internally, these are evaluated as strings. So, `@sprite("sprite 1")` becomes `"sprite 1"`.

