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

# Function/reporter calls
A reporter is any round block in Scratch. When you place them in a variable, the variable changes to the reporter's value. These are identical to function expressions in Scratch.
```
sensing_askandwait("What's your name?")
name = sensing_answer() // here, the sensing_answer() is the answer block in scratch. `name = ` is the `set variable to` block. 
looks_say(operator_join("My name is ", name)
```
Some Scratch blocks cannot be called this way. This is because they do not return anything. You can imagine the blocks not 'fitting' together. (You can't fit a `move 10 steps` block into an `and` block, can you?)