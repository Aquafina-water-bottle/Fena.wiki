**NOTE: This 1.12 section is a super incomplete tutorial that IS A WORK IN PROGRESS**

# Coordinate system, Blocks, Command blocks, NBT, Terminology
Currently, this is generally all memorization, which is why this is actually the boring stuff.
There is little application because just with these alone, there simply isn't much you can do.
All of the lessons following this will build on this knowledge, since this is a general overview.

Why am I teaching you coordinates (with coords being a shorthand), of all the fancy things I can be teaching you about minecraft commands, such as how to give effects or enchantments?
This is because coordinates are used much more often in a fundamental level.
This also allows me to introduce many different commands throughout the lesson since so many commands use coordinates.

## Contents
* Coordinate types:
* * Block Coordinates
* * Entity Coordinates
* * Entity Rotation Coordinates
* * Combining Entity and Block Coordinates
* Coordinate specification types:
* * Absolute
* * Relative
* NBT
* * Block NBT
* * Entity NBT
* Json syntax
* * Similarities and differences to NBT
* Application of NBT and Coordinates
* * Structure blocks
* Command blocks
* * Impulse
* * Repeating
* * Chain
* Command terminology
* * Preamble
* * Command
* * Command Name
* * Command Arguments
* * TODO check terminology.txt just in case
* Byte of Python
* Related Resourses

## Block Coordinates
> Book Section "1: Coordinates"

In general, if you know how discrete integer (numbers with no decimal places, or whole numbers) graphs work, then you know how this works.
The most basic concept of this is that each block has a unique set of three numbers: an X, Y and Z coordinate.
These coordinates are essentially numbers on a solid 3D grid, where they increase by one in the positive X, Y, Z directions and decrease by one in the negative X, Y, Z directions.
To have a literal minecraft representation of this, ensure the state is on "Block Coordinates", and then start it up.

There should be a particle effect that pops up in the middle of the grid, as well as a message above your hotbar that specifically says the coordinates of the block.
That specifically shows the center of the block.

> **Troubleshooting**
>
> If you have optifine, there are some particle effects that don't show up even when you force it through minecraft like I did.
> For this, you must go to TODO: options for particles

Notice that when you want to move it up once, you have to move it up one entire block space because a block cannot be part of two grid sections at once.
This is how it is a discrete integer.

Without having commands say the coordinates for you, you can actually use the debug (default key: F3) screen to see the coordinates of the first block you are facing.
TODO: Provide screenshot

> **Troubleshooting**
>
> In some cases, your screen might actually look like this: TODO reduced debug info.
> This could be because one of two reasons: The gamerule "reducedDebugInfo" is set to true, or the option in chat settings for having reduced debug info is set to true.
> To fix the gamerule, simply run `/gamerule reducedDebugInfo false`.
> To fix the chat setting options, do the following:
>
> `[ESC] -> "Chat Settings..." -> Switch "Reduced Debug Info" to "Off"`

> **Troubleshooting**
>
> It takes a while for eGO to actually register coordinates for some reason, but single player worlds should be fine.
> TODO explain more, test on different servers

### Example usage in commands
> Book Section "1.1: Example Block Coordinates"
`/setblock` uses block coordinates as their first argument.

Lets suppose I want open and close a Hunger Game-esque door as shown in front of you.
There are pistons underneath all the stair blocks that should be active before the game starts, and then inactive when the countdown stops and the game starts.
```
> TODO
```

TODO fill roof (stonebrick with slabs surrounding)
TODO remake room with fill commands (3)
TODO remake entire section with structure blocks

## Absolute Coordinates
What you saw above are **absolute coordinates**, because they have direct numeric values attached to them.

## Relative "Tilde" Coordinates
* offset
* combine to give "World Coordinates"

## Entity Coordinates
I've been avoiding the elephant in the room. What about those clearly non-integer X/Y/Z values in your debug screen right here in front of our very faces?
* TODO include screenshot
* why the big explanation: entity coordinates and block coordinates are very similar in nature, but are ultimately slightly different concepts
* f3 screen: XYZ

Entity Rotation Coordinates:
    - pass

Local "Caret" Coordinates:
    - pass

Combining Entity Coordinates and Block Coordinates
    - `/tp`: primarily accepts entity coordinates, but what does it do with integer values?
        - y is unaffected, x/z += 0.5
        - notice the teleport result when you teleport to an integer value
        Why am I saying all of this?
        This is because a common mistake that players make when exploring the coordinate system is by getting the position as an integer using the XYZ on the debug screen
            while always rounding down their numbers.
        By rounding down, I specifically mean something like "-0.9 -> 0", "-251.63 -> -251.0", "0.9 -> 0", and "251.63 -> 251".
        When you look at the block you are looking at, you realize that although the positive numbers are accurate, you must properly round down negative numbers! TODO screenshot
    - `/setblock`: primarily accepts block coordinates, but what does it do with decimal values?
        - 1.13: as expected, integer values are the exact same as its decimal counterpart
        - 1.12: floors down (0.9 -> 0, -0.1 -> -1) to the closest integer, unintuitive!!!
            - show gifs
            - if you plan on converting block coordinates to entity coordinates, actually summon entities at the corresponding spot

Introduction to NBT (Data) Tags:
    NBT specifically stands for "Numeric Binary Tag".
    This means when we talk about "NBT Tags", when directly translated, we are talking about "Numeric Binary Tag Tags".
    > Minecraft likes their tags, because there are [way too many different things](https://www.asdf.org) that share the same name with "tag".
    >
    > ![tag, tag, tag](https://i.imgur.com/dLsmOJI.png)

Application of Block Coordinates:
    - `/blockdata`
    - Structure blocks:
        - pass
    - Command Blocks:
        - pass
    pass
    - usage of structure blocks, setblock, fill
        - block syntax

Application of Entity Coordinates:
    - Rotation NBT Tag
    - Position NBT Tag

# Tl;dr
* Coords are simply a way to determine where an entity or block is within a 3d grid
* Absolute coords (`25`) are the true numerical value of where an entity or block is
* Relative coords (`~25`) defines a place relative to the selected position
* Local coordinates (`^25`) defines a place given the rotation of the selected entity


# Tutorial Specific Assignment
Let's make the minimum viable product of Anvil Drop.
To play this, you require two people: one person controlling the rate of anvils dropping, and one person playing in an arena.
Go to book section "Project" of your book to find the lamest arena of all time, and you can start from there.

# Byte of Python Pages
* TODO literally get the list of damn pages

> This version is essentially what EdgeGamers used to do before the days of full out advanced minecraft commands, except with worldedit.
> Literally what this means is that we did this before, so this essentially was put into use at one point and not completely useless.


Specific Assignments:
    Musical Breakaway:
        - pass
    Races:
        - ECR
    Duck Hunt:
        - Arrow Intile and setblocks
    Survival Games:
        - pass


