# **WIP**
# Basic setup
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
# Village upgrade settings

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
