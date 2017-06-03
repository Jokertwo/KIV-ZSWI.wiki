# 1. Úvod
## 1.1	Předmět specifikace  
Czech-American TV je nekomerční zahraniční stanice, kterou založil producent českého původu John Honner. Stanice pravidelně vysílá v 60 městech USA a i prostřednictvím internetu. Je to jediný televizní program vysílající pořady v angličtině propagující cizí zemi. Cílem televizní stanice je rozšířit povědomí o České republice a její kultuře. Veřejné nekomerční vysílání má formu videodokumentů, ve kterých se anglicky mluvící divák dozví řadu informací o českých regionech, městech nebo památkách.
## 1.2	Cílové publikum, návod ke čtení
Tato specifikace je určena pro administrátory webu http://www.catvusa.com. 
## 1.3	Rozsah projektu
Naším výsledným produktem bude upravení stávající šablony WordPress používanou webem Czech American TV, tak aby byla strojové čitelná pro potřeby zrakově postižených. Ověřit kompatibilitu pomocí W3C certifikace a strojového čtení http://wave.webaim.org/

## 1.4	Odkazy

•	https://cs.wordpress.org  	Odkaz na stránky WordPress.  
•	http://wave.webaim.org/   	Validační web pro strojové čtení.  
•	http://w3.org			Validační web pro HTML
# 2.	Obecný popis
## 2.1	Kontext systému
Stránky catvusa.com jsou veřejné stránky určené pro všechny, kteří se chtějí dozvědět více o České republice.
## 2.2	Funkce produktu
Produkt zlepší strojové čtení webu http://www.catvusa.com. Odstraní chyby nevyhovující standardu HTML5.
## 2.3	Třídy uživatelů
Projekt je zaměřen pro nevidomé návštěvníky webu http://www.catvusa.com používající hlasové čtečky pro prohlížení internetových stránek.
## 2.4	Provozní prostředí
Pro správnou funkci WordPressu je třeba na serverovém stroji mít nainstalovanou databázi MySQL, skriptovací jazyk PHP. Pro prohlížení je třeba internetový prohlížeč. Na výběru prohlížeče nezáleží. Stránky jsou přizpůsobeny pro většinově používané prohlížeče například Internet Explorer, Google Chrome, Opera, FireFox .
## 2.5	Omezení návrhu a implementace
Implementace je realizována pomocí jazyku PHP, JavaScript, HTML5. Pro update databáze je nutné použít skriptovací jazyk SQL.  

Z důvodu zpětné komptability se staršími prohlížeči je nutné používat i standart HTML4.
## 2.6	Uživatelská dokumentace 
Uveďte seznam všech součástí uživatelské dokumentace, která se bude se systémem dodávat (uživatelské manuály, online nápověda, průvodci, atd.)
## 2.7	Předpoklady a závislosti
Projekt bude vypracován pouze na testovacím webu, který není nejaktuálnější verzí současného stavu stránek catvusa.com. Nelze tedy zaručit tedy zaručit plnou kompatibilitu.
# 3.	Funkce systému
## 3.1	Strojové čtení webu
Doplnit všem obrázkům vyskytujících se na daných webových stránkách atribut „alt“ (Alternativní popis obrázku), pokud se tam nenachází.

### 3.1.1	Priorita
Tento úkol má vysokou prioritu.
### 3.1.2	Funkční požadavky
* Požadavek 1: 
	Nalezení a oprava chyb v stávající šabloně pro strojový čtení.
	
## 3.2	Opravení zdrojového kódu pro validator.w3.org
Upravení stávající šablony, tak aby odpovídala standardizaci W3C a byla plně kompatibilní s HTML5.

### 3.2.1	Priorita
Tento úkol má střední prioritu.
### 3.2.2	Funkční požadavky
* Požadavek 1: 
	Nalezení a oprava chyb v stávajícím kóde HTML.

## 3.3 Validace CSS
Upravení stávajících kaskádových stylu, tak aby odpovídali standardizaci W3C a byli plně kompatibilní s CSS3.
### 3.3.1	Priorita
Tento úkol má nízku prioritu.
### 3.3.2	Funkční požadavky
* Požadavek 1: 
	Nalezení a oprava chyb v stávajících kaskádových stylech.
# 4.	Požadavky na vnější rozhraní
Požadavky na vnější rozhraní nejsou zadavatelem požadovány.
# 5.	Další parametrické požadavky
## 5.1	Kvalitativní parametry
Součástí zadaného projektu je i validace upravených stránek. Validace bude probíhat pomocí validátoru https://validator.w3.org/ dodržující standart W3C pro HTML5 a http://wave.webaim.org/ pro ověření přístupnosti a validity pro čtecí zařízení.

# Dodatek A: Slovníček
* HTML5 -- je v informatice verze značkovacího jazyka HTML sloužícího pro tvorbu webových stránek. Finální specifikace byla vydána 28. října 2014. Proti předchozí verzi HTML4 z roku 1997 přináší podstatné změny, přičemž mezi nejdůležitější patří přímá podpora přehrávání multimédií v prohlížeči a podpora pro aplikace, které fungují i bez připojení k Internetu.
* PHP -- je skriptovací programovací jazyk určený především pro programování dynamických internetových stránek a webových aplikací například ve formátu HTML, XHTML či WML. PHP lze použít i k tvorbě konzolových a desktopových aplikací. Pro desktopové použití existuje kompilovaná forma jazyka.
* WORDPRESS -- je svobodný open source redakční publikační systém napsaný v PHP a MySQL a vyvíjený pod licencí GNU GPL. Je oficiálním nástupcem systému b2/cafelog.
* MySQL -- MySQL je multiplatformní databáze. Komunikace s ní probíhá – jak už název napovídá – pomocí jazyka SQL. Podobně jako u ostatních SQL databází se jedná o dialekt tohoto jazyka s některými rozšířeními.
JAVASCRIPT -- je multiplatformní, objektově orientovaný skriptovací jazyk. Používá se jako interpretovaný programovací jazyk pro WWW stránky, často vkládaný přímo do HTML kódu stránky. Jsou jím obvykle ovládány různé interaktivní prvky GUI (tlačítka, textová políčka) nebo tvořeny animace a efekty obrázků.
