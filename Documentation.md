# WORK IN PROGRESS

### Table of Contents
* [**Formatting**](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#formatting)
* * [General](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#general)
* * [Skipping Lines](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#skipping-lines)
* * [Comments & Comment Blocks](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#comments--comment-blocks)

* [**Primary Statements**](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#primary-statements)
* * [Array](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#array)
* * [Split](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#split)
* * [Define](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#define)
* * [Functions](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#functions)
* * [Function Calls](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#function-calls)
* * [Import](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#import)
* * [Options](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#options)
* * [Unassign](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#unassign)
* * [If](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#if)
* * [Loop](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#loop)
* * [Use](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#use)
* * [Group](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#group)
* * [Conditional](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#conditional)
* * [MFunc](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#mfunc)
* [**Secondary Statements**](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#secondary-statements)
* * [calc](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#calc)
* * [Sin & Cos & Tan](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#sin--cos--tan)
* * [Converting between int and double](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#int-and-double)
* [**Shared Characteristics for Variables**](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#shared-characteristics-for-variables)
* * [Parameters](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#parameters)
* * [Coordinate Parameters](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#coordinate-parameters)
* * [Visibility](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#visibility)
* * [Activate](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#activate)
* * [Null](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#null)
* [**Shortcuts**](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#shortcuts)
* * [Execute Shortcuts](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#execute-shortcuts)
* * [Function Shortcuts](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#function-shortcuts)
* * [Scoreboard Shortcuts](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#scoreboard-shortcuts)
* * [Selector Shortcuts](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#selector-shortcuts)
* [**Config**](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#config)
* * [importLibraryPath](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#importlibrarypath)
* * [preventServerKick](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#preventserverkick)
* * [serverPlugins & serverOverrideArray](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#serverplugins-and-serveroverridearray)
* * [groupSuffixPulse & groupSuffixRepeating](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#groupsuffixpulse--groupsuffixrepeating)
* * [RCON (rconEnable, rconFunction, etc.)](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#rcon-rconenable-rconfunction-etc)
* * [minecraftCommandsArray](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#minecraftcommandsarray)
* * [blockArray](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#blockarray)
* * [selectorArray](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#selectorarray)
* * [targetSelectorArray](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#targetselectorarray)
* [**Other**](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#other)
* * [Naming conventions](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#naming-conventions)
* * [Group Coordinates](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#group-coordinates)
* * [Number Precision](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#number-precision)


# Formatting
Similar to Python, this language is dependent on specific formatting. You can't just have everything on one line.

[**Up**](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#table-of-contents)

## General
For each primary statement that consists of more than one line, an additional tab space is required after it. To end the statement, remove the tab space and keep writing from then on.
Primary statements are formatted in one of the following three ways:
1. 'NAME' proceeded with ':' (meaning no arguments are required)
2. 'NAME' proceeded with '{Arguments}' (meaning it is a single line statement, and no additional tabulation is required)
3. 'NAME' proceeded with '{Arguments}:' (meaning it is a multi line statement, and future tabulation is required)

[**Up**](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#table-of-contents)

## Skipping Lines
Sometimes, commands such as 'tellraw' and 'summon' can take up too much horizontal space. Luckily, there's a way to prevent that.
* Anything between `/*` and `*/` will be parsed as one line.
* * These must be put at the beginning of a line
* * Anything to the right of these characters will be skipped while compiling, so the code must be between them.
* * Any whitespace to the right of all the lines except the first line will be removed
* * Instead of having to type `*/` and `/*` immediately if there are multiple long commands, `-/-` can be used instead.
* * This will be immediately parsed as one line. Even if you put any primary statements such as 'LOOP {1 3 + 1}:' within it, that will be shoved into that singular line.

**Example**
```
/*
///	Stealth (Green)
	summon ArmorStand -58.6 17.75 433.5 
	{Tags:["RREntity","RRDisplayStand"],
	DisabledSlots:2096896,
	NoGravity:1,
	NoBasePlate:1,
	ShowArms:1,
	Small:0,
	Invulnerable:1,
	PersistenceRequired:1,
	Invisible:0,
	Rotation:[90f,0f],
	Pose:{
		Body:[0f,0f,0f],
		Head:[5f,0f,0f],
		LeftArm:[40f,0f,0f],
		RightArm:[-50f,0f,0f],
		LeftLeg:[-40f,0f,0f],
		RightLeg:[60f,0f,0f]
		},
	ArmorItems:
	[
		{},
		{},
		{},
		{id:wool,Count:1,Damage:5}
	],
	HandItems:
	[
		{id:redstone_block,Count:1b,tag:{ench:[{id:0,lvl:1}]}},
		{id:firework_charge,Count:1,tag:{ench:[{id:0,lvl:1}]}}
	]
	}

-/-

///	Warrior (Green)
	summon ArmorStand -64.5 17.0 436.5 
	{Tags:["RREntity","RRDisplayStand"],
	DisabledSlots:2096896,
	Marker:1,
	NoGravity:1,
	NoBasePlate:1,
	ShowArms:1,
	Small:0,
	Invulnerable:1,
	PersistenceRequired:1,
	Invisible:0,
	Rotation:[180f,0f],
	Pose:{
		Body:[0f,0f,0f],
		Head:[0f,0f,0f],
		LeftArm:[0f,20f,0f],
		RightArm:[-50f,0f,0f],
		LeftLeg:[0f,0f,-5f],
		RightLeg:[0f,0f,5f]
		},
	ArmorItems:
	[
		{id:chainmail_boots,Count:1},
		{id:chainmail_leggings,Count:1},
		{id:iron_chestplate,Count:1},
		{id:iron_helmet,Count:1}
	],
	HandItems:
	[
		{id:iron_sword,Count:1b},
		{id:shield,Count:1,tag:{BlockEntityTag:{Patterns:[],Base:10}},Damage:10s}
	]
	}
*/


///	will be parsed as the following
summon ArmorStand -58.6 17.75 433.5 {Tags:["RREntity","RRDisplayStand"],DisabledSlots:2096896,NoGravity:1,NoBasePlate:1,ShowArms:1,Small:0,Invulnerable:1,PersistenceRequired:1,Invisible:0,Rotation:[90f,0f],Pose:{Body:[0f,0f,0f],Head:[5f,0f,0f],LeftArm:[40f,0f,0f],RightArm:[-50f,0f,0f],LeftLeg:[-40f,0f,0f],RightLeg:[60f,0f,0f]},ArmorItems:[{},{},{},{id:wool,Count:1,Damage:5}],HandItems:[{id:redstone_block,Count:1b,tag:{ench:[{id:0,lvl:1}]}},{id:firework_charge,Count:1,tag:{ench:[{id:0,lvl:1}]}}]}

summon ArmorStand -64.5 17.0 436.5 {Tags:["RREntity","RRDisplayStand"],DisabledSlots:2096896,Marker:1,NoGravity:1,NoBasePlate:1,ShowArms:1,Small:0,Invulnerable:1,PersistenceRequired:1,Invisible:0,Rotation:[180f,0f],Pose:{Body:[0f,0f,0f],Head:[0f,0f,0f],LeftArm:[0f,20f,0f],RightArm:[-50f,0f,0f],LeftLeg:[0f,0f,-5f],RightLeg:[0f,0f,5f]},ArmorItems:[{id:chainmail_boots,Count:1},{id:chainmail_leggings,Count:1},{id:iron_chestplate,Count:1},{id:iron_helmet,Count:1}],HandItems:[{id:iron_sword,Count:1b},{id:shield,Count:1,tag:{BlockEntityTag:{Patterns:[],Base:10}},Damage:10s}]}
```

* Another option to skip lines is to put `;` at the end of a line to skip the current line
* * Unlike the previous method, this will only be parsed once the GROUPs and MFUNCs are parsed
* * This essentially reduces its purpose to support 'LOOP' to iterate through multiple numbers or elements while maintaining it to be on the same line
* * Any whitespace to the right of all the lines except the first line will be removed (like always)

**Example**
```
LOOP {1 10 + 1}:
	IF {|0| = 1}:
		say |0| ;
	IF {|0| > 1}:
		|0| ;
		
/// returns the following
say 1 2 3 4 5 6 7 8 9 10
```

[**Up**](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#table-of-contents)

## Comments & Comment Blocks
Obviously, comments are really useful. Here's how they're used:
* All empty lines (including lines filled with only whitespace) will be removed while compiling
* Comments (formatted by adding `//` in the beginning of a line) will be removed while compiling
* * Comments cannot be put after the beginning of a line (eg. `say 2 // test comment` does not work)
* Comment blocks (formatted by putting lines of code between `//=` and `=//`) will be removed while compiling
* * Similarly to comments, `//=` and `=//` must be placed at the beginning of a line for it to be detected. Putting any of those at an end of a line will render itself useless.

[**Up**](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#table-of-contents)

# Primary Statements
These are the statements that have to be used at the beginning of a line, like `DEF` and `ARRAY`. Similar to how Minecraft displays their command usage, anything within `<` and `>` will be required and anything within `[` and `]` will be optional. Generally, the beginning optional arguments can be switched around, but the following shows the recommended order of said arguments.

These primary statements can be further broken down into 3 groups: Variables (Array thru Unassign), Control flow (If thru Use) and Commands (Cond thru MFunc).

[**Up**](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#table-of-contents)

## Array
The main purpose of arrays are to hold and store large amounts of information while being easy to access. So far, these arrays cannot be changed, they can only be deleted and added back.

**Syntax (Regular)**
```
ARRAY {[GLOBAL] [COORDS|TELE] [ACTIVATE <Name>] <Name>}:
	element 1
	element 2
	element 3
```

**Syntax (2D)**
```
ARRAY {[GLOBAL|null] [COORDS|TELE] <Name>}:
	{
		element 1
		element 2
		element 3
	} {
		element 4
		element 5
		element 6
	}
```

What 'GLOBAL' does: (hop to)
What 'COORDS' does: (hop to)
What 'ACTIVATE' does: (hop to)

**Usage (Regular)**
```
///	Gets the 4th element in a normal array
Arr_Name[3]
	
///	Returns the entire array in a list format separated by ';'
Arr_Name[S]
	
///	Returns the length of the array
Arr_Name[L]
	
///	Returns the length of the array subtracted by one
Arr_Name[-1]
```

**Usage (2D)**
```
///	Gets the 5th element in the 4th array
Arr_Name[3][4]

///	Returns 'Returns array #4 in a list format separated by ';'
Arr_Name[3][S]

///	Returns the length of the given array within the 2D array
Arr_Name[3][L]

///	Returns the length of the given array within the 2D array subtracted by one
Arr_Name[3][-1]

///	Returns the number of elements within all arrays
Arr_Name[L][L]

///	Returns the number of arrays within the 2D array
Arr_Name[L]

///	Returns the number of arrays within the 2D array subtracted by one
Arr_Name[-1]
```

**Example**
```
ARRAY {COORDS Arr_Name}:
	-62.43 14 421.6
	-64.43 14 421.6
	-66.43 14 421.6
	-68.43 14 421.6
	-68.4 14 415.6
	-66.4 14 415.6
	-64.4 14 415.6
	
///	Gets '-68.43 14 421.6'
say Arr_Name[3]

///	Gets '-62.43 14 421.6;-64.43 14 421.6;-66.43 14 421.6;-68.43 14 421.6;-68.4 14 415.6;-66.4 14 415.6;-64.4 14 415.6'
say Arr_Name[S]

///	Gets '7'
say Arr_Name[L]


ARRAY {GLOBAL Arr_Test}:
	{
		element1
		element2
		element3
	} {
		element1_1
		NULL
		element1_3
	}

///	Gets 'element1_3'
say Arr_Test[1][2]

///	Returns 'element1_1;;element1_3'
say Arr_Test[1][S]

///	Returns '3'
say Arr_Test[0][L]

///	Returns '6'
say Arr_Test[L][L]

///	Returns '2'
say Arr_Test[L]
```

[**Up**](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#table-of-contents)

## Split
**Syntax**
```
SPLIT {<Array_Name> <String>} {Split_String} [{Split_String_2} etc...]
```

[**Up**](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#table-of-contents)

## Define
Definitions are mainly used to store information and/or shorten sequences of text that have to be repeatedly typed out.

**Syntax**
```
DEF [GLOBAL] [COORDS|TELE] <Name> <NULL|Literally_Anything>
```

What 'GLOBAL' does: (hop to)
What 'COORDS' does: (hop to)

**Example**
```
DEF GLOBAL $Duration$ Duration:2147483647
summon area_effect_cloud ~ ~ ~ {$Duration$,Tags:["RREntity","RRTimer"]}

///	returns to the following:
summon area_effect_cloud ~ ~ ~ {Duration:2147483647,Tags:["RREntity","RRTimer"]}
```

[**Up**](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#table-of-contents)

## Functions
Functions are essentially a way of typing out 'copy/paste'. This part is the 'copy' end of the 'copy/paste'.

**Syntax**
```
FUNC {[GLOBAL] [ACTIVATE <Another_Name>] <Name>}:
	literally
	anything
	can
	go
	here
```

What 'GLOBAL' does: (hop to)
What 'ACTIVATE' does: (hop to)

[**Up**](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#table-of-contents)

## Function Calls
Whenever functions are called, it just plops the block of code down according to the function name.

**Syntax**
```
CALL {Function_Name}
CALL {Function_Name, Another_Function(Parameters;can;be;put;here), [etc.]}

OR

Function_Name
Another_Function(Any;number;of;parameters)
```

[**Up**](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#table-of-contents)

## Import
This is similar to functions, as it copies and pastes whatever CCU file(s) you give it. Under the CCU library, it contains random functions, definitions and arrays that could be useful to use while programming.

**Syntax**
```
IMPORT {[LIBRARY|WITHIN] [GETDIR] [GETCOORDS (Currently unimplemented)] <File name or directory>}
```
[**Up**](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#table-of-contents)

## Options
This is essentially the mini-config file for each specific document. It controls the command block layout, the file output and the default function path to write the mcfunction files.

**Syntax**
```
OPTIONS:
	[blockOption <Block> [Data]]
	[coordsOption <Coordinates>]
	[styleOption <+X|-X|+Z|-Z> <Integer>]
	[parseOption <true|false>]
	[commandOption <true|false>]
	[combinerOption <true|false>]
	[filePathFuncOption <Directory>]
	[keepCoordsOption <true|false>]
```

* `blockOption` is what block type all the command block groups will be
* * Defaults to `air 0`
* `coordsOption` is the corner of each block groups, and can be relative
* * If they are relative, coordinates directed at groups will not work in mcfunction files
* * Defaults to `~5 ~5 ~5`
* `styleOption` contains 2 parts, one on the horizontal direction and the other on the vertical height
* * Defaults to `+X 16`
* `parseOption` is whether or not it outputs the '_parsed.txt' file
* * Defaults to `true`
* `commandOption` is whether or not it outputs the '_cmd.txt' file
* * Defaults to `true`
* `combinerOption` is whether or not it outputs the '_combiner' file
* * Defaults to `true`
* `filePathFuncOption` is the file path to where all the mcfunction files will be stored from this document
* * Defaults to `null`
* `keepCoordsOption` is useless at the moment and might get removed so that's that
* * Defaults to `who cares`

[**Up**](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#table-of-contents)

## Unassign
This removes any given variable you give it.

**Syntax**
```
UNASSIGN {[GLOBAL] <ARRAY|DEF|FUNC> <Array_Name|Define_Name|Func_Name>}
```

[**Up**](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#table-of-contents)

## If
This allows for easy comparison between either strings or numbers. Note that anything within <Number> can be a calculation for another number. Imagine there's an imaginary `CALC()` encapsulating <Number>.

**Syntax**
```
IF {<String> < = | != > <String>}:
	say code block when true
IF {<Number> < = | != | >= | <= | > | < > <Number>}:
	say code block when true

```

[**Up**](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#table-of-contents)

## Loop
This is essentially a for loop, either iterating through a list of strings or a set of numbers.

**Syntax**
```
LOOP {<Beginning Number> <Ending Number> < + | - | * | / | ^ > <Incrementing Number>}:
	say |0|

LOOP {String1;String2;[etc..]}:
	say |0|
```

[**Up**](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#table-of-contents)

## Use
Use adds a certain bit of text at the beginning or at the end of the given lines. Whether it also adds a space or not will be determined whether `NOSPACE` exists. This normally defaults to `BEG`.

**Syntax**
```
USE {[BEG|END] [NOSPACE] <String>}:
	line 1
	line 2
```

[**Up**](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#table-of-contents)

## Group
This is the main method of organizing commands within command blocks. All commands that you want to put into a singular group should be encapsulated by this.

**Syntax**
```
GROUP {[PULSE|CLOCK] [BLOCK <Block> [Data]] <Group Name>}:
	command 1
	command 2
```

`BLOCK` is used to override `blockOption` within the `OPTIONS` encapsulation. For example, if you want to activate only 2 groups when put into the world, they can be set as redstone blocks.

[**Up**](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#table-of-contents)

## Conditional
This is just to make the command blocks within it conditional command blocks. Obviously, this wouldn't work if it's found with `MFUNC`.

**Syntax**
```
COND:
	command 1
	command 2
```

[**Up**](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#table-of-contents)

## MFunc
This is the main method of organizing commands within mcfunction files. All commands you want to put into a singular mcfunction file should be encapsulated by this.

**Syntax**
```
MFUNC {[BRANCH <File Path>] <File name> [NickName]}:
	command 1
	command 2
```

`BRANCH` is used to give this a visual organization look, as any `MFUNC` statement within the `MFUNC BRANCH` statement will also have the file path added to the back of the file name. If there are more `BRANCH` statements within it, all preceeding file paths will be added to the back of the file name.

# Secondary Statements
[Insert stuff here]

[**Up**](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#table-of-contents)

## Calc
[Insert stuff here]

[**Up**](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#table-of-contents)

## Sin & Cos & Tan
[Insert stuff here]

[**Up**](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#table-of-contents)

## Int and Double
[Insert stuff here]

[**Up**](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#table-of-contents)

# Shared Characteristics for Variables
[Insert stuff here]

[**Up**](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#table-of-contents)

## Parameters
[Insert stuff here]

[**Up**](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#table-of-contents)

## Coordinate Parameters
[Insert stuff here]

[**Up**](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#table-of-contents)

## Visibility
[Insert stuff here]

[**Up**](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#table-of-contents)

## Activate
[Insert stuff here]

[**Up**](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#table-of-contents)

## Null
[Insert stuff here]

[**Up**](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#table-of-contents)

# Shortcuts
[Insert stuff here]

[**Up**](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#table-of-contents)

## Execute Shortcuts
[Insert stuff here]

[**Up**](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#table-of-contents)

## Function Shortcuts
[Insert stuff here]

[**Up**](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#table-of-contents)

## Scoreboard Shortcuts
[Insert stuff here]

[**Up**](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#table-of-contents)

## Selector Shortcuts
[Insert stuff here]

[**Up**](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#table-of-contents)

# Config
[Insert stuff here]

[**Up**](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#table-of-contents)

## importLibraryPath
[Insert stuff here]

[**Up**](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#table-of-contents)

## preventServerKick
[Insert stuff here]

[**Up**](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#table-of-contents)

## serverPlugins and serverOverrideArray
[Insert stuff here]

[**Up**](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#table-of-contents)

## groupSuffixPulse & groupSuffixRepeating
[Insert stuff here]

[**Up**](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#table-of-contents)

## RCON (rconEnable, rconFunction, etc.)
[Insert stuff here]

[**Up**](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#table-of-contents)

## minecraftCommandsArray
[Insert stuff here]

[**Up**](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#table-of-contents)

## blockArray
[Insert stuff here]

[**Up**](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#table-of-contents)

## selectorArray
[Insert stuff here]

[**Up**](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#table-of-contents)

## targetSelectorArray
[Insert stuff here]

[**Up**](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#table-of-contents)

# Other
[Insert stuff here]

[**Up**](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#table-of-contents)

## Naming conventions
[Insert stuff here]

[**Up**](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#table-of-contents)

## Group Coordinates
[Insert stuff here]

[**Up**](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#table-of-contents)

## Number Precision
[Insert stuff here]

[**Up**](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#table-of-contents)