# Experiment 1
Cílem testování je ověřit kompatibilitu pomocí strojového čtení http://wave.webaim.org/report#/catvusa.com.  
Úkolem bylo doplnit alternativní popisky ke většině obrázků. Podrobný postup opravy této chyby je popsán v dokumentu [Popis SQL skriptu](https://github.com/Jokertwo/ZSWI/wiki/Popis-SQL-skriptu). Pro řádné otestování je potřeba nahrát skript do databáze stránek www.catvusa.com a otestovat jej.
***
# Experiment 2
Cílem testování je ověřit kompatibilitu pomocí W3C certifikace https://validator.w3.org/.  
Podle výpisu [chyb](https://github.com/Jokertwo/ZSWI/blob/master/Results/Showing%20results%20for%20147.228.65.pdf) je vidět, že většina chyb se týká opět obrázků, ve kterých chybí atribut __src__, ve kterém se uchovává cesta k jednotlivým obrázkům. Tento atribut byl nahrazen __data-src__, který plní stejnou úlohu, ale načítá obrázek až v té chvíli, kdy se má skutečně zobrazit. Pro validnost stránky jsme se rozhodli doplnit atribut __src__ do tagu obrázku ****< img >**** s prázdnou hodnotou.
***
# Experiment 3
Cílem testování je ověřit kompatibilitu pomocí W3C certifikace http://www.css-validator.org/validator.html.cs.  
Wordpress šablona používá několik tříd kaskádových stylů. 
* styly.css
* bootstrap.min.css verze=4.7.5  
* animate.3.min.css verze=4.7.5
* front.css verze=4.7.5
## Výpis chyb
https://jigsaw.w3.org/css-validator/validator?uri=www.catvusa.com&profile=css3&usermedium=all&warning=1&vextwarning=&lang=cs  

Tyto chyby nebylo možné odstranit, protože CSS, které šablona používá, jsou optimalizovány pro nejčastěji používané prohlížeče. Jsou to například Internet Explorer, Google Chrome, Opera, FireFox. Ve stylech jako takových nebyly nalezeny žádné logické či syntaktické chyby. Avšak z důvodu nejednoznačnosti normy validátor https://jigsaw.w3.org/ nedokáže zpracovat filtry pro Internet Explorer. Po odstranění těchto částí kódu se nám povedlo [styly](https://github.com/Jokertwo/ZSWI/blob/master/Results/style.css) úspěšně validovat bez chyb. Stránky by se však ve starších prolížečích Internet Explorer nezobrazovali správně. Proto jsme se rozhodli tyto chyby ignorovat. Stejné stanovisko jsme zaujali ke všem podobným chybám, které jsme při práci našli.