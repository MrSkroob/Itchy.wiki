A source file is any file with the `.itch` extension attached to it. It's expected that your project has the following file system:
```
Project Name/
    Sprite1/
        costumes/
        sounds/
        Sprite1.itch
    Stage/
        costumes/
        sounds/
        Stage.itch
```
There *must* be a stage "sprite" or your project will not compile. Sprites are case sensitive, but `stage` is not. It is expected that the source file matches the name of the sprite.

If that sounds too complicated, the compiler also supports compiling individual files. So it can compile something like `program.itch` directly.