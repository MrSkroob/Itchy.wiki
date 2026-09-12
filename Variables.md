# Defining Variables
Grammar for variable definition: `<vardefstat> ::= [<Shared>] <Type> <Symbol> <StatementSeparator>`. 

```
  shared    var    foo      ;
[<Shared>] <Type> <Symbol> <StatementSeparator>
            var    foo      ;
[<shared>] <Type> <Symbol> <StatementSeparator>
```

The `shared` keyword signifies whether the variable is a global variable or not. A global variable can be accessed by all `.itch` files in your project. This is identical to the `For all sprites` and `For this sprite only` options when defining a variable in Scratch. 

The `Type` can be a `var, list, bool, number` or `string`. 

You cannot assign a variable at the same time as the definition. So: `shared var foo = 1;` is syntactically incorrect.

> Note: Defining variables in `stage.itch` will **always** be a `shared` variable, whether you have written `shared` or not.

# Assigning Variables
Grammar for assigning variable: `<varassignstat> ::= <var> <Assign> <equation>`.
Grammar for `<var>`: `<var> ::= <Symbol> [<slice>]`

```
 bar      [0]
<Symbol> [<slice>]
 bar
<symbol> [<slice>]
```

```
 bar   =        0
<var> <Assign> <equation>

 bar[0]  =        0
<var>   <Assign> <equation>
 bar   +=       7 + 5
<var> <Assign> <equation>
```

An equation can be anything that evaluates to something. So: `1+2` is an expression, but `define foo() {}` is not. `1+2` can evaluate to `3`, but `define foo() {}` can't evaluate to anything meaningful. 

# Scoping
As mentioned above, all variables with the `shared` keyword are global by default. If they do not, then the variables are only accessible by the file itself. 

This does not necessarily mean they are 'local'. You can tell since variable definitions are only allowed at the top of the file. This means that any part of your source file can access that variable. 

What's different are parameters. 
These are only accessible within the function. So:
```
define foo(baz: var) {
}

baz = 0 // undefined error
```

# Parameters
Grammar for parameters: `<argtype> ::= <Symbol> <Colon> <Type>`
```
 baz      :   var
<Symbol> ":" <Type>
```
Parameters are different to variables. As mentioned above, they are scoped to only exist within functions. They are also read only. This means that
```
define foo(baz: var) {
    baz = 1 // not valid
    baz += 1 // also not valid
    return baz + 1 // baz itself is not being modified, so this is allowed.
}
```
Parameters also guard against invalid types. So:
```
define adder(a: number, b: number) {
    return a + b
}


adder("one", 2) // InvalidTypeError
```