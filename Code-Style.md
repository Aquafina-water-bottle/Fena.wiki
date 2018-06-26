# General naming conventions
Pretty much everything that you can stylize should be in snake_case

**Rationale:**
* Python generally uses snake case, and we are using python for lots of our events
* Minecraft likes to use snake case for most things
* * Examples: block names, entity names
* They generally seem to be moving towards more snake case 
* * Example: `happyVillager (1.12) -> happy_villager (1.13)`


# Mcfunction documentation
There should be comment above all mcfunctions to state its purpose and what entity it is being used as and at.
A mcfunction can be "used as" an entity through `execute as <entity> run function ...`.
Similarly, a mcfunction can be "used at" an entity through `execute at <entity> run function ...`.
If they are multi purpose (have different functions for different entities), say what it does for each entity.
However, most mcfunctions really shouldn't be multipurpose.

**Rationale:**
* General documentation reasoning: Simply tells everyone what this mcfunction actually does
* Tracking what the mcfunction is being used on 

**Format:**
```
# <as|at|ast> <entity>: description
!mfunc foobar:
    ...
```
* `as`: `execute as entity ...`
* `at`: `execute at entity ...`
* `ast`: `execute as entity at @s ...`

**Entity examples:**
* `players`: Any arbitrary player, whether they are in the game or not
* `host`: Any player with `g.host=1`
* `_stand`: The tag for `_stand` that an armor stand has when initializing an event
* `_*` (where `*` is for any string): Any specific tag that is used by the event
* `any`: Any arbitrary entity
* `arbitrary`: It does not matter who the mcfunction is being used on. It might not even be an entity. 
* * Examples: gamerule gameLoopFunction, command block

**Examples:**
```
# as players: Clear their inventory after any round
!mfunc reset_player_after_round:
    item @s - *

# as _stand: Count the number of players
# as players: Gives an extra extra speed boost if player num <= 4
!mfunc count_players:
    result(_cl @s) if(@a)
    effect @s[type=player,_cl=..4] + $(Effects.SPEED) 1 0 true

# at players: Heals players around them
# Note that players extremely close to this player will not be healed
!mfunc heal_others_around:
    effect @a[dist=0.1..] + $(Effects.HEALTH) 1 0 true

# ast players: Heals themselves if they are under a coal block
!mfunc heal_others:
    ifblock(~ ~-1 ~ coal_block) effect @s + $(Effects.HEALTH) 1 0 true
```


## Common mcfunctions
There are plenty of mcfunctions that appear in most, if not all events. These mcfunctions MUST have the entity usage as specified below.

**Mcfunctions that MUST be in every event:**
* `!mfunc init:` The main initialization function used on the host
* `!mfunc main:` The main repeating function used on arbitrary
* `!mfunc term:` The main termination function used on arbitrary

**Commonly used mcfunctions:**
* `!mfunc book:` The function to give a book, used on players
* `!mfunc input/*:` The function to input something to the system, used on the host by the host
* * This is generally ran as options through the book
* * These should be the only functions used by the host, apart from `!mfunc init` and `!mfunc term`


# Prefixes
All objectives, teams, bossbars and tags should be prefixed specifically to the event that it was made for. All prefixes should be fully lowercase to match the snake_case coding style.

**Rationale:**
* Prevents mixup between different events
* Makes it easy to identify where the objectives, teams, bossbars and tags come from

**Examples:**
* Sand tomb: `st`
* Block hunt Has Daa: `bh_hd`


## Special prefixes:
### `g`: Global usage
These can be used by any event or system arbitrarily.
Any global prefixes for minecraft dynamic utilities (objectives, teams, bossbars) should only be initialized, terminated and documented in `floo_network/src/main.fena`.

**Examples:**
* `g.sa` as an objective where a score of 1 means you are in the region for the event
* `g.x` as an objective to display the x coordinate

### `gp`: Global python usage
These can be used by any event or system arbitrarily. However, the restriction is that they should only be invoked through python methods.
Similarly to global prefixes, any minecraft dynamic utility with global python prefixes are defined under `floo_network/src/main.fena`.

**Examples:**
* `gp.tp`: objective to teleport players to a certain event using an the event's id
* `gp.sp`: objective to set player's spawmpoints to a certain event using the event's id


