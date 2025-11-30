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