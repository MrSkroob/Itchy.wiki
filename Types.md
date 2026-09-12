# Primitives
Since the Scratch VM is written in Javascript, a lot of the types mirror Javascript's implementation exactly. If you want to know what happens if you try and use a massive integer, please refer to https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number or any other relevant documentation.
- `number`: identically to Javascript, this can be floats, integers, positive and negative numbers.
- `string`: a *string* of characters. "Hello world!"
- `bool`: `true` or `false`. 
- `var`: this is Itchy's `any` type. So why isn't it called `any`? This is because `any` can match with *any* type, while `var` can match with anything *except* `list`. This is because in Scratch, variables and lists are completely separate entities. 

# Non primitives
- `list`: unlike Javascript, Python, or other languages, a `list` in Itchy is not a first class object. In other words, it can't be passed as a parameter or directly manipulatable. While it can be passed in as a parameter, the compiler will warn you that it will give you unexpected behaviour. Scratch will convert any `list`s into space separated `string`s. This means that something like `[1, 2, 3]` will be converted into `"1 2 3"`. 
- `function`: Itchy actually supports functions (not procedures!). This means that functions can return things. That said, it is also not a first class object - you cannot pass it in anything. 

# Type checking
The Itchy compiler tries to enforce types between things. If you use the LSP, hovering over a function will tell you what it'll return. If it shows `nothing`, then you cannot use it in an expression (i.e. x = functionCall()). As long as the function is compatible with one of the types, and vice versa, then the type check will pass.

For example:

```
number variable


define foo(switch: bool) {
     if bool == true {
         return 1;
     }
     else {
         return "two";
     }
}


variable = foo(false); // this is okay, even if during runtime foo() will return 1.
```

It's recommended that whenever you define a variable, you try to use the most narrow type possible. Avoid using `var` unless you're planning for a function to accept multiple types. Even so, it might be better to do:

```
define genericMethod(value: var, type: string) {
    if type == "number" {
        return var + 1;
    }
    elseif type == "string" {
        return var[0]
    }
}


define numberMethod(value: number) {
    return genericMethod(value, "number");
}


define stringMethod(value: string) {
    return genericMethod(value, "string");
}
```
but there's some additional overhead where the compiler needs to write additional blocks to support return statements. As always, try to balance readability and performance. 


Here's a handy table for comparing what type works with what:

| Type | Compatible with |
|---|---|
| `var` | `var`<br>`string`<br>`number`<br>`bool` |
| `list` | `list`<br>`string` |
| `string` | `string`<br>`list`<br>`var` |
| `number` | `number`<br>`var` |
| `bool` | `bool`<br>`var` |
| `unknown` | `unknown` |
| `nothing` |  |
