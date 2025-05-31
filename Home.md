# Hra Arimaa

Jako téma své semestrální práce jsem si vybral hru Arimaa, která je inovací známé hry šachy. Na semestrální práci pracuji sám. Pravidla hry jsou dostupná na těchto odkazech:

* [Arimaa homepage](http://arimaa.com/arimaa/)
* [Arimaa na Wikibooks](https://en.wikibooks.org/wiki/Arimaa)
* [Základní pravidla Arimaa v češtině](https://cs.wikipedia.org/wiki/Arimaa)

## Obsah Wiki

* Schéma obrazovek hry
* Objektový návrh hry
* Popis programu
* Uživatelský manuál

## Vize projektu

Podstatou hry Arimaa je hra dvou soupeřů, ve které se střídají po jednotlivých kolech. Hráč má možnost také hrát proti AI hráči.

Implementace zahrnuje Main Menu obrazovku, která se zobrazí po spuštění hry. Zahrnuta je i obrazovka How To Play s uživatelským manuálem a odkazy na pravidla hry a dále okno se seznamem uložených her, kde si můžeme vybrat a pokračovat v uložené hře tlačítkem Load. Uložené pozice se dají také odstranit tlačítkem Delete, ovšem nenávratně.

Z okna How To Play se dostaneme tlačítkem Back buď do Main Menu, nebo okno zavřeme a můžeme pokračovat ve hře v Main Game okně podle toho, z jakého okna jsme se na How To Play dostali. Níže je popsáno, jak se na toto dostaneme z Main Game okna.

Před začátkem hry je možno si vybrat jména obou hráčů do příslušných políček a tlačítkem OK potvrdit a vybrat herní mód PvP či Human Player vs AI Player pomocí check boxů. Dva AI hráči hru hrát nemohou, takže při zaškrtnutí obou check boxů jsme upozorněni zprávou, že musíme konfiguraci změnit. Hráč jedna je zlatý, hráč dva je stříbrný.

Nejdůležitější je samotná obrazovka Main Game s deskovou hrou.

* Zde se kromě samotné hrací plochy s figurkami nachází hrací hodiny, které měří délku kola hráče na tahu.
* Hráč si může před startem přeskládat své figurky myší podle pravidel.
* Hra začne, až oba dva hráči kliknou na tlačítko Ready, kterým signalizují, že jsou spokojeni s rozestavěním svých figurek.
* V každém kole je zvýrazněno jméno a čas přemýšlení hráče, který je právě na tahu.
* Hráč v rámci jednoho kola může vracet své provedené tahy pomocí Takeback tlačítka.
* Konec kola také hráč provede příslušným tlačítkem End Turn. Zde se podle pravidel rozhodne, jestli adekvátně ukončil kolo.
* Průběh hry je zaznamenán Arimaa notací vpravo od hrací desky, kterou si můžeme také otevřít v novém plnohodnotném okně, které se tlačítkem Back zavře, a my můžeme pokačovat ve hře.
* Pomocí tlačítek se šipkami pod seznamem s notací se můžeme podívat na provedené tahy v minulých kolech. Hra nám nedovolí jít šipkou doleva či doprava o více, než je možné z hlediska počtu odehraných kol.
* Hra jde uložit pod nějakým jedinečným jménem tlačítkem Save. Pokud tak neučiníme, jsme upozorněni zprávou, že jméno je zabrané a musíme hru uložit pod jiným jménem. Tlačítkem Save hra nekončí.
* Po kliknutí na tlačítko Main Menu jsme upozorněni zprávou, jestli jsme si jisti, že chceme zpátky do Main Menu a že neuložený postup bude ztracen. Druhým kliknutím se přesuneme do Main Menu.
* Během hry můžeme kliknutím tlačítka How To Play otevřít příslušné okno s uživatelským manuálem a odkazy na pravidla hry.
* Na konci hry je oznámen vítěz ve spodu obrazovky a po konci hry se tlačítkem End Game vrátíme do Main Menu.

Vše je znázorněno na schématu obrazovek hry a jejich propojení. Ovládání hry (tlačítek, figurek) je myší a zadávání jmen je pomocí klávesnice. V uživatelském manuálu je vysvětleno ovládání hry a co jaké tlačítko dělá na každé obrazovce. V objektovém návrhu se nachází propojení tříd, jejich proměnné, metody a jejich hierarchie vyobrazené v UML diagramu. V popisu programu nalezneme využité soubory a jejich účel v projektu.