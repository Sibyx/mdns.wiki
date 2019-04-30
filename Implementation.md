V tejto časti dokumentácie detailne rozoberieme implementáciu projektu. Začneme opisom adresárovej štruktúry, prejde celým opisom [MVC architektúry](https://cs.wikipedia.org/wiki/Model-view-controller) a opíšeme jednodlivé [Django aplikácie](https://docs.djangoproject.com/en/2.2/ref/applications/).

Projekt bol vyvýjaný na macOS 10.14 so systémovým Python interprétom verzie 3.7 v PyCharm IDE od Jetbrains. Ako debugger sme použili Python štandardnú knižnicu [pdb](https://docs.python.org/3/library/pdb.html).

Jazyk zdrojového kódu je angličtina, code style sa riadi podľa [PEP8](https://www.python.org/dev/peps/pep-0008/). Každý text v projekte sa lokalizuje cez gettext.

# Štruktúra projektu

- `_docs`: Súbory spojené s dokumentáciou projektu (obrázky, diagramy, MySQL Worbench model)
- `core`: Django aplikácia, ktorá obsahuje nosné časti projektu ako je napríklad definícia ORM mapovania, implementácia soft-delete funcionality
- `importer`: Django aplikácia zodpovedná za import dát z externých zdrojov (ITIS, Species+) alebo generovanie dát pre rezentačné účely
- `locales`: Lokalizačné gettext súbory
- `media`: Priestor pre statické súbory vytvorené používateľom (v praxi sa jedná o upload path)
- `settings`: Definícia prostredí, v ktorých môže projekt bežať (development, production)
- `static`: Statické súbory definované programátorom (napríklad skompliované CSS a JS files)
- `templates`: Hierarchicky uložené šablóny, ktoré sa používajú na generovanie HTML front-endu
- `tmp`: .gitkeep priečinok pre jednoduhšie rozbiehanie projektu, Django tu ukladá logy
- `web`: Django aplikácia reprezentujúce webovú časť softvéru spoločne s jej aplikačnou logikou

# Konfigurácia

V projekte aktuálne rozoznávame dva druhy prostredia v ktorých može aplikácia bežať. Zdieľaná konfigurácia projektu sa nachádza v súbore `base.py` , rozdiely sa nachádzajú v súboroch (ktoré dedia obsah z `base.py`) pomenovaných podľa prostredí.

Citlivé údaje ako heslá sa nenachádzajú zdrojových kódoch ale sú načítavané z prostredia (environemnt variables) alebo z `.env` súboru (v prípade, že existuje v koreni projektu). **Z prostredia je možné načítať len vybrané konfiguračné hodnoty!**

Prístup na databázu sa celý definuje cez prostredie, príklad `.env` súboru sa nachádza v `.env.example`.

## Development

Cesta: `settings/development.py`

Prostredie uspôsobené na vývoj aplikácie. Zapína Django DEBUG mód, definuje lokálnu časovú zónu a pravidlá pre generovanie demonštračných dát (development potrebuje menšiu DB).

## Production

Cesta: `settings/production.py`

Prepnutie časovej zóny na UTC, definícia hostname a aktivovanie aplikačného monitoringu.

# Aplikácie

## Core

V tejto aplikácii je zadefinované celé ORM mapovanie projektu:

- `core/models`: Django Model objekty. Každý model je v separátnom súbore kvôli prehľadnosti, vždy definujeme `def __str__` metódy, zjednodušuje to front-end. Aby projekt spoznal model, musí byť importovaný v `core/models/__init__.py`
- `core/managers`: Django Manager. V projekte sú aktuálne dva, jeden ktorý definuje správanie pre vytváranie požívateľa kvôli funkčnosti django-admin modulu. Druhý je implementácia BaseManagera kde je vyriešený soft-delete.
- `core/migrations`: Django Migrations, ktoré sa používajú na vytváranie schémy.

### BaseModel

Abstraktný model, od ktorého dedí každý model v projekte. Definuje zdieľané stĺpce, soft-delete/hard-delete (pomocou vlastného QuerySet a Manager objektu). Prepisuje default `objects` manager na taký, ktorý vracia iba nezmazané záznamy (za zmazaný záznam sa považuje záznam s vyplnenou hodnotou `deleted_at`).

V rámci BaseManager je aj implementovaná metóda `random()`, ktorá vracia náhodný záznam.

## Importer

Časť projektu zodpovedná za dve časti: import z externých zdrojov a generovanie prezentačných dát. Aplikácia obsahuje iba dva django-admin príkazdy (opísané v špecifikácii).

Na generovanie dát používame knižnicu [Faker](https://github.com/joke2k/faker) a na entomolocké dáta sme si napísali vlastné Providers v `importer/providers/*`.

Import dát je momentálne jednoduché parsovanie CSV súboru, management príkaz bol písaný univerzálne s možnosťou pridávania vlastných ovládačov na nové dátové zdroje (priečinok `importer/providers/*`).

## Web

Nosná časť projektu, ktorá nesie väčšinu aplikačnej logiky (implementovaná vo `web/views/*`). Každá časť systému má vlastný view, na ktorý vedie odkaz z `web/urls.py`.

Šablónu k views sa nachádzajú v príslušnom priečinku v `/templates`. Používame dedičnosť šablón a máme napísané pomocné časti na skladanie Bootstrap formulárov a modálnych okien.

Formuláre definujeme ako [Django Forms](https://docs.djangoproject.com/en/2.2/topics/forms/) objekty. 

Front-end požíva AJAX na interakciu s niektorými formulármi (alebo ich prvkami) a tabuľkami (stránkovanie a filtrovanie). Na stránkovanie používame [Django Paginator](https://docs.djangoproject.com/en/2.2/topics/pagination/).