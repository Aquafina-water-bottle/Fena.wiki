## Repeating command blocks
* In general, never set repeating command blocks as always active, and repeating command blocks should be turned off after use.
* They should be generally toggled with a lever and a lamp to indicate it is on

**Rationale**
* Repeating command blocks just cause unnecessary lag
* It is difficult to pinpoint where a repeating command block is in the world
* Even if mistakes happen (because mistakes do happen), if you activated the command block with a lever & lamp, it is easier to spot the active repeating command block.

## `/kill`
Whenever you do a `/kill` command, remember the power that it possesses.

To prevent anything bad from happening, do one or more of the following:
* Put a small radius for a manual `/kill` command
* * eg. `/kill @e[type=armor_stand,r=5]`
* Test it out with a say command before killing it
* * eg. `/say @e[tag=test] ; /kill @e[tag=test]`
* If you want to kill just a few pesky entities, add a count as well
* * eg. `/kill @e[name=hello,c=2]`

**Rationale**

You can kill literally every entity with a mistype.
We have many entities in the world that aren't easily replacable if you kill them.
For example, various item frames, paintings, etc.
This best practice simply lowers the chance for that to become a reality.

## `/kill @e` or `/kill @a` in a repeating command block
If this happens, congratulations, you played yourself.
However, stay put since you're probably near that command block.
There are a few ways of getting rid of this, but by far the easiest way is to use [this text client](https://github.com/ORelio/Minecraft-Console-Client).
With this, you can type even though you are very much dead.
Since you are most likely near your command block, you can most likely type something like the following to purge your area of repeating command blocks:
```
/fill ~-10 ~-10 ~-10 ~10 ~10 ~10 air 0 replace repeating_command_block 0
```
Another option is to download the reigon file, use MCEdit to remove the block and reupload the region file,
but that requires box access, knowledge on how to use MCEdit and way too much time.

## Gamerules
In general, there are plenty of gamerules you can play with, and a select few that you should not ever touch at any time.
The full list of gamerules ranked on priority can be found [[here|Gamerules]]

## Recursive functions
We will all have to deal with these if you ever want to utilize the full power of mcfunctions.
In general, make sure you change the `maxCommandChainLength` gamerule to a relatively low number so you don't overwhelm the server with a metric fuck ton of commands.

## `/say` vs `/tellraw`
When displaying text, `/say` should only be used for debugging / testing purposes.
Instead, `/tellraw` should be used to actually display text for an event, among other things such as `/title`.

**Rationale**

For the most part, you can literally replicate an entire say comand with a tellraw command.
Not only is a say command ugly, but it gives you little to no control on what is actually outputted.




