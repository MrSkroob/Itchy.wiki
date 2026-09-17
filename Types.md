# Primitives
Since the Scratch VM is written in Javascript, a lot of the types mirror Javascript's implementation exactly. If you want to know what happens if you try and use a massive integer, please refer to https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number or any other relevant documentation.
- `number`: identically to Javascript, this can be floats, integers, positive and negative numbers.
- `string`: a *string* of characters. "Hello world!"
- `bool`: `true` or `false`. 
- `var`: this is Itchy's `any` type. So why isn't it called `any`? This is because `any` can match with *any* type, while `var` can match with anything *except* `list`. This is because in Scratch, variables and lists are completely separate entities. 

# Non primitives
- `list`: unlike Javascript, Python, or other languages, a `list` in Itchy is not a first class object. In other words, it can't be passed as a parameter or directly manipulatable. While it can be passed in as a parameter, the compiler will warn you that it will give you unexpected behaviour. Scratch will convert any `list`s into space separated `string`s. This means that something like `[1, 2, 3]` will be converted into `"1 2 3"`. 
- `function`: Itchy actually supports functions (not procedures!). This means that functions can return things. That said, it is also not a first class object - you cannot pass it in anything. 

# Type annotations
The compiler will automatically annotate what things might be returned from a function you wrote. For example:
```
define foo(flag: bool) {
    if flag {
        return 0; // number
    }
    else {
        return "zero"; // string
    }
}
```
However, there might be scenarios where you know better than the compiler. 
```
define bar(flag: string) {
    if flag == "number" {
        return 1;
    }
    elseif flag == "string" {
        return "one";
    }
    control_stop("all"); // stop if we receive an invalid flag - think of this like raising an exception
}
```
For a function like `bar`, you might know that the function will only ever return a `number` or a `string`. So, you can explicitly tell the compiler that like this:
```
define bar(flag: string) -> number | string {
    if flag == "number" {
        return 1;
    }
    elseif flag == "string" {
        return "one";
    }
    control_stop("all");
}
```
