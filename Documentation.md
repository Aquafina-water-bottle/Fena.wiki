So this will be more populated with info once I'm done but right now it's just here to store the correct syntax for 
everything

### Table of Contents
* [Primary Statements](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#primary-statements)
* * [Array](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Documentation#array)

# Primary Statements
These are the statements that have to be used at the beginning of a line, like `DEF` and `ARRAY`. Similar to how Minecraft displays their command usage, anything within `<` and `>` will be required and anything within `[` and `]` will be optional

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

**Example**
```
ARRAY {COORDS Arr_Name}:
	T-Shirt
	Computer
	Airplane
	Microphone
```