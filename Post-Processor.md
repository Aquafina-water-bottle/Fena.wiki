# Scoreboard shortcuts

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