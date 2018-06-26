These are the list of possible gamerules for the event server (version **1.12**), specifically for the main world.
Some gamerules should not ever be changed, while some can be.
Here are the expected settings for said gamerules.
Note that regardless of the priority, they should always be reset back to their default values after the event.


## High priority
These gamerules should **NEVER** be changed for any reason what so ever, because changing them will affect other events or the server unintentionally.

#### `/gamerule commandBlockOutput false`
Rationale:
* Everyone's chat will be spammed like no tomorrow.

#### `/gamerule doFireTick false`
Rationale:
* We don't want fire spreading to literally anything
* Rire can be put on anything without disappearing with this setting

#### `/gamerule doMobSpawning false`
Rationale:
* Mobs should never naturally spawn, since you can summon them easily enough.
* We have lots of dark places under and in our maps, where if this is set to true in one event, mobs will spawn in other maps.

#### `/gamerule logAdminCommands false`
Rationale:
* Prevents the server log file from being spammed
* This prevents the log file from being literal gigabytes in size (this happened before)

#### `/gamerule randomTickSpeed 0`
Rationale:
* Prevents anything from growing or disappearing
* This is extremely useful for builds where you don't want specific plants to grow
* If this is ever unset, this will affect many events because many builds rely on this to be set as 0 for things not to grow

#### `/gamerule reducedDebugInfo false`
Rationale:
* When building/teching for events, this info is crutial to determine what is what and where it is
* During any event, no one gets a large advantage being able to see unnecessary debug info


## Medium priority
These gamerules can be changed, but only for very specific scenarios.
* `/gamerule announceAdvancements false`
* `/gamerule disableElytraMovementCheck false`
* `/gamerule doLimitedCrafting false`
* `/gamerule doTileDrops false`
* `/gamerule doWeatherCycle false`
* `/gamerule gameLoopFunction -`
* `/gamerule keepInventory false`
* `/gamerule maxCommandChainLength ?`
* `/gamerule maxEntityCramming 24`
* `/gamerule sendCommandFeedback true`
* `/gamerule mobGriefing false`

## Low priority
These gamerules can be changed and will not affect most events.
* `/gamerule doDaylightCycle false`
* `/gamerule doEntityDrops false` (prevents paintings, item frames from dropping items)
* `/gamerule doMobLoot false`
* `/gamerule naturalRegeneration true`
* `/gamerule showDeathMessages <true|false>`
* `/gamerule spawnRadius 10`
* `/gamerule spectatorsGenerateChunks true`

