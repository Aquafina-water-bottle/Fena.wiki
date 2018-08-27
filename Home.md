This is a minecraft preprocessor language for 1.12 that harnesses the power of (a slightly different format of) pyexpander and
command shortcuts to allow for less verbose commands and near-backwards compatability to 1.13.
Ultimately, this preprocessor aims to make minecraft commands more readable and generally nicer to work with.
There is a separate python library found [here](https://gitlab.com/ego-mc-events/EdgeGamers-Events) (under lib) to assist your command needs,
with documentation for that under "Library Overview" on the sidebar.

**In general:**
* It is just easier to show what this preprocessor does with [[a few examples|Examples]].
* If all goes well, installing should be a simple, three to four command line process [[found here|Installation]].
* The main purpose of this language is to support the Minecraft events server for EdgeGamers Organization.
* A 1.13 version will soon (I say "soon" loosely because uni is comming up) be supported with a very similar language syntax.


## What this is not
This is NOT a preprocessor that works with "minecraft logic", so there is nothing like `if (@e[tag=condition]): some commands`.
Instead, this works with actual python language logic, so there is `if some_int == 5: return "some_int is equal to 5"`.

This is NOT a preprocessor that has built in "magic", so you can't pull out random functions like `raycast(selector, max_dist)`.
All functions must be hard coded in some existing python library, or put into the script itself.
Therefore, any "magic" can actually be easily analyzed, and said functions or classes should have proper documentation.

**Rationale:**
* Both of the above are how they are because "magic" implies overhead
* Especially for minecraft commands, there should be as little overhead as possible
* It is generally difficult to see what they actually do because they are literally built in the language
* It is much easier to see what something does if they are simply provided in an external library, where you can specifically see the code behind it.


