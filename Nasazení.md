Návod pro nasazení projektu

## Požadavky

  * Kompatibilní Java Servlet Container - např. Tomcat server
  * BaseX server v módu serveru

## Návod pro rozběhnutí BaseX

1. Stáhnutí BaseX alespoň ve verzi 7.2.1 (nižší verze mají nejednotný způsob s pojmenováním dokumentů)

2. Rozbalení

3. Spuštění
```
java -cp BaseX721.jar org.basex.BaseXServer -S
```
(Databáze bude vytvořena v ~/BaseXData uživatele pod kterým je databáze spuštěna)

## Návod pro nasazení

1. Stažení aktuální verze ze SVN.

2. Provedení *Clean and build*

3. Deploy */dist/flickr-graphr.war* na server.

4. Nastavit přístupové údaje k BaseX databázi
```
<CESTA K DEPLOYED APLIKACI>/WEB-INF/BaseXConf.xml
```
(např. /var/lib/tomcat6/webapps/flickr-graphr/WEB-INF/BaseXConf.xml)
{{{
<properties>
    <entry key="hostname">localhost</entry>
    <entry key="port">1984</entry>
    <entry key="username">admin</entry>
    <entry key="password">admin</entry>
</properties>
}}}

5. Restartovat Tomcat (v případě, že byly přihlašovací údaje editovány po nasazení).

6. Import dat - je-li potřeba
Import obstarávají následující třídy z balíku *cz.muni.fi.pb138.flickrgraphr.flickr.api.batch*
```
ImportWeekTopTags
ImportUsers
ImportUploadedPhotos
ImportTopPhotos
ComputeTopUsers
```
V každé třídě je potřeba nastavit připojení k databázi.

```
  BaseXSession database = new BaseXSession("localhost", 1984, "admin", "admin");
```


Dále je potřeba nastavit počáteční a koncové datum a cestu k souborům pro validaci vstupu/výstupu.

```
  private static final String BEGIN_DATE = "2012-05-10";
  private static final String END_DATE = "2012-05-23";

  private static final String ROOT_PATH = "file:///home/jan/TEMP/flickr-graphr/src";	
```

_V případě ImportWeekTopTags je zapotřebí nastavit také cestu k souborům s obsahem, protože flickr neposkytuje údaje zpětně._

```
  private static final String DOCUMENT_PATH = "file:///home/jan/TEMP/hotListsToImport/";	
```