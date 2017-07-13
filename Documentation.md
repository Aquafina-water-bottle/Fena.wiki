So this will be more populated with info once I'm done but right now it's just here to store the correct syntax for 
everything

### Table of Contents
* [Primary Statements](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#primary-statements)
* * [Array](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#array)
* * [Define](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#define)

# Primary Statements
These are the statements that have to be used at the beginning of a line, like `DEF` and `ARRAY`. Similar to how Minecraft displays their command usage, anything within `<` and `>` will be required and anything within `[` and `]` will be optional.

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

///	Gets '7'
say Arr_Name[L]


ARRAY {GLOBAL Arr_Test}:
	{
		say element1
		say element2
		say element3
	} {
		say element1_1
		NULL
		say element1_3
	}

///	Gets 'element1_3'
	Arr_Name[1][2]
	
///	Returns 'element1_1;;element1_3'
	Arr_Name[3][S]
	
///	Returns '2'
	Arr_Name[0][L]
	
///	Returns '6'
	Arr_Name[L][L]
	
///	Returns '1'
	Arr_Name[L]
```

## Define
**Syntax**
```
DEF [GLOBAL] [COORDS|TELE] <Name> <NULL|Literally_Anything>
```

**Example**
```
DEF GLOBAL $Duration$ Duration:2147483647
```

