It's inevitable that you will encounter an error or a warning when coding. So, what's the difference?

An error will *always* have the word `Error` in the name. For example: `SyntaxError`. These *must* be fixed in order for your code to compile.

A warning will *never* have the word `Error` in the name. For example: `NeverReached`. These *should* be fixed in order for your code to compile.

A warning is a recommendation; it does not need to be fixed in order for your code to be compiled. By default, the compiler has `compile_with_warnings` set to `True`. Set this to `False` in `cli.py` to allow compilation with errors. 

> Note: You may also see things like `strict_mode`. Do not set this to False. The compiler will refuse to create an output. This is used by the `LSP` when doing static analysis.

# Warnings
## Unbound
You haven't defined this variable. If compiled, the compiler will generate this variable for you. The variable will always be generated without the `shared` keyword. 

## NeverReached
This code will never be executed. This typically happens when:
1. You've placed code outside of an event/function:
```
looks_say("Hello to you too!"); // never gets executed.

event event_whenflagclicked() {
    looks_say("Hello world!"); // gets executed.
}
```
2. You've placed code under a `forever` or `while true` loop.
```
forever {
    looks_say("Forever!");
}
looks_say("look at me, ma!"); // never gets executed
```
```
while true {
    looks_say("and ever!");
} 
looks_say("I'm in a markdown file!"); // never gets executed
```
3. You've placed code under a return statement.
```
// code above
return;
looks_say("I'm guarded well.")
```
Note the use of the semicolon. If that wasn't added, the compiler will treat `looks_say()` as part of the `return` statement. Then it'll give a different error. See: `ReturnNothingError`. 

## Shadow
Okay, this should really say "shadowed", but I'm way too tired to correct this. Anyway, your sprite variable conflicts with a `shared` one.

Say in `Stage.itch` you define:
```
shared var HELLO
```
and in `Sprite1.itch` you define:
```
var HELLO
```
then the sprite one will be considered shadowed by the shared variable. This is also the case if you simply define multiple variables with the same name.

## NotReferenced
Simply functions or variables you've written that haven't been used yet. `Shared` variables will never have this error (though please don't make a variable `shared` simply to silence the warning).

# Errors
## DuplicateDefinitionError 
You've defined this function twice. All function names must be unique.
```
define foo() {
    looks_say("I'm number 1");
}


define foo() { // bad. do not define twice.
    looks_say("No, *I'm* number 1.");
}
```
## ReturnNothingError
You've tried to use a function that doesn't return anything like this:
```
number = iReturnNothing();
```
> Think: Round blocks don't connect to regular Scratch blocks!

## ArgumentError
You've either:
1. Not given the correct number of arguments.
2. Did not give the correct argument.

For example, `operator_mathop` expects an operator in the second parameter. If you give an invalid one, this error will be raised.

## NotDefinedError
Not to be confused with NotReferenced. This applies to functions. Itchy isn't smart enough to create an entire function for you. 

## SyntaxError
You wrote something that didn't follow strict grammar rules. 

## TypeMismatch/InvalidTypeError
`TypeMismatch` happens in 2 cases: 
1. You're trying to pass a `list` as a parameter (the only exceptions are Scratch blocks which explicitly have the `list` type. You could also define one yourself, but a warning will still be given).
2. You're assigning something that's different to the variable type. I.e. you're trying to assign a string to a variable declared as a number. This is probably not what you want; hence the warning. 

Otherwise, it's an `InvalidTypeError`.
> Note: Sometimes, in normal Scratch, code will happily execute which will fail if it's written in `Itchy`. An example would be: ```sentence = "one" + 2```. This would be perfectly valid in Scratch, but `sentence` will be evaluated to nothing; this is strange, undefined behaviour so is treated as an error. 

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