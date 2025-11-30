# Příkazy
## Příkazy pro hráče
.village teleport / tp  
.v teleport / tp  
➝ Teleportuje do guild vesnice.  

.village tp set  
.v tp set  
➝ Uloží teleportační bod.  

.village info / i  
.v info / i  
➝ Zobrazí stav currency+boss+produkci pro guildu.  

.village production / p  
.v production /p   
➝ Zobrazí produkci  

.village currency / c  
.v currency / c  
➝ Zobrazí suroviny a cap  

.village boss / b  
.v boss / b  
➝ Zobrazí stav bossů  

.village expedition / e  
.v expedition / e  
➝ Zobrazí stav expedice  

.village back / b   
.v back / b   
➝ Teleportuje na poslední pozici po příkazu .v tp   
> Funguje pouze v otevřeném světě   

.village questdaily / qd  
.v questdaily / qd  
➝ Zobrazí aktuální denní úkol  
> Pokud je povolen více jak 1 úkol tak se používá stránkování pro přepínání stránek s úkoly.    
> Příklad: .village questdaily 5  

.village questweekly / qw  
.v questweekly / qw  
➝ Zobrazí aktuální týdenní úkol  
> Pokud je povolen více jak 1 úkol tak se používá stránkování pro přepínání stránek s úkoly.   
> Příklad: .village questweekly 5  

## Admin Příkazy  
.gv list [PAGE]  
➝ Vypíše název guildy a její ID   
Příklad: .gv list 15  

.gv set <GUILDID> <material1|2|3|4> <50>  
➝ Přidá nebo odebere material guildě  
Příklad: .gv set 46 material2 50  
Příklad: .gv set 42 material3 -50  

.gv create [GUILDID] [ignorecap]  
➝ Vytvoří guildovní vesnici pro danou guildu ručně (bez kontroly ceny).  
Pokud GUILDID není zadán, použije se gilda, ve které se GM právě nachází.  
Volitelný parametr ignorecap (0/1) určuje, zda se má ignorovat limit z GuildVillage.MaxVillages (např. pro testovací nebo eventové účely).  
Příklad (vlastní gilda): .gv create  
Příklad (jiná gilda, ignoruje limit): .gv create 42 1  

.gv delete GUILDID  
➝ Kompletně odstraní vesnici dané gildy z databáze (customs.gv_guild, customs.gv_currency, customs.gv_upgrades, creature, gameobject) a zároveň odstraní všechny objekty ze světa.  
Používej opatrně — příkaz trvale maže veškerá data spojená s vesnicí.  
Příklad: .gv delete 42  

.gv reset GUILDID  
➝ Resetuje celou vesnici pro danou guildu: okamžitě despawne creatury/objekty v jejím **phaseMask** na mapě **37**, smaže související záznamy (`customs.gv_upgrades`, `creature`, `gameobject`, v `customs.gv_currency` vynuluje `timber/stone/iron/crystal`) a pak **znovu nainstaluje** základní layout (`base`).  
Příklad: `.gv reset 48`  

.gv creature ENTRY [MOVEMENTTYPE SPAWNDIST SPAWNTIMESECS]  
➝ Přidá **creature template** do `customs.gv_creature_template` pro layout **base** na mapě **37** v **aktuální pozici hráče**.  
Defaulty (pokud neuvedeš rozšířené parametry): `MOVEMENTTYPE=1`, `SPAWNDIST=15`, `SPAWNTIMESECS=300`.   
Příklad (jen entry): `.gv creature 12345`    
Příklad (všechny parametry): `.gv creature 12345 0 5 600`  

.gv excreature EXPANSIONKEY ENTRY FACTION [MOVEMENTTYPE SPAWNDIST SPAWNTIMESECS]  
➝ Přidá **expansion creature template** do `customs.gv_expansion_creatures` (klíč `expansion_key`), mapa **37**, pozice z hráče. `FACTION` může být `0/1/2` nebo `both/alliance/horde`.  
Defaulty: `MOVEMENTTYPE=0`, `SPAWNDIST=0`, `SPAWNTIMESECS=300`.  
Příklad (minimum): `.gv excreature vendor_armorer 12345 both`  
Příklad (všechny parametry): `.gv excreature vendor_armorer 12345 alliance 1 10 900`

.gv object ENTRY [SPAWNTIMESECS]  
➝ Přidá **gameobject template** do `customs.gv_gameobject_template` pro layout **base** na mapě **37** v **aktuální pozici hráče**. Rotace se nastaví na `0/0/0/0`.  
Default: `SPAWNTIMESECS=0`.  
Příklad (default): `.gv object 178123`   
Příklad (s respawnem): `.gv object 178123 120`  

.gv exobject EXPANSIONKEY ENTRY FACTION [SPAWNTIMESECS]  
➝ Přidá **expansion gameobject template** do `customs.gv_expansion_gameobjects` (klíč `expansion_key`), mapa **37**, pozice z hráče. Rotace `0/0/0/0`. `FACTION` může být `0/1/2` nebo `both/alliance/horde`.  
Default: `SPAWNTIMESECS=0`.   
Příklad (default): `.gv exobject vendor_armorer 178123 horde`    
Příklad (s respawnem): `.gv exobject vendor_armorer 178123 2 300`  

> Poznámky:  
> - Všechny “add” příkazy berou **souřadnice a orientaci z aktuální pozice hráče**, ukládají **map=37** a layout `base` (pro expansion varianty `expansion_key` dle zadání).  
> - `reset` se projeví **ihned** (živé objekty a creatury v dané fázi zmizí bez restartu) a po wipe proběhne **live reinstalace** základního layoutu.   
> - Restart serveru je ale vždy doporučen aby nedošlo k vizualní duplicitě objektů nebo NPC  

---

# Základní nastavení [DB]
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

# Nastavení vylepšení vesnice [DB]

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
# Stav měny pro guildy [DB]
## gv_currency
---
# Nastavení dropu currency [DB]
## gv_loot
---
# Nastavení Expedic [DB]
## gv_expedition_active
## gv_expedition_catalog
## gv_expedition_gear_catalog
## gv_expedition_guild
## gv_expedition_loot
## gv_expedition_member_watch
## gv_expedition_mission_cost
## gv_expedition_requirements
---
# Nastavení úkolů [DB]
## gv_guild_quests
## gv_quest_catalog
## gv_quest_creature_multi
--
# Nastavení produkce [DB]
## gv_production_active
## gv_production_catalog
## gv_production_upgrade
--
# Nastavení teleportéru [DB]
## gv_teleport_menu
## gv_teleport_player

---
# Stav měny pro guildy [DB]
## gv_currency [LOG]
---
# Nastavení dropu currency [DB]
## gv_loot
---
# Nastavení Expedic [DB]
## gv_expedition_active [LOG]
## gv_expedition_catalog
## gv_expedition_gear_catalog
## gv_expedition_guild
## gv_expedition_loot [LOG]
## gv_expedition_member_watch [LOG]
## gv_expedition_mission_cost
## gv_expedition_requirements
---
# Nastavení úkolů [DB]
## gv_guild_quests [LOG]
## gv_quest_catalog
## gv_quest_creature_multi
--
# Nastavení produkce [DB]
## gv_production_active [LOG]
## gv_production_catalog
## gv_production_upgrade
--
# Nastavení teleportéru [DB]
## gv_teleport_menu
## gv_teleport_player [LOG]
## gv_teleport_back [LOG]