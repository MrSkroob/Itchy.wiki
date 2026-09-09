# Defining Variables
Grammar for variable definition: `<vardefstat> ::= [<Shared>] <Type> <Symbol> <StatementSeparator>`. 

```
 shared   var    foo      ;
<Shared> <Type> <Symbol> <StatementSeparator>
```

The `shared` keyword signifies whether the variable is a global variable or not. A global variable can be accessed by all `.itch` files in your project. This is identical to the `For all sprites` and `For this sprite only` options when defining a variable in Scratch. 

The `Type` can be a `var, list, bool, number` or `string`. 

You cannot assign a variable at the same time as the definition. So: `shared var foo = 1;` is syntactically incorrect.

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