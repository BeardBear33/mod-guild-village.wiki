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

.village back 
.v back  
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

.village aoeloot  
.v aoeloot  
➝ Zapíná nebo vypíná AoE loot  

## Admin Příkazy  
.gv list [PAGE]  
➝ Vypíše název guildy a její ID   
Příklad: .gv list 15  

.gv init [GuildID]
➝ Kontrola a respawn pro chybějící creatures a gameobjects
Příklad (Kompletní kontrola): .gv init 
Příklad (Specifická kontrola podle GuildID): .gv init 66 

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
## gv_currency [LOG]
Log stavu měny pro každou guildu, která vlastní guildovní vesnici.  
Pro změnu hodnot používejte admin příkaz, například:  
* .gv set guildId material4 62  
* .gv set guildId material4 -62  

---

# Nastavení dropu currency [DB]
## gv_loot
* entry = ID creatury, ze které má hráč dostávat materiál.  
* currency = Volba materiálu  
  * material1  
  * material2  
  * material3  
  * material4  
  * random = Náhodně vybere 2–4 materiály, mezi které rozpočítá následné min-max množství.  
* chance = Nastavení šance, zda vůbec nějaký materiál získáme nebo ne.  
* min_amount = Minimální množství, které v případě úspěšné šance dostaneme.  
* max_amount = Maximální množství, které v případě úspěšné šance dostaneme.  
 
---

# Nastavení expedic [DB]
## gv_expedition_active [LOG]
Záznam pro právě probíhající a dokončené expedice.  

## gv_expedition_guild [LOG]
Záznam o tom, kolik hrdinů má guilda zakoupeno a odesláno na expedice, a jaký je maximální počet, který může zakoupit.  
Jejich aktuálně zakoupené ilvl vylepšení. Pozor, zde nic neupravujte.  

## gv_expedition_loot [LOG]
Seznam předmětů, které byly získány z expedic, pro jejich následnou distribuci.  

## gv_expedition_member_watch [LOG]
Slouží pro config klíč „GuildVillage.Expeditions.LootMinMemberAgeDays“.  
Každý hráč má zde uložené datum a čas, kdy se přidal do guildy, aby nemohli snadno tradovat předměty z expedic.  
Pokud hráč změní guildu nebo ji opustí, tabulka se sama aktualizuje.  
Při první instalaci modulu je proveden seed pro všechny aktuální guildy a jejich členy na serveru s datem 10.1.2025 00:00:00  

## gv_expedition_catalog
* slot = Pozor, nesmíte překročit limit 25 hrdinů, jinak vám nebude správně fungovat šance na úspěch.  
* label_cs = Libovolné jméno pro hrdinu, zobrazuje se jenom při nakupování. Pozor, vyplňte i label_en, klidně stejným jménem.  
* label_en = Libovolné jméno pro hrdinu, zobrazuje se jenom při nakupování. Pozor, vyplňte i label_cs, klidně stejným jménem.  
* cost_mat1..4 = Cena v materiálech 1–4  
  * Pokud je 0, nebude vyžadovat žádný materiál k zakoupení.  
* cost_gold = Cena ve zlatě  
  * Pokud je 0, nebude vyžadovat žádné zlato k zakoupení.  
* succesChance = Základní šance na úspěch expedice (v %) při odeslání daného počtu hrdinů (`slot`). Pokud pro daný počet hrdinů neexistuje řádek, použije se 100 %. Hodnota je interně omezena na maximum 100 %.  
  * 1–5 = Normal + Heroic dungeony  
  * 6–10 = Raid 10-man  
  * 11–25 = Raid 25-man  

## gv_expedition_gear_catalog
* tier_ilvl = Hodnota, která se používá v `gv_expedition_requirements` pro specifické dungeony/raidy.  
* label_cs = Libovolný název položky v katalogu. Pozor, vyplňte i label_en, klidně stejným názvem.  
* label_en = Libovolný název položky v katalogu. Pozor, vyplňte i label_cs, klidně stejným názvem.  
* cost_mat1..4 = Cena v materiálech 1–4  
  * Pokud je 0, nebude vyžadovat žádný materiál k zakoupení.  
* cost_gold = Cena ve zlatě  
  * Pokud je 0, nebude vyžadovat žádné zlato k zakoupení.  
* enabled = Vhodné, pokud máte fázovaný content a nechcete povolit posílání expedic do vyšších raidů/dungeonů, než je vaše aktuální fáze.  
  * Pokud nastavíte 0 u některého tier_ilvl, je nutné dát 0 i pro všechny jeho následující tier_ilvl.  

## gv_expedition_mission_cost
* mission_name = Libovolný název mise v katalogu.  
* cost_mat1..4 = Cena v materiálech 1–4  
  * Pokud je 0, nebude vyžadovat žádný materiál k zakoupení.  
* cost_gold = Cena ve zlatě  
  * Pokud je 0, nebude vyžadovat žádné zlato k zakoupení.  
* last_update = Pouze orientační datum a čas v případě úpravy. Nastavuje se sám, není nutné něco vyplňovat.  

## gv_expedition_requirements
* mission_name = Musí se shodovat s `mission_name` v `gv_expedition_mission_cost`.  
* ilvl = Požadovaný ilvl, při kterém se mise zobrazí v katalogu. Musí mít konkrétní hodnotu z `gv_expedition_gear_catalog`.  
* heroes = Minimální počet hrdinů potřebných k odeslání na misi a zobrazení v katalogu.  

---

# Nastavení úkolů [DB]
## gv_guild_quests [LOG]
Záznam aktivních úkolů pro každou guildu, která je má odemčené.  

## gv_quest_catalog
* id = Katalogové číslo  
* reset_type = Volba, jestli je to denní nebo týdenní úkol: `daily` `weekly`    
* quest_type = Volba, jaký typ úkolu to bude, a podle toho se vyplňují další sloupce  
  * kill_boss_normal = Zabíjení dungeon bossů (počítá i Heroic bossy). Nastavuje se pouze `quest_count`  
  * kill_boss_heroic = Zabíjení Heroic dungeon bossů. Nastavuje se pouze `quest_count`  
  * kill_creature = Zabíjení specifických monster (lze rozšířit v `gv_quest_creature_multi`). Nastavuje se pouze `creature_entry`, `quest_count`  
  * kill_creature_type = Zabíjení specifického typu monster. Nastavuje se pouze `creature_type`, `quest_count`  
    * beast  
    * undead  
    * elemental  
    * demon  
    * dragonkin  
    * giant  
    * humanoid  
    * critter  
    * mechanical  
  * pvp_kill = Počítá se pouze honorable kill. Nastavuje se pouze `quest_count`  
  * loot_herbal/ores/skinning/fish = Sbírání kytek, těžba veinů, stahování kůže a fishing. Nastavuje se pouze `quest_count`  
  * craft_alchemy/blacksmithing/leatherworking/inscription/tailoring/jewelcrafting/engineering/cooking = Jakákoli výroba ve vybrané profesi. Nastavuje se pouze `quest_count`  
  * enchant = Očarování předmětů. Nastavuje se pouze `quest_count`  
  * disenchant = Rozebírání předmětů. Nastavuje se pouze `quest_count`   
  * craft_item = Výroba specifického předmětu. Nastavuje se `item_entry`, `quest_count`   
* creature_entry = Vyplňuje se pouze pro typ úkolu `kill_creature`, jinak musí být `0`  
* creature_type = Vyplňuje se pouze pro typ úkolu `kill_creature_type`, jinak musí být prázdné  
* item_entry = Vyplňuje se pouze pro typ úkolu `craft_item`, jinak musí být `0`  
* quest_count = Potřebné množství pro dokončení úkolu   
* required_expansion = `expansion_key` z `gv_upgrade_catalog` – úkol nebude guilda dostávat, dokud nebude mít zakoupené rozšíření.   
* reward1..5 = Zde je možnost zvolit samostatný typ materiálu nebo náhodný roll. Také je možnost zadat přímo itemID, který chcete dát za odměnu, předměty se pak posílají Guild Masterovi poštou.   
  * material1  
  * material2  
  * material3  
  * material4  
  * random = Náhodně vybere 2–4 materiály, mezi které rozpočítá následné min-max množství. 
* reward1_count..5 = Množství předmětů/materiálu  
* enabled = Pokud je 0, quest se nedostane do poolu.  

## gv_quest_creature_multi
Tato tabulka slouží jako rozšíření, pokud chcete pro typ úkolu `kill_creature` mít více monster.  
* quest_id = Musí se shodovat s úkolem v `gv_quest_catalog` a úkol musí být typu `kill_creature`  
* creature_entry = Creature ID, u kterého to má počítat zabití.  

---

# Nastavení produkce [DB]
## gv_production_active [LOG]
Seznam aktivních produkcí pro každou guildu.   

## gv_production_catalog
Nastavení cen pro vylepšení produkce, lze upravovat jen `label_cs`, `label_en`, `cost_material1..4`.  

## gv_production_upgrade [LOG]
Seznam zakoupených vylepšení pro každou guildu. 

---

# Nastavení teleportační platformy [DB]
## gv_teleport_menu
* id = Katalogové číslo  
* teleporter_entry = Musí být vždy 990203  
* label_cs = Název položky v menu (nesmí být prázdné).  
* label_en = Název položky v menu (nesmí být prázdné).  
* x/y/z/o = Pozice, na kterou vás to teleportuje (obvykle na pozici další přidané platformy v `gv_expansion_gameobjects`)  
* sort_index = Řazení řádků v menu teleportéru.  
* expansion_required = Pokud se má teleport odemknout až s nějakým rozšířením. `expansion_key` z `gv_upgrade_catalog`  

---

# Teleport příkaz [DB]
## gv_teleport_player [LOG]
Zapisuje nový teleportační bod pro hráče při použití příkazu `.v tp set`.  

## gv_teleport_back [LOG]
Zapisuje návratovou pozici po použití příkazu `.v tp` pro příkaz `.v back`.  