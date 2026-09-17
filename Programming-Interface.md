Blocks in Scratch are either "stack" blocks, "reporter" blocks or "hat" blocks. Stack blocks are, well, *stacked* together. Reporter blocks *report* a sprite or stage's state. Event blocks run code attached to them when something happens. Reporter blocks are the round ones, if that makes more sense. In the LSP, they're either `(scratch block)` or `(event block)` or `(reporter block)`. 

# Sprite/Stage
## Definitions
`effect: string`
> Must be one of: ["color", "fisheye", "whirl", "pixelate", "mosaic", "brightness", "ghost"]

`soundeffect: string`
> Must be one of: ["PITCH", "PAN LEFT/RIGHT"]

`message: string`
> These can be either existing or non-existing messages. If the messages do not exist, they are defined. 

`variable: var`
> Must be a variable you have defined. For example, if you have defined `var score`, you'd write `score`. 

`list: list`
> Must be a list you have defined. For example, if you have defined `list numbers`, you'd write `numbers`.

`costume_property: string`
> Must be one of: ["name", "number"]

`operator: string`
> Must be one of: ["abs", "floor", "ceiling", "sqrt", "sin", "cos", "tan", "asin", "acos", "atan", "ln", "log", "e ^", "10 ^"]

`keys: string`
> Must be one of: ["a", "b", "c", "d", "e", "f", "g", "h", "i", "j", "k", "l", "m", "n", "o", "p", "q", "r", "s", "t", "u", "v", "w", "x", "y", "z", "space", "up arrow", "down arrow", "right arrow", "left arrow", "any"]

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

(scratch block) `sound_changeeffectby`(CHANGE: number, effect: sound_effect) -> nothing

> Changes the sound effect strength by CHANGE.

(scratch block) `sound_seteffectto`(VALUE: number, effect: sound_effect) -> nothing

> Sets the sound effect strength to VALUE.

(scratch block) `sound_cleareffects`() -> nothing

> Resets all sound effect strengths to 0. 

(scratch block) `sound_changevolumeby`(VOLUME: number) -> nothing

> Changes the volume by VOLUME. Caps out at 100. 

(scratch block) `sound_setvolumeto`(VOLUME: number) -> nothing

> Sets the volume to VOLUME.

(scratch reporter) `sound_volume`() -> number

> Returns the volume [0, 100].

## Operators

(scratch reporter) `operator_mod`(NUM1: number, NUM2: number) -> number

> Modulus: NUM1 % NUM2

(scratch reporter) `operator_round`(NUM: number) -> number

> Returns the rounded NUM. 0.5 becomes 1, 0.4 becomes 0. 

(scratch reporter) `operator_join`(STRING1: string, STRING2: string) -> string

> Returns a STRING1 and STRING2 joined together.

(scratch reporter) `operator_letter_of`(LETTER: number, STRING: string) -> string

> Returns the LETTER(st/rd/th) letter of STRING.

(scratch reporter) `operator_length`(STRING: string) -> number

> Returns the length of STRING.

(scratch reporter) `operator_contains`(STRING1: string, STRING2: string) -> bool

> Returns if STRING1 contains STRING2.

(scratch reporter) `operator_mathop`(NUM: number, OPERATOR: operator) -> number

> Returns the mathematical operation applied by OPERATOR on NUM.  

## Events
(scratch event) `event_whenflagclicked`()

> Executes code when the green flag is clicked.

(scratch event) `event_whenkeypressed`(KEY_OPTION: keys)

> Executes code when a key specified is pressed. If the key is held down, it will run the code once. Then, after a delay, the event will execute code a few times per second. This mirrors typing behaviour. 

(scratch event) `event_whengreaterthan`(VALUE: number, WHENGREATERTHANMENU: string)

> Triggers an event when GREATERTHANMENU exceeds VALUE. GREATERTHANMENU expects ["LOUDNESS", "TIMER"] only.

(scratch event) `event_whenbroadcastreceived`(BROADCAST_OPTION: message)

> Executes code when the message BROADCAST_OPTION is sent. 

(scratch block) `event_broadcast`(BROADCAST_INPUT: message)

> Sends the message BROADCAST_INPUT

(scratch block) `event_broadcastandwait`(BROADCAST_INPUT: message)

> Sends the message BROADCAST_INPUT and yields until the code finishes executing. 

## Control
(scratch block) `control_wait`(DURATION: number) -> nothing

> Yields DURATION seconds. 

(scratch block) `control_wait_until`(CONDITION: boolean) -> nothing

> Waits until the given CONDITION is true. 

(scratch block) `control_stop`(STOP_OPTION: string) -> nothing

> Stops code from being executed instantly. STOP_OPTION must be one of: ["this script", "all", "other scripts in sprite"]. This block is used internally by the assembler for `return` statements. 

(scratch block) `

