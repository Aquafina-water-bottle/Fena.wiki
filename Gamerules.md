
# Gamerules
These are the list of possible gamerules for the 1.12 event server, specifically for the main world.
Some gamerules should not ever be changed, while some can be.
Here are the expected settings for said gamerules.
Note that regardless of the priority, they should always be reset back to their default values after the event.

## High priority
* These gamerules should never be changed for any reason what so ever.
#### `/gamerule commandBlockOutput false`
#### `/gamerule doFireTick false`
#### `/gamerule doMobSpawning false`
#### `/gamerule logAdminCommands false`
#### `/gamerule mobGriefing false`
#### `/gamerule randomTickSpeed 0`
#### `/gamerule reducedDebugInfo false`

## Medium priority
#### `/gamerule announceAdvancements false`
#### `/gamerule disableElytraMovementCheck false`
#### `/gamerule doLimitedCrafting false`
#### `/gamerule doTileDrops false`
#### `/gamerule doWeatherCycle false`
#### `/gamerule gameLoopFunction -`
#### `/gamerule keepInventory <true|false>`
#### `/gamerule maxCommandChainLength ?`
#### `/gamerule maxEntityCramming 24`
#### `/gamerule sendCommandFeedback true`

## Low priority
#### `/gamerule doDaylightCycle false`
#### `/gamerule doEntityDrops false`
* eg. paintings, item frames, etc.
#### `/gamerule doMobLoot false`
#### `/gamerule naturalRegeneration true`
#### `/gamerule showDeathMessages <true|false>`
#### `/gamerule spawnRadius 10`
#### `/gamerule spectatorsGenerateChunks true`
