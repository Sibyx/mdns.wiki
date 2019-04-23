Digitálna databáza exemplárov v entomoligickej zbierke. Systém je implementovaný ako webová aplikácia, prístupná on-line.
Systém slúži na vytváranie, kategorizovanie a vyhľadávanie záznamov. Zároveň umožnuje generovanie QR štítkov,
správu zapožcaných exemplárov a základný štatistický prehľad o zbierke formou jednoduche dahsboard. Správa aplikácie
je umožnená iba autorizovaným používateľom, možnosť prezerania a vyhľadávania je pre všetkých návštevníkov.
Súčasťou je jednoduchý import/export mechanizmus.

Pôvodný prepis komunikácie s klientom (spolu s gramatickými chybami) sa nachádza v tomto [dokumente](https://github.com/fiit-dbs-2019/dbs2019-project-assignment-nightgaunt/blob/master/_docs/client_notes.pdf).

## Komponenty

V tejto časti zadefinujeme základné členenie aplikácie (toto členenie reflektuje aj členenie Django projektu 
na podaplikácie).

### Databáza exemplárov - Katalóg

Nosná časť projektu, v ktorej zabezpečujeme budovanie digitálnej entomologickej zbierky formou katalógu.
Jedna z hlavných požiadaviek je jednoduché pridávanie a upravovanie exemplárov (aj hromadnou formou).
V katalógu sa dá vuhľadávať na základe jednotlivých atribútov a zároveť cez fulltext. Katalóg je prístupný verejne.

Ku každému exempláru vypĺňame jeho taxonomické atribúty, fotografie vo vysokom rozlíšení a informácie zbere a zbernej
lokalite (vizualizácia na mape).

Exempláre sú skladované po krabiciach a tento systém je nutné zohľadniť aj pri tvorbe katalógu. Kategorizácia je aj
na taxonomickej úrovni aj na logickej úrovni v rámci skladných boxov.

### Generátor lokalitných štítkov

V rámci systému umožnujeme vytváranie tzv. lokalitných štítkov a popisných štítkov na krabice. Generovanie umožnujeme
v rôznych veľkostiach a generujeme príslúšné QR kódy, ktoré odkazujú na online lokalitu exempláru, prípadne krabice.

### Zapožičiavanie a kontakty

Súčasťou aplikácie je možnosť ukladania informácii o zapožičaní krabíc / exemplárov spolu s vygenerovaním príslušných zmlúv.
Vo výsledku, používateľ má kompletný prehľad o svojich zapožičaniach spolu s kontaktnými osobami. V systéme implementujeme aj
jednoduchý adresár pre často používané kontaktné osoby. 

V budúcnosti vieme realizovať jednoduchý notifikačný systém, ktorý zasiela pripomienky pred koncovým dátumom zapožičania.

V profile exempláru si vieme pomocou portálu vypýtať exemplár na zapožičanie.

### Import / Export

Pre existujúce zbierky je nevyhnutné implementovať jednoduchý importovací mechanizmus, ktorý umožní na základe predom definovaných 
Excel súborov vkladať dáta. V rovnakej forme by mali byť dáta exportovateľné. 

Import / Export podlieha nasledujúcim častiam systému:

- Exempláre
- Krabice
- Kontakty
- Taxonomické číselníky (rody, poddruhy, druhy, organizmy)

### Štatistiky

Nad databázou generuje základné druhy štatistík ako:

- Počet krabíc a exemplárov (štatistiky poďla druhov, rodov atď)
- Vizualizácia na mape

Informácie o návšetvnosti sú monitorované cez [Matomo](https://matomo.org/). Systém počíta s úzkou integráciou tejto
aplikácie aj z dôvodou monitorovania používanosti systému za účelom zlepšovania UX.

## Entity

Nižsie opisujeme nosné entity nad ktorými bude postavený dátový model systému. V zoznamoch atríbutov zobruzujeme iba informácie
o spojené s dátami. Meta informácie ako identifikátory, časové údaje alebo cudzie klúčne ešte nie sú zohľadnené. Jedná sa 
logický popis dátového modelu. Dynamické atribúty (agregácie) nie sú taktiež zohľadnené.

Moholo by byť zaujímavé aplikovať jednotlivé entity kompatilne s pravidlami semantic webu. Napríklad definovať entity
podľa [schema.org](https://schema.org).

### Exemplár (Specimen)

Exemplár je entita, ktorá nesie informácie o zázname v kartotéke (zbierke). Obsahuje taxonomické informácie, informácie o zbere,
príslušnť ku kategórii, fotografie a možnosti poznámkovania.

Treba zhodnotit akú taxonomickú hrierarchiu a naming použijeme (zisti od Mareka). Je nutné rozumnie vytvoriť databázovú
hierarchiu a zamyslieť sa nad možnosťou pre autocomplete. Treba myslieť na to, že databáza nemusí byť kompletná.
Zbytočne nekomplikovať vnútornú štruktúru. Externé databázy by som používal iba na čítanie pre generovaní formulára,
dáta by sa následne importovali a vytváral by som vlastnú vnútornú štruktúru, ktorá by bola plne kompatibilná
s nejakým formálnym modelom. 

**Konvencie**:

- [ICZN](https://en.wikipedia.org/wiki/International_Code_of_Zoological_Nomenclature)

**Databázy**:

- [Cataloguq of life](http://www.catalogueoflife.org/): Podklad pre taxonomický autocomplete.
- [ITIS](https://www.itis.gov): Taxonimicka databaza (tomuto vôbec nerozumiem, je to nejaká grafová databáza)
- [Science+](https://speciesplus.net/): Taxonomicka databaza (tu si stiahol ten pekný Excel)

**Atribúty**:

- nickname: možnosť prepísať automaticky generovaný taxonomický názov
- genus: rod
- subgenus: podrod
- spieces: druh
- form: forma
- description
	- author
	- year
- note: priestor pre poznámky
- gender: číselník, nepovinný
- dna
	- informácia či bol exemplár podrobený DNA testu
	- typ testu
	- dodatočná informácia o testovaní
- photos: fotografie exempláru
- labels: rozmýšlam že by bolo zaujímave dať možnosť pridávať rôzne labels pre exempláre prípadne krabice

### Krabica (Box)

Krabica je záznam reprezentujpúci fyzickú krabicu kde je exemplár umiestnený. Má kategorizačný charakter.
Väčšina atribútov krabice bude počítaná dynamicky na základe jej obsahu, nižšie vypocujeme

**Atribúty**:

- title (názov): logický názov krabice (napr. Mravce 4)
- description: ľubovolný popis krabice (nejakých richtext)

### Zapožičanie (Rent)

Informácie o zapožičaní krabice alebo exempláru. Potrebujeme časové ohraničenia a kontaktnú osobu. Na základe tých informácií
sa budú generovať zmluvy.

**Atribúty**:

- title: nejaký stručný názov zapožičania (Martin Mravce - Marec 2016)
- date_from
- date_to
- contact: kontaktná osoba
- boxes (m:n)
- items (m:n)
- description

### Kontakt (Contact)

Entita na ktorú odkazuje zapožičanie ako na kontaktnú osobu. Držíme kvôli možnosti automatického doplňovaňia.
Dáta a názvy entít by mohli byť platný [schema.org Person](https://schema.org/Person).

**Atribúty**:

- name: meno
- surname: priezvisko
- organization
- email
- skype
- phone
- address
	- street1
	- street2
	- city
	- postal code
	- country

### Fotografia (Photo)

Záznam reprezentujúci fotografiu priradenú exempláru. Obsahuje metainformácie o súbore, prípadný popis alebo infomrácie 
o obsahu fotografie. Metainformácie o súbore preskakujeme zo zoznamu atribútov.

Bolo by zaujímave čítať EXIF záznamy (má zmysel robiť cache a tieto infomácie prečítať iba raz a uložiť ich do DB?).

**Atribúty**:

- description: rich text popis snímky
- happened_at: dátum vyhotovenia snímku (EXIF vie pomôcť ale nerád sa spolieham)
- type: má zmysel vytvárať nejaký typ pre fotografie? 

### Používateľ

Systém spravujú autorizovaní používatelia, ktorí ako jediný vedia vykonávať zmeny. V tejto fáze projektu,
bude stačit rozdeľovať používateľov na prihlásených a anonýmnych. Nakoľko je ale potenciál na pokračovanie v projekte,
postavíme si základy pre správu právomocí na základe [RBAC](https://en.wikipedia.org/wiki/Role-based_access_control).

Momentálne každý prihlásený používateľ bude administrátor.

**Atribúty**:

- name
- surname
- role
- email
- password

## Scenáre

### Prihlásenie

- **Verzia**: v1.0
- **Scénár**: 1
- **Milestone**: [Autentifikácia & implementácia ORM mapovania](https://github.com/fiit-dbs-2019/dbs2019-project-assignment-nightgaunt/milestone/2)
- **Issues**
	- [Prihlásenie a autentifikácia](https://github.com/fiit-dbs-2019/dbs2019-project-assignment-nightgaunt/issues/4)
	- [Implementácia ORM](https://github.com/fiit-dbs-2019/dbs2019-project-assignment-nightgaunt/issues/3)

Používateľ je schopný pristúpiť do zabezpečenej časti aplikácie pomocou svojho mena a heslo. Aplikácia si
samozrejme pamätá aktívne prihlásenie. Používateľ sa prihlasuje pomocou svojho e-mailu a heslo.

Vytvoráranie používateľov v prvej fáze projektu bude výnimočné a na takéto účely nám bude stačiť východzí
konzolový nástroj [createsuperuser](https://docs.djangoproject.com/en/2.1/ref/django-admin/#createsuperuser),
ktorý treba avšak patrične upraviť a nakofigurovať pre naše potreby.

V rámci spomínaného scenára nainštalujeme aj front-end framework [Semantic UI](https://semantic-ui.com). Prácu si 
zjednudúšíme už existujúcou komponentou [django2-semantic-ui](https://github.com/Sibyx/django2-semantic-ui), ktorú avšak tiež 
pre naše potreby musíme upraviť.

### Pridanie krabice

- **Verzia**: v1.0
- **Scénár**: 2
- **Milestone**: [2. Odovzdanie: Import & krabice](https://github.com/fiit-dbs-2019/dbs2019-project-assignment-nightgaunt/milestone/3)
- **Issues**:
	- [Správa krabíc](https://github.com/fiit-dbs-2019/dbs2019-project-assignment-nightgaunt/issues/8)

Proces manálneho pridania krabicke v rátane jej upravovania a listovania už existujúcich krabíc. Cieľom je vytvoriť
jednoduché a intuitívne prostredie v rámci ktorého vieme spravovať tisíce záznamov o krabiciach.

Súčasťou procesu je aj vygenerovanie QR kódu, ktorý reprezentuje krabicu.

### Import entomoligockých dát

- **Verzia**: v1.0
- **Scénár**: 3
- **Milestone**: [2. Odovzdanie: Import & krabice](https://github.com/fiit-dbs-2019/dbs2019-project-assignment-nightgaunt/milestone/3)
- **Issues**:
	- [Import entomoligockých dát](https://github.com/fiit-dbs-2019/dbs2019-project-assignment-nightgaunt/issues/9)

Aby sme mohli zabezpečiť čo najlepší UX, systém umožňuje autocomplete mechanizmus. Pre úspešnú implementáciu tohoto
mechanizmu je nevyhnutné dopredu pri inštalácii systému predvyplniť entomologickú databázu.

V prvej verzii budeme podporovať dataset od [Science+](https://speciesplus.net/), kde sa dá stiahnuť CSV súbor,
ktorý obsahuje cca 178 tisíc rôznych živočíchov, čo na prvotnú verziu a testovanie úplne stačí. Pre produkčné využitie
bude potrebné nájsť ale iný zdroj dát nakoľko systém má byť primárne používaný v oblasti entomológie.

V rámci zjednodušenia bude stačiť implementovť import iba ako 
[django-admin](https://docs.djangoproject.com/en/2.1/howto/custom-management-commands/) príkaz.

### Pridanie exempláru

Interaktívny formulár, ktorý prevedie používateľa procesom pridania nového exempláru do zbierky. 

- **Verzia**: v1.0
- **Scénár**: 4
- **Milestone**: [3. Odovzdanie: Správa exemplárov & Dashboard](https://github.com/fiit-dbs-2019/dbs2019-project-assignment-nightgaunt/milestone/4)
- **Issues**:
	- [Správa exemplárov](https://github.com/fiit-dbs-2019/dbs2019-project-assignment-nightgaunt/issues/21)

### Dashboard

Prehľad kde používateľ má možnosť vidieť informácie o svojej entomologickej zbierke (veľkosť, rozloženie poďla taxonomických atribútov, rast zbierky v čase).

- **Verzia**: v1.0
- **Scénár**: 5
- **Milestone**: [3. Odovzdanie: Správa exemplárov & Dashboard](https://github.com/fiit-dbs-2019/dbs2019-project-assignment-nightgaunt/milestone/4)
- **Issues**:
	- [Dashboard](https://github.com/fiit-dbs-2019/dbs2019-project-assignment-nightgaunt/issues/25)

### Vyhľadávanie

### Zapožičanie

### Hromadná editácia

