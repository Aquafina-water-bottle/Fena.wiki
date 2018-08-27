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
When this is NOT specified, this will automatically output all functions under `{cwd}/functions/fena/`, where `cwd` is the current working directory (where fena.py was ran).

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



