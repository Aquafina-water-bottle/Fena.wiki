Through command line, you can run `fena.py <your_file_name>` in command line. For general help, enter `fena.py -h`.

# Command line arguments
```
$ fena.py -h
Fena: semantic_version=7.0.0, public_version=0.4.0-ALPHA
usage: fena.py [-h] [-c] [-d] file_name [output_path]

positional arguments:
file_name    main fena file
output_path  the directory in which all mcfunctions will be created, with
             the default being 'functions/fena'

optional arguments:
  -h, --help   show this help message and exit
  -c, --clean  removes all mcfunction files inside the output directory
  -d, --debug  puts say commands at the front of each mcfunction to show who
               is running it
```

## `[output_path]`
This is an optional argument to specify where any mcfunctions will be actually outputted.
For 1.12, if an output path is specified, it is expected that a directory called "functions" exists somewhere above the output path.

## `-d, --debug`
Enabling debug mode simply puts a say command at the top of each mcfunction that enables it.
See [below](#mfunc) on how to disable debug mode for a specific function.

## `-c, --clean`
This removes any files ending with ".mcfunction".
This does not recursively remove mcfunctions.
Instead, this takes all of the directory paths of each created mcfunction file, and removes all mcfunctions in those directories.
For example, given the following file structure:

```
fena:
 L upper_module:
    L created.mcfunction
    L unaffected_module:
       L unaffected.mcfunction
    L affected_module:
       L affected.mcfunction
```

If fena.py creates functions inside the folders `fena/upper_module` and `fena/upper_module/affected_module`, both `created.mcfunction` and `affected.mcfunction` will be deleted.
However, `unaffected.mcfunction` will not be deleted.


# General syntax
```
# Comments are defined here
# There are no in-line comments.
say For example, # this is not a comment.

# Rationale:
# - Group tags are being introduced in 1.13, and it will be extremely difficult
#   to determine when something is a comment or a group tag.
```


# Statements
Statements are anything starting with
So far, there are only three statements to work with in 1.12.

## `!set`
pass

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


# Commands and their shortcuts
pass


# Other random info
* A bad grammar for the entire language can be found [here](../blob/fenalib/parser.py)
* Debug files can be found under `site-packages/fenalib/log` for the three layers of preprocessing
* Pyexpander documentation can be found [here](http://pyexpander.sourceforge.net/reference-expander.html)

