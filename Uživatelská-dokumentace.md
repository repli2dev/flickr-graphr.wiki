Flickr Graphr ukládá statistiky z webu [Flickr](http://www.flickr.com/) a umožňuje vytváření vizualizací.

Statistiky (konkrétní čísla) nejsou volně k dispozici. *Graphr průběžně stahuje informace o nahraných fotografiích a aktuálně používaných štítcích (tags).* Ty ukládá do XML databáze. Graphr z výsledků počítá skóre a to se zobrazuje uživateli pomocí Google Charts.

##Jednotlivé vizualizace:

 * *Users*- uživatelé s nejvíce "zajímavými" fotkami
 * *Tags* - používané štítky
 * *Photos* - počet nahraných fotografií
 
U grafů je většinou možné specifikovat časové období, pro které se mají statistiky zobrazovat.

## Users

_*Vizualizace uživatelů s nejvíce "zajímavými" fotkami.*_

Každý den Graphr stahuje fotografie s nejvyšší *[http://www.flickr.com/explore/interesting](interestingness)*. "Graphr skóre" uživatele pro daný den se počítá z posledních sedmi dnů umístění v interestingness listu Flickru. Algoritmus _interestingness_ není veřejně známý, zohledňuje množství shlédnutí, počet komentářů, umístění ve skupinách apod.

![](https://raw.githubusercontent.com/repli2dev/flickr-graphr/master/doc/users_top.png)

Je možné zobrazit si uživatele s nejvyšším skóre, nebo vyhledat další uživatele a jejich skóre přidat do grafu. Hledat lze podle *ID*, *e-mailu* a *Display name*.

Kliknutím na uživatele v grafu nebo v legendě grafu se pod grafem zobrazí informační panel o uživateli.



##  Tags

_*Nejvíce používané štítky (tags hotlist).*_

Graphr ukládá štítky v období za poslední dva týdny.

![](https://raw.githubusercontent.com/repli2dev/flickr-graphr/master/doc/tags_graph.png)

Štítky lze vyhledat a přidat do grafu ručně, nebo je možné použít *tag cloud* pod grafem. Tag cloud podporuje "stránkování".

![](https://raw.githubusercontent.com/repli2dev/flickr-graphr/master/doc/tags_cloud.png)



## Photos

_*Počet nahraných fotografií v daném časovém intervalu.*_

Z grafu lze vypozorovat, že uživatelé nahrávají nejméně fotografií v pátek a nejvíce v neděli, nebo pondělí.



![](https://raw.githubusercontent.com/repli2dev/flickr-graphr/master/doc/photos_per_day.png)

