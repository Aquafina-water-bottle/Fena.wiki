Statements are anything starting with an exclamation mark.
So far, there are only three statements to work with in 1.12.

## `!set`
This sets certain variables that act like an in file config.
The two options are `constobj` and `prefix`.

**`prefix`**
This is used to define the prefix for scoreboard objectives, teams, and tags.
All three have their associated shortcuts, and for the prefix to apply you MUST use the shortcuts.

**`constobj`**
This is used to define the constant number objective, where a fake player name as a number maps to the exact same number as a value.
For example, an example command to set the number for the objective is `scoreboard players set 1 <constobj> 1`.
This is used for the shortcuts

**Examples**

**Rationale:**
All three have their associated shortcuts, and for the prefix to apply you MUST use the shortcuts.


## `!mfunc`
```
# fena.py -d test_mfunc.fena

# This defines a mcfunction of the given name.
# in this case, this will create `hello.mcfunction`.
!mfunc hello:
    say hello

# If you want, a literal string can be used
# A literal string was originally there to define a full path, but this is NOT supported for this version of Fena.
# A full path should only be supported for the 1.13 version of Fena.
!mfunc "hello2":
    say hello2

# As said above, if the debug mode is enabled, this option removes the debug command from this function
!mfunc without_debug debug=false
    say no debug
```

turns to

```
/functions/fena/hello.mcfunction
    say debug mode: running hello
    say hello

/functions/fena/hello2.mcfunction
    say debug mode: running hello2
    say hello2

/functions/fena/without_debug.mcfunction
    say no debug

```

## `!folder`
pass


