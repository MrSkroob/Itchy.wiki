# What is `Itchy`?

> Having or causing an itch.

Har, har har. In all seriousness though, `Itchy` is resolved with a [Scratch](https://scratch.mit.edu/). Or, a toy programming language that compiles into (or resolves into)  blocks/[.sb3](https://en.scratch-wiki.info/wiki/Scratch_File_Format) files.

Realistically you wouldn't use this for any production purposes, more so for education. Perhaps you're a fan of Scratch, perhaps you're looking for a less painful way to code larger Scratch projects, or perhaps you want to get into text-based coding but find not having a visual of what your output will be too boring or confusing.

# Notation

Itchy uses a modified version of `EBNF` (Extended Backus-Naur Form). The elements are as follows:
- `<rule> := ...`: a rule
- `<Symbol>`: a pre-defined rule. I use regex in conjunction with EBNF to simplify things for myself. Why define a rule for the alphabet if I can make a regex like `[a-zA-Z]`?
- `<rule1> | <rule2> | <rule3>`: a pipe `|` is used to define alternatives. Or, "you may match any of these rules". 
- `[<rule1>]`: an optional rule. You may match this 1 or 0 times.
- `{<rule1>}`: multiple rules. You may match this 0 or more times. 
- `(<rule1> | <rule2>)`: brackets `()` are used for grouping. Used when defining an entire new rule is a little much.
- `// comment`: `//` signifies a comment. 

For the curious, here's the full grammar that the actual parser reads and uses:
```
<program> ::= {<vardefstat>} <chunk> <EOF> 
<chunk> ::= {<stat> {<StatementSeparator>}}
<stat> ::= <whilestat> | <ifstat> | <forstat> | <functionstat> | <eventstat> | <varassignstat> <StatementSeparator> | <functioncall> <StatementSeparator> | <foreverstat> | <laststat> <StatementSeparator>

<vardefstat> ::= [<Shared>] <Type> <Symbol> <StatementSeparator>
<foreverstat> ::= <Forever> <wrap>
<whilestat> ::= <While> <equation> <wrap>
<ifstat> ::= <If> <equation> <wrap> {<ElseIf> <equation> <wrap>} [<Else> <wrap>]
<forstat> ::= <For> <Symbol> <forbody> <wrap>
// some rules can have {} and () which are good enough to determine if a statement has ended.
// others like 1 += 1 should have seperators
<functionstat> ::= <Define> [<Warp>] <function>
<eventstat> ::= <Event> <Symbol> <args> <wrap>
<varassignstat> ::= <var> <Assign> <equation>
<functioncall> ::= <Symbol> <args>
<laststat> ::= <Return> [<varlist1>]

<asset> ::= <AssetType> <args>

<forbody> ::= "=" <equation> <FieldSeperator> <equation> <FieldSeperator> <equation> | <In> <var>
<tableconstructor> ::= "[" [<varlist1>] "]"
<wrap> ::= "{" [<chunk>] "}"
<function> ::= <Symbol> <funcbody>
<funcbody> ::= "(" [<paramlist>] ")" <wrap>
<slice> ::= "[" <equation> "]"
<equation> ::= <comparison>
<comparison> ::= <addition> { ("==" | ">" | "<" | <In> ) <addition> }
<addition> ::= <multiplication> { ("+" | "-") <multiplication> }
<multiplication> ::= <unary> { ("*" | "/" | "and" | "or") <unary> }
<unary> ::= ["-" | "not"] <primary>
<primary> ::= <literals> | "(" <equation> ")"
<var> ::= <Symbol> [<slice>]
<literals> ::= <functioncall> | <tableconstructor> | <var> | <Bool> | <Number> | <String> | <asset>
// <explist1> ::= <equation> {<FieldSeperator> <explist1>}
<varlist1> ::= <equation> {<FieldSeperator> <equation>} [<FieldSeperator>]
<args> ::= "(" [<varlist1>] ")"
<argtype> ::= <Symbol> <Colon> <Type>
<paramlist> ::= <argtype> {<FieldSeperator> <argtype>} [<FieldSeperator>]

// note that rules are evaluated left to right
// for performance, it's better to have non-terminators at the end. 
// note that rules with capital letters are terminators. 
``` 

