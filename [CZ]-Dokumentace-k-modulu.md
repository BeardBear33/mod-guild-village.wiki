# **WIP**
# Základní nastavení
Pokud je za názvem tabulky uvedeno [LOG], jde o tabulku pro důležité zápisy, do kterých není vhodné dělat vlastní změny.

## gv_guild [LOG]
Zapisuje zakoupené guildovní vesnice.  
Pokud chcete někomu smazat guildovní vesnici, dělejte to přes příkaz: `.gv delete <ID>`.

## gv_creature_template
Definuje, jaké CREATURE se mají spawnout při vytvoření vesnice.  
Pozn.: Pokud zde přidáte záznam až po vytvoření vesnice, CREATURE se nespawnou dodatečně.

## gv_gameobject_template
Definuje, jaké GAMEOBJECTY se mají spawnout při vytvoření vesnice.  
Pozn.: Pokud zde přidáte záznam až po vytvoření vesnice, GAMEOBJECT se nespawne dodatečně.

---
# Nastavení vylepšení vesnice

## gv_upgrade_catalog
* id = Katalogové číslo (doporučuji vysoké hodnoty pro vlastní záznamy kvůli bezpečnosti updatů).  
* category = Kategorie v menu NPC (textová): "trainers", "professions", "portal", "objects", "vendor", "others".  
* expansion_key = Libovolný název rozšíření; propojuje se s (gv_expansion_gameobjects, gv_expansion_creatures, gv_upgrade_poi).  
* expansion_key_required = Volitelný klíč – prerekvizita; položka je viditelná, ale „zamčená“, dokud není koupeno.  
* label_cs / label_en = Název položky v menu (nesmí být prázdné).  
* info_cs / info_en = Volitelný doplňkový popis pro položku v menu.  
* cost_material1..4 = Cena v materiálech 1–4.  
* sort_order = Pořadí zobrazení u NPC (vzestupně).  
* catalog_npc = Které NPC položku prodává. 0 = **obě NPC**, 1 = pouze **Guild Village Core**, 2 = pouze **Expedition Camp Core**  
* enabled = Povoluje prodej položky; 0 = skryto, NULL/1 = povoleno (default).  

## gv_upgrades [LOG]
Log nákupů pro každou guildu (blokuje duplicitní instalace stejného `expansion_key`).  

## gv_upgrade_poi
* id = Katalogové číslo (doporučuji vysoké hodnoty pro vlastní záznamy).  
* expansion_key = Pokud chcete přidat POI pro guarda, zadejte zde `expansion_key` z tabulky `gv_upgrade_catalog`.  
* faction = Kdo u guarda uvidí POI: 0 = Alliance + Horde, 1 = Alliance, 2 = Horde.  
* poi_id = ID z `world.points_of_interest`.  
* name_cs / name_en = Název volby u guarda.  

## gv_expansion_creatures
* id = Katalogové číslo (doporučuji vysoké hodnoty). 
* expansion_key = Klíč z `gv_upgrade_catalog`, pro který se mají spawnout CREATURE.  
* entry = ID CREATURE, které se mají spawnout.  
* map = Map ID. 
* position_x/y/z = Souřadnice.  
* orientation = Orientace (radiany).  
* spawntimesecs = Respawn time po smrti.  
* spawndist = Wander distance (pro pohyb).  
* movementtype = Chování: 0 = stojí na místě, 1 = náhodný pohyb do vzdálenosti `spawndist`.  
* faction = Pro kterou frakci je upgrade dostupný a bude nainstalován: 0 = obě, 1 = Alliance, 2 = Horde.  
  * Položka v katalogu se frakci zobrazí jen tehdy, když pro její `expansion_key` existuje obsah pro danou frakci (nebo neutrální = 0).  

## gv_expansion_gameobjects
* id = Katalogové číslo (doporučuji vysoké hodnoty).  

* expansion_key = Klíč z `gv_upgrade_catalog`, pro který se mají spawnout GAMEOBJECTS.  
* entry = ID GAMEOBJECT, který se má spawnout.  
* map = Map ID.  
* position_x/y/z = Souřadnice.  
* orientation = Orientace (radiany).  
* rotation0..3 = Rotace GO (kvaternion).  
* spawntimesecs = Pokud se GO nerespawnuje, nastavte 0; jinak čas respawnu.  
* faction = Pro kterou frakci je upgrade dostupný a bude nainstalován: 0 = obě, 1 = Alliance, 2 = Horde.  
  * Položka v katalogu se frakci zobrazí jen tehdy, když pro její `expansion_key` existuje obsah pro danou frakci (nebo neutrální = 0). 

---
# Stav měny pro guildy
## gv_currency
---
# Nastavení dropu currency
## gv_loot
---
# Nastavení Expedic
## gv_expedition_active
## gv_expedition_catalog
## gv_expedition_gear_catalog
## gv_expedition_guild
## gv_expedition_loot
## gv_expedition_member_watch
## gv_expedition_mission_cost
## gv_expedition_requirements
---
# Nastavení úkolů
## gv_guild_quests
## gv_quest_catalog
## gv_quest_creature_multi
--
# Nastavení produkce
## gv_production_active
## gv_production_catalog
## gv_production_upgrade
--
# Nastavení teleportéru
## gv_teleport_menu
## gv_teleport_player

---
# Stav měny pro guildy
## gv_currency [LOG]
---
# Nastavení dropu currency
## gv_loot
---
# Nastavení Expedic
## gv_expedition_active [LOG]
## gv_expedition_catalog
## gv_expedition_gear_catalog
## gv_expedition_guild
## gv_expedition_loot [LOG]
## gv_expedition_member_watch [LOG]
## gv_expedition_mission_cost
## gv_expedition_requirements
---
# Nastavení úkolů
## gv_guild_quests [LOG]
## gv_quest_catalog
## gv_quest_creature_multi
--
# Nastavení produkce
## gv_production_active [LOG]
## gv_production_catalog
## gv_production_upgrade
--
# Nastavení teleportéru
## gv_teleport_menu
## gv_teleport_player [LOG]
## gv_teleport_back [LOG]