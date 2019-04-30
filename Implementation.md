V tejto časti dokumentácie detailne rozoberieme implementáciu projektu. Začneme opisom adresárovej štruktúry, prejde celým opisom [MVC architektúry](https://cs.wikipedia.org/wiki/Model-view-controller) a opíšeme jednodlivé [Django aplikácie](https://docs.djangoproject.com/en/2.2/ref/applications/).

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

# Aplikácie

## Core

## Importer

## Web