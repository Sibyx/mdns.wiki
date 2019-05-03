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

# Čo nás zaujalo

Vyberáme, niekoľko problémov, ktoré nás zaujiali z implementočného hladiska pri riešení projektu a považujeme za potrebné aby boli spomenuté.

## Bootstrap integrácia

Aby sme zabezpečili jednoduché (časovo nenáročné) ale zároveň prívetivé používateľské rozhranie, rozhodli sme sa použiť [Bootstrap](https://getbootstrap.com/) framework. Nakoľko v projekte na vykreslovanie, spracovávanie a validáciu formulárov používame [Django Forms](https://docs.djangoproject.com/en/2.2/topics/forms/), museli sme vytvoriť metodiku na vykreslovanie bootstrap-like formulárov.

Vytvorili sme čiastkové [Django šablóny](https://docs.djangoproject.com/en/2.2/ref/templates/builtins/#include), ktoré vykonávajú celú logiku vykreslovania:

- `templates/_partials/bootstrap/form.html`: Šabolnána, ktorú používame na vykreslovanie jadra formulára, obsahuje cyklus, ktorý prechádza položkamy a odkazuje na čiastkovú šablónu, ktorá generuje jednotlivé položky formulára.
- `templates/_partials/bootstrap/form.html`: Šablóna, ktorá vyberá aký typ položky sa ide vykresliť (či sa jedná o dátum, heslo alebo select). Aby sme vedeli detekovať typ widgetu, vytvorili sme filtre `field_type` `field_template` (web/templatetags/fieldtype), ktoré vrátia typ objektu, ktoré Django používa interne na vykreslenie widgetu a cestu k nami vytvorenej šablóne, ktorá definuje bootstrap šablónu.
- `templates/_partials/bootstrap/fields/*.html`: Každý potencionálny prvok formulára má vlastnú šablónu, ktorá sa volá rovnako ako [Django Widget](https://docs.djangoproject.com/en/2.2/ref/forms/widgets/) objekt pre daný [Field](https://docs.djangoproject.com/en/2.2/ref/forms/fields/).

Dôležité bolo napojiť funkcionalitu vykreslovania validačných chýb na Bootstrap štýlovanie.

## Dynamické tabuľky

V projekte používame komponentu [bootstrap-table](https://bootstrap-table.com/) na vytváranie tabuliek. Rozhodli sme sa tak hlavne z performance dôvodov, pretože pri väčšom množstve dát, musíme paginovať aby sme nezatažovali databázu a aplikačný server.

Bootstrap-table, skladá AJAX požiadavku kde zohľadnuje filter a stránkovanie. Na strane servera používame [Django Pagonator](https://docs.djangoproject.com/en/2.2/topics/pagination/), ktorý upravuje [QuerySet](https://docs.djangoproject.com/en/2.2/ref/models/querysets/) podľa žiadaného stránkovania. Docielili sme tak veľmi svižné načítavanie záznamov v tabuľkách.

## ORM a transakcie

Práca s databázov v Django frameworky je veľmi elegantná. Volania na databázu sú formou transakcií aby sa zachovala atomickosť vytvárania entít a integrita dát. Každé volanie je prepared statement, ktorého hodnoty najprv prejdú sanitizáciou (kvôli SQL Injection).

V projekte máme implementovaný vlastný `BaseModel` (`core/models/base.py`), ktorý má pretažený východzí QuerySet a Manager tak aby sme mali integrovaný soft-delete a hard-delete. Default Manager bol presunutý do objektu `objects_all` v modeli.

## Select2

Namiesto natívnych `<select>` vstupov, používame [select2](https://select2.org/) komponentu, ktorá filtruje a paginuje dynamické dáta (ako napríklad vypĺňanie entít cez cudzie kľúče alebo číselníky). Na načítavanie záznamov sa používa AJAX.