All statements that do not end in `}` need a `;` to end the statement. Internally, they're called statement separators. 
```
motion_movesteps(10); // good
motion_movesteps(10) // bad

while true {
} // good

while true {
}; // also fine

number = 1 + 2 // bad
number = 1 + 2; // good
```

Think of these as the regular blocks in Scratch; move(10) is a good example. 

# Control flow

Itchy has if and else statements and has also abstracted away `elseif`. This means that instead of doing:
```
if <expression> {
    ...
}
else {
    if <expression> {
        ...
    }
    else {
        ...
    }
}
```
You can do:
```
if <expression> {
    ...
}
elseif <expression> {
    ...
}
else {
    ...
}
```
Much cleaner.

# For loops
Grammar for for loops:
```
 for   i        =   1          ,                10         ,                1
"for" <Symbol> "=" <equation> <FieldSeperator> <equation> <FieldSeperator> <equation> 
 for   i        in   numbers
"for" <Symbol> "in" <var>
```
If you decide to use for-in loops, please note that only `list`s and `string`s can be used in var.

The first equation is the start number; the second equation is the stop number; the third number is the increment. 

So if you want to count from 1 to 10, you do:
```
for i = 1, 10, 1 {
    looks_say(i);
}
// ...and in reverse
for i = 10, 1, -1 {
    looks_say(i);
}
// and something nonsensical:
for i = 10, 1, 1 {
    looks_say(i) // this never runs
}

```
