# Making Events
This will be a high level documentation of how to use templates and `make.py`.
Any [[command line|Terminology#command-line]] arguments should be documented inside the `make.py` script, along with `make.py --help`.

# `fena.py`
`fena.py` is the main file that comes with `pip install fena`.
This can be ran simply by typing `fena.py` in [[command line|Terminology#command-line]] as your first argument.

This file is not very extensible by design in terms of how many different files it can compile.

**Rationale:**
* Its main purpose is simply to compile one file and output it in some other area, with some additional command line arguments
* Each environment for mcfunctions will likely be drastically different
* Therefore, compiling multiple fena files will likely require external scripts to make sure all are compiled correctly.


# `make.py`
This allows you to automatically update project libraries, build multiple projects or create templates in one easy command.

## `make.py lib`
This fully updates the library folder for a certain project folder.
It does this by literally removing any existing lib folder in the project, and copying the main lib folder into the project folder.
The main lib folder is the folder named `lib` in the highest level folder (along with `functions`, `templates` and `scripts`).

**Examples:**
* `make.py lib anvil_drop`
* `make.py lib sand_tomb the_pit_3` (multiple arguments)
* `make.py lib all`

## `make.py template`
This simply creates any specified template.
The tmeplates are defined under the main `templates` folder.
All this does is copy the files under the template folder into `{project_name}/src`, and makes the library for said project.

**Examples:**
* `make.py template project anvil_drop`
* `make.py template blockhunt hasdaa`

## `make.py build`
This is a utility geared to building all events under a subdirectory, so you don't have to manually compile each file.
If you want to build just one file, `fena.py` can be used 

**Examples:**
* `../../../make.py build all` when your [[cwd|Terminology#cwd]] is under `functions/ego/blockhunt` will re-compile all of the blockhunt maps.
* `../../make.py build anvil_drop and sand_tomb` when your cwd is under `functions/ego` will re-compile anvil_drop and sand_tomb

# Making Events
You can easily make certain events through the templates and editing some json / fena files.

## Prerequisite
1. Make you sure you have installed everything correctly

## Races
There are three general types of races:
* Checkpoint
* Lap
* Regular
  * Places (specify coordinates for each place for piston activation through redstone blocks)
  * Finish line (not yet implemented)

Making each race should follow a similar format:
0. Look at the [[prerequisites|Making-Events#prerequisite]]
1. Set your [[cwd|Terminology#cwd]] to the races directory `cd functions/ego/races`
2. Create the new template `../../../make.py template <template name> <race name>`
   * **Template Names:**
     * Checkpoint: `cp_race`
     * Lap: `lap_race`
     * Regular: `reg_race`
   * **Examples:**
     * `../../../make.py template cp_race dank_memes_race`
     * `../../../make.py template reg_race lol_race`
3. Modify the json file under `races/<race name>/src/main.json`
   * Comments for what fields should be under the json file will be under `races/<race name>/src/main.fena`
4. Add any additional commands as necessary
   * The most common additional commands are commands to actually open and close the race
     * Variables should be pre-defined in the `main.fena` along with comments
   * Checkpoint races in particular might have to be changed in order to properly teleport players
     * Without editing the main function, checkpoint races should have hay blocks underneath any place where the players should be teleported
       * These hay blocks must be pointing up/down
       * See salt race as an example


## Blockhunt
Each block hunt map is extremely standard, most of which have no additional commands.
1. Set your [[cwd|Terminology#cwd]] to the blockhunt directory `cd functions/ego/blockhunt`
2. Create the new template `../../../make.py template blockhunt <blockhunt name>`
3. Modify the json file under `blockhunt/<blockhunt name>/src/main.json`
   * Comments for what fields should be under the json file will be under `blockhunt/<blockhunt name>/src/main.fena`
4. Add all necessary blocks under `blockhunt/<blockhunt name>/src/main.json`
   * You can get the block states by looking at the correct block, going to the debug (F3) menu and see what states are showing to the right of the debug menu.
5. Add any additional commands as necessary
   * As said before, most blockhunt maps don't require additional commands, so this step shouldn't really be necessary


## Virus
Making a virus map should be extremely similar to blockhunt, since they quite literally use the same base library.
1. Set your [[cwd|Terminology#cwd]] to the virus directory `cd functions/ego/virus`
2. Create the new template `../../../make.py template virus <virus name>`
3. Modify the json file under `virus/<virus name>/src/main.json`
   * Comments for what fields should be under the json file will be under `virus/<virus name>/src/main.fena`
4. Add any additional commands as necessary
   * The most common additional commands are commands to actually open and close the doors to the virus arena
     * Variables should be pre-defined in the `main.fena` along with comments






