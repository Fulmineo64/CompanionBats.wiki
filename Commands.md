The Companion bats mod adds 2 new commands that can be used by Operators level 2 and above: 
- batexp
- batclassexp

Both commands modify the Companion Bat's exp, in detail the first one changes the exp and the second one the class exp.

To use these commands correctly you will need a **Companion bat in item form in your main hand**.

*It won't work with the Bat Flute or an empty hand.*

The syntax of the commands themselves is pretty simple:

```
/batexp <Integer>
/batclassexp <Integer>
```

Example

```
/batexp 100
/batclassexp 50
```

These commands are validated through Brigadier, Mojang's command parser & dispatcher, so don't worry about messing up.

The minimum value for both commands is 1.

There's no maximum value, but the value for the exp is automatically capped to the maximum exp obtainable by level set.

