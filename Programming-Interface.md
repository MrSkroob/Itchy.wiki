Blocks in Scratch are either "stack" blocks, "reporter" blocks or "hat" blocks. Stack blocks are, well, *stacked* together. Reporter blocks *report* a sprite or stage's state. Event blocks run code attached to them when something happens. Reporter blocks are the round ones, if that makes more sense. In the LSP, they're either `(scratch block)` or `(event block)` or `(reporter block)`. 

They will be written like this:
```
opcode(arg1: type, arg2: type, arg3: type) -> type1 | type2
```

# Stage exclusive
## Looks
`looks_switchbackdropto(BACKDROP: string) -> nothing`
Switches the backdrop to the given `BACKDROP` name. It's recommended you use `@costume()` for completion and clarity. 
