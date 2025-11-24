# Vítejte na wiki mod-guild-village!
Pokud jste v tomto projektu noví, důrazně doporučujeme věnovat čas postupnému přečtení všech sekcí. Získáte tak lepší představu o tom, co s Guild Village můžete a nemůžete dělat, a také jak nejlépe nakonfigurovat své prostředí pro úspěch.

## Co zde najdete

* Stručný přehled databázového schématu modulu
* Logické rozdělení tabulek do funkčních celků

## Požadavky & kompatibilita

* Modul je testován na Ubuntu 24.04.3
* Modul je kompaktibilní s jádrem Azerothcore na branch PlayerBots
* Testováno s **MySQL 8.4.x**. Starší verze mohou vyžadovat úpravy datových typů nebo indexů.
* Modul je navržen tak, aby byl nezávislý na core tabulkách (mimo reference na guildy/hráče tam, kde je to nezbytné).

***

# Welcome to the mod-guild-village wiki!  
If you are new to this project, it is strongly recommended to take the time to read through each section to get a better understanding of what you can or can't do with Guild Village as well as how best to configure your setup for success.

## What you'll find here

* A concise overview of the module’s database schema
* A logical breakdown of tables by functional areas

## Requirements & Compatibility

* The module is tested on Ubuntu 24.04.3
* Compatible with AzerothCore on the Playerbots branch
* Tested with MySQL 8.4.x; older versions may require adjustments to data types or indexes
* Designed to be independent of core tables (except for references to guilds/players where necessary)