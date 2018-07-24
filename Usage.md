Through command line, you can run `fena.py <your_file_name>` in command line.
Without an output path, this simply puts all functions into `functions/fena/`.
For general help with command line arguments, enter `fena.py -h`.

# Hello World
Create a file called `hello_world.fena`.
Note that the fena language does not require the file extension to be .fena.
Copy the following code into the file:
```
!mfunc hello_world:
    tellraw @a {"text":"Hello world!"}
```
After, simply run `fena.py hello_world.fena` in command line, and you should get the following under mcfunctions/fena/hello_world.fena:
```
tellraw @a {"text":"Hello world!"}
```

# What is happening to my file?
Currently, this text is going through three layers of preprocessing.
The first layer is a pre-pyexpander script that transforms the specialized pyexpander syntax to true pyexpander syntax, and gets rid of empty and commented lines.
The second layer is actually pyexpander, which is simply a preprocessor that works with any given python code.
The third layer is Fena, which turns all the statements and command shortcuts into mcfunctions with minecraft commands.
To see all of the individual outputs from each preprocessor, see the [[debugging section|Debugging]].

For example,
```
# arbitrary: simply just spams the chat with some numbers.
!mfunc spam:
    $for(x in range(5)):
        say $(x)

    say spam
```
turns into the following from the pre-pyexpander script:
```
!mfunc spam:
    $for(x in range(5))
    say $(x)
    $endfor
    say spam
```
which turns into the following from pyexpander:
```
!mfunc spam:
    say 0
    say 1
    say 2
    say 3
    say 4
    say spam
```
which turns into the following mcfunction from Fena:
```
/functions/fena/spam.mcfunction
    say 0
    say 1
    say 2
    say 3
    say 4
    say spam
```

# General syntax
```
# Comments are defined here
# There are no in-line comments.
say For example, # this is not a comment.

# Rationale:
# - Group tags are being introduced in 1.13, and it will be extremely difficult
#   to determine when something is a comment or a group tag.
```

# Other random info
* A grammar for the entire Fena language can be found [here](../blob/fenalib/parser.py)
* * Note that this is extremely modified BNF??? TODO check
* Debug files can be found under `site-packages/fenalib/log` for the three layers of preprocessing
* * More info on this in the [[debugging|Debug]] section
* Pyexpander documentation can be found [here](http://pyexpander.sourceforge.net/reference-expander.html)

