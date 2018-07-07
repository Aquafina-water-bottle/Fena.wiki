Note that many practical uses of Fena can be found [here](https://gitlab.com/ego-mc-events/EdgeGamers-Event).

```
# Simple generator (without binary search) to fill 1 to 100 blocks in the z direction
# The number is determined by an objective called "_fill_to"
# any objectives starting with an underscore will have a prefix replace it
# eg. _fill_to -> fena.fill_to
# the prefix is defined below:

!set prefix = fena

# defines an mcfunction file named "fill_1_to_100.mcfunction"
# note that anything starting with "!" is fena
!mfunc fill_1_to_100:

    # note that anything starting with "$" is pyexpander
    $for(num in range(1, 101)):
        # $(num) is the python output, whicn will be a number between 1 and 100
        # shortcut for a selector: _fill_to=$(num) selects anyone with a score of $(num) on the objectie of _fill_to
        @a[_fill_to=$(num)]: fill ~ ~ ~ ~ ~ ~$(num) stonebrick 0
```

turns to:

```
/functions/fena/fill_1_to_100.mcfunction
    execute @a[score_fena.fill_to_min=1,score_fena.fill_to=1] ~ ~ ~ fill ~ ~ ~ ~ ~ ~1 stonebrick 0
    execute @a[score_fena.fill_to_min=2,score_fena.fill_to=2] ~ ~ ~ fill ~ ~ ~ ~ ~ ~2 stonebrick 0
    execute @a[score_fena.fill_to_min=3,score_fena.fill_to=3] ~ ~ ~ fill ~ ~ ~ ~ ~ ~3 stonebrick 0
    execute @a[score_fena.fill_to_min=4,score_fena.fill_to=4] ~ ~ ~ fill ~ ~ ~ ~ ~ ~4 stonebrick 0
    execute @a[score_fena.fill_to_min=5,score_fena.fill_to=5] ~ ~ ~ fill ~ ~ ~ ~ ~ ~5 stonebrick 0
    execute @a[score_fena.fill_to_min=6,score_fena.fill_to=6] ~ ~ ~ fill ~ ~ ~ ~ ~ ~6 stonebrick 0
    execute @a[score_fena.fill_to_min=7,score_fena.fill_to=7] ~ ~ ~ fill ~ ~ ~ ~ ~ ~7 stonebrick 0
    execute @a[score_fena.fill_to_min=8,score_fena.fill_to=8] ~ ~ ~ fill ~ ~ ~ ~ ~ ~8 stonebrick 0
    execute @a[score_fena.fill_to_min=9,score_fena.fill_to=9] ~ ~ ~ fill ~ ~ ~ ~ ~ ~9 stonebrick 0
    execute @a[score_fena.fill_to_min=10,score_fena.fill_to=10] ~ ~ ~ fill ~ ~ ~ ~ ~ ~10 stonebrick 0
    execute @a[score_fena.fill_to_min=11,score_fena.fill_to=11] ~ ~ ~ fill ~ ~ ~ ~ ~ ~11 stonebrick 0
    execute @a[score_fena.fill_to_min=12,score_fena.fill_to=12] ~ ~ ~ fill ~ ~ ~ ~ ~ ~12 stonebrick 0
    execute @a[score_fena.fill_to_min=13,score_fena.fill_to=13] ~ ~ ~ fill ~ ~ ~ ~ ~ ~13 stonebrick 0
    execute @a[score_fena.fill_to_min=14,score_fena.fill_to=14] ~ ~ ~ fill ~ ~ ~ ~ ~ ~14 stonebrick 0
    execute @a[score_fena.fill_to_min=15,score_fena.fill_to=15] ~ ~ ~ fill ~ ~ ~ ~ ~ ~15 stonebrick 0
    execute @a[score_fena.fill_to_min=16,score_fena.fill_to=16] ~ ~ ~ fill ~ ~ ~ ~ ~ ~16 stonebrick 0
    execute @a[score_fena.fill_to_min=17,score_fena.fill_to=17] ~ ~ ~ fill ~ ~ ~ ~ ~ ~17 stonebrick 0
    execute @a[score_fena.fill_to_min=18,score_fena.fill_to=18] ~ ~ ~ fill ~ ~ ~ ~ ~ ~18 stonebrick 0
    execute @a[score_fena.fill_to_min=19,score_fena.fill_to=19] ~ ~ ~ fill ~ ~ ~ ~ ~ ~19 stonebrick 0
    execute @a[score_fena.fill_to_min=20,score_fena.fill_to=20] ~ ~ ~ fill ~ ~ ~ ~ ~ ~20 stonebrick 0
    execute @a[score_fena.fill_to_min=21,score_fena.fill_to=21] ~ ~ ~ fill ~ ~ ~ ~ ~ ~21 stonebrick 0
    execute @a[score_fena.fill_to_min=22,score_fena.fill_to=22] ~ ~ ~ fill ~ ~ ~ ~ ~ ~22 stonebrick 0
    execute @a[score_fena.fill_to_min=23,score_fena.fill_to=23] ~ ~ ~ fill ~ ~ ~ ~ ~ ~23 stonebrick 0
    execute @a[score_fena.fill_to_min=24,score_fena.fill_to=24] ~ ~ ~ fill ~ ~ ~ ~ ~ ~24 stonebrick 0
    execute @a[score_fena.fill_to_min=25,score_fena.fill_to=25] ~ ~ ~ fill ~ ~ ~ ~ ~ ~25 stonebrick 0
    execute @a[score_fena.fill_to_min=26,score_fena.fill_to=26] ~ ~ ~ fill ~ ~ ~ ~ ~ ~26 stonebrick 0
    execute @a[score_fena.fill_to_min=27,score_fena.fill_to=27] ~ ~ ~ fill ~ ~ ~ ~ ~ ~27 stonebrick 0
    execute @a[score_fena.fill_to_min=28,score_fena.fill_to=28] ~ ~ ~ fill ~ ~ ~ ~ ~ ~28 stonebrick 0
    execute @a[score_fena.fill_to_min=29,score_fena.fill_to=29] ~ ~ ~ fill ~ ~ ~ ~ ~ ~29 stonebrick 0
    execute @a[score_fena.fill_to_min=30,score_fena.fill_to=30] ~ ~ ~ fill ~ ~ ~ ~ ~ ~30 stonebrick 0
    execute @a[score_fena.fill_to_min=31,score_fena.fill_to=31] ~ ~ ~ fill ~ ~ ~ ~ ~ ~31 stonebrick 0
    execute @a[score_fena.fill_to_min=32,score_fena.fill_to=32] ~ ~ ~ fill ~ ~ ~ ~ ~ ~32 stonebrick 0
    execute @a[score_fena.fill_to_min=33,score_fena.fill_to=33] ~ ~ ~ fill ~ ~ ~ ~ ~ ~33 stonebrick 0
    execute @a[score_fena.fill_to_min=34,score_fena.fill_to=34] ~ ~ ~ fill ~ ~ ~ ~ ~ ~34 stonebrick 0
    execute @a[score_fena.fill_to_min=35,score_fena.fill_to=35] ~ ~ ~ fill ~ ~ ~ ~ ~ ~35 stonebrick 0
    execute @a[score_fena.fill_to_min=36,score_fena.fill_to=36] ~ ~ ~ fill ~ ~ ~ ~ ~ ~36 stonebrick 0
    execute @a[score_fena.fill_to_min=37,score_fena.fill_to=37] ~ ~ ~ fill ~ ~ ~ ~ ~ ~37 stonebrick 0
    execute @a[score_fena.fill_to_min=38,score_fena.fill_to=38] ~ ~ ~ fill ~ ~ ~ ~ ~ ~38 stonebrick 0
    execute @a[score_fena.fill_to_min=39,score_fena.fill_to=39] ~ ~ ~ fill ~ ~ ~ ~ ~ ~39 stonebrick 0
    execute @a[score_fena.fill_to_min=40,score_fena.fill_to=40] ~ ~ ~ fill ~ ~ ~ ~ ~ ~40 stonebrick 0
    execute @a[score_fena.fill_to_min=41,score_fena.fill_to=41] ~ ~ ~ fill ~ ~ ~ ~ ~ ~41 stonebrick 0
    execute @a[score_fena.fill_to_min=42,score_fena.fill_to=42] ~ ~ ~ fill ~ ~ ~ ~ ~ ~42 stonebrick 0
    execute @a[score_fena.fill_to_min=43,score_fena.fill_to=43] ~ ~ ~ fill ~ ~ ~ ~ ~ ~43 stonebrick 0
    execute @a[score_fena.fill_to_min=44,score_fena.fill_to=44] ~ ~ ~ fill ~ ~ ~ ~ ~ ~44 stonebrick 0
    execute @a[score_fena.fill_to_min=45,score_fena.fill_to=45] ~ ~ ~ fill ~ ~ ~ ~ ~ ~45 stonebrick 0
    execute @a[score_fena.fill_to_min=46,score_fena.fill_to=46] ~ ~ ~ fill ~ ~ ~ ~ ~ ~46 stonebrick 0
    execute @a[score_fena.fill_to_min=47,score_fena.fill_to=47] ~ ~ ~ fill ~ ~ ~ ~ ~ ~47 stonebrick 0
    execute @a[score_fena.fill_to_min=48,score_fena.fill_to=48] ~ ~ ~ fill ~ ~ ~ ~ ~ ~48 stonebrick 0
    execute @a[score_fena.fill_to_min=49,score_fena.fill_to=49] ~ ~ ~ fill ~ ~ ~ ~ ~ ~49 stonebrick 0
    execute @a[score_fena.fill_to_min=50,score_fena.fill_to=50] ~ ~ ~ fill ~ ~ ~ ~ ~ ~50 stonebrick 0
    execute @a[score_fena.fill_to_min=51,score_fena.fill_to=51] ~ ~ ~ fill ~ ~ ~ ~ ~ ~51 stonebrick 0
    execute @a[score_fena.fill_to_min=52,score_fena.fill_to=52] ~ ~ ~ fill ~ ~ ~ ~ ~ ~52 stonebrick 0
    execute @a[score_fena.fill_to_min=53,score_fena.fill_to=53] ~ ~ ~ fill ~ ~ ~ ~ ~ ~53 stonebrick 0
    execute @a[score_fena.fill_to_min=54,score_fena.fill_to=54] ~ ~ ~ fill ~ ~ ~ ~ ~ ~54 stonebrick 0
    execute @a[score_fena.fill_to_min=55,score_fena.fill_to=55] ~ ~ ~ fill ~ ~ ~ ~ ~ ~55 stonebrick 0
    execute @a[score_fena.fill_to_min=56,score_fena.fill_to=56] ~ ~ ~ fill ~ ~ ~ ~ ~ ~56 stonebrick 0
    execute @a[score_fena.fill_to_min=57,score_fena.fill_to=57] ~ ~ ~ fill ~ ~ ~ ~ ~ ~57 stonebrick 0
    execute @a[score_fena.fill_to_min=58,score_fena.fill_to=58] ~ ~ ~ fill ~ ~ ~ ~ ~ ~58 stonebrick 0
    execute @a[score_fena.fill_to_min=59,score_fena.fill_to=59] ~ ~ ~ fill ~ ~ ~ ~ ~ ~59 stonebrick 0
    execute @a[score_fena.fill_to_min=60,score_fena.fill_to=60] ~ ~ ~ fill ~ ~ ~ ~ ~ ~60 stonebrick 0
    execute @a[score_fena.fill_to_min=61,score_fena.fill_to=61] ~ ~ ~ fill ~ ~ ~ ~ ~ ~61 stonebrick 0
    execute @a[score_fena.fill_to_min=62,score_fena.fill_to=62] ~ ~ ~ fill ~ ~ ~ ~ ~ ~62 stonebrick 0
    execute @a[score_fena.fill_to_min=63,score_fena.fill_to=63] ~ ~ ~ fill ~ ~ ~ ~ ~ ~63 stonebrick 0
    execute @a[score_fena.fill_to_min=64,score_fena.fill_to=64] ~ ~ ~ fill ~ ~ ~ ~ ~ ~64 stonebrick 0
    execute @a[score_fena.fill_to_min=65,score_fena.fill_to=65] ~ ~ ~ fill ~ ~ ~ ~ ~ ~65 stonebrick 0
    execute @a[score_fena.fill_to_min=66,score_fena.fill_to=66] ~ ~ ~ fill ~ ~ ~ ~ ~ ~66 stonebrick 0
    execute @a[score_fena.fill_to_min=67,score_fena.fill_to=67] ~ ~ ~ fill ~ ~ ~ ~ ~ ~67 stonebrick 0
    execute @a[score_fena.fill_to_min=68,score_fena.fill_to=68] ~ ~ ~ fill ~ ~ ~ ~ ~ ~68 stonebrick 0
    execute @a[score_fena.fill_to_min=69,score_fena.fill_to=69] ~ ~ ~ fill ~ ~ ~ ~ ~ ~69 stonebrick 0
    execute @a[score_fena.fill_to_min=70,score_fena.fill_to=70] ~ ~ ~ fill ~ ~ ~ ~ ~ ~70 stonebrick 0
    execute @a[score_fena.fill_to_min=71,score_fena.fill_to=71] ~ ~ ~ fill ~ ~ ~ ~ ~ ~71 stonebrick 0
    execute @a[score_fena.fill_to_min=72,score_fena.fill_to=72] ~ ~ ~ fill ~ ~ ~ ~ ~ ~72 stonebrick 0
    execute @a[score_fena.fill_to_min=73,score_fena.fill_to=73] ~ ~ ~ fill ~ ~ ~ ~ ~ ~73 stonebrick 0
    execute @a[score_fena.fill_to_min=74,score_fena.fill_to=74] ~ ~ ~ fill ~ ~ ~ ~ ~ ~74 stonebrick 0
    execute @a[score_fena.fill_to_min=75,score_fena.fill_to=75] ~ ~ ~ fill ~ ~ ~ ~ ~ ~75 stonebrick 0
    execute @a[score_fena.fill_to_min=76,score_fena.fill_to=76] ~ ~ ~ fill ~ ~ ~ ~ ~ ~76 stonebrick 0
    execute @a[score_fena.fill_to_min=77,score_fena.fill_to=77] ~ ~ ~ fill ~ ~ ~ ~ ~ ~77 stonebrick 0
    execute @a[score_fena.fill_to_min=78,score_fena.fill_to=78] ~ ~ ~ fill ~ ~ ~ ~ ~ ~78 stonebrick 0
    execute @a[score_fena.fill_to_min=79,score_fena.fill_to=79] ~ ~ ~ fill ~ ~ ~ ~ ~ ~79 stonebrick 0
    execute @a[score_fena.fill_to_min=80,score_fena.fill_to=80] ~ ~ ~ fill ~ ~ ~ ~ ~ ~80 stonebrick 0
    execute @a[score_fena.fill_to_min=81,score_fena.fill_to=81] ~ ~ ~ fill ~ ~ ~ ~ ~ ~81 stonebrick 0
    execute @a[score_fena.fill_to_min=82,score_fena.fill_to=82] ~ ~ ~ fill ~ ~ ~ ~ ~ ~82 stonebrick 0
    execute @a[score_fena.fill_to_min=83,score_fena.fill_to=83] ~ ~ ~ fill ~ ~ ~ ~ ~ ~83 stonebrick 0
    execute @a[score_fena.fill_to_min=84,score_fena.fill_to=84] ~ ~ ~ fill ~ ~ ~ ~ ~ ~84 stonebrick 0
    execute @a[score_fena.fill_to_min=85,score_fena.fill_to=85] ~ ~ ~ fill ~ ~ ~ ~ ~ ~85 stonebrick 0
    execute @a[score_fena.fill_to_min=86,score_fena.fill_to=86] ~ ~ ~ fill ~ ~ ~ ~ ~ ~86 stonebrick 0
    execute @a[score_fena.fill_to_min=87,score_fena.fill_to=87] ~ ~ ~ fill ~ ~ ~ ~ ~ ~87 stonebrick 0
    execute @a[score_fena.fill_to_min=88,score_fena.fill_to=88] ~ ~ ~ fill ~ ~ ~ ~ ~ ~88 stonebrick 0
    execute @a[score_fena.fill_to_min=89,score_fena.fill_to=89] ~ ~ ~ fill ~ ~ ~ ~ ~ ~89 stonebrick 0
    execute @a[score_fena.fill_to_min=90,score_fena.fill_to=90] ~ ~ ~ fill ~ ~ ~ ~ ~ ~90 stonebrick 0
    execute @a[score_fena.fill_to_min=91,score_fena.fill_to=91] ~ ~ ~ fill ~ ~ ~ ~ ~ ~91 stonebrick 0
    execute @a[score_fena.fill_to_min=92,score_fena.fill_to=92] ~ ~ ~ fill ~ ~ ~ ~ ~ ~92 stonebrick 0
    execute @a[score_fena.fill_to_min=93,score_fena.fill_to=93] ~ ~ ~ fill ~ ~ ~ ~ ~ ~93 stonebrick 0
    execute @a[score_fena.fill_to_min=94,score_fena.fill_to=94] ~ ~ ~ fill ~ ~ ~ ~ ~ ~94 stonebrick 0
    execute @a[score_fena.fill_to_min=95,score_fena.fill_to=95] ~ ~ ~ fill ~ ~ ~ ~ ~ ~95 stonebrick 0
    execute @a[score_fena.fill_to_min=96,score_fena.fill_to=96] ~ ~ ~ fill ~ ~ ~ ~ ~ ~96 stonebrick 0
    execute @a[score_fena.fill_to_min=97,score_fena.fill_to=97] ~ ~ ~ fill ~ ~ ~ ~ ~ ~97 stonebrick 0
    execute @a[score_fena.fill_to_min=98,score_fena.fill_to=98] ~ ~ ~ fill ~ ~ ~ ~ ~ ~98 stonebrick 0
    execute @a[score_fena.fill_to_min=99,score_fena.fill_to=99] ~ ~ ~ fill ~ ~ ~ ~ ~ ~99 stonebrick 0
    execute @a[score_fena.fill_to_min=100,score_fena.fill_to=100] ~ ~ ~ fill ~ ~ ~ ~ ~ ~100 stonebrick 0
```



A more complex example:

```
# taken as a sample from lib/event/virus_common.fena
# this file named "test.fena" was used by command line: `fena.py test.fena`

!set prefix = virus
!set constobj = number

# any valid python code can be put here
$py:
    from typing import NamedTuple

    class MfuncInput(NamedTuple):
        mfunc_name: str
        var_name: str
        objective: str

    countdown_mfunc_input = MfuncInput("countdown", "&Countdown", "_icd")
    gametime_mfunc_input = MfuncInput("gametime", "&GameTime", "_igt")
    glowing_mfunc_input = MfuncInput("glowing", "&GlowingUntil", "_igl")
    mfunc_inputs = [countdown_mfunc_input, gametime_mfunc_input, glowing_mfunc_input]


# creates three mcfunctions using the pyexpander for loop
$for(mfunc_input in mfunc_inputs):
    $py:
        mfunc_name, var_name, objective = mfunc_input

    # _stand: sets the variable name and displays the minutes/seconds
    !mfunc calc_input_$(mfunc_name):

        # anything inside $() is evaluated in python, and is replaced with the string of the result
        # this specifically is a shortcut for scoreboard players operation
        # eg. "_cl" -> "virus.cl"
        $(var_name) _cl = @s $(objective)

        # another scoreboard players operation shortcut, with the number objective being "number"
        # this is specified as the "constobj" (constants objective) above
        $(var_name) _cl *= 20

        # sets total seconds
        $(var_name)TotalSeconds _cl = @s $(objective)

        # sets general minutes
        $(var_name)Minutes _cl = @s $(objective)
        $(var_name)Minutes _cl /= 60

        # sets display seconds to armor stand and variable
        @s $(objective) %= 60
        $(var_name)Seconds _cl = @s $(objective)

        # sets the first digit of the seconds as 0 if seconds < 10
        # so x:9 displays as :09, and x:20 displays as x:20 (reset)
        $(var_name)Additional reset _cl

        # execute shortcut with ":"
        # notice the 1.13-esque score selector
        @s[$(objective)=..9]: $(var_name)Additional _cl = 0

        # scoreboard players set shortcut
        @s $(objective) = 0


# note that objectives are also parsed correctly in this tellraw!
!mfunc display_settings:
    title @s actionbar {"text":"","extra":[
        {"text":"Initial game time: [","color":"green"},
            {"score":{"name":"&GameTimeMinutes","objective":"_cl"},"color":"yellow","bold":"true"},
            {"text":":","color":"yellow","bold":"true"},
            {"score":{"name":"&GameTimeAdditional","objective":"_cl"},"color":"yellow","bold":"true"},
            {"score":{"name":"&GameTimeSeconds","objective":"_cl"},"color":"yellow","bold":"true"},
            {"text":" (","color":"yellow"},
            {"score":{"name":"&GameTimeTotalSeconds","objective":"_cl"},"color":"yellow"},
            {"text":"s)","color":"yellow"},

        {"text":"], Glowing until: [","color":"green"},
            {"score":{"name":"&GlowingUntilMinutes","objective":"_cl"},"color":"yellow","bold":"true"},
            {"text":":","color":"yellow","bold":"true"},
            {"score":{"name":"&GlowingUntilAdditional","objective":"_cl"},"color":"yellow","bold":"true"},
            {"score":{"name":"&GlowingUntilSeconds","objective":"_cl"},"color":"yellow","bold":"true"},
            {"text":" (","color":"yellow"},
            {"score":{"name":"&GlowingUntilTotalSeconds","objective":"_cl"},"color":"yellow"},
            {"text":"s)","color":"yellow"},

        {"text":"], Countdown: [","color":"green"},
            {"score":{"name":"&CountdownMinutes","objective":"_cl"},"color":"yellow","bold":"true"},
            {"text":":","color":"yellow","bold":"true"},
            {"score":{"name":"&CountdownAdditional","objective":"_cl"},"color":"yellow","bold":"true"},
            {"score":{"name":"&CountdownSeconds","objective":"_cl"},"color":"yellow","bold":"true"},
            {"text":" (","color":"yellow"},
            {"score":{"name":"&CountdownTotalSeconds","objective":"_cl"},"color":"yellow"},
            {"text":"s)","color":"yellow"},

        {"text":"]","color":"green"}
    ]}

```

turns to

```
functions/fena/calc_input_countdown.mcfunction
    scoreboard players operation &Countdown virus.cl = @s virus.icd
    scoreboard players operation &Countdown virus.cl *= 20 number
    scoreboard players operation &CountdownTotalSeconds virus.cl = @s virus.icd
    scoreboard players operation &CountdownMinutes virus.cl = @s virus.icd
    scoreboard players operation &CountdownMinutes virus.cl /= 60 number
    scoreboard players operation @s virus.icd %= 60 number
    scoreboard players operation &CountdownSeconds virus.cl = @s virus.icd
    scoreboard players reset &CountdownAdditional virus.cl
    execute @s[score_virus.icd=9] ~ ~ ~ scoreboard players set &CountdownAdditional virus.cl 0
    scoreboard players set @s virus.icd 0

/mnt/c/Users/Austin-zs/Documents/Austin/powder game code/Programming/Github/Fena.wiki/functions/fena/calc_input_gametime.mcfunction
    scoreboard players operation &GameTime virus.cl = @s virus.igt
    scoreboard players operation &GameTime virus.cl *= 20 number
    scoreboard players operation &GameTimeTotalSeconds virus.cl = @s virus.igt
    scoreboard players operation &GameTimeMinutes virus.cl = @s virus.igt
    scoreboard players operation &GameTimeMinutes virus.cl /= 60 number
    scoreboard players operation @s virus.igt %= 60 number
    scoreboard players operation &GameTimeSeconds virus.cl = @s virus.igt
    scoreboard players reset &GameTimeAdditional virus.cl
    execute @s[score_virus.igt=9] ~ ~ ~ scoreboard players set &GameTimeAdditional virus.cl 0
    scoreboard players set @s virus.igt 0

/mnt/c/Users/Austin-zs/Documents/Austin/powder game code/Programming/Github/Fena.wiki/functions/fena/calc_input_glowing.mcfunction
    scoreboard players operation &GlowingUntil virus.cl = @s virus.igl
    scoreboard players operation &GlowingUntil virus.cl *= 20 number
    scoreboard players operation &GlowingUntilTotalSeconds virus.cl = @s virus.igl
    scoreboard players operation &GlowingUntilMinutes virus.cl = @s virus.igl
    scoreboard players operation &GlowingUntilMinutes virus.cl /= 60 number
    scoreboard players operation @s virus.igl %= 60 number
    scoreboard players operation &GlowingUntilSeconds virus.cl = @s virus.igl
    scoreboard players reset &GlowingUntilAdditional virus.cl
    execute @s[score_virus.igl=9] ~ ~ ~ scoreboard players set &GlowingUntilAdditional virus.cl 0
    scoreboard players set @s virus.igl 0

/mnt/c/Users/Austin-zs/Documents/Austin/powder game code/Programming/Github/Fena.wiki/functions/fena/display_settings.mcfunction
    title @s actionbar {"text":"","extra":[{"text":"Initial game time: [","color":"green"},{"score":{"name":"&GameTimeMinutes","objective":"virus.cl"},"color":"yellow","bold":"true"},{"text":":","color":"yellow","bold":"true"},{"score":{"name":"&GameTimeAdditional","objective":"virus.cl"},"color":"yellow","bold":"true"},{"score":{"name":"&GameTimeSeconds","objective":"virus.cl"},"color":"yellow","bold":"true"},{"text":" (","color":"yellow"},{"score":{"name":"&GameTimeTotalSeconds","objective":"virus.cl"},"color":"yellow"},{"text":"s)","color":"yellow"},{"text":"], Glowing until: [","color":"green"},{"score":{"name":"&GlowingUntilMinutes","objective":"virus.cl"},"color":"yellow","bold":"true"},{"text":":","color":"yellow","bold":"true"},{"score":{"name":"&GlowingUntilAdditional","objective":"virus.cl"},"color":"yellow","bold":"true"},{"score":{"name":"&GlowingUntilSeconds","objective":"virus.cl"},"color":"yellow","bold":"true"},{"text":" (","color":"yellow"},{"score":{"name":"&GlowingUntilTotalSeconds","objective":"virus.cl"},"color":"yellow"},{"text":"s)","color":"yellow"},{"text":"], Countdown: [","color":"green"},{"score":{"name":"&CountdownMinutes","objective":"virus.cl"},"color":"yellow","bold":"true"},{"text":":","color":"yellow","bold":"true"},{"score":{"name":"&CountdownAdditional","objective":"virus.cl"},"color":"yellow","bold":"true"},{"score":{"name":"&CountdownSeconds","objective":"virus.cl"},"color":"yellow","bold":"true"},{"text":" (","color":"yellow"},{"score":{"name":"&CountdownTotalSeconds","objective":"virus.cl"},"color":"yellow"},{"text":"s)","color":"yellow"},{"text":"]","color":"green"}]}

```

