# Schéma databáze (Guild Village)

Tato stránka poskytuje **informační úvod** k databázové vrstvě modulu **Guild Village**. Modul používá vlastní tabulky v databázi `customs`, kde ukládá data o vesnicích, úkolech (denní/týdenní), odměnách, produkčních systémech, expedicích hrdinů a souvisejících prvcích.


---

## Co zde najdete

* stručný přehled databázového schématu modulu
* logické rozdělení tabulek do funkčních celků





## Požadavky & kompatibilita

* Modul je testován na Ubuntu 24.04.3
* Modul je kompaktibilní s jádrem Azerothcore na branch PlayerBots
* Testováno s **MySQL 8.4.x**. Starší verze mohou vyžadovat úpravy datových typů nebo indexů.
* Modul je navržen tak, aby byl nezávislý na core tabulkách (mimo reference na guildy/hráče tam, kde je to nezbytné).
