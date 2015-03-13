Níže naleznete popisnou část dokumentace – řeší se zde datová struktura systému, použité technologie a použité postupy. Znalost dokumentace je velmi vhodná pro údržbu a rozšiřování systému. Pokrytí kódu je provedeno v *JavaDoc* komentářích.

## Použité technologie

Používá se Java v. 6 a Tomcat alespoň verze 6.

Použité knihovny:
 - *Cron4j* pro automatizované časované spouštění úloh
 - *BaseX* pro přístup k BaseX databázi
 - *Commons validator* pro validace různých typů údajů
 - *Saxon 9 HE* pro XSLT transformace
 - JUnit v.4 pro jednotkové testování

## Souborová struktura

| *Cesta (balík)* | *Popis* |
| --------------- | ------- |
| cz.muni.fi.pb138.flickrgraphr.api | Naše API (servlety a nezbytné třídy) |
| cz.muni.fi.pb138.flickrgraphr.api.dbquery | Databázové dotazy pro naše API |
| cz.muni.fi.pb138.flickrgraphr.backend.cron | Integrace automatického spouštění |
| cz.muni.fi.pb138.flickrgraphr.backend.downloader | Stahování vzdálených zdrojů |
| cz.muni.fi.pb138.flickrgraphr.backend.storage | Integrace BaseX databáze |
| cz.muni.fi.pb138.flickrgraphr.backend.tasks | Úlohy k pravidelnému spouštění |
| cz.muni.fi.pb138.flickrgraphr.flickr.api | Entity pro práci nad Flickr API |
| cz.muni.fi.pb138.flickrgraphr.flickr.api.batch | Třídy pro import dat |
| cz.muni.fi.pb138.flickrgraphr.tools | Často používané funkce (datum, čas, načítání souboru) |
| /src/xml/scheme | Validační schémata pro data z Flickeru, vstupu do databáze |
| /src/xml/xquery | XQuery dotazy nad databází |
| /src/xml/xslt | Transformace nad vstupními daty |
| /web/META-INF/context.xml | Deployment path |
| /web/WEB-INF/BaseXConf.xml | Konfigurace pro přístup k databázi |
| /web/WEB-INF/beans.xml | Konfigurace beanů |
| /web/WEB-INF/scheduler.xml | Konfigurace automaticky spouštěných úloh |
| /web/WEB-INF/web.xml | Konfigurace listenerů, mapování servletů atd. |
| /web/ (zbytek) | Frontend (HTML + JS) |
| /test/ | Jednotkové testy |
| /doc/ | Dokumentace (JavaDoc + dokumentační fotky z návrhu...) |
| /libs/ | Používané knihovny |

## Obecně

 - Pracuje se pouze s validními dokumenty (konfigurace časovače, konfigurace databáze, odpovědi API z flickeru,...)
 - V případě nevalidity dokumentu se incident loguje.
 - Chyby dělíme na dva typy:
    - Uživatelského rázu - tzn. uživatel udělal chybu v parametru, o těchto chybách musí být uživatel spraven. (Neplatí pokud je zřejmé, že takovou chybu vyvolal svou úmyslnou aktivitou.)
    - Systémového rázu - něco přestalo fungovat -> můžeme zobrazit _interní chybu serveru_.

## Crawler

Časování úkolů zajišťuje knihovna [cron4j](http://www.sauronsoftware.it/projects/cron4j/).

Třída *cz.muni.fi.pb138.flickrgraphr.backend.cron.TaskSchedulerServletContextListener* je provedena ihned po nasazení na server a zajišťuje spuštění časovacího subsystému. V případě jakékoliv chyby/neúspěchu se časovací systém nespustí (a provede se patřičné zalogování).

  - Nejprve se načte konfigurace ze souboru *scheduler.xml*. To zařizuje třída *cz.muni.fi.pb138.flickrgraphr.backend.cron.Configuration*, která zvaliduje a převede do interní reprezentace. Časování se provádí klasickou _cron-like_ syntaxí. Lze vygenerovat [http://www.squidoo.com/online-crontab-generator průvodcem]. Soubor *scheduler.xml* má následující formát (viz *scheduler.xsd*)
  
```
<tasks>
	<task id="1">
		<name>cz.muni.fi.pb138.flickrgraphr.backend.tasks.WeekHotListTask</name>
		<time>20 20 * * *</time>
	</task>
</tasks>
```

  - Konfigurace je předána třídě *cz.muni.fi.pb138.flickrgraphr.backend.cron.TaskFactory*, která vytvoří instanci třídy *cz.muni.fi.pb138.flickrgraphr.backend.cron.TaskCollector* (v tomto kroku se instanciují příslušné úlohy), která sdružuje všechny platné úlohy požadované konfigurací k časování.
  - Instance třídy *cz.muni.fi.pb138.flickrgraphr.backend.cron.TaskCollector* je předána třídě *Scheduler* (cron4j) a ten je následně spuštěn.

Úlohy se nacházejí v balíku *cz.muni.fi.pb138.flickrgraphr.backend.tasks*. Každá z nich musí dědit třídu *TaskInContext*, která umožňuje přiřadit úloze servlet kontext, aby se úloha mohla dostat k databázi.

## Crawler - Flickr API

Každá dotazovaná entita Flickeru (například *TopTags*) je reprezentována třídou v balíku *cz.muni.fi.pb138.flickrgraphr.flickr.api* a dědí třídu *AbstractFlickrEntity*.

Třída poskytuje metody _load/unload_, které zajišťují persistenci entity do/z databáze.

Pravidla/konvence pro entity:

  - Třída musí umět běžet v servlet kontejneru i bez něj (kvůli hromadnému importu).
  - Musí umět reprezentovat i jiné dny (je-li to možné)
  - Pracuje pouze s validními daty (validuje data)
  - V případě problémů se vyhazuje *FlickrEntityException*

Obecné fungování entity - konkrétní entity mohou tento pracovní tok různě upravovat.

  - Vytvoření s parametry (kontext, datum,...)
  - Získání dat (sestavení URL a jejich stažení pomocí třídy *cz.muni.fi.pb138.flickrgraphr.backend.downloader.Downloader*)
  - Validace vstupních dat (každá vstupní data musí mít přesně daný formát daný XSD schématem)
  - Transformace dat pomoc (pomocí XSL) nebo jiný způsob získání dat (XSLT)
  - Validace výstupních dat (každá vstupní data musí mít přesně daný formát daným XSD schématem)
  - Perzistence do databáze

## API

Flickr-graphr poskytuje API pro naše GUI, které získává data k vizualizacím. HTTP servlety ze třídy *cz.muni.fi.pb138.flickrgraphr.api* přistupují k dotazům v balíku *cz.muni.fi.pb138.flickrgraphr.api.dbquery*.

Servlety *přijímají*, *validují* parametry, kterými poté zásobují dotaz (v XQuery) - pomocí metody _setParameter_, jehož výsledek (provedením metody _execute_) potom předají na výstup. V případě nevalidního vstupu (špatný parametr, neexistující data) vrátí validnní JSON objekt s kódem a popisem chyby. V případě problému systémového rázu vrací _interní chybu serveru_.

Databázové dotazy reprezentují jednu konkrétní část dat. Zpracovávají data z XML databáze a jejich výstupem jsou korektní JSON data. Každý dotaz musí dědit třídu *cz.muni.fi.pb138.flickrgraphr.api.dbquery.AbstractDatabaseQuery*, která mu zprostředkovává přístup ke kontextu (databázi atd).

Přehled implementovaných metod API: *[GraphrAPI Graphr API]*

## Frontend

Viz *[Vývojářská dokumentace ke GUI](Dokumentace GUI)*

## Konkrétnosti ##

### Perzistenční vrstva

Zpřístupnění perzistenční vrstvy pro vrstvu našeho API a Crawleru zajišťuje třída *cz.muni.fi.pb138.flickrgraphr.backend.storage.DatabaseServletContextListener*, která se spouští automaticky po nasazení aplikace. Provádí tyto kroky:

  - Načtení přihlašovacích údajů z Properties soboru *BaseXConf.xml* (v XML - standartní Java)
  - Vytvoření a uložení objektu *cz.muni.fi.pb138.flickrgraphr.backend.storage.BaseXSession* do kontextu aplikace.

Objekt *cz.muni.fi.pb138.flickrgraphr.backend.storage.BaseXSession* instanciuje na požádání třídu *ClientSession* (z BaseX). Pomocí metody _get_ lze získat čisté spojení, pomocí _get_ s parametry lze získat existující databázi, případně vytvořit novou.

###Downloader

Třída *cz.muni.fi.pb138.flickrgraphr.backend.downloader.Downloader* slouží pro získávání vzdálených zdrojů. Zdroj se ji předává pomocí řetězce, který obsahuje URL. V případě jakékoliv chyby je vyhozena *cz.muni.fi.pb138.flickrgraphr.backend.downloader.DownloaderException*.

Příklad použítí *cz.muni.fi.pb138.flickrgraphr.backend.downloader.DownloaderSample*

###Validator

Třída *cz.muni.fi.pb138.flickrgraphr.api.Validator* slouží k rozpoznání typu vstupních dat (z řetězce) - zda-li jde o datum, uživatelské ID, nebo přezdívku. Používá se v našem API.

### JSONBuilder

Třída *cz.muni.fi.pb138.flickrgraphr.api.JsonBuilder* slouží pro vytváření validních JSON objektů reprezentující nastalý chybový stav (zahrnují číslo chyby i její popis). Využívá se v našem API. GUI se řídí pomocí čísla chyby.

### DateTimeHelper

Třída *cz.muni.fi.pb138.flickrgraphr.tools.DateTimeHelper* spojuje metody pro práci s časem a datem.

### IOHelper

Třída *cz.muni.fi.pb138.flickrgraphr.tools.IOHelper* poskytuje pár často používaných metod pro práci se soubory.