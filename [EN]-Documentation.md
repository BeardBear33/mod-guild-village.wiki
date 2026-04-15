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

.village back
.v back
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

.village aoeloot  
.v aoeloot  
➝ Toggles AoE loot on or off  

## Admin Commands  
.gv list [PAGE]   
➝ Lists the guild name and its ID  
Example: .gv list 15  

.gv init [GuildID]
➝ Check and respawn for missing creatures and gameobjects.
Example (Full Scan): .gv init 
Example (Specific scan based on GuildID): .gv init 66 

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

---

# Currency state for guilds [DB]
## gv_currency [LOG]
Log of the currency state for each guild that owns a guild village.
To change values, use an admin command, for example:
* .gv set guildId material4 62
* .gv set guildId material4 -62

---

# Currency drop settings [DB]
## gv_loot
* entry = Creature ID from which the player should receive the material.  
* currency = Material selection  
  * material1  
  * material2  
  * material3  
  * material4  
  * random = Randomly selects 2–4 materials and distributes the following min-max amount between them.  
* chance = Setting the chance whether we get any material at all or not.  
* min_amount = Minimum amount we receive if the chance roll is successful.  
* max_amount = Maximum amount we receive if the chance roll is successful.  

---

# Expedition settings [DB]
## gv_expedition_active [LOG]
Record for currently ongoing and completed expeditions.  

## gv_expedition_guild [LOG]
Record of how many heroes a guild has purchased, how many are currently sent on expeditions, and the maximum number it can purchase.  
Their currently purchased ilvl upgrades. Warning: do not edit anything here.  

## gv_expedition_loot [LOG]
List of items obtained from expeditions for their subsequent distribution.  

## gv_expedition_member_watch [LOG]
Used for the config key "GuildVillage.Expeditions.LootMinMemberAgeDays".  
Each player has the date and time they joined the guild stored here, so they cannot easily trade expedition items.  
If a player changes guild or leaves it, the table updates itself.  
On the first installation of the module, a seed is performed for all current guilds and their members on the server with the date 2025-10-01 00:00:00  

## gv_expedition_catalog
* slot = Warning: you must not exceed the limit of 25 heroes, otherwise the success chance will not work correctly.  
* label_cs = Arbitrary hero name, shown only when purchasing. Warning: also fill in label_en, it can be the same name.  
* label_en = Arbitrary hero name, shown only when purchasing. Warning: also fill in label_cs, it can be the same name.  
* cost_mat1..4 = Cost in materials 1–4  
  * If it is 0, no material is required to purchase.  
* cost_gold = Cost in gold  
  * If it is 0, no gold is required to purchase.  
* succesChance = Base expedition success chance (in %) when sending a given number of heroes (`slot`). If no row exists for the given number of heroes, 100% is used. The value is internally capped at a maximum of 100%.  
  * 1–5 = Normal + Heroic dungeons  
  * 6–10 = 10-man raid  
  * 11–25 = 25-man raid  

## gv_expedition_gear_catalog
* tier_ilvl = Value used in gv_expedition_requirements for specific dungeons/raids.  
* label_cs = Arbitrary catalog item name. Warning: also fill in label_en, it can be the same name.  
* label_en = Arbitrary catalog item name. Warning: also fill in label_cs, it can be the same name.  
* cost_mat1..4 = Cost in materials 1–4  
  * If it is 0, no material is required to purchase.  
* cost_gold = Cost in gold  
  * If it is 0, no gold is required to purchase.  
* enabled = Useful if you have phased content and do not want to allow sending expeditions to higher raids/dungeons than your current phase.  
  * If you set 0 for a given tier_ilvl, you must also set 0 for all following tier_ilvl values.  

## gv_expedition_mission_cost
* mission_name = Arbitrary mission name in the catalog.  
* cost_mat1..4 = Cost in materials 1–4  
  * If it is 0, no material is required to purchase.  
* cost_gold = Cost in gold  
  * If it is 0, no gold is required to purchase.  
* last_update = Informational date and time in case of an adjustment. It is set automatically; there is no need to fill anything in.  

## gv_expedition_requirements
* mission_name = Must match mission_name in gv_expedition_mission_cost.  
* ilvl = Required ilvl for the mission to appear in the catalog; it must use a specific value from gv_expedition_gear_catalog.  
* heroes = Minimum number of heroes required to send them on the mission and to display the mission in the catalog.  

---

# Quest settings [DB]
## gv_guild_quests [LOG]
Record of active quests for each guild that has them unlocked.  

## gv_quest_catalog
* id = Catalog number  
* reset_type = Choice whether it is a daily or weekly quest: `daily` `weekly`    
* quest_type = Choice of what type of quest it will be; based on this, other columns are filled in  
  * kill_boss_normal = Killing dungeon bosses (also counts Heroic bosses). Only `quest_count` is set  
  * kill_boss_heroic = Killing Heroic dungeon bosses. Only `quest_count` is set  
  * kill_creature = Killing specific creatures (can be extended in `gv_quest_creature_multi`). Only `creature_entry`, `quest_count` are set  
  * kill_creature_type = Killing a specific type of creature. Only `creature_type`, `quest_count` are set  
    * beast  
    * undead  
    * elemental  
    * demon  
    * dragonkin  
    * giant  
    * humanoid  
    * critter  
    * mechanical  
  * pvp_kill = Only honorable kills are counted. Only `quest_count` is set  
  * loot_herbal/ores/skinning/fish = Gathering herbs, mining veins, skinning and fishing. Only `quest_count` is set  
  * craft_alchemy/blacksmithing/leatherworking/inscription/tailoring/jewelcrafting/engineering/cooking = Any crafting within the selected profession. Only `quest_count` is set  
  * enchant = Enchanting items. Only `quest_count` is set  
  * disenchant = Disenchanting items. Only `quest_count` is set   
  * craft_item = Crafting a specific item. `item_entry` and `quest_count` are set   
* creature_entry = Filled in only for quest type `kill_creature`, otherwise it must be `0`  
* creature_type = Filled in only for quest type `kill_creature_type`, otherwise it must be empty  
* item_entry = Filled in only for quest type `craft_item`, otherwise it must be `0`  
* quest_count = Required amount to complete the quest   
* required_expansion = `expansion_key` from `gv_upgrade_catalog` – the guild will not receive the quest until it has purchased the expansion.   
* reward1..5 = Here you can choose an individual material type or a random roll. You can also directly specify the itemID you want to give as a reward; items are then sent to the Guild Master by mail.   
  * material1  
  * material2  
  * material3  
  * material4  
  * random = Randomly selects 2–4 materials and distributes the subsequent min-max amount between them. 
* reward1_count..5 = Number of items/materials  
* enabled = If 0, the quest will not be added to the pool.  

## gv_quest_creature_multi
This table is used as an extension if you want to have more creatures for a `kill_creature` type quest.  
* quest_id = Must match the quest in `gv_quest_catalog`, and the quest must be of type `kill_creature`  
* creature_entry = Creature ID for which kills should be counted.  

---

# Production settings [DB]
## gv_production_active [LOG]
List of active productions for each guild.   

## gv_production_catalog
Price settings for production upgrades; only `label_cs`, `label_en`, `cost_material1..4` should be edited.  

## gv_production_upgrade [LOG]
List of purchased upgrades for each guild.   

---

# Teleport platform settings [DB]
## gv_teleport_menu
* id = Catalog number  
* teleporter_entry = Must always be 990203  
* label_cs = Name of the menu entry (must not be empty).  
* label_en = Name of the menu entry (must not be empty).  
* x/y/z/o = Position to which it teleports you (usually the position of another added platform in `gv_expansion_gameobjects`)  
* sort_index = Row ordering in the teleporter menu.  
* expansion_required = If the teleport should be unlocked only with a certain expansion. `expansion_key` from `gv_upgrade_catalog`  

---

# Teleport Command [DB]
## gv_teleport_player [LOG]
Records a new teleport point for the player when using the `.v tp set` command.  

## gv_teleport_back [LOG]
Records the return position after using the `.v tp` command for the `.v back` command.  