# 26. 9. 2022
Prítomní: Všetci prítomní

**Plán stretnutia:**

* Rozdelenie rolí
* Vyriešiť prvé cvičenie
* dohodnúť sa na čase stretnutí
* Prvé cvičenie vyriešené. Poznámka k riešeniu: “Ostal Vam tam visiet ten nemergnuty branch issue2 a celkovo je dobre vsetky branche potom, ako su mergnenute zmazat. Ale inak fajn.”

**Rozdelenie rolí:**

* dokumentácia - Lenka Čakurdová
* implementácia - Pavol Repiský
* manažment práce - Filip Piták
* manažment komunikácie - Timotea Chalupová

Dohodnutý čas stretnutí: Pondelok 13:30 Unispace


***

# 3. 10. 2022
Prítomní: Všetci prítomní

**Plán stretnutia:**


**Riešené body:**
* Napísať zadávatelovi (pomôcť s rozbehaním)
* Dohodnúť sa na novom čase meetingov
* Dohodnuť sa na postupe pri vytváraní katalógu požiadaviek

![image](https://user-images.githubusercontent.com/99983872/193575531-b827b3a9-628c-46e9-9d3b-273010702a1c.png)

Rozdelili sme si prvých 12 bodov (katalóg požiadaviek).

Lenka Č. (Introduction)
* 1.1 Purpose of requirements document
* 1.2 Scope of the product

Pavol R.
* 1.3 Definitions, acronyms and abbreviations
* 1.4 References
* 1.5 Overview of the remainder of the document

Filip P. (General description)
* 2.1 Product perspective
* 2.2 Product functions\n

Timotea Ch.
* 2.3 User characteristics
* 2.4 General constraints
* 2.5 Assumptions and dependencies

Dohodnutý plán na nasledujúce týždne: Cca od 10.10. - 14.10. rozbehanie listu lokálne, Cca od 10.10. - 14.10. katalóg požiadaviek, Cca od 17.10. research list-u, zistit ako co funguje


***


# 10. 10. 2022
Prítomní: Timotea, Pavol, Filip

**Plán stretnutia:**
* Katalog
  * status
  * Rozplánovať a rozdeliť prácu na nasl. tyzden
* Plan na dalsi tyzden

**Riešené body:**

Katalog
* Aký obsah má byť v časti 2.4 a 2.5 (obmedzenia, predpoklady a zavislosti)
  * Obmedzenie na jazyk
  * spôsob ukladania a vyhodnocovania vzorca
  * generovanie PDF na pozadí
* Rozdelenie poslednej časti katalógu

![image](https://user-images.githubusercontent.com/114353360/194859385-f3190785-9f40-469a-b7fc-c33572582553.png)

**Plán na nasl. týždeň**

![image](https://user-images.githubusercontent.com/114353360/194859624-9ec8c4d3-6f47-40e8-bb5a-2593c332f2cd.png)

**Iné:**
* Git branches
  * Vytvorili sa master a develop branches pre nás. Dohodli sme sa, že do nášho master sa budú dávať iba dokumentačné materiály a implementácia bude prebiehať v develop branch. Ak bude zvyšný čas na bonusovú funkcionalitu tak sa urobi ososbitná branch pre tuto feature.
* Zápisnica zo stretnutí
  * Dohodli sme sa, že by sme sa mohli kruhovo striedať v písani zápisnice aby to nemal stále iba jeden na starosti.


***

# 17.10.2022
Prítomní: Všetci prítomni

**Plán stretnutia**
* Katalog
* Navrh na vzorec
* Plan na nasl. tyzdne

**Riesene body:**
* prejst si s P.P. katalog
* opytat sa ohladom navrhu riesenia pre vzorec
  (vyklikavacie menu aby bolo debilo-vzdorne alebo skor string [problem s validaciou pri chybe])
* katalog by mal byt ukonceny, staci odsuhlasit P.P. a posleme Andrejovi
* otazky na P.P. 

**Plán na nasl. týždeň**

![image](https://user-images.githubusercontent.com/114353360/196174988-56a2381d-9186-4e56-9a65-1eb63e19a393.png)

***


# 24.10.2022
Prítomní: všetci prítmoní

**Plán Stretnutia:**
* plán na ďalší týždeň (rozdelenie úloh)

**Riešené body:**
* prejdený návrh databázy z roku 2013

**Plán na nasl. týždeň**
* dať na kontrolu katalóg Andrejovi
* spoločný braintstorming
* spoznať frameworky
* prelinkovať local LIST na kempelen DB

***


# 1.11.2022
Prítomní: všetci

**Plán Stretnutia:**
* Update aktuálnych 'in progress tasks'
* Plánovanie návrhu

**Riešené body:**
* Rozrobené tasks
  * Zapojenie Kempelen DB do local LIST
    * Aktuálne sa správne pripajáme z lokalneho LISTu na Kempelen DB. Pri vyrobení dát v LIST sme narazili na chybu (pri otvorení Obsah>Zostavy úloh) sa zobrazi datamapper error. Po debug a research sa zistilo, že vramci MySQL sú vyhradené keywords/frázy medzi ktorými je aj 'Groups'. Pri vyrobení Kempelen DB je možné, že sa nesprávne vytvorila tabulka 'Groups' kde vznikol konflikt s vyhradeným keyword.

![image](https://user-images.githubusercontent.com/114353360/199285389-9c824a3b-d07a-462f-ba0e-87bb9fdf1c4c.png)

https://www.inmotionhosting.com/support/server/databases/error-1064/
  * Naplnenie Kempelen DB
    *  Máme dummy dáta: študentov, učiteľov, úlohy, typy zostáv, miestnosť, kurz a skupinu. Už len chýbajú zostavy úloh a ohodnotenie aby sme mali pripravené dáta pre implementáciu.
* Plánovanie návrhu
  *  Rozpísali sme si general outline a čo všetko potrebujeme čo najskôr urobiť:

![image](https://user-images.githubusercontent.com/114353360/199288760-79c00b70-e1b3-4d00-be05-5f0f5b97becc.png)
  *  Urobili sme analýzu návrhu, urobili si plán na prvú iteráciu návrhu a rozdelili úlohy:

![image](https://user-images.githubusercontent.com/114353360/199289020-92573e93-67e4-4612-8a8e-eaf990b18008.png)
  *  Rozbor riešenia pre vyrobenie formuly. Doplnenie návrhu z min. týždňa kde úživateľ bude mať tlačidlá ako na https://wolframalpha.com/ pri výbere operátorov/premenných/... cez tlačidlá. Môžeme predpokladať, že učiteľ bude mať jasno čo robí a nebude skúšať limity tejto funkcionality, preto by tlačidla mohli vedieť na mieste kurzoru doplniť text so správnym uzatvorkovaním (napr. pri stlačení tlačidla "<=" sa dosadí na mieste kurzora text "( __ <= ___ )" ). Validácia by sa uskutočnila na záver pri uloženi formuly. 

    * Dohodli sme sa, aby s nápadom na design/implementaciu/logiku neprišiel iba jeden, pri tejto požiadavke (UI pre vyrobenie formuly) si všetci urobíme research a vyrobenie UI + implementačný návrh ("takto a takto by zadával učiteľ veci, toto a toto by sa udialo na pozadí vtedy a vtedy, našiel som takuto a takuto funkciu v codeigniter čo nam vyrobi modalne okno/menu/validaciu/...")

![image](https://user-images.githubusercontent.com/114353360/199289860-52b6cbca-e968-4cec-895c-ef68ac430805.png)

**Plán na nasl. týždeň**
  * Do konca víkendu spracovať prvú iteráciu návrhu, príprava základ. diagramov a štruktúry dokumentu
  * Vyriešiť chybnú inicializáciu Kempelen DB (opýtať sa na stretnutí s P.P. v stredu 9PM) + pripraviť dáta do DB
  *  Na next team meeting vytlačiť ERD DB + požiadavky. Do ERD sa spíšu potrebne additions a nové tabuľky, z požiadaviek si vytvoríme plán pri implementácii (postupnosť, zistiť aký task blokuje iné tasks, 'naceniť' man-days a koľko ľudí do task priradiť, rozbitie tasks na menšie subtasks)
***


# 07.11.2022
Prítomní: všetci

**Plán Stretnutia:**
* Prebehnúť pokroky v rozdelených taskoch návrhu
* Prejsť požiadavky a urobiť návrh zmien v DB ERD
* Prejsť zadefinovanú štruktúru dokumentu návrhu a rozdeliť prácu

**Riešené body:**
* Pokroky v návrhu
  * Prešli sme si spracovaný ER diagram súčasného LISTu, pozreli sme či naozaj všetky časti sú potrebné pre nás a či niečo nechýba. Zistili sme, že 3-5 tabuľky niesu dôležité pre náš projekt a môžeme ich vyňať, taktiež niektoré tabuľky majú 20+ premenných medzi ktorými sú aj nadbytočné premenne mimo rozsahu nášho projektu. Tu sme zvážili, že opýtame sa P.P. či môžeme naozaj použiť iba tabuľky a premenne iba vrámci scope projektu.
  * Prešli sme si prvú iteráciu UI Mockups od Timotei. Vrámci prvej iterácie Timotea urobila viac variant riešení, nechala niektoré veci 'otvorené' aby sme prediskutovali čo by bolo ideálne riešenie. Návrhy sme prediskutovali a skončili sme s otázkami na P.P. a Andreja (ešte si dohodneme stretnutie, kde odprezentujeme všetky návrhy)
  * Prešli sme si štruktúru dokumentácie, aktuálna štruktúra obsahuje všetko čo treba, jediné sme pridali sekciu na zadefinovanie technológii a vnútorných interfaces
* Požiadavky a ich zapracovanie do ERD
  * Prešli sme si jednotlivé požiadavky z katalógu požiadaviek a postupne sme prediskutovali aké zmeny by sme zapracovali do ERD (rôzné alternatívy a nasl. výber najlepšieho). Evidovali sme nedostatok, kde musíme vymyslieť spôsob zapracovania formuly do DB aby sme jednoznačne určili typ premennej pre premennu (bude custom alebo validovany string neskor pouzity priamo v SQL command). Zapracované zmeny sa vložia do grafickej podoby ERD a zvýraznia sa naše zmeny.
![image](https://user-images.githubusercontent.com/114353360/200334524-1f540002-b517-4402-a639-f4fc04e7b1a8.png)

* Prešli sme si štruktúru dokumentu a uvažovali sme na obtiažnosti jednotl. sekcii a vytvorili akýsi plán práce. Sekcia "Datovy model" a "User Interface" zostáva na Pala a Timoteu, sekcia so zadefinovaním technológii a interfaces na Lenku (+ Filip pri vytvorení semantiky štruktúry exportu a výpomoc). Posledná sekcia s UML diag. sme dohodli, že bude potrebne spoločne urobiť stretnutie s brainstorming **(stretko urobíme ešte do nasl. team meeting next pondelok)**, preto aby bola práca efektívna na next meeting, Filip spracuje analýzu systému a zapracuje draft jednotlivých diagramov, ktoré sa na dohodnutom stretku dokončia a budú pripravené na prezentáciu a poradenie sa s P.P. / Andrejom.


**Plán na nasl. týždeň**
* Dohodnúť stretnutie na UML brainstorming
* Zapracovať zmeny do ERD, vyňať nepotrebné variables z tabuliek a urobiť stručné popisy tabuliek a ich variables (Pavol)
* Zapracovať pripomienky UI Mockups, highlight pridané elementy (tlačidlá,...), urobiť popisy týchto zmien a nových okien (Timotea)
* Pridať návrhnuté sekcie do dokumentu návrhu, vytvoriť popisy pre použité technológie a interfaces (Lenka)
* Vytvoriť analýzu potrebné pre UML (class, sequence diagrams) a draft UML diagramov, vytvoriť návrh semantiky štruktúry pre export, pozrieť možnosti pre vygenerovanie PDF. (Filip)

***


# 14.11.2022
Prítomní: všetci

**Plán Stretnutia:**
* Prejsť si a skontrolovať zmeny v návrhu
* Rozdeliť si zostávajúce úlohy návrhu

**Riešené body:**
* Dohodli sme sa na forme implementácie vzorca a spôsobu jeho ukladania
* Analyzovali a nakresli sme drafty niektorých UML diagramov
* Prešli sme si zmeny vo používateľskom rozhraní, databázovom ER diagrame a nových sekcií v návrhu.

**Plán na nasl. týždeň**
* Naplánovať stretnutie s Andrejom, na ktorom si prejdeme jednotlivé časti návrhu aby sme sa mohli posunúť ďalej
* Po stretnutí si rozdeliť a dokončiť zostávajúce úlohy v návrhu 
* Preštudovať si testovacie scenáre

***


# 23.11.2022
Prítomní: všetci

**Plán Stretnutia:**
* GUI - prebrať potrebné zmeny
* rozdelenie úloh

**Riešené body:**
* GUI
  * pridať textarea na zadavanie mimimálneho počtu bodov
  * opýtať sa P. Petroviča na export - štruktúra + upravovanie typu zostavy úloh

**Plán na nasl. týždeň**
* sekvenčný diagram - export (Filip)
* sekvenčný diagram - formula + vyhodnotenie (Filip)
* class diagram + component (Lenka)
* upraviť návrh GUI (Tima)
* research wkhtmltopdf (Tima) 
* dokončenie testovacích scenárov (Paľo)
* plán implementácie (spolu na stretnutí)
***


# 28.11.2022
Prítomní: všetci

**Plán Stretnutia:**
* vybrať tool na export pdf
* plán implementácie
* UML class diagram

**Riešené body:**
* tool na export
  * zo štyroch sme výber zúžili na dve možnosti (opýtať sa P. Petroviča)
* vznikla prvotná verzia plánu implementácie, ešte bude možno potrebovať úpravu:

![image](https://user-images.githubusercontent.com/99983872/204342057-18c82987-3056-4e01-879a-7fbf77765a28.png)


**Plán na nasl. týždeň**
* to čo sme nestihli, preriešime na stretnutí v stredu 20:00, na ktorom sa dohodneme aj na našich individuálnych úlohách


# 30.11.2022
Prítomní: všetci

**Plán Stretnutia:**
* to čo sme nestíhli naposledy
  * UML class diagram

**Riešené body:**
  * prešli sme si triedny diagram 

**Plán na nasl. týždeň**
  * kontrola testovacích scénarov + UI zobrazovanie zapocitavanie typu (Tima)
  * kontrola návrhu + pokec ku komponent diagram (Paľo)
  * uprava DB (Filip)
  * dokončit class diagram + operand class (Lenka)

# 05.12.2022
Prítomní: všetci

**Plán Stretnutia:**
* Dokončenie návrhu
  * Class Diagram
  * Plán implementácie
* Migrácia update
* Rozdelenie úloh

**Riešené body:**
  * Návrh
    * Prešli sme si návrh tried pre formulu, tu sme zistili že bude veľa duplicitného kódu a tiež sme potrebovali niekde zahrnúť zapojenie konštant a premenných do formúl. Vymyslel sa nový návrh, ktorý neskôr chceme odkonzultovať s P.P. a požiadať o jeho input na problematiku s návrhom

![image](https://user-images.githubusercontent.com/114353360/205637192-90b8b041-0180-4c03-9e2f-ef3cbf233d74.png)


    * Plán implementácie sme dotiahli do finálnej podoby
    * Dokument návrhu je pripravený na odoslanie klientovi hneď po dohodnutí štruktúre tried a po pridaní Class Diagram
  * Migrácia
    * File na zbehnutie migrácie je pripravený, je potrebné od P.P. sa dozvedieť jednak ako prebieha migrácia (je nieco potrebne okrem vykonanie prikazu update_database?), taktiež je potrebné sa opýtať ako sa dá overiť či migrácia zbehla úspešne

**Plán na nasl. týždeň**
* Filip
  * Vykonanie a kontrola migrácie
  * Implementácia a konfigurácia TinyMCE editor pre formula
* Lenka
  * Class Diagram + class files definition
  * Úprava zobrazenia súčtov bodov (zobraziť iba tie, ktoré sa započítavajú do final. súčtu)
  * Úprava dropdown v okne create/edit zostava (ponúka má obsahovať iba reálne typy)
* Timotea
  * Úprava študentského a učiteľského rozhrania
    * Zobrazovanie minimum pre typ (student iba info, ucitel zafarbenie policka v tabulke na zeleno ak dosiahol minimum)
    * Zobrazenie info pre student ci sa typ zostavy zapocitava do final. súčtu
* Pavol
  * Edit formulára na create typu zostavy úloh a pridanie button na edit
  * Vytvorenie view (nové modálne okno) pre edit typu zostavy

