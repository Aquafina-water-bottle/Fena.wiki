### Table of Contents
* [**Formatting**](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#formatting)
* * [General](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#general)
* * [Comments & Comment Blocks](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#comments--comment-blocks)
* * [Escaping](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#escaping)
* * [Combining Lines](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#combining-lines)

* [**Primary Statements**](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#primary-statements)
* * [Array](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#array)
* * [Set](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#set)
* * [Split](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#split)
* * [Define](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#define)
* * [Functions & Function Calls](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#functions--function-calls)
* * [Import](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#import)
* * [Options](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#options)
* * [Unassign](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#unassign)
* * [If & Else & Elif](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#if--else--elif)
* * [Loop](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#loop)
* * [Use](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#use)
* * [Group](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#group)
* * [Initialize & Finalize](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#initialize--finalize)
* * [Conditional](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#conditional)
* * [MFunc](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#mfunc)
* * [Print](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#print)
* * [Exit](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#exit)

* [**Secondary Statements**](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#secondary-statements)
* * [Parse](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#parse)
* * [Calc](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#calc)
* * [Integers and Decimals](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#int--dec)
* * [Math Functions](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#math-functions)

* [**Shared Characteristics for Variables**](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#shared-characteristics-for-variables)
* * [Number Parameters](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#number-parameters)
* * [Coordinate Parameters](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#coordinate-parameters)
* * [Visibility](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#visibility)
* * [Activate](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#activate)

* [**Shortcuts**](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#shortcuts)
* * [Selector Shortcuts](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#selector-shortcuts)
* * [Execute Shortcuts](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#execute-shortcuts)
* * [Scoreboard Shortcuts](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#scoreboard-shortcuts)
* * [Function Shortcuts](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#function-shortcuts)

* [**Config**](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#config)
* * [CCU Options](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#ccu-options)
* * [RCON Options](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#rcon-options)
* * [MC Options](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#mc-options)

* [**Troubleshooting**](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#config)
* * [Shortcuts](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#ccu-options)

* [**Other**](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#other)
* * [Naming conventions](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#naming-conventions)
* * [Group Coordinates](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#group-coordinates)
* * [Number Precision](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#number-precision)
* * [Limitations](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#limitations)
* * [The Future of CCU](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#the-future-of-ccu)


# Formatting
Some general information:
* The general formatting will be similar to python (aka this is mostly tab space and line dependent)
* All empty lines (including lines filled with only whitespace) will be removed while compiling
* All whitespace to the right of each line will be removed

[**Up**](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#table-of-contents)

## Comments & Comment Blocks
Obviously, comments are really useful. Here's how they're used:
* Comments are anything past `//`, and this can be placed anywhere
* Comment blocks, formatted by putting lines of code between `//=` and `=//`) will be removed while compiling
* * These must be put at the beginning of a line (ignoring whitespace)
* * Anything to the right of `//=` and `=//` will be also removed

**Example**
```
// say this is a comment
say this is a proper command // yet this is a comment
//= This
is a comment block
=// This is also removed
yet this is not removed
```

> #### Note for NPP Users
> There is special syntax highlighting for comments, but the syntax highlighting is only activated with `///`. 
> The reason why most, if not all comments in this documentation are with three backslashes are so they can activate that syntax highlighting if copied and pasted in NPP.

[**Up**](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#table-of-contents)

## Escaping
Escaping can be used anywhere. It's used for if you don't want literally anything to do whatever its orginal function was.
* Anything between \` will be escaped

**Example**
```
`//` not a comment
this will not `\`
combine any line
```

[**Up**](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#table-of-contents)

## Combining Lines
Sometimes, long commands such as 'tellraw' and 'summon' can take up too much horizontal space. Luckily, there's a way to spread everything out horizontally.
* Anything between `/*` and `*/` will be parsed as one line. (excluding comments)
* * These must be put at the beginning of a line (ignoring whitespace)
* * Any white space to the left of each line after the first line will be removed
* * Any white space to the right of each line after the first line will be combined
* * `-/-` can be used in between the `/*` and `*/` encapsulation to start a new line
* * This will be immediately parsed as one line. Any primary statements within it will be combined into that one line.

**Example**
```
/*
///	Stealth (Green)
	summon armor_stand -58.6 17.75 433.5 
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
	},ArmorItems:[
		{},
		{},
		{},
		{id:wool,Count:1,Damage:5}
	],HandItems:[
		{id:redstone_block,Count:1b,tag:{ench:[{id:0,lvl:1}]}},
		{id:firework_charge,Count:1,tag:{ench:[{id:0,lvl:1}]}}
	]}

-/-

///	Warrior (Green)
	summon armor_stand -64.5 17.0 436.5 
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
	},ArmorItems:[
		{id:chainmail_boots,Count:1},
		{id:chainmail_leggings,Count:1},
		{id:iron_chestplate,Count:1},
		{id:iron_helmet,Count:1}
	],HandItems:[
		{id:iron_sword,Count:1b},
		{id:shield,Count:1,tag:{BlockEntityTag:{Patterns:[],Base:10}},Damage:10s}
	]}
*/


///	will be parsed as the following (notice how all tab spaces after the first line are removed)
summon armor_stand -58.6 17.75 433.5 {Tags:["RREntity","RRDisplayStand"],DisabledSlots:2096896,NoGravity:1,NoBasePlate:1,ShowArms:1,Small:0,Invulnerable:1,PersistenceRequired:1,Invisible:0,Rotation:[90f,0f],Pose:{Body:[0f,0f,0f],Head:[5f,0f,0f],LeftArm:[40f,0f,0f],RightArm:[-50f,0f,0f],LeftLeg:[-40f,0f,0f],RightLeg:[60f,0f,0f]},ArmorItems:[{},{},{},{id:wool,Count:1,Damage:5}],HandItems:[{id:redstone_block,Count:1b,tag:{ench:[{id:0,lvl:1}]}},{id:firework_charge,Count:1,tag:{ench:[{id:0,lvl:1}]}}]}

summon armor_stand -64.5 17.0 436.5 {Tags:["RREntity","RRDisplayStand"],DisabledSlots:2096896,Marker:1,NoGravity:1,NoBasePlate:1,ShowArms:1,Small:0,Invulnerable:1,PersistenceRequired:1,Invisible:0,Rotation:[180f,0f],Pose:{Body:[0f,0f,0f],Head:[0f,0f,0f],LeftArm:[0f,20f,0f],RightArm:[-50f,0f,0f],LeftLeg:[0f,0f,-5f],RightLeg:[0f,0f,5f]},ArmorItems:[{id:chainmail_boots,Count:1},{id:chainmail_leggings,Count:1},{id:iron_chestplate,Count:1},{id:iron_helmet,Count:1}],HandItems:[{id:iron_sword,Count:1b},{id:shield,Count:1,tag:{BlockEntityTag:{Patterns:[],Base:10}},Damage:10s}]}
```

* If you want to just combine just a few lines, you can put `\` at the end of a line to combine the current line with the future line
* * Similarly to the previous one, this parses immediately

**Example**
```
@e[type=armor_stand,MMStand,MMgn>=1,MMgl=0,MMgc=3] tellraw @a[$SA$] \
		{"text":"","extra"[{"text":"Warning: ","color":"red","bold":"true"},{"text":"Please use guess 3.","color":"gold"}]}

///	will be parsed as the following
@e[type=ArmorStand,MMStand,MMgn>=1,MMgl=0,MMgc=3] tellraw @a[$SA$] {"text":"","extra"[{"text":"Warning: ","color":"red","bold":"true"},{"text":"Please use guess 3.","color":"gold"}]}
```

* Another option to combine lines is to put `;` at the end of a line to skip the current line
* * Unlike the previous methods, this will only combine lines once after everything around it is parsed
* * This essentially reduces its purpose to support 'LOOP' to iterate through multiple numbers / elements while keeping it on same line
* * Anything white space to the right of each line after the first line will be removed (like always)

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

# Primary Statements
These are the statements that have to be used at the beginning of a line, like `DEF` and `ARRAY`. Similar to how Minecraft displays their command usage, anything within `<` and `>` will be required and anything within `[` and `]` will be optional. Generally, the beginning keywords can be switched around, but the following shows the recommended order of said keywords.

[**Up**](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#table-of-contents)

## Array
The main purpose of arrays are to hold and store large amounts of information while being easy to access. So far, these arrays cannot be changed, they can only be deleted and added back.

**Syntax (Regular)**
```
ARRAY {[GLOBAL|TEMP|RETURN] [COORDS|TELE] [ACTIVATE <Name>] <Name>}:
	element 1
	element 2
	element 3
```

**Syntax (2D)**
```
ARRAY {[GLOBAL|TEMP|RETURN] [COORDS|TELE] <Name>}:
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

What 'GLOBAL', 'TEMP' and 'RETURN' does: [Visibility](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#visibility)

What 'COORDS' and TELE' does: [Coordinate Parameters](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#coordinate-parameters)

What 'ACTIVATE' does: [Activate](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#activate)

**Usage (Regular)**

* `Arr_Name[#]` gets element (# + 1) just like how a normal array works
* `Arr_Name[S]` returns the entire array in a list format separated by ';'
* `Arr_Name[L]` returns the length of the array
* `Arr_Name[-1]` Returns the length of the array subtracted by one

**Usage (2D)**
* `Arr_Name[#][#]` gets element (2nd # + 1) in array (# + 1)
* `Arr_Name[3][S]` returns array (# + 1) in a list format separated by ';'
* `Arr_Name[3][L]` returns the length of the array (# + 1)
* `Arr_Name[3][-1]` returns the length of the array (# + 1) subtracted by one
* `Arr_Name[L][L]` returns the number of elements within all arrays
* `Arr_Name[L]` returns the number of arrays within the 2D array
* `Arr_Name[-1]` returns the number of arrays within the 2D array subtracted by one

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

///	Gets '-62.43 14 421.6;-64.43 14 421.6;-66.43 14 421.6;-68.43 14 421.6;-68.4 14 415.6;-66.4 14 415.6;-64.4 14 415.6'
say Arr_Name[S]
	
say Arr_Name[3] /// Gets '-68.43 14 421.6'
say Arr_Name[L] /// Gets '7'

ARRAY {GLOBAL Arr_Test}:
	{
		element1
		element2
		element3
	} {
		element1_1
		``
		element1_3
	}

say Arr_Test[1][2] /// Gets 'element1_3'
say Arr_Test[1][S] /// Returns 'element1_1;;element1_3'
say Arr_Test[0][L] /// Returns '3'
say Arr_Test[L][L] /// Returns '6'
say Arr_Test[L] /// Returns '2'
```

[**Up**](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#table-of-contents)

## Set
This can set a specific element in an array to any given input.

**Syntax**
```
SET <Array_Name[Index1][Index2]> <String>
```

**Example**
```
ARRAY {Arr_UseSet}:
	say 1
	say 2
	say 3
	
SET Arr_UseSet[1] say not 2
say Arr_UseSet[S] /// returns with 'say 1;say not 2;say 3;'
```

[**Up**](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#table-of-contents)

## Split
This splits the given string around matches of the given Split_Strings and creates an array with the given array name. If no arguments are given or there is no split string inside the ending curly brackets, it will split on every character. 

**Syntax**
```
SPLIT {[MAX <Integer>] [GLOBAL|TEMP|RETURN] [COORDS|TELE] <Array_Name> <String>} {Split_String} [{Split_String_2} etc...]
```

* MAX <Integer> is the maximum number of splits there are
* The array stated can be used like any other array

**Example**
```
SPLIT {GLOBAL Array_Name This is a random string} { } {d}
say Array_Name[S] /// will return with 'This;is;a;ran;om;string'
SPLIT {MAX 4 GLOBAL Array_Name This is a random string} { } {d}
say Array_Name[S] /// will return with 'This;is;a;ran;om string' as it splits it 4 times max
SPLIT {Arr_Name This is a string}
say Array_Name[S] /// will return with 'T;h;i;s; ;i;s; ;a; ;s;t;r;i;n;g'
```

[**Up**](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#table-of-contents)

## Define
Definitions are mainly used to store information and/or shorten sequences of text that have to be repeatedly typed out. They can be thought of as a written "find / replace."

**Syntax**
```
DEF [GLOBAL|TEMP|RETURN] [COORDS|TELE] <Name> <Literally_Anything>
```

* Definitions will be parsed literally everywhere except when used at `UNASSIGN` and the definition name name for `DEF`.
* * This means definitions can be inside definitions

What 'GLOBAL', 'TEMP' and 'RETURN' does: [Visibility](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#visibility)

What 'COORDS' and 'TELE' does: [Coordinate Parameters](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#coordinate-parameters)

**Example**
```
DEF GLOBAL $Duration$ Duration:2147483647
DEF $FirstNum$ 3
DEF $SecondNum$ 5
DEF $AnItemTag$ ench:[{id:0,lvl:$FirstNum$},{id:1,lvl:$SecondNum$}]

/// returns with 'summon area_effect_cloud ~ ~ ~ {Duration:2147483647,Tags:["RREntity","RRTimer"]}'
summon area_effect_cloud ~ ~ ~ {$Duration$,Tags:["RREntity","RRTimer"]}
say $AnotherInt$ /// ench:[{id:0,lvl:3},{id:1,lvl:5}]
```

[**Up**](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#table-of-contents)

## Functions & Function Calls
Functions are essentially a way of typing out 'copy/paste' to a block of code. This is the 'copy' part.

**Syntax**
```
FUNC {[GLOBAL|TEMP|RETURN] [PARSESEP] [ACTIVATE <Another_Name>] <Name>}:
	literally
	anything
	can
	go
	here
```

What 'GLOBAL', 'TEMP' and 'RETURN' does: [Visibility](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#visibility)

What 'ACTIVATE' does: [Activate](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#activate)

Whenever functions are called, it just plops the block of code down according to the function name.

**Syntax**
```
CALL {Function_Name}
CALL {Function_Name()}
CALL {Function_Name(Any;number;of;parameters)}
Function_Name
Function_Name()
Function_Name(Any;number;of;parameters)
```

What parameters are: (hope to)

**Example**
```
//= Results in the following:
	$InsideFunc$
	say code
	say block
	say this only works after the function is called
=//

/// The DEF is only processed after the function is called because all the FUNC does is copy
FUNC {Func_ThisIsAFunction}:
	say code
	say block
	DEF GLOBAL $InsideFunc$ say this only works after the function is called
	
$InsideFunc$ /// Should stay as the definition
Func_ThisIsAFunction() /// Calls the function here
$InsideFunc$ /// Should change to the say command
```

[**Up**](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#table-of-contents)

## Import
This is similar to functions, as it copies and pastes any .ccu file or _dat.txt you give it. The CCU library contains various functions, definitions and arrays that could be useful to use while programming. Note that no matter what, you cannot import the same file twice.

**Syntax**
```
IMPORT {[LIBRARY|WITHIN] [GETDIR] [GETCOORDS] <File name or directory>}
```

* `LIBRARY` is a shortcut to get to the CCU library without specifying the actual file path
* * Normally, the path set as default to the CCU Library folder, but it can be customized under the config file [importLibraryPath](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#importLibraryPath)
* `WITHIN` is a shortcut for getting files at the location of the file being compiled
* * If nothing is found, looks up the file one folder up the file. If that isn't found, it will result in an error
* Without using `LIBRARY` or `WITHIN`, there must be a direct path specified to the given folder
* * It is highly encouraged to use LIBRARY or WITHIN to make it easier to use when transfering documents to a new computer
* `GETDIR` specifies that the path is a directory
* * Any files inside the directory (including inside directories found in the directory) will be detected by the import
* `GETCOORDS` is a special import that imports coordinates of each group for a given .ccu file
* * These can be called back by `File_Name.Grp_Name`
* `LIBRARY` with `GETDIR` does not need any arguments because this means that the entire library will be imported
* `WITHIN` with `GETDIR` also does not need any arguments, because this would directly check all the files at the location of the compiled file and one folder above it

Note that the word 'ISIMPORT' will return true if it is an import, while returning false otherwise.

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
	[parseChangesOption <true|false>]
	[deleteFunctionFolderOption <true|false>]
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
* `parseChangesOption` is an option for parsing small changes to command block groups
* * If set to true, it will only put changed commands inside the compiler, effectively making it easier to get the command blocks into minecraft if you don't have RCON or 1.12 functions
* * This is not completely foolproof. It is possible for large enough changes so that groups interfere, so use this wisely (aka only a few small changes)
* * Defaults to `false`
* `deleteFunctionFolderOption` is an option for deleting the entire directory as stated by `filePathFuncOption`
* * I would recommend double checking that the directory is correct by compiling first with this set to false
* * Defaults to `false`

[**Up**](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#table-of-contents)

## Unassign
This removes any given variable you give it.

**Syntax**
```
UNASSIGN {[GLOBAL] <ARRAY|DEF|FUNC> <Array_Name|Define_Name|Func_Name>}
```

[**Up**](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#table-of-contents)

## If & Else & Elif
This is pretty much like how all if/else/elif statements work. Note that there is no support for AND or OR, so the IF statements must be encapsulated within each other. Note that there must be spaces between the numbers and the operators, just like all math calculations.

**Syntax**
```
IF {<String> < = | != > <String>}:
	say code block when true
	
IF {<Number> < = | != | >= | <= | > | < > <Number>}:
	say code block when returned as true
ELIF {<Same syntax as IF>}:
	say code block when returned as true if the previous IF statement returned false
ELSE:
	say code block if the previous ELIF statement returned false
```

**Example**
```
DEF $GetString$ random String
IF {$GetString$ = not the correct string}:
	say the if statement returned with true
ELSE:
	say the if statement returned with false /// should return with this
	
IF {3 != 5}:
	say 3 != 5 /// should return with this
ELSE:
	say 3 = 5

///	Loops through numbers 1-10 and compares it to the number 5
//= Results in the following:
	say 1 < 5
	say 2 < 5
	say 3 < 5
	say 4 < 5
	say 5 = 5
	say 6 > 5
	say 7 > 5
	say 8 > 5
	say 9 > 5
	say 10 > 5
=//

LOOP {1 10 + 1}:
	IF {|0| < 5}:
		say |0| < 5
	ELIF {|0| = 5}:
		say |0| = 5
	ELSE:
		say |0| > 5
	
IF {(3 + 2) = 7 - 4 / 2}:
	say (3 + 2) = 7 - 4 / 2 = 5 /// should return this because all math equals to 5
ELSE:
	say math was not true
```

[**Up**](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#table-of-contents)

## Loop
This is essentially a for loop, either iterating through a list of strings or a set of numbers. This uses the number parameter system, which is further explained here: [Number Parameters](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#number-parameters)

**Syntax**
```
LOOP {<Beginning Number> <Ending Number> < + | - | * | / | ^ > <Incrementing Number>}:
	say |0|

LOOP {String1;String2;[etc..]}:
	say |0|
```

**Example**
```
LOOP {16 1 / 2}:
///	Gives any number of pumpkins between 1 and 31
	give @a[RRgi>=|0|] minecraft:pumpkin |0| 0
	@a[RRgi>=|0|] RRgi - |0|
	
ARRAY {Arr_FibonacciLookup}:
	0
	1
	1
	2
	3
	5
	8
	13
	21
	34
	55

LOOP {Arr_FibonacciLookup[S]} {1 Arr_FibonacciLookup[L] + 1}:
	say Element |1| of the Fibonacci sequence is |0|
	
LOOP {(8 % 2) (20 / 2 + 3.5) + (3 - 1)}:
	say |0|
	
DEF $FibonacciLength$ 10
LOOP {0 ($FibonacciLength$ - 1) + 1}:
	IF {|0| = 0}:
		DEF GLOBAL $Var1$ 0
		DEF GLOBAL $CalcFib$ 0
	IF {|0| = 1}:
		DEF GLOBAL $Var2$ 1
		DEF GLOBAL $CalcFib$ 1
	IF {|0| > 1}:
		DEF GLOBAL $CalcFib$ CALC($Var1$ + $Var2$)
		DEF GLOBAL $Var1$ $Var2$
		DEF GLOBAL $Var2$ $CalcFib$
	say Calculating: Index |0| --> $CalcFib$
	
LOOP {1 3 + 1}:
	LOOP {A;B}:
		say |0| is the letter while |0;1| is the number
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

**Example**
```
//= Results in the following:
	execute @e[type=ArmorStand,tag=RRStand] ~ ~ ~ summon zombie ~ ~ ~ {Tags:["RREntity","RRZombie"],DeathLootTable:"minecraft:empty"}
	execute @e[type=ArmorStand,tag=RRStand] ~ ~ ~ scoreboard players add @a[m=2] RRti 1
=//

USE {execute @e[type=ArmorStand,tag=RRStand] ~ ~ ~}:
	summon zombie ~ ~ ~ {Tags:["RREntity","RRZombie"],DeathLootTable:"minecraft:empty"}
	scoreboard players add @a[m=2] RRti 1
	
//= Results in the following:
	give @a leather_helmet 1 0 {HideFlags:127,ench:[{id:0,lvl:1}]}
	give @a leather_chestplate 1 0 {HideFlags:127,ench:[{id:0,lvl:1}]}
	give @a leather_leggings 1 0 {HideFlags:127,ench:[{id:0,lvl:1}]}
	give @a leather_boots 1 0 {HideFlags:127,ench:[{id:0,lvl:1}]}
=//

USE {END 1 0 {HideFlags:127,ench:[{id:0,lvl:1}]}}:
	USE {NOSPACE give @a leather_}:
		helmet
		chestplate
		leggings
		boots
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

## Initialize & Finalize
Commands stated inside these will not turn into command blocks, but rather ran as is and then deleted. `INITIALIZE` does this at the beginning of the command chain while `FINALIZE` does this at the end.
A default command within INITIALIZE when groups are used will be the beginning fill command(s) to fill the background with air.
Default commands within FINALIZE when groups are used will be the individual setblock commands for each group.

**Syntax**
```
INITIALIZE:
	say command 1
	say command 2
	
FINALIZE:
	say command 3
	say command 4
```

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

[**Up**](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#table-of-contents)

## Print
This is used for outputting any message you want in the console. Keep in mind any array calls and definitions will be parsed in the message.

**Syntax**
```
PRINT [Message]
```

Example: `PRINT [Royal Rumble] Parsing Classes` will output `[Royal Rumble] Parsing Classes`

[**Up**](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#table-of-contents)

## Exit
This the exact same as PRINT, except it stops the program entirely. Literally nothing will be compiled because the program is stopped.

**Syntax**
```
EXIT [Message]
```

Example: `EXIT This is an exit message` will output `EXIT:   This is an exit message`

[**Up**](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#table-of-contents)

# Secondary Statements
Secondary statements can be put pretty much anywhere, meaning they are not restricted by having to be at the beginning of a line.

[**Up**](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#table-of-contents)

## Parse
Anything inside PARSE() will just remove the escape character to allow definitions, array calls, or literally anything you want to be parsed.

**Syntax**
```
PARSE(<Any string>) /// removes any ` in the string
```

**Example**
```
DEF $Test$ asdf
say `$Test$` /// results in 'say $Test$'
say PARSE(`$Test$`) /// results in 'say asdf'
```

[**Up**](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#table-of-contents)

## Calc
Pretty much any basic math calculation should work here. Just like all math, everything except brackets must be separated by spaces. Avaliable operators are `%`, `^`, (`*`, `/`,) (`+`, `-`) that said order. Note that CALC is not required in places where math is already done (such as arguments for LOOP and IF)

**Syntax**
```
CALC(<Any math operation or number>)
```

**Example**
```
say CALC(3 + 2) is equal to CALC(1 + 4) and CALC(12 % 7)
```

[**Up**](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#table-of-contents)

## Integers & Decimals
If decimal places aren't specified in the numbers, the result will be without decimals, aka an integers. This might be useful in some cases, but in cases where decimal precision is required, putting a decimal place anywhere should properly change the number.

**Example**
```
say CALC(3 + (1.0 / 3)) /// returns with 'say 3.33333333333333'
say CALC(3.0 + CALC(1 / 3)) /// returns with 'say 3.33333333333333'
say CALC(3 + 10.0 / 3) /// returns with 'say 6.33333333333333'
say CALC(3.0 + 10 / 3) /// returns with 'say 6.33333333333333'
say CALC(3 + 10 / 3) /// returns with 'say 6' (rounded from 6.33)
say CALC(3 + 11 / 3) /// returns with 'say 7' (rounded from 6.66)
```

There are options to convert between integers and decimals in case you have no control on how the input will be structured.

**Syntax**
```
INT(<Any math operation or number>)
DEC(<Any math operation or number>)
```

**Example**
```
say CALC(3 + DEC(1 / 3)) /// returns with 'say 3.33333333333333'
say DEC(3 + (1 / 3)) /// returns with 'say 3.33333333333333'
say INT(3.0 + DEC(10 / 3)) /// returns with 'say 6' (rounded from 6.33)
say INT(3.0 + 10.0 / 3.0) /// returns with 'say 6' (rounded from 6.33)
```

[**Up**](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#table-of-contents)

## Math Functions
There are plenty of implemented math functions, including `SIN`, `COS`, `TAN`, `ABS`, `LOG`, and `LOG10`.

`SIN`, `COS`, and `TAN`, are your regular trigonometry functions, working with degrees only. `ABS` stands for absolute value, which will make anything negative a positive value. `LOG` is log base e (or natural log / ln) while `LOG10` is log base 10. The change of base formula can be used to change the base of the log calculation (`LOG(Number) / LOG(Base_Number)`)

**Syntax**
```
SIN(<Any math operation or number>)
ABS(<Any math operation or number>)
LOG10(<Any math operation or number>)
You get the drill lol
```

**Example**
```
say SIN(30.0) = CALC(1.0 / 2) = 1/2
say COS(30.0) = CALC(3 ^ (0.5) / 2) = sqrt(3)/2
say TAN(30.0) = CALC(1 / (3 ^ 0.5)) = 1/sqrt(3)
say CALC(LOG(32.0) / LOG(2.0)) = 5
```

[**Up**](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#table-of-contents)

# Shared Characteristics for Variables
Definitions, functions and arrays generally have some commonalities, which are listed below.

[**Up**](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#table-of-contents)

## Number Parameters
For **functions** and **definitions**, parameters can be put right after their names by putting brackets at the end of the name. Each parameter must be separated by a semicolon. Recalling parameters are what the number parameters are. They are either formatted as `|Number|` or `|Number;SecondNumber|`, where the first number represents the place of the parameter while the second number represents how far above the current range it is.

**Example**
```
///	Results in 'say Param1 Param2 Param3'
DEF $Definition$ say |0| |1| |2|
$Definition$(Param1;Param2;Param3)

//=	Results in the following:
	say Param1
	say Param2
	say Param3
=//
FUNC {Func_Name}:
	say |0|
	say |1|
	say |2|
	
Func_Name(Param1;Param2;Param3)

//=	Results in the following:
	say 10
	say 11
	say 12
	The current param used by the definition is 3 while the second parameter in the function above is 11
=//

FUNC {Func_Foobar}:
	say |0|
	say |1|
	say |2|
	
	DEF $ParamTest$ The current param used by the definition is |0| while the second parameter in the function above is |1;1|
	
	$ParamTest$(3)

Func_Foobar(10;11;12)
```

Even if there are additional parameters that aren't used, they will simply be ignored. If there are no parameters for a definition or a function, the second number still increments the further outside it is. Additional tab spaces for primary statements such as IF or COND do not increment the second number.

**Example**
```
//= Results in the following:
	say four
	this function
	has no parameters
	say abc
	say the most outside 4th parameter is four
	however this function has parameters
	First is (a_number) and second is () while the Func_Outside2 parameter is abc
	First is (spaces ) and second is ( between semicolons matter) while the Func_Outside2 parameter is abc
=//
FUNC {Func_Outside4}:
	say |3| |5|
	FUNC {Func_Outside3}:
		this function
		has no parameters
		
		FUNC {Func_Outside2}:
			say |0|
			say the most outside 4th parameter is |3;2|
			however this function has parameters
			DEF $Def_Outside1$ First is (|0|) and second is (|1|) while the Func_Outside2 parameter is |0;1|
			$Def_Outside1$(a_number) /// The correct number of parameters aren't required
			$Def_Outside1$(spaces ; between semicolons matter)
			
		Func_Outside2(abc)
	Func_Outside3() /// Empty brackets are the equivilant as no brackets
Func_Outside4(one;two;three;four;five)


//= Results in the following:
	say Sadly, 2 != 5
	say 3 = 3
	say 5 = 5
	10 != 3 although 5 = 5
=//
FUNC {Func_TestingIf_Out2}:
	IF {|0| = 5}:
		FUNC {Func_TestingIf_Out1}:
			IF {|0| = 3}:
				say |0| = 3
				say |0;1| = 5 /// notice how the if statements do not increment the second number
			ELSE:
				|0| != 3 although |0;1| = 5
		Func_TestingIf_Out1(3)
		Func_TestingIf_Out1(10)
	ELSE:
		say Sadly, |0| != 5
Func_TestingIf_Out2(2)
Func_TestingIf_Out2(5)
```

[**Up**](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#table-of-contents)

## Coordinate Parameters
For **definitions** and **arrays**, `COORDS` and `TELE` make it possible for additional arguments to be put onto the coordinates. Similarly to how regular parameters work, coordinate parameters are put right after the definition. Instead of round brackets, square brackets are used, and instead of semicolons, commas are used and any amount of space can be between the colons.

If they are specified as `COORDS`, the coordinates will be referred to as `x`, `y`, and `z` for the first three and `2x`, `2y` and `2z` for the last three.

If they are specified as `TELE`, the coordinates will be referred to as `x`, `y`, `z`, `ry`, and `rx`.

**Example**
```
DEF COORDS $Coords$ 20 31 6
say $Coords$[x, y, z] /// the full unchanged coordinates '20 31 6'
say $Coords$[x + 2, y - 3, z + 1] /// the coordinates with math '22 28 7'
say $Coords$[y - 5, x - 2, x + 6 + (2 * x)] /// the paramaters can be any combination of x, y and z '26 18 66'

ARRAY {COORDS Arr_Coords}:
	1 20 -7
	~-5 ~10 ~5
	569 23 -653 580 31 -647
	
LOOP {0 Arr_Coords[-1] + 1}:
	Arr_Coords[|0|][x + 5, y + 5, z + 5] /// Relative coordinates can have the same math done with them
	
/// Accessing all coordinates in the last element of the array
Arr_Coords[2][x, y, z, 2x, 2y, 2z]

DEF TELE $TeleCoords$ 473 8 -27 -90 15
summon area_effect_cloud $TeleCoords$[x, y, z] {Rotation:[$TeleCoords$[ry]f, $TeleCoords$[rx]f],Duration:10}
```

[**Up**](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#table-of-contents)

## Visibility
For all variables (**definitions**, **functions**, and **arrays**), whether the variables exist or not is based off of their visbility, which generally means how many tab spaces there are. Variables cannot be used in places where less tab spaces are present, and said variables will be automatically deleted at that state. This can be circumvented by adding `GLOBAL` to the beginning of the variable statement.

Exceptions to the above is with 'IF', 'LOOP' and 'FUNC', meaning that any additional tab spaces within these will not be counted for visibility.

If you make a variable that is the exact same name as another variable but it is more encapsulated, it will create a new variable that can only be used in that more encapsulated state.

**Example NOTE THAT THIS ISN'T UPDATED YET**
```
FUNC {Func_TestingVisibility}:
	IF {|0| = 23}:
		DEF $Def_1$ 23 has been found
		DEF GLOBAL $Def_2$ 23 has been found globally /// will be defined globally
		
		say $Def_1$
		say $Def_2$
		
	say $Def_1$ /// will not work as a definition
	say $Def_2$
	
Func_TestingVisibility(23)
	
FUNC {Func_TestingRepeatedDefinitions}:
	DEF $SameDef$ This is the first definition.
	IF {|0| = 5}:
		DEF $SameDef$ This is the second definition.
		say $SameDef$ /// will output the second definition
	
	say $SameDef$ /// will output the first definition
	
say $SameDef$ /// will not work

Func_TestingRepeatedDefinitions(5)

DEF GLOBAL $UnassignMe$ This is the global definition
FUNC {Func_UsingUnassignProperly}:
	say $UnassignMe$ /// will result in the global definition
	
	DEF $UnassignMe$ This is the encapsulated definition
///	will result in the encapsulated definition
///	this is because the definitions always prefers the more encapsulated definition
	say $UnassignMe$
	
///	only the global version of $UnassignMe$ is removed
///	therefore, this should result in the encapsulated definition only
	UNASSIGN {GLOBAL DEF $UnassignMe$}
	say $UnassignMe$
	
///	Now this will remove the encapsulated $UnassignMe$
	UNASSIGN {DEF $UnassignMe$}
	say $UnassignMe$
	
say $UnassignMe$ /// will result in the global definition because nothing in the function is processed without it being called
Func_UsingUnassignProperly()
say $UnassignMe$ /// this global definition now will not work
```

`TEMP` `RETURN` `PARSESEP` blah blah

[**Up**](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#table-of-contents)

## Activate
With **arrays** and **functions**, all this does is put the function name stated after `ACTIVATE` to the end of array or function statement.

**Example**
```
FUNC {Func_Random}:
	Func_TestingActivate()
	say $ActivateDefinition$
	
///	Both function call 1 and function call 2 are the exact same

///	Function call 1
FUNC {ACTIVATE Func_Random() Func_TestingActivate}: /// puts 'Func_Random' at the end
	DEF $ActivateDefinition$ This is a proper definition now

///	Function call 2
FUNC {Func_TestingActivate}:
	DEF $ActivateDefinition$ This is a proper definition now
Func_Random()

Func_TestingActivate() /// results in 'say This is a proper definition now'
```

[**Up**](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#table-of-contents)

# Shortcuts
What separates this language from many others is the ability to do command shortcuts to make commands more legible and easier to write. It pretty much borrows the exact same system as CBP, but with a few additions to for scoreboard shortcuts.

[**Up**](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#table-of-contents)

## Selector Shortcuts
The only avaliable selector shortcuts are related to scores and tags.

**Syntax**
```
@a[name>=1] --> @a[score_name_min=1]
@a[name<=1] --> @a[score_name=1]
@a[name=1] --> @a[score_name_min=1,score_name=1]
@a[name>1] --> @a[score_name_min=0]
@a[name<1] --> @a[score_name=2]
@a[name>=1<=6] --> @a[score_name_min=1,score_name=6]
@a[name>1<6] --> @a[score_name_min=2,score_name=5]
```

[**Up**](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#table-of-contents)

## Execute Shortcuts
For the most part, having to type 'execute' and the following '~ ~ ~' just takes up screen space and are unnecessarily long. Here's shortcuts for that.

**Syntax**
```
[execute] <Selector> [coordinates] <command>
[execute] <Selector> [coordinates] [block [data] [coordinates]] <command>
[execute] <Selector> [coordinates] detect [coordinates] <block> [data] <command>
```

**Example**
```
///	Recommended (as these are the shortest way)
@a ~ ~1 ~ say test /// execute @a ~ ~1 ~ say test
@a say test /// execute @a ~ ~ ~ say test
@a stonebrick 0 ~ ~1 ~ say test /// execute @a ~ ~ ~ detect ~ ~1 ~ stonebrick 0 say test
@a stonebrick ~ ~1 ~ say test /// execute @a ~ ~ ~ detect ~ ~1 ~ stonebrick * say test
@a stonebrick 0 say test /// execute @a ~ ~ ~ detect ~ ~ ~ stonebrick 0 say test
@a stonebrick say test /// execute @a ~ ~ ~ detect ~ ~ ~ stonebrick * say test

///	Not recommended (due to having irrelevant coordinates and using 'detect')
@a ~ ~ ~ say test /// execute @a ~ ~ ~ say test
@a ~ ~ ~ detect ~ ~ ~ stonebrick 0 say test /// execute @a ~ ~ ~ detect ~ ~ ~ stonebrick 0 say test
@a ~ ~ ~ detect stonebrick 0 say test /// execute @a ~ ~ ~ detect ~ ~ ~ stonebrick 0 say test
@a detect ~ ~ ~ stonebrick 0 say test /// execute @a ~ ~ ~ detect ~ ~ ~ stonebrick 0 say test
@a detect stonebrick 0 say test /// execute @a ~ ~ ~ detect ~ ~ ~ stonebrick 0 say test
@a stonebrick 0 ~ ~ ~ say test /// execute @a ~ ~ ~ detect ~ ~ ~ stonebrick 0 say test
@a stonebrick ~ ~ ~ say test /// execute @a ~ ~ ~ detect ~ ~ ~ stonebrick * say test
```

[**Up**](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#table-of-contents)

## Scoreboard Shortcuts
Scoreboard shortcuts are here to prevent the user from having to type out the entire scoreboard command because it will just become tedious after a while. These scoreboard shortcuts are supported for scoreboard teams and scoreboard players, while there are plenty of library entries in `utils.ccu` for additional definitions and functions for scoreboard objectives and scoreboard teams installation.

**Syntax**
```
scoreboard players add: <Player> <Objective> + <Int> [Data Tag]
scoreboard players remove: <Player> <Objective> - <Int> [Data Tag]
scoreboard players set: <Player> <Objective> = <Int> [Data Tag]
scoreboard players test: <Player> <Objective> ? <Min Int> [Max Int]
scoreboard players reset: <Player> reset <Objective>
scoreboard players enable: <Player> enable <Objective>

scoreboard players tag (add): <Player> + <Tag> [Data Tag]
scoreboard players tag (remove): <Player> - <Tag> [Data Tag]

scoreboard teams join: J> <Team> <Player> [Player 2] [Etc...]
scoreboard teams leave: L> <Player> [Player 2] [Etc...]
scoreboard teams empty: E> <Team>
```

**Example**
```
[Insert stuff here]
```

[**Up**](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#table-of-contents)

## Function Shortcuts
Functions can have nicknames, and those nicknames can be used to refer back to the proper function call. If you call a function with a nickname, you do not need to type "function" before it.

**Example**
```
OPTIONS:
	filePathFuncOption C:\Users\Austin\Documents\Austin\powder game code\eGO\Server Stuff\1.12\world\data\functions\custom
	
///	C:/Users/Austin/Documents/Austin/powder game code/eGO/Server Stuff/1.12/world/data/functions/custom/init.mcfunction will be the location of the mcfunction file
//= Will return with the following:
	say this is a function
	scoreboard players add @a[m=2] RRti 1
	function custom:init if execute @a[m=2,score_RRti=10]
=//

MFUNC {init MFunc_Init}: /// In this case, the nickname is called "MFunc_Init"
	say this is a function
	@a[m=2] RRti + 1
	MFunc_Init if @a[m=2,RRti<=10]
```

[**Up**](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#table-of-contents)

# Config
Below is the explanation of the config file named `CCU.ini`, normally found in the original CCU folder.

[**Up**](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#table-of-contents)

## EGO
This is a special option which should only be set as "true" if you are part of EdgeGamers Organization Minecraft Event Team. If set to true, all settings except the ones with custom file paths will be set to the default EdgeGamers Organization settings. Chances are that you've never heard of this, and if so, it should be set to false if you want to do anything with your config file. Defaults to false without a warning message.

[**Up**](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#table-of-contents)

## CCU Options
### regFilePath
This is the file that gets compiled. This can be left blank if NPP is used with CCU_NPP.bat

### globalFilePath
This is the file that gets a copied version of the _combiner.txt, _cmd.txt and _parsed.txt. The actual file itself will contain the combiner commands while the file with _cmd and _parsed extensions will have their respective commands. If left blank, this defaults to global.txt under the CCU folder. This only exists to reduce the number of documents open at a given time.

### globalFunctionFilePath
This specifies a mcfunction file that contains all the commands found inside the _cmd.txt file.

### importLibraryPath
This is to specify a custom library file path. If left blank, the library path defaults to the CCU folder library.

### preventServerKick
This is primarily for if command combiners are being used in a server or not. If they are, set to true to prevent being kicked from copying and pasting a combiner command.

### serverPlugins
This is primarily for if commands are being used in a server with plugins that uses the same commands as some vanilla minecraft commands. If so, set to true.

### groupSuffixPulse and groupSuffixRepeating
This is a list of words that can be strung at the end of a group name to set it either as a CLOCK or PULSE type. For example, if "Pulse" is in groupSuffixPulse and a group name is called "Grp_MainPulse", it will set the group to a pulse command block type. If it has the actual "CLOCK" or "PULSE", their respective keywords will take priority over the names of the groups.

[**Up**](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#table-of-contents)

## RCON Options
### rconEnable
This just says whether RCON will be used at all or not. If this is set to false, all RCON options won't be taken into account.

### rconDouble
Because I have no idea how to detect packet loss, this would set the command block twice in case anything doesn't send. Note that the initial and final commands won't be sent twice.

### rconIP
Specify the RCON IP here (look under the server console when the server starts). Normally, it's `127.0.0.1` or `0.0.0.0` (as localhost)

### rconPort
Specify the RCON port number here (this is set under server.properties. The default should be '25575')

### rconPassword
Specify the rcon password here (this is a custom password set under server.properties)

[**Up**](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#table-of-contents)

## MC Options
* This section is mostly to make commands work with any version past 1.10. Change the following as necessary.
* Note that the config file is set with 1.12 settings as default.
* General vanilla copy/pastas for each version:
* * [**1.10**](https://pastebin.com/raw/mtbe5FLG)
* * [**1.11**](https://pastebin.com/raw/tAGNpkxg)
* * [**1.12**](https://pastebin.com/raw/9MmqWbva)

### mcVersion
This is to ensure that the combiner commands are up to date with the proper minecraft version. Set this to `1` for 1.10.x, `2` for 1.11.x or `3` for 1.12.x.

### minecraftCommandsArray
This is the full list of minecraft commands. If there is a command that isn't in here that is used in a plugin, add it here to prevent activating any unwanted command shortcuts. To easily get the full list of commands, type /[tab], get the log and remove spaces

### minecraftCommandsExceptionArray (INCOMPLETE)
Normally this will be the array for when there is a command that takes another command as an argument, but I'll add this later lol

### serverOverrideArray
This is to specify the list of commands that must have "minecraft:" right before it. This will only be used if `serverPlugins` is set to true.

### blockArray
This is to specify the full list of blocks avaliable in minecraft so the execute detect shortcut can properly work. Just like before, you can get the full list of blocks by typing ./setblock ~ ~ ~ [tab], going to the log file, removing 'minecraft:' and spaces, and finally copy/paste.

### selectorArray
This is to list out all the avaliable selectors.

### targetSelectorArray
This is the full list of selector variables that isn't score_name and score_name_min. If any new target selector variables ever gets added, put it here to prevent it being used as a selector shortcut for scores.

[**Up**](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#table-of-contents)

# Troubleshooting
In case things go awry, look no further to whatever this section is. Feel free to contact me in github by posting an issue if this section doesn't cover your problem.

## Shortcuts
* Execute and scoreboard shortcuts will NOT work in tellraw messages, books, signs, or anything else that has clickEvents.
* If there is a custom command that isn't vanilla, add it in the config file under the array `minecraftCommandsArray`. If the command takes another command as an argument, put it under `minecraftCommandsExceptionArray`
* If an execute detect shortcut doesn't seem to be working properly, make sure the block is properly named, If you are 100% sure the block is properly named, put that block name in the config file under the array `blockArray`
* If something is becoming a score even though it's a proper selector target variable, add it to the config file under the array `targetSelectorArray`

[**Up**](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#table-of-contents)

# Other
This is the section to put all the things I couldn't fit into pretty much anything else.

## Naming conventions
There are plenty of naming conventions, generally for reasons such as syntax highlighting and remembering what function everything has.
* Most definitions should be enclosed with `$`
* * Dollar signs are pretty much never used in anything, and dollar signs prevent accidental mismatching of definitions.
* * Example if you were to make definitions as 'activate' and 'deactivate'. The 'activate' definition might take over the 'deactivate' definition, and this can be avoided if they were instead named as '$activate$' and '$deactivate$'.
* * Definitions that will be used for calculating anything in a library will be named as `$CCU_Something$`
* * Otherwise, definitions in libraries will start with `CCU_`
* Function names should start with `Func_`
* * Otherwise, functions in libraries will start with `CCU.`
* Array names should start with `Arr_`
* * Otherwise, arrays used for scoreboard objectives and scoreboard teams should start with `Obj_`  and `Team_` respectively
* All direct coordinates should be put into arrays or definitions
* * This is to remember what each pair of coordinates actually mean instead of them being a random set of numbers
* * This is also to make it easier to move coordinates all at once if necessary
* All group names should start with `Grp_` and all mcfunction nicknames should start with `MFunc_`
* Any additions to the library where a function or array is required as an arbitrary argument should have said function / array named `ARGS`

[**Up**](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#table-of-contents)

## Group Coordinates
Coordinates for each group can be specified using the group name itself. They are subject to the same coordinate parameters as any definition or array call with the type `COORDS`, and further reading on that can be done here: [Coordinate Parameters](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#coordinate-parameters). Any command within a group can also call its own group by using `GSELF`.

If the group name is called inside a fill or clone command, it will get the coordinates of the entire group. Otherwise, it will just be the coordinates to the default block of the group.

**Example**
```
GROUP {Grp_GroupName}:
	setblock Grp_GroupName air 0
	setblock GSELF air 0 /// virtually the same as above
	clone GSELF ~ ~20 ~ /// clones the group to 20 blocks above itself
	
GROUP {Grp_SecondGroup}:
	setblock Grp_GroupName redstone_block 0 /// activates Grp_GroupName
	say GSELF[x, y, z, 2x, 2y, 2z] /// can get the full coordinates of the group
	say Grp_SecondGroup[x, y, z, 2x, 2y, 2z] /// virtually the same as above
```

[**Up**](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#table-of-contents)

## Number Precision
All math is either calculated with doubles (decimal) or longs (integer). Any number with a decimal point is generally rounded to the 11th number, while the integers are in the range of -9,223,372,036,854,775,808 to 9,223,372,036,854,775,807. I'd assume no one will go past this number for real applications, and if you do, good luck with that.

[**Up**](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#table-of-contents)

## Notepad++ Formatting
There are additional features for formatting if you're using the CCU.xml file under the CCU file for NPP. To import it, go to (toolbar) Language --> Define your language... --> Import --> Select CCU.xml --> Close out of the language window --> Language --> Click 'CCU' at the very bottom of the list

* `//<` and `//>` are for folding because I don't think NPP languages can simply fold groups / mfuncs / functions
* `///` is used instead of `//` for comments to activate proper syntax highlighting
* `//()` is a special comment
* `//==` and `=//` activates a special comment box, normally used for documentation like javadocs (`/**` and `*/`)

[**Up**](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#table-of-contents)

## Limitations
Just like any actual language, limitations to the language are to be expected. In this case, there are plenty.
* CCU doesn't compile. I know, I lied :(
* * My definition of 'compile' is that the program processes the file at a lower level language
* * In this case, everything remains in java
* * This makes the actual processing much slower. Normally, programs will take well under 10 seconds to fully process, but programs that have to go through tens of thousands of numbers in a given `LOOP` will probably take a few minutes, aka a few minutes that could be better spent not waiting.
* Repeated math calculations could result in an overflow error
* * Take the Fibonacci sequence example back when we discussed `LOOP` ([Loop](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#loop)). Put the line `PRINT $CalcFib$` right after the line `say Calculating: Index |0| --> $CalcFib$` (with the same number of tab spaces) and you can see an insane number of `CALC(1 + 0)`s everywhere
* * This is because `CALC` is only parsed once everything around it has been parsed
* * NOTE: There is a library entry under `utils.ccu` called `CCU.instantCalc` and `CCU.instantGlobalCalc` to make sure this problem doesn't happen
* There is little to no support for string manipulation or some basic control statements.
* * Statements such as while, break and continue are not supported, leaving out some key features of most languages
* Errors are confusing to work with
* * Errors can very well be during mid-processing, where the line might be changed around before being displayed in the error
* * Also, it does not show the line number
* I'm pretty much done with this project
* * Since this is now fully released, I will not be working on this program much other than bug fixing and updating it to work with 1.13 whenever the snapshots come out.
* * I worked on this for over a month straight with even more hours put into it in the background and I seriously need to work on stuff like learning how to write minecraft plugins,  programming better, EGO events, and most importantly, real life crap

[**Up**](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#table-of-contents)

## The Future of CCU
If I ever get the time to work on this (which is probably next summer at this rate), expect the following:
* A complete overhaul of the technical aspects of the program
* * There are so many things I want to change, many of which are relating to the internal structure of the program. This includes better javadocs and comments, proper utilization of objects to store information, using regex more often, etc.
* Proper control flow statements (`WHILE`, `CONTINUE`, `BREAK`)
* Proper string manipulation (`REPLACE`, `REPLACEREGEX`, `SUBSTRING`, `INDEXOF`, `LASTINDEXOF`, `SPLIT` with more arguments (regex and max number))
* Rework how errors are shown (Featuring an entire sub-package dedicated to errors and error detection)
* Improved math calculator and math in variables
* IF statements with `AND` and `OR`
* Changing most keywords to use flags to make typing faster

[**Up**](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#table-of-contents)