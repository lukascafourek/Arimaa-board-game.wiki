**Desková hra Arimaa**

Na této stránce se nachází návod k aplikaci krok po kroku. Všechna schémata jednotlivých obrazovek jsou na této Wiki umístěna. Ovládání hry (tlačítek, figurek) je pomocí myši, jména se zadávají klávesnicí.

**Spuštění programu:**

* Návod, jak program zkompilovat a spusttit v prostředí IntelliJ Idea se nachází v README.
* Po spuštění programu se objeví _Main Menu_ obrazovka.

**Main Menu:**

* Tlačítkem Start se přesuneme na obrazovku _Start_ pro výběr hry.
* Tlačítkem Load se přesuneme na obrazovku _Load_, kde se nachází seznam uložených her.
* Tlačítkem How To Play se přesuneme na obrazovku _HowToPlay_, kde se nachází tento manuál společně s odkazy na pravidla hry.
* Tlačítkem Exit ukončíme program.

**Start:**

* Na této obrazovce si vybereme, jestli chceme hrát lokální hru pro dva hráče, nebo hru proti počítači.
* _Player One_ je barvy _Gold_ a začíná hru jako první. Do pole _Name_ zvolíme jméno a tlačítkem _OK_ potvrdíme. Pokud jsme zadali neplatné jméno, jsme oznámeni. Také můžeme check boxem zvolit, jestli _Player One_ bude počítač.
* To stejné platí i pro hráče _Player Two_, který je vždy barvy _Silver_ a hraje jako druhý. Opět zvolíme jméno a jestli za něj bude hrát počítač.
* Tlačítko Game nás posune na obrazovku _Main Game_ samostatné hry mezi hráči.
* V případě, že zatrhneme oba dva check boxy pro počítač, tak nás tlačítko Game nepustí dál a jsme na to upozorněni zprávou.
* Tlačítkem Back se vrátíme na _Main Menu_ obrazovku. (POZOR - Pokud se vrátíme do menu, tak se nám vymaže naše konfigurace hry.)

**Load:**

* Zde se nachází seznam uložených pozic hraných her s jejich názvy.
* Kliknutím na danou uloženou pozici a poté na tlačítko Load se přesuneme na _Main Game_ obrazovku hry a můžeme pokračovat v rozehrané hře.
* Po kliknutí na nějakou uloženou pozici a poté na tlačítko Delete se zobrazí upozornění, jestli chceme tuto pozici nenávratně odstranit, potvrzením uloženou hru vymažeme.
* Tlačítkem Back se vrátíme na obrazovku _Main Menu_.

**How To Play:**

* Na této obrazovce se nachází tento manuál společně s odkazy na pravidla hry Arimaa a relevantní stránky.
* Tlačítkem Back zavřeme toto okno a vrátíme se na _Main Menu_ obrazovku, nebo na _Main Game_ obrazovku podle toho, z jaké obrazovky jsme se na _HowToPlay_ dostali.

**Main Game:**

* Důležitá obrazovka samostatné hry mezi dvěma hráči.
* V levé horní časti je tlačítko Ready, kterým dáme najevo, že jsme spokojeni s rozmístěním figurek. Hra začíná, jakmile oba hráči kliknou na toto tlačítko.
* Tlačítkem How To Play se nám otevře nové okno s tímto manuálem a odkazy na pravidla hry.
* Tlačítkem Takeback vrátíme poslední náš provedený tah, můžeme vrátit jen tahy provedené během jednoho našeho kola.
* Tlačítkem End Turn ukončíme naše kolo a to i v případě, kdy nechceme využít všechny 4 tahy, musíme ale aspoň jeden tah využít.
* Uprostřed je hrací plocha, na které se nachází zlaté i stříbrné figurky. Kliknutím na figurku s ní můžeme táhnout podle pravidel. Po kliknutí na figurku se políčka, na které můžeme vstoupit, zbarví světle zelenou barvou.
* Na desce jsou 4 políčka zbarvená světle červenou barvou, která značí pasti, jak je uvedeno v pravidlech hry.
* Klikat můžeme nejen na své figurky. Protivníkovy figurky se dají využít v PUSH nebo PULL tazích uvedených v pravidlech hry.
* Předtím, než klikneme na tlačítko Ready, si můžeme prohodit pozice našich figurek tím, že vždy klikneme na jednu figurku a poté na figurku, se kterou ji chceme prohodit, přičemž je povolena jakákoliv konfigurace.
* Nad hrací deskou se nachází jméno hráče s Gold figurkami a počítadlo jeho tahů a kola společně s využitým časem přemýšlení viditelných jen během jeho kola. To stejné je pod hrací deskou pro hráče se Silver figurkami.
* Vpravo nahoře tlačítko Main Menu nás vrátí na _Main Menu_ obrazovku, objeví se ještě upozornění, jestli jsme si jisti, že chceme ukončit hru. Při potvrzení jsme vráceni na _Main Menu_ obrazovku. (POZOR - Ztrácí se tak celá rozehraná hra, pokud jsme si ji neuložili.)
* Pod tlačítkem Main Menu je pole pro zvolení jména pro uložení hry a napravo od tohoto pole je tlačítko Save, kterým naši rozehranou hru uložíme. Opět pokud je jméno pro uložení hry neplatné nebo už je zabrané, hra nám oznámí zprávou, že musíme jméno změnit. S uložením hry hra nekončí, můžeme pokračovat ve hře.
* Vpravo uprostřed se nachází pole, ve kterém je notace hry s odehranými koly a jednotlivými provedenými tahy v každém kole.
* Pod polem s notací jsou tlačítka --\>, \<-- a ALL. Prvními dvěma tlačítky se posouváme vpřed nebo vzad v poli s notací pro zobrazení odehraných jednotlivých kol. Při tomto se hrací deska a notace mění podle toho, v jakém kole se pomocí šipek nacházíme. Nemůžeme se pohybovat šipkami o více, než je dovoleno z hlediska odehraných kol. Tlačítkem ALL se nám otevře nové okno _Notation_ s celou notací.
* Pokud se notace i hrací deska nachází kvůli klikání na šipky \<-- a --\> v jiném než aktuálním stavu, tak po kliknutí na jakékoli tlačítko mimo tyto šipky nebo na hrací desku se místo jejich klasické funkce nejdříve vrátíme deskou i notací do aktuálního stavu a pak můžeme pokračovat v klasickém ovládání všech prvků hry.
* Během dělání jakékoliv akce, ať už prohlížení notace nebo pravidel a uživatelského manuálu, herní čas našeho kola se nezastaví. To platí i v případě, kdy si prohlížíme už provedené tahy pomocí šipek. Hráč má 3 minuty na provedení svých tahů a ukončení kola. V případě, že tak neučiní, prohrává.
* Po výhře některého z hráčů se v dolní části obrazovky objeví, kdo a jakým způsobem vyhrál. Pod tím se zobrazí tlačítko End Game, kterým se vrátíme zpět na obrazovku _Main Menu_. (Pokud po 50 odehraných kolech každého hráče není výherce, hra končí a výherce se určí podle pravidel.)

**Notation:**

* Na této obrazovce se nachází pole s celou notací hrané hry s jednotlivými koly a tahy za každé kolo.
* Tlačítkem Back se nám okno zavře a vrátíme se zpět do rozehrané hry v okně _Main Game_.

**Pravidla hry Arimaa**

* [Pravidla a informace o hře Arimaa - Wikipedie](https://en.wikipedia.org/wiki/Arimaa)
* [Arimaa na Wikibooks - opět informace a pravidla](https://en.wikibooks.org/wiki/Arimaa)
* [Oficiální stránka hry Arimaa ](http://arimaa.com/arimaa/)- odkazy na Game rules, Match rules a Arimaa notaci