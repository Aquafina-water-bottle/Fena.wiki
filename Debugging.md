There are plenty of debug files on hand if you are having troubles with Fena.
Similarly to accessing the config, you need to know the location of Fena.
Do `pip show fena` or `pip3 show fena` for the location, and then go to `fenalib/log`.
If you have used fena.py successfully at least once, there should be 4 files:

### `after_pre_pyexpander.txt`
* Shows the file after the first level of preprocessing after being ran through `fenalib/pre_pyexpander.py`
* It is now readable to the general pyexpander library

### `after_pyexpander.txt`
* Shows the file after pyexpander is ran through it
* The file should now be ready for the fena blocks and shortcuts

### `parsed_cmds.txt`
* Displays all parsed minecraft commands for each created mcfunction in this one text file
* Everything has been successfully ran if this file was updated

### `debug_info.log`
* This should spit out general logging information for:
* * Advancing to each token to get their type and location
* * Stating where the beginning and end of an indentation block is
* Note that whether creating this file or not should be togglable in a future version


# Common Errors
something something scoreboard error
* TODO

