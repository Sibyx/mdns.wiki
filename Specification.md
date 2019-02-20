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

### Štatistiky

Nad databázou generuje základné druhy štatistík ako:

- Počet krabíc a exemplárov (štatistiky poďla druhov, rodov atď)
- Vizualizácia na mape

Informácie o návšetvnosti sú monitorované cez [Matomo](https://matomo.org/). Systém počíta s úzkou integráciou tejto
aplikácie aj z dôvodou monitorovania používanosti systému za účelom zlepšovania UX.

## Entity

### Krabica (Box)

### Zapožičanie (Rent)

### Kontakt (Contact)

### Exemplár (Item)

### Fotografia (Photo)

## Procesy

### Pridanie exempláru

### Pridanie krabice

### Hromadná editácia

### Vyhľadávanie

### Zapožičanie
