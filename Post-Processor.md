## Command line arguments

Grammar:
```
cmd_line_args ::= (path_to_ccu_script && (output_path)? )?
```

The output_path can be specified as absolute or relative.

Examples
```
python C:\path\to\main.py C:\Users\Username\AppData\Roaming\.minecraft\saves\Snapshot 17w18b\data\functions\function_pack\src\main.ccu C:\Users\Username\AppData\Roaming\.minecraft\saves\Snapshot 17w18b\data\functions\function_pack

if the python script was ran under "\function_pack\src"
# script.py main.ccu ../
```

## Separating into mcfunctions

There is a built-in statement that you can call using `!mfunc name`. Anything past it with an indent will be put into said mcfunction file.

Grammar:
```
mfunc_stmt ::= "mfunc" && STR && NEWLINE & INDENT && suite && DEDENT
```

Example:
```
!mfunc wiki_test
	say ayy
```


## Scoreboard shortcuts

These are shortcuts for scoreboard teams and scoreboard players.

Grammar:
```
players_cmd ::= [players_math_cmd, players_test_cmd, players_obj_cmd]
players_math_cmd ::= selector && STR && ["+", "-", "="] && INT && (DATATAG)?
players_test_cmd ::= selector && STR && ["?"] && INT && (INT)?
players_obj_cmd ::= selector && ["reset", "enable"] && STR
```

Examples:
```
@a RRti - 1 {SomeData:Tag}
@a RRti = 10 {SomeData:Tag}
@a RRti ? 5
@a RRti ? 0 10
@a reset RRti
@a enable RRti
@a + RRTimer {SomeData:Tag}
@a - RRTimer {SomeData:Tag}
join RRd_y @a
leave @a
empty RRd_y
```
to
```
scoreboard players remove @a RRti 1 {SomeData:Tag}
scoreboard players set @a RRti 10 {SomeData:Tag}
scoreboard players test @a RRti 5
scoreboard players test @a RRti 0 10
scoreboard players reset @a RRti
scoreboard players enable @a RRti
scoreboard players tag @a add RRTimer {SomeData:Tag}
scoreboard players tag @a remove RRTimer {SomeData:Tag}
scoreboard teams join RRd_y @a
scoreboard teams leave @a
scoreboard teams empty RRd_y
```

## Execute shortcuts

Grammar:
```
execute_cmd ::= "execute"? && selector && coords? && (["detect", "ifblock"] && coords? && block && [INT, STR]?)?
```

## Selector shortcuts

tl;dr 1.13 ranges

