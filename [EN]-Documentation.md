# Commands
## Player Commands
.village teleport / tp  
.v teleport / tp  
➝ Teleports to the guild village.  

.village tp set  
.v tp set  
➝ Saves a teleport point.  

.village info / i  
.v info / i  
➝ Displays guild+boss+production status.  

.village production / p  
.v production /p  
➝ show production status  

.village currency / c  
.v currency / c  
➝ show materials & caps  

.village boss / b  
.v boss / b  
➝ show bosses status  

.village expedition / e  
.v expedition / e  
➝ show expedition status  

.village back / b  
.v back / b  
➝ Teleports you back to your last position after using .v tp  
> Only in the open world.  

.village questdaily / qd  
.v questdaily / qd  
➝ show active daily quest  
> If more than one quest is enabled, pagination is used to switch between the quest pages.   
> Example: .village questdaily 5  

.village questweekly / qw  
.v questweekly / qw  
➝ show active weekly quest  
> If more than one quest is enabled, pagination is used to switch between the quest pages.  
> Example: .village questweekly 5  

## Admin Commands  
.gv list [PAGE]   
➝ Lists the guild name and its ID  
Example: .gv list 15  

.gv set <GUILDID> <material1|2|3|4> <50>  
➝ Adds or removes materials for a guild  
Example: .gv set 46 material2 50  
Example: .gv set 42 material3 -50  

.gv create [GUILDID] [ignorecap]  
➝ Manually creates a guild village for the specified guild (without cost check).  
If **GUILDID** is not provided, the guild of the current GM will be used.  
The optional parameter **ignorecap** (0/1) determines whether to ignore the limit defined by `GuildVillage.MaxVillages` (useful for testing or events).  
Example (own guild): `.gv create`  
Example (another guild, ignoring cap): `.gv create 42 1`  

.gv delete GUILDID  
➝ Completely removes the specified guild’s village from the database (`customs.gv_guild`, `customs.gv_currency`, `customs.gv_upgrades`, `creature`, `gameobject`) and also deletes all related objects from the world.  
Use with caution — this command permanently deletes all data associated with the village.  
Example: `.gv delete 42`

.gv reset GUILDID  
➝ Resets the entire village for the specified guild: instantly despawns creatures and objects in its **phaseMask** on map **37**, deletes related records (`customs.gv_upgrades`, `creature`, `gameobject`, resets `timber/stone/iron/crystal` in `customs.gv_currency`), and then **reinstalls** the base layout (`base`).  
Example: `.gv reset 48`

.gv creature ENTRY [MOVEMENTTYPE SPAWNDIST SPAWNTIMESECS]  
➝ Adds a **creature template** to `customs.gv_creature_template` for the **base** layout on map **37** at the player’s current position.  
Defaults (if not specified): `MOVEMENTTYPE=1`, `SPAWNDIST=15`, `SPAWNTIMESECS=300`.  
Example (entry only): `.gv creature 12345`  
Example (all parameters): `.gv creature 12345 0 5 600`

.gv excreature EXPANSIONKEY ENTRY FACTION [MOVEMENTTYPE SPAWNDIST SPAWNTIMESECS]  
➝ Adds an **expansion creature template** to `customs.gv_expansion_creatures` (`expansion_key`), map **37**, at player position.  
`FACTION` can be `0/1/2` or `both/alliance/horde`.  
Defaults: `MOVEMENTTYPE=0`, `SPAWNDIST=0`, `SPAWNTIMESECS=300`.  
Example (minimum): `.gv excreature vendor_armorer 12345 both`  
Example (full): `.gv excreature vendor_armorer 12345 alliance 1 10 900`

.gv object ENTRY [SPAWNTIMESECS]  
➝ Adds a **gameobject template** to `customs.gv_gameobject_template` for the **base** layout on map **37** at the player’s current position. Rotation is set to `0/0/0/0`.  
Default: `SPAWNTIMESECS=0`.  
Example (default): `.gv object 178123`  
Example (with respawn): `.gv object 178123 120`

.gv exobject EXPANSIONKEY ENTRY FACTION [SPAWNTIMESECS]  
➝ Adds an **expansion gameobject template** to `customs.gv_expansion_gameobjects` (`expansion_key`), map **37**, at player’s position. Rotation `0/0/0/0`.  
`FACTION` can be `0/1/2` or `both/alliance/horde`.  
Default: `SPAWNTIMESECS=0`.  
Example (default): `.gv exobject vendor_armorer 178123 horde`  
Example (with respawn): `.gv exobject vendor_armorer 178123 2 300`

> Notes:  
> - All “add” commands take **coordinates and orientation from the player’s current position**, store **map=37** and layout `base` (for expansions, `expansion_key` as specified).  
> - `reset` applies **instantly** (live creatures and objects vanish immediately) and performs a **live reinstallation** of the base layout.  
> - However, a server restart is always recommended to avoid visual duplication of objects or NPCs.

---

# Basic setup [DB]
If a table name is followed by [LOG], it is a table used for important writes and you should avoid making custom changes to it.

## gv_guild [LOG]
Records purchased guild villages.  
If you want to delete a guild’s village, use the command: `.gv delete <ID>`.

## gv_creature_template
Defines which CREATUREs should spawn when a village is created.  
Note: If you add a record here after the village has already been created, the CREATUREs will not spawn retroactively.

## gv_gameobject_template
Defines which GAMEOBJECTs should spawn when a village is created.  
Note: If you add a record here after the village has already been created, the GAMEOBJECT will not spawn retroactively.

---
# Village upgrade settings [DB]

## gv_upgrade_catalog
* id = Catalog number (I recommend high values for custom records for update safety).  
* category = NPC menu category (text): "trainers", "professions", "portal", "objects", "vendor", "others".  
* expansion_key = Arbitrary upgrade key; links to (gv_expansion_gameobjects, gv_expansion_creatures, gv_upgrade_poi).  
* expansion_key_required = Optional prerequisite key; the item is visible but “locked” until the prerequisite is purchased.  
* label_cs / label_en = Item name in the menu (must not be empty).  
* info_cs / info_en = Optional additional description shown in the menu.  
* cost_material1..4 = Cost in materials 1–4.  
* sort_order = Display order at the NPC (ascending).  
* catalog_npc = Which NPC sells the item. 0 = **both NPCs**, 1 = **Guild Village Core** only, 2 = **Expedition Camp Core** only.  
* enabled = Enables selling the item; 0 = hidden, NULL/1 = enabled (default).  

## gv_upgrades [LOG]
Purchase log for each guild (prevents duplicate installations of the same `expansion_key`).  

## gv_upgrade_poi
* id = Catalog number (I recommend high values for custom records).  
* expansion_key = If you want to add a POI for the guard, enter the `expansion_key` from `gv_upgrade_catalog` here.  
* faction = Who will see the POI at the guard: 0 = Alliance + Horde, 1 = Alliance, 2 = Horde.  
* poi_id = ID from `world.points_of_interest`.  
* name_cs / name_en = Label of the option at the guard.  

## gv_expansion_creatures
* id = Catalog number (I recommend high values).  
* expansion_key = Key from `gv_upgrade_catalog` for which CREATUREs should spawn.  
* entry = CREATURE ID to spawn.  
* map = Map ID. 
* position_x/y/z = Coordinates.  
* orientation = Orientation (radians).  
* spawntimesecs = Respawn time after death.  
* spawndist = Wander distance (for movement).  
* movementtype = Behavior: 0 = stands in place, 1 = random movement up to `spawndist`.  
* faction = Which faction the upgrade is available to and will be installed for: 0 = both, 1 = Alliance, 2 = Horde.  
  * The catalog item is shown to a faction only if there is content for its `expansion_key` for that faction (or neutral = 0).  

## gv_expansion_gameobjects
* id = Catalog number (I recommend high values).  
* expansion_key = Key from `gv_upgrade_catalog` for which GAMEOBJECTs should spawn.  
* entry = GAMEOBJECT ID to spawn.  
* map = Map ID.  
* position_x/y/z = Coordinates.  
* orientation = Orientation (radians).  
* rotation0..3 = GO rotation (quaternion).  
* spawntimesecs = If the GO does not respawn, set 0; otherwise the respawn time.  
* faction = Which faction the upgrade is available to and will be installed for: 0 = both, 1 = Alliance, 2 = Horde.  
  * The catalog item is shown to a faction only if there is content for its `expansion_key` for that faction (or neutral = 0).
