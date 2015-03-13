# Přístup na server

Virtuální server běží na stroji Aidike a je za NATem, takže přímý přístup zvenčí není možný.
Z bastlixu jsou proto vytvořené reverzní ssh tunely na aisu.

## Přístup na Bastlův
   `ssh <login@FI>@aisa.fi.muni.cz`
   `ssh <bastlix login>@localhost:11010`


## Porty aisa
Následuje seznam portů na aise a jejich mapování na serveru Bastlix. Přímý přístup typu `http://aisa.fi.muni.cz:11012` není možný. Aisa na těchto portech nenaslouchá. 
Nejjednodušší je vytvořit si ssh tunel ze svého počítače na aisu. Například pro tomcat by příkaz vypadal takto:

`ssh <login@FI>@aisa.fi.muni.cz -L <pozadovany port>:aisa.fi.muni.cz:11012 -N`

Případně je možné ještě přidat parametr `-f`,  který příkaz přesune na pozadí (potom je nutné jej zabít přes htop nebo něco podobného). Stránka potom bude přístupná z `http://localhost:<pozadovany port>`.
Doporučuji tyto věci mapovat na porty jako 8080 a podobně. Při pokusu o nanapování třeba na port 22 budete dostávat hlášku o tom že se pokoušíte překrýt privilegovaný port...

  * 11010  - ssh
  * 11011 - xml databáze
  * 11012 - tomcat