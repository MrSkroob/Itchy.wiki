Blocks in Scratch are either "stack" blocks, "reporter" blocks or "hat" blocks. Stack blocks are, well, *stacked* together. Reporter blocks *report* a sprite or stage's state. Event blocks run code attached to them when something happens. Reporter blocks are the round ones, if that makes more sense. In the LSP, they're either `(scratch block)` or `(event block)` or `(reporter block)`. 

# Sprite/Stage
## Definitions
`effect: string`
> Must be one of: ["color", "fisheye", "whirl", "pixelate", "mosaic", "brightness", "ghost"]

`message: string`
> These can be either existing or non-existing messages. If the messages do not exist, they are defined. 

`variable: var`
> Must be a variable you have defined. For example, if you have defined `var score`, you'd write `score`. 

`list: list`
> Must be a list you have defined. For example, if you have defined `list numbers`, you'd write `numbers`.

`costume_property: string`
> Must be one of: ["name", "number"]

## Looks
(scratch block) `looks_switchbackdropto(BACKDROP: string)` -> nothing

> Switches the backdrop to the given `BACKDROP` name. Additionally, the options can be `"next backdrop"`,  `"previous backdrop"`, `"random backdrop"` as well as a string supplied by `@costume` or normal string.  

(scratch block) `looks_nextbackdrop`() -> nothing

> Switches to the next backdrop. The costumes are sorted in alphabetical order/numerical order. If you want a particular costume to appear first, use: `1COSTUME_NAME` and then `2COSTUME_NAME`, etc.

(scratch block) `looks_changeeffectby`(CHANGE: number, EFFECT: effect) -> nothing

> Updates the filter strength applied to the sprite/stage by CHANGE.

(scratch block) `looks_seteffectto`(VALUE: number, EFFECT: effect) -> nothing

> Sets the filter strength applied to the sprite/stage to VALUE.

(scratch block) `looks_cleargraphiceffects`() -> nothing

> Resets the filter strength of all effects to 0.

(scratch reporter) `looks_backdropnumbername`(NUMBER_NAME: costume_property) -> string | number

> Returns the costume number if supplied with "number" or costume name if supplied with "name". 

## Sound
(scratch block) `sound_playuntildone`(SOUND_MENU: string) -> nothing

> Plays a given sound and yields until it is done playing. Use `@sound()` or a normal string.

(scratch block) `sound_play`(SOUND_MENU: string) -> nothing

> Plays a given sound without yielding. 

(scratch block) `sound_stopallsounds`() -> nothing

> Stops playback of all currently playing sounds. Also resets their progress back to the start. There is currently no way of pausing sounds in Scratch.
