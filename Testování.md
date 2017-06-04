# Experiment 1
Cílem testování je ověřit kompatibilitu pomocí strojového čtení http://wave.webaim.org/report#/catvusa.com  
Úkolem bylo doplnit alternativní popisky ke většině obrázkům. Podrobní postup opravy této chyby je popsán v dokumentu [Popis SQL skriptu](https://github.com/Jokertwo/ZSWI/wiki/Popis-SQL-skriptu). Pro řádné otestování je potřeba nahrát skript do databáze stránek www.catvusa.com a otestovat jej.
***
# Experiment 2
Cílem testování je ověřit kompatibilitu pomocí W3C certifikace https://validator.w3.org/  
Podle výpisu [chyb](https://github.com/Jokertwo/ZSWI/blob/master/Results/Showing%20results%20for%20147.228.65.pdf) je vidět, že většina chyb se týká opět obrázku, ve kterých chybí atribut __src__, ve kterém se uchovává cesta k jednotlivým obrázkům. Tento atribut byl nahrazen __data-src__, který plní stejnou úlohu, ale načítá obrázek až v té chvíli když se má skutečně zobrazit. Pro validnost stránky jsme se rozhodli doplnit atribut __src__ do tagu obrázku ****< img >**** s prázdnou hodnotou.
***
# Experiment 3
Cílem testování je ověřit kompatibilitu pomocí W3C certifikace https://jigsaw.w3.org/css-validator/  
Wordpress šablona používá několik tříd kaskádových stylu. 
* styly.css
* bootstrap.min.css verze=4.7.5  
* animate.3.min.css verze=4.7.5
* front.css verze=4.7.5
## Výpis chyb
https://jigsaw.w3.org/css-validator/validator?uri=www.catvusa.com&profile=css3&usermedium=all&warning=1&vextwarning=&lang=cs  
Tyhle chyby nebylo možné odstranit z důvodů, že šablony Wordpressu jsou optimalizovaný pro většinu prohlížečů, například Internet Explorer, Google Chrome, Opera, FireFox. Ve stylech nebyli nalezený žádné logické, či syntaktické chyby, ale validátor https://jigsaw.w3.org/ nemá implementované některé částí pro jednotlivé prohlížeče. Validátor nedokáže pro Internet Explorer zpracovat filtry, které jsou v prohlížeči implementovány. Po odstranění tyhle části kódů se nám povedlo [styly](https://github.com/Jokertwo/ZSWI/blob/master/Results/style.css) úspěšně validovat bez chyb, ale stránky se ve starších prohlížečích Internet Explorer nezobrazovali správně. Proto jsme se rozhodli tyhle chyby ignorovat.  
V dalších třídách stylů jsou při výpisu chyb validatorem té samé chyby proto jsme se rozhodli dále nevěnovat pozornost tímto chybám.

