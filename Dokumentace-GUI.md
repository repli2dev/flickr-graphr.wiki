GUI je napsáno v HTML a !JavaScriptu, používá framework *jQuery*.

## Jak GUI pracuje?

Základem je jedna statická HTML stránka, do které se pomocí !JavaScriptu načítají jednotlivé moduly.

Moduly je možno přidávat, každý modul má svoje unikátní jméno.

Modul se načítá ze stránky odkazem `<a href="#nazev-modulu">Můj modul</a>`.

### První spouštění

 - Načtení HTML stránky, CSS a javascriptových knihoven
 - Pokud je URL hash prázdný, dynamicky se načtě modul `index`
 - Pokud je URL hash neprázdný, dynamicky se načtě modul udávaný názvem hashe.
 - Načte se šablona modulu `template.html`
 - Zavolá se metoda modulu `load()`

### Změna stránky

Volaná při změně hashe.

 - Kontrola, jestli je modul stáhnutý, pokud ano, kroky 2 a 3 se přeskočí
 - Načte se skript modulu `script.js`
 - Načte se šablona modulu `template.html`
 - Zavolá se metoda modulu `load()`

## Soubory

| *Název*         | *Funkce* |
|-----------------|----------|
| `index.jsp`  | Hlavní stránka |
| `css/*`      | Kaskádové styly samotného GUI |
| `css/flick/*`      | Kaskádové styly a obrázky jQuery UI |
| `images/*`         | Použité obrázky |
| `js/autorun.js`    | Soubor spouštěný při inicializaci GUI |
| `js/flickr-graphr.js` | Deklarace základních metod pro načítání modulů do GUI a komunikaci s Graphr API|
| `js/flickr-api.js`    | Třída pro komunikaci s Flickr API |
| `js/jquery-1.7.2.min.js`    | jQuery framework |
| `js/jquery-ui-1.8.20.custom.min.js`    | jQuery UI |
| `js/utils.js`    | Pomocné funkce |
| `js/plugins/*`     | Externí knihovny pro JavaScript a jQuery |
| `modules/`         | Složka obsahující moduly |
| `modules/*/template.html`  | Šablona webové stránky modulu |
| `modules/*/script.js`  | Skripty použité v modulu |


## Struktura modulu

### template.html

Statická HTML stránka obsahující šablonu webové stránky modulu.

Je načtena do property: `FlickrGraphr.modules["nazev-modulu"].template`

### script.js

Soubor musí obsahovat deklaraci modulu.

*Název modulu musí být shodný se složkou, ve které je umístěn.*

```

FlickrGraphr.modules["nazev-modulu"] = {

    /**
     *  Titulek zobrazovaný v elementu TITLE (je vložen do šablony umístěné ve FlickrGraphr.js)
     */
    title : "Muj modul",
    
    /**
     * Tato metoda se volá při otevření modulu
     */
    load : function(){
    
        // vyčištění horní části stránky - nachází se v ní datum apod - viz index.jsp
        $("#topnav").html('');
    
    },
    
    /**
     * Zdrojová šablona (nahrazená souborem template.html)
     */
    template : ""
}
```


    
## Pluginy pro jQuery / JavaScriptové knihovny

| *Název*         | *Funkce* | *Autor* |
|---------------- |-----------|---------|
| jQuery UI | HTML widgety (např. date picker, tlačítka) | http://jqueryui.com |
| date.format | metoda format pro !JavaScriptový Date | Steven Levithan, http://stevenlevithan.com |
| jquery.ba-hashchange | plugin pro obsluhu změny URL hashe (část za #)| Ben Alman, http://benalman.com/projects/jquery-hashchange-plugin/ |
| jquery.tagcloud-2 | tag cloud | Schaffer Krisztián, http://woophoo.com |