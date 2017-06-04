<h2>Úvod</h2> 

Tento dokument popisuje návrh SQL skriptu. Postupně uvádí a popisuje důvod realizace přes popis funkce a až po konečnou implementaci.  

Dokument slouží i jako kostra pro implementaci a jako dokumentace pro jeho pozdější údržbu.

<h2>Účel systému</h2> 

Výsledný skript doplní do databáze alternativní popisky ke všem obrázkům, které jsou v databázi uloženy. Alternativní popisky skript získá z té samé databáze, kterou bude aktualizovat. 

<h2>Slovníček definic, pojmů a zkratek</h2>

**Alternativní popisek** – Alternativní popis obrázku se za běžné situace nezobrazí. Zobrazí se pouze tehdy, vyskytne-li se chyba během načítání, kdy obrázek není k dispozici. Dále je využíván při použití hlasové čtečky, která je tak schopna přečíst a popsat co se na obrázku nachází. Realizuje se pomocí atributu alt elementu <img>.

<h2>Odkazy na další dokumenty</h2>

•	https://www.w3schools.com/sql/		Odkaz na stránky s popisem jednotlivých funkci jazyka SQL<br>
•	https://cs.wordpress.org  		Odkaz na stránky WordPress.<br>

<h2>Analýza problému a popis skriptu</h2>
<h3>2.1 Analýza problému</h3>
Účel skriptu je update MySQL databáze napojenou na redakční systém WordPress. WordPress pro uchování informací (jako například nastavení, příspěvky, nahrané media, atd.) používá databázi. Konkrétně v případě obrázků je možné při nahrávání přes webové rozhraní zadat název, popis a alternativní popisek, ale ani jeden z těch atributů není povinný. 

Pokud uživatel nahraje obrázek do Wordpressu, vytvoří se záznam v tabulce ¨wp_post¨. Do této tabulky se kromě jiného ukládá informace o názvu souboru (sloupec ¨post_title¨), názvem zadaným uživatelem (sloupec ¨post_excerpt¨) a popisem obrázku zadaným uživatelem (sloupec ¨post_content¨). V případě že uživatel poslední 2 hodnoty při nahrávání nezadá, daná buňka v tabulce zůstane nevyplněná. Zároveň každý nový záznam svůj primární klíč (sloupec ¨ID¨). Do databáze se také kromě jiného uloží informace o koncovce daného obrázku (sloupec ¨post_mime_type¨) a to ve formě image/? (otazník je nahrazen koncovkou souboru).

Hodnota alternativní popisek se ukládá do tabulky ¨wp_postmeta¨ kam se ukládají i ostatní metadata. Při vložení nového alternativního popisku se přidá nový řádek kde sloupec ¨meta_id¨ je primární klíč, ¨post_id¨ je cizí klíc z tabulky ¨wp_post¨, sloupec ¨meta_key¨  má hodnotu ¨_wp_attachment_image_alt¨  a ve sloupci ¨meta_value¨ se uloží hodnota zadaná uživatelem. 

V případě že uživatel alternativní popisek nezadá, řádek se vůbec nevyplní. Výše uvedené informace je vše potřebné pro vytvoření skriptu, který získá informace z tabulky ¨wp_post¨. V případě že pro daný obrázek neexistuje záznam v tabulce ¨wp_postmeta¨ kde ¨post_id¨ odpovídá ¨ID¨  z tabulky ¨wp_post¨ a ¨meta_key¨  má hodnotu ¨_wp_attachment_image_alt¨ skript takový záznam vytvoří.
<h3>2.2 Popis skriptu</h3>
	Skript probíhá ve třech iteracích, kdy se nejdříve snaží najít popis obrázku, následně název zadaný uživatelem a v poslední iteraci bere název souboru, pod jakým byl obrázek nahrán. Skript postupuje od nejpřesnějšího popisu až k obecnému názvu obrázku pod jakým ho má uživatel uložen.
	
	

<h3>2.3 Ukázka skriptu s komentářem</h3>
	Konkrétně tato ukázka skriptu je první iterací celého skriptu. Tato iterace se pokouší nalézt popis obrázku a tuto hodnotu použít jako alternativní popisek obrázku.

`````SQL
INSERT INTO wp_postmeta -- vlož řádek do tabulky wp_postmeta 
   (post_id,meta_key,meta_value) -- výčet do kterých sloupců se bude vkládat  			
    SELECT -- vnořený select z další tabulky, 
   		ID, -- hodnota ID se vloží do post_id
	   '_wp_attachment_image_alt', -- vloží se do sloupce meta_key 
           post_content -- vloží se do sloupce meta_value popis pokud existuje
		FROM wp_posts -- z které tabulky vládám
			WHERE post_mime_type LIKE 'image/%' -- pouze obrázky
				AND
                   		 post_content != "   " -- post_content není prázdny řetězec
                    				AND
				ID NOT IN (SELECT post_id
					FROM wp_postmeta
                                    		WHERE meta_key = '_wp_attachment_image_alt') 
                                                     -- image ještě nemá popis            
                                                            ;-- ukončeni dotazu
`````
<h3>2.4 Zvolené technologie</h3>
Jelikož se jedná o databázový skript nad databází napsanou v jazyku MySQL samotný skript je napsaný v SQL.
