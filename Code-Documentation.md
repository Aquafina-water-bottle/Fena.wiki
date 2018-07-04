Within each fena file, each mcfunction and dynamic utility should be documented.

**Rationale:**
* General documentation reasoning: Simply tells everyone what this thing actually does
* Tracking what the mcfunction is being used on is crutial for determining what it does
* Objectives and team names are limited to 16 characters, meaning most objectives and team names are made of very few characters
* * This makes documentation for these even more crutial because they are not self explanitory

# Mcfunction documentation
There should be comment above all mcfunctions to state its purpose and what entity it is being used as and at.
A mcfunction can be "used as" an entity through `execute as <entity> run function ...`.
Similarly, a mcfunction can be "used at" an entity through `execute at <entity> run function ...`.
If they are multi purpose (have different functions for different entities), say what it does for each entity.
However, most mcfunctions really shouldn't be multipurpose.

**Format:**
```
# <as|at|ast> <entity> OR arbitrary: description
!mfunc foobar:
    ...
```
* `as`: `execute as entity ...`
* `at`: `execute at entity ...`
* `ast`: `execute as entity at @s ...`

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


# Minecraft dynamic utilities documentation
Minecraft dynamic utilities (as defined by me for a lack of a better name) are objectives, teams and bossbars.
All of these should be initialized through their respective DynamicUtilityGroup.new() method.
Each multiline string automatically ignore comments, so documentation can be placed in said comments.

**Format:**
```
# objectives
# <entity> [(<calc_type>)]: description
_obj _ Display Name

# using states:
# <entity> (state): description
# 0: description of 0
# 1: description of 1
# 2: description of 2
# 3: description of 3
_obj _ Display Name

# teams
# <entity>: description
_team Display Name

# bossbars
# <entity>: description
_bb Display Name
```
* Note that calc_type is optional.
* Entities are the same format as stated above


# Code Documentation Keys
**`entity`**
* `players`: Any arbitrary player, whether they are in the game or not
* `host`: Any player with `g.host=1`
* `_stand`: The tag for `_stand` that an armor stand has when initializing an event
* `_*` (where `*` is for any string): Any specific tag that is used by the event
* `any`: Any arbitrary entity
* `arbitrary`: It does not matter who the mcfunction is being used on. It might not even be an entity (command block, gameLoopFunction).

**`calc_type`**
* `auto`: Automatically increments because the criteria is not dummy
* `boolean`: Holds 0 for false, and 1 for true
* * This may have additional description for what 0 and 1 specifically mean to clarify the description
* `state`: Holds defined integer for defined states
* * This should have additional description for what each state means


