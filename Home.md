# Vítejte na wiki mod-guild-village!
Pokud jste v tomto projektu noví, důrazně doporučujeme věnovat čas postupnému přečtení všech sekcí. Získáte tak lepší představu o tom, co s Guild Village můžete a nemůžete dělat, a také jak nejlépe nakonfigurovat své prostředí pro úspěch.

## Co zde najdete  

* Stručný přehled databázového schématu modulu  
* Logické rozdělení tabulek do funkčních celků  
* Seznam příkazů 

## Požadavky & kompatibilita

* Modul je testován na Ubuntu 24.04.3  
* Modul je kompaktibilní s jádrem Azerothcore na branch PlayerBots  
* Testováno s **MySQL 8.4.x**. Starší verze mohou vyžadovat úpravy datových typů nebo indexů.  
* Modul je navržen tak, aby byl nezávislý na core tabulkách (mimo reference na guildy/hráče tam, kde je to nezbytné).  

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

***

# Welcome to the mod-guild-village wiki!   
If you are new to this project, it is strongly recommended to take the time to read through each section to get a better understanding of what you can or can't do with Guild Village as well as how best to configure your setup for success.  

## What you'll find here  

* A concise overview of the module’s database schema  
* A logical breakdown of tables by functional areas  
* Command list

## Requirements & Compatibility  
 
* The module is tested on Ubuntu 24.04.3  
* Compatible with AzerothCore on the Playerbots branch  
* Tested with MySQL 8.4.x; older versions may require adjustments to data types or indexes  
* Designed to be independent of core tables (except for references to guilds/players where necessary)  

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
