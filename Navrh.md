Cieľom projektu je vytvoriť webovú aplikáciu, ktorá umožní vizualizovať aktuálne štatistické dáta o fotografiách v službe Flickr.

## Detailnější popis

Vytvorená aplikácia bude v pravidelných intervaloch (cca. 1x za deň) posielať na Flick API dotazy na aktuálne štatistiky (najpopulárnejšie fotografie a tagy za daný deň,...). Výsledky týchto dotazov bude po vhodných transformáciách ukladať do lokálnej natívnej XML databázy.

Webový frontend bude používateľovi ponúkať možnosť zvoliť si druh štatistiky a na základe jeho voľby vytvorí dotaz na Google Charts API a zobrazí výslednú vizualizáciu.

Ponúkané vizualizácie:
 * *vývoj rebríčka najpopulárnejších používateľov* za posledný týždeň/mesiac (na základe umiestnenia ich fotografii v rebríčkoch najlepších fotografii z každého dňa v sledovanom období)
 * *vývoj rebríčka najpopulárnejších tagov* za nedávne obdobie (podľa frekvencie ich použitia v danom období)
 * *vývoj množství nahraných fotek* za variabilně nastavitelné období.

## SW návrh

Po dohodě se členy týmu s ohledem na zkušenosti a nabízené možnosti jednotlivých technologií byly zvoleny tyto technologie:
 * Java pro backend, HTML a Javascript pro frontend.
 * Nativní XML databáze BaseX

Architektura
 # Crawler
 # API
 # Frontend

Schéma jednotlivých vrstiev projektu a ich interakcií:

[Schéma](https://github.com/repli2dev/flickr-graphr/blob/master/doc/schema-v1.1.png?raw=true)

### Crawler

Backend, který má na starosti pravidelně prováděné operace:
 * Údržba databáze
 * Periodické dotazování Flicker API

Pro jeho provedení bude použit cron4j.

Konfigurace bude ve formě XML souboru. Úloha (resp. její kontejner) bude umět zprostředkovat přístup k databázi.

Jednotlivé úlohy budou provádět dotazy na Flicker API, které po transformacích uloží do databáze. Viz vizualizace výše.

### API

Lehkotonážní API, které bude umožnovat přístup k datům pro vizualizace. Nad databázi proběhne XQuery s transformací do JSON.

JSON objekty jsou dotazovatelné přes Flickr API. Objekty budou mít jednotný formát dat s rozlišením stavu (ok, fail).

### Frontend

Zajístí potřebný kontakt s uživatelem: výběr vizualizace, nastavení parametrů, následné získání dat přes API (AJAX query) a jejich vykreslení s pomocí Google Charts API.