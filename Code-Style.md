# General naming conventions
Pretty much everything that you can stylize should be in snake_case

**Rationale**
* Python generally uses snake case, and we are using python for lots of our events
* Minecraft likes to use snake case for most things
* * Examples: block names, entity names
* They generally seem to be moving towards more snake case 
* * Example: `happyVillager (1.12) -> happy_villager (1.13)`


# CommandGroup methods
Methods defined under the any objects that are inherited from `CommandGroup` has a `cmd_init` and `cmd_term`.

**Python method beginnings**
* `cmd_`: outputs multiple commands (returns str)
* `mfunc_`: outputs `!mfunc` declarations containing any number of commands (returns str).
* `cmd_input_` or `mfunc_input_`: should used inside a `!folder input:` block. (returns str)


# Prefixes
All objectives, teams, bossbars and tags should be prefixed specifically to the event that it was made for. All prefixes should be fully lowercase to match the snake_case coding style.

**Rationale**
* Prevents mixup between different events
* Makes it easy to identify where the objectives, teams, bossbars and tags come from

**Examples**
* Sand tomb: `st`
* Block hunt Has Daa: `bh_hd`


## Special prefixes:
### `g`: Global usage
These can be used by any event or system arbitrarily.
Any global prefixes for minecraft dynamic utilities (objectives, teams, bossbars) should only be initialized, terminated and documented in `floo_network/src/main.fena`.

**Examples**
* `g.host` as boolean objective to specify whether they are a host or not.
* `g.sa` as an objective where a score of 1 means you are in the region for the event
* `g.x` as an objective to display the x coordinate

### `gp`: Global python usage
These can be used by any event or system arbitrarily. However, the restriction is that they should only be invoked through python methods.
Similarly to global prefixes, any minecraft dynamic utility with global python prefixes are defined under `floo_network/src/main.fena`.

**Examples**
* `gp.tp`: objective to teleport players to a certain event using an the event's id
* `gp.sp`: objective to set player's spawmpoints to a certain event using the event's id

### `gr`: Global ranks
These can be used by any event or system arbitrarily, similarly to a regular global prefix.
The only difference is that this defines a boolean value for a rank.
Similarly to global prefixes, any minecraft dynamic utility with global python prefixes are defined under `floo_network/src/main.fena`.

**Examples**
* `gr.ec`: objective to specify whether a member is an EC or not
* `gr.apps`: objective to specify whether a member is in APPS or not



