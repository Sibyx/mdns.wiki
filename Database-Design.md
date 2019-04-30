Databázový diagram sme chceli kresliť pomocou super fancy nástroja [dbdiagram.io](https://dbdiagram.io/home)
ale prišli sme na to, že vôbec nevyhovuje našim požiadavkám a nepracuje sa s ním až tak dobre ako sa pôvodne zdalo.

Preto sme sa rozhodli vrátit k nestavilnej klasik [MySQL Workbench](https://www.mysql.com/products/workbench/),
ktorý na tvorbu EER diagramov bohate stačí.

## Konvencie

- každý záznam má hodnoty `created_at` a `updated_at`, ktoré sa vypĺňajú na strane databázového servra
- PK sú v skutočnosti typu UUID (v diagrame mám INT - MySQL Workbench nepozná UUID)
- všetky datetime hodnoty sú typu `timestamp with timezone`
- FK majú formát `<entity>_id`
- názvy tabuliek sú v množnom čísle

## Dátový model

**Poznámky**

- trápia ma pomnožné názvy entít (spieces a subspieces), bude mi to robiť bordel v ORM (nemám rád bordel v ORM)
- nepáči sa mi riešenie tabuľky `organisms`

Entity v dátovom modeli sú detailne opísané v časti [Špecifikácia](https://github.com/fiit-dbs-2019/dbs2019-project-assignment-nightgaunt/wiki/Specification).

![EER Diagram](https://github.com/fiit-dbs-2019/dbs2019-project-assignment-nightgaunt/blob/master/_docs/eer.png)

## Vizualizácia reálnej DB

Vizualizácia bola generovaná pomocou nástroja [SchemaCrawler](https://www.schemacrawler.com/).

![Database Diagram](https://github.com/fiit-dbs-2019/dbs2019-project-assignment-nightgaunt/blob/develop/_docs/database.png)