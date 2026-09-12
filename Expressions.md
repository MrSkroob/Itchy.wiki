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

This is identical to clearing a list in Scratch, then calling `additemtolist` repeatedly. 

# Variable references
You reference a variable by naming it. So:
```
var helloWorld

event event_whenflagclicked() {
    helloWorld = "Hello world!"
    looks_say(helloWorld)
}
```

# Assets
It's a good habit to use the asset datatype when naming sprites, costumes, sounds and messages. These can be used as constants. Internally, they're treated identically to the `string` type. They're written as: `@sprite("sprite 1")`, `@costume("costume 1")`, `@sound("meow")` and `@message("message 1")`. 

For example:
```
event_broadcast(@message("message 1")); // this works. LSP supports renaming and autocomplete.
event_broadcast("message 1") // this also works, but isn't recommended if you're using the LSP.

looks_switchcostumeto(@costume("costume 1"));
```

# Function/reporter calls
A reporter is any round block in Scratch. When you place them in a variable, the variable changes to the reporter's value. These are identical to function expressions in Scratch.
```
sensing_askandwait("What's your name?")
name = sensing_answer() // here, the sensing_answer() is the answer block in scratch. `name = ` is the `set variable to` block. 
looks_say(operator_join("My name is ", name)
```
Some Scratch blocks cannot be called this way. This is because they do not return anything. You can imagine the blocks not 'fitting' together. (You can't fit a `move 10 steps` block into an `and` block, can you?)

# Operators
Itchy has most operators (we follow Scratch's conventions): `+,-,*,/,and,or,not,==,>,<`. The `%` (mod) and `^` (exponent) operators are missing, but are fulfilled by the `operator_mathop` function. 

# Operator precedence
You should know BEDMAS (Brackets, Exponent, Division, Multiplication, Addition, Subtraction). Itchy follows the same order:
1. `()`
2. `- | not`
3. `* | / | and | or`
4. `+ | -`
5. `== | > | < | in`

# Type caviats
Mathematical operators expect numbers on both sides. Despite `1 + "two"` being an accepted expression in Scratch, it produces "" (an empty string). This is probably not what you want, so `Itchy` explicitly forbids it. 

Another restriction is `"hello" and "world"`. In some languages, strings can evaluate to `true`, so you can check if a string is empty by doing `if string`. In Scratch, the blocks are fundamentally incompatible. `and` has two diamond shapes. This means that round blocks (reporters) cannot fit, so the compiler forbids this. 
