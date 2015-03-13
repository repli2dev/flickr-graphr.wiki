API poskytuje přístup k databázi pro GUI.

## Formát požadavku ##

K API se přistupuje z webového browseru přes URL: api/_nazev-metody_

Data jsou posílána jako parametry v HTTP metodě GET.

## Formát výstupu ##

JSON objekt.

Pokud se jedná o chybu na straně serveru (nefunkční databáze, ...) API vrátí HTTP status 500.

### Správný výstup ###
```
{
   "stat":"ok",
   "data": posílaná data
}
```

### Chybový výstup ###
```
{
   "stat": "fail",
   "error": {
        "code":     číslo chyby,
        "message":  text chyby
   }
}
```

| Číslo chyby | Význam |
| ------------- | -------- |
| 1 | _Data nejsou k dispozici._ |
| 2 | _Dotazovaný uživatel neexistuje._ |
| 3 | _Neplatné parametry._ |


# Metody Graphr API #

## top-tags ##

Vrátí *skóre pro určený tag* za posledních 14 dní.
Pokud tag není v databázi, výsledek je prázdný objekt. API nevrátí objekt se skóre 0.

### Parametry ###

| Jméno | Typ a formát | Popis |
| ---- | ------ | ---------------------------------------- |
| *tag* | string | _Název tagu pro který vypsat data._ |
| *method* | our | their | _Formát vrácených dat._ |

### Příklad ###

` api/top-tags?tag#eclipse&method#our `
```
{
   "stat":"ok",
   "data":[
      {
         "tag":"eclipse",
         "date":"2012-05-21",
         "score":52.5
      },
      {
         "tag":"eclipse",
         "date":"2012-05-22",
         "score":73.5
      },
      {
         "tag":"eclipse",
         "date":"2012-05-23",
         "score":71
      }
   ]
}

```

## interesting-tags ##

*Nejvíce používané tagy* za posledních 14 dní.

Parametry udávají rozsah vypisovaných dat (obdobně jako v LIMIT v MySQL).

### Parametry ###

| Jméno | Typ a formát | Popis |
| ---- | ------ | ---------------------------------------- |
| *start* | integer | _Číslo od kterého vypisovat položky._ |
| *records* | integer | _Počet položek - 1._ |

### Příklad ###

`api/interesting-tags?start#0&records#4`

```
{
   "stat":"ok",
   "data":[
      {
         "tag":"erstermai"
      },
      {
         "tag":"gladwell"
      },
      {
         "tag":"prickig"
      }
   ]
}
```

## uploaded-photos ##

*Počet fotografií nahraných na Flickr* v zadaném časovém intervalu.

Pokud pro datum neexistují v databázi záznamy, API vrátí prázdný objekt (nevrátí objekt s nulovou hodnotou).

### Parametry ###

| Jméno | Typ a formát | Popis |
| ---- | ------ | ---------------------------------------- |
| *start-date* | YYYY-MM-DD | _Počáteční datum._ |
| *end-date* | YYYY-MM-DD | _Koncové datum._ |

### Příklad ###

`api/uploaded-photos?start-date#2012-05-20&end-date#2012-05-23`

```
{
   "stat":"ok",
   "data":[
      {
         "date":"2012-05-20",
         "score":1989152
      },
      {
         "date":"2012-05-21",
         "score":1915687
      },
      {
         "date":"2012-05-22",
         "score":1658474
      },
      {
         "date":"2012-05-23",
         "score":1508396
      }
   ]
}
```


## top-day-ids ##

*Uživatelé s nejvyšším skóre* v daný den.

### Parametry ###

| Jméno | Typ a formát | Popis |
| ---- | ------ | ---------------------------------------- |
| *date* | YYYY-MM-DD | _Datum._ |
| *count* | integer | _Počet položek._ |

### Příklad ###

`api/top-day-ids?date#2012-05-20&count#5`

```
{
   "stat":"ok",
   "data":[
      {
         "userId":"60509750@N08",
         "date":"2012-05-20"
      },
      {
         "userId":"9253318@N02",
         "date":"2012-05-20"
      },
      {
         "userId":"28953617@N07",
         "date":"2012-05-20"
      },
      {
         "userId":"90759038@N00",
         "date":"2012-05-20"
      },
      {
         "userId":"44597739@N04",
         "date":"2012-05-20"
      }
   ]
}
```

## top-users ##

*Skóre daného uživatele* pro daný časový interval.

Pokud skóre není v databázi, API vrátí skóre 0 pro každý den (narozdíl od top-tags).

Parametr name lze použít jako vyhledávací pole pro: display name, e-mail, user ID.

### Parametry ###

| Jméno | Typ a formát | Popis |
| ---- | ------ | ---------------------------------------- |
| *name* | string | _ID uživatele, display name, nebo e-mail._ |
| *start-date* | YYYY-MM-DD | _Počáteční datum._ |
| *end-date* | YYYY-MM-DD | _Koncové datum._ |

### Příklad ###

`api/top-users?name#36040418@N08&start-date#2012-05-23&end-date#2012-05-25`

```
{
   "stat":"ok",
   "data":[
      {
         "userId":"36040418@N08",
         "displayName":"SteveJM2009",
         "date":"2012-05-23",
         "score":5432
      },
      {
         "userId":"36040418@N08",
         "displayName":"SteveJM2009",
         "date":"2012-05-24",
         "score":6628
      },
      {
         "userId":"36040418@N08",
         "displayName":"SteveJM2009",
         "date":"2012-05-25",
         "score":7894
      }
   ]
}
```