## Oficiální zadání
_Cílem projektu je vizualizovat unikátním způsobem data z Flickeru pomocí GoogleCharts._

_Naprogramujte webovou aplikaci, kde bude umožňovat uživatelsky přívětivě nakonfigurovat vámi vybranou netriviální vizualizaci. Data k této vizualizaci získejte přes API Flickeru._

_Data si ukládejte do XML databáze. Následně umožněte vizualizovat tyto data pomocí GoogleCharts_

_Smysluplné využití unit testů bude bráno jako velké plus._

## Požadavky

### Funkční požadavky
Z pohledu uživatelské funkčnosti jsme identifikovaly tyto požadavky:
 * Unikátní (= nikde jinde nedosažitelné) netriviální (= stejnou informaci nelze získat letmým pohledem na data přímo na flickeru, popřípadě by jejich získávání vyžadovalo systematickou práci) vizualizace.
 * Uživatelsky přívětivé - uživatel bude moci vybrat jakou vizualizaci chce zobrazit a zvolit její případné parametry.

### Nefunkční požadavky
Ze zadání (V ISu) a konzultací jsme identifikovaly následující nefunkční požadavky: 
 * Použití *veřejné* části Flicker API (tzn. nepoužívat data vztahující se ke konkrétnímu uživateli.)
 * Výsledkem bude webová aplikace 
 * Použití GoogleCharts
 * Použití nativní XML databáze
 * Použití jednotkových testů