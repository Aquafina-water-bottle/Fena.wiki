# WORK IN PROGRESS

### Table of Contents
* **Formatting**
* * Curly Brackets
* * Tabulation
* * Skipping Lines
* * Comments & Comment Blocks

* [**Primary Statements**](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#primary-statements)
* * [Array](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#array)
* * [Define](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#define)
* * [Functions](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#functions)
* * [Function Calls](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#function-calls)
* * [Import](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#import)
* * [Options](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#options)
* * [Unassign](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#unassign)
* * If
* * Loop
* * Use
* * Group
* * Conditional
* * MFunc
* **Secondary Statements**
* * Calc
* * Sin & Cos & Tan
* **Shared Characteristics for Variables**
* * Parameters
* * Coordinate Parameters
* * Null
* **Shortcuts**
* * Execute Shortcuts
* * Function Shortcuts
* * Scoreboard Shortcuts
* * Selector Shortcuts
* **Config**
* * importLibraryPath
* * preventServerKick
* * serverPlugins & serverOverrideArray
* * groupSuffixPulse & groupSuffixPulse
* * RCON (rconEnable, rconFunction, etc.)
* * minecraftCommandsArray
* * blockArray
* * selectorArray
* * targetSelectorArray
* **Other**
* * Group Coordinates
* * Number Precision
* * Updating CCU

# Primary Statements
These are the statements that have to be used at the beginning of a line, like `DEF` and `ARRAY`. Similar to how Minecraft displays their command usage, anything within `<` and `>` will be required and anything within `[` and `]` will be optional. Generally, the beginning optional arguments can be switched around, but the following shows the recommended order of said arguments.

## Array
**Syntax (Regular)**
```
ARRAY {[GLOBAL] [COORDS|TELE] <Name>}:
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

**Usage (Regular)**
```
///	Gets the 4th element in a normal array
Arr_Name[3]
	
///	Returns the entire array in a list format separated by ';'
Arr_Name[S]
	
///	Returns the length of the array subtracted by one
Arr_Name[L]
```

**Usage (2D)**
```
///	Gets the 5th element in the 4th array
Arr_Name[3][4]

///	Returns 'Returns array #4 in a list format separated by ';'
Arr_Name[3][S]

///	Returns the length of the given array within the 2D array subtracted by one
Arr_Name[3][L]

///	Returns the number of elements within all arrays
Arr_Name[L][L]

///	Returns the number of arrays within the 2D array subtracted by one
Arr_Name[L]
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

///	Gets '6'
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

///	Returns '2'
say Arr_Test[0][L]

///	Returns '6'
say Arr_Test[L][L]

///	Returns '1'
say Arr_Test[L]
```
[**Up**](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#table-of-contents)

## Define
**Syntax**
```
DEF [GLOBAL] [COORDS|TELE] <Name> <NULL|Literally_Anything>
```

**Example**
```
DEF GLOBAL $Duration$ Duration:2147483647
summon area_effect_cloud ~ ~ ~ {$Duration$,Tags:["RREntity","RRTimer"]}

///	turns to the following:
summon area_effect_cloud ~ ~ ~ {Duration:2147483647,Tags:["RREntity","RRTimer"]}
```
[**Up**](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#table-of-contents)

## Functions
**Syntax**
```
FUNC {[GLOBAL] [ACTIVATE <Another_Name>] <Name>}:
	literally
	anything
	can
	go
	here
```
[**Up**](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#table-of-contents)

## Function Calls
**Syntax**
```
CALL {Function_Name}
CALL {Function_Name;Another_Function;[etc.]}

OR

Function_Name
Another_Function
```
[**Up**](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#table-of-contents)

## Import
**Syntax**
```
IMPORT {[LIBRARY|WITHIN] [*] [GROUPCOORDS (Currently unimplemented)] <File name or directory>}
```
[**Up**](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#table-of-contents)

## Options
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
[**Up**](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#table-of-contents)

## Unassign
**Syntax**
```
UNASSIGN {<ARRAY|DEF|FUNC> <Array_Name|Define_Name|Func_Name>}
```
[**Up**](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#table-of-contents)





