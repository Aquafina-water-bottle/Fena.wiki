To access the config, first run the following in command line:
* Windows: `pip show fena`
* Linux: `pip3 show fena`

From there, go to the location as specified, and then go under `fenalib/config`.
For example, the location for Linux users should be `~/.local/lib/python<version>/site-packages/fenalib/config`.

The main config file should be `config.ini`.
Each option should have their own comment describing its purpose.
Note the syntax does not allow spaces between commas or equal signs.

# Example `config.ini`
```
# version as "1.12" or "1.13"
version=1.12

# whether this is used as a part of ego (edgegamers organization) or not
# this should be set to false unless you actually are using this for the ego event server
ego=true

# all commands that can be put before a regular command
# might be removed soon
leading_commands=execute

# any commands that require "minecraft:" before it due to conflicts with plugins
plugin_conflict_commands=tp,weather,gamemode
```

The other config files include json data carriers.
* `blocks.json`: Specifies all string block ids (without `minecraft:`)
* `bossbar.json`: (Unused) specifies the parse type of multiple bossbar sub commands
* `command_names.json`: Specifies all beginning command names
* `effects.json`: Specifies all string effect id names (without `minecraft:`)
* `entities.json`: Specifies all entity id names (without `minecraft:`)
* `execute.json`: Defines various data relating to the execute command including dimension shortcuts and regular execute shortcut names
* `items.json`: Specifies all item id names (without `minecraft:`)
* `particles.json`: (Unused) Specifies all particle id names (without `minecraft:`)
* `replaceitem.json`: Specifies all replaceitem slots for both entities and blocks (without beginning with `slot.` for 1.12)
* `scoreboard.json`: Specifies operator shortcut replacements
* `selector.json`: Specifies the parse type for each selector shortcut
* `team_options.json`: Specifies the parse type of multiple team sub commands

