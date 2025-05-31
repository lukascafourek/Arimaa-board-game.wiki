Na této stránce se nachází popis programu, vše je rozděleno na použité soubory a balíčky.

Použité obrázky pro figurky jsou uložené v _src/main/resources_.

Uložené pozice her se nachází v _saved_games_ v kořenovém adresáři.

V adresáři _logs v kořenovém adresáři_ jsou dva konfigurační soubory pro loggery. Do této složky se také ukládají samotné log soubory.

V _src/main/java_ je také soubor _module-info.java_, který obsahuje požadavky na externí knihovny pro hru.

V testovacím modulu v balíčku cz.cvut.fel.pjv.logic se nachází Unit testy pro třídy Board, Figure, WinRules, MoveRules, Notation a SaveAndLoad.

**Hierarchie balíčků v src/main/java:**

* cz.cvut.fel.pjv
  * logic
    * AiPlayer.java
    * Board.java
    * Figure.java
    * HumanPlayer.java
    * MoveRules.java
    * Notation.java
    * Player.java
    * SaveAndLoad.java
    * Time.java
    * WinRules.java
  * gui
    * HowToPlay.java
    * Load.java
    * MainGame.java
    * MainMenu.java
    * NotationScreen.java
    * Start.java
  * Controller.java
  * GameData.java
  * Launcher.java

Balíček _logic_ obsahuje logické třídy hry, balíček _gui_ obsahuje grafické rozhraní hry s použitím Java Swing. Soubor Launcher.java je Main třídou, ve které běží spuštěný program.

**Logic balíček:**

* **AiPlayer** - potomek třídy HumanPlayer pro AI hráče. Importuje _java.util.Random_, protože se tento AI hráč rozhoduje náhodně. V konstruktoru vytváří nový _Random_ a také přidává metody, které jsou pro AI hráče důležité. Používá gettery/settery z Player třídy a checkMove metodu z HumanPlayer třídy. Importuje _java.util.ArrayList_.
* **Board** - třída, která v sobě uchovává všechny metody a atributy ohledně hrací desky. Má HAS-A vztah na třídu Notation a Rules. Uložené pozice hracích desek každého tahu se uchovávají v poli matic. V metodě _chooseWinner_ využívá třídu Rules. Importuje _java.util.Arrays_ kvůli ukládání desky do pole hracích desek.
* **Figure** - statická Util třída, která je importována do třídy MoveRules a volá se její jediná metoda pro stanovení síly figurky.
* **HumanPlayer** - potomek třídy Player, který implementuje metodu checkMove potřebnou pro zjištění provedení tahu lidským hráčem. Používá gettery/settery z Player třídy. Importuje _java.util.ArrayList_.
* **MoveRules** - v této třídě se nachází metody, které rozhodují, jestli se může s danou figurkou pohnout, nebo ne. Využívá se v třídách Controller, Board, Player, popřípadě AiPlayer. Má HAS-A vztah k třídě Board. Třída se vytvoří v Controller třídě. Importuje _java.util.ArrayList_ kvůli vkládání validních tahů do pole těchto tahů.
* **Notation** - třída, která ukládá provedené tahy v jednotlivých tazích. Každé kolo má své pole Stringů a následně jsou všechna tato pole uložena do pole polí. Importuje _java.util.ArrayList_ pro použití pole notací.
* **Player** - abstraktní třída, která metody (gettery/settery) na zjištění údajů hráče. Tato třída má HAS-A vztah na třídy Notation, Board a MoveRules. Je předkem tříd HumanPlayer a AiPlayer.
* **SaveAndLoad** - tato statická Util třída slouží pro uložení/nahrání/odstranění všech nutných tříd do a z jediného souboru typu JSON. Importuje _java.io.\*_ pro využití výjimek a nacházení errorů při ukládání/načítání souboru. Také kontroluje platnost zadaného jména souboru. Je importována do tříd Controller a Load.
* **Time** - třída pro zprostředkování herního času pro přemýšlení hráčů v každém kole. Využívá separátního vlákna. Třída je propojena přímo s gui MainGame pro nižší režii vlákna.
* **WinRules** - tato třída obsahuje metody pro rozhodnutí o výhře některého z hráčů. Vytváří se a využívá v třídě Board a má HAS-A vztah k třídě Board. Importuje _java.util.ArrayList_ kvůli vkládání validních tahů do pole těchto tahů v metodách.

**Gui balíček:**

* **HowToPlay** - obrazovka, na které se nachází uživatelský manuál hry a odkazy s pravidly.
* **Load** - obrazovka, na které se nachází seznam uložených her.
* **MainGame** - hlavní obrazovka, na které probíhá samotná hra Arimaa mezi dvěma hráči.
* **MainMenu** - hlavní menu, které se objeví po spuštění hry.
* **NotationScreen** - obrazovka, která obsahuje celý seznam s notací hrané hry.
* **Start** - obrazovka konfigurace hráčů, jejich pojmenování a výběr, jestli hraje člověk nebo počítač.

**Controller:** soubor, který kombinuje gui MainGame obrazovky s logikou hry. Je vytvořen ve Start nebo Load třídě podle toho, jestli jde o novou nebo rozehranou hru. Importuje _java.util.ArrayList_ a _javax.swing.\*_ pro propojení gui s logikou. Vytváří logické třídy a GameData ukládací třidu.

**GameData:** soubor, který obsahuje všechny atributy hry k uložení/načtení do/z JSON souboru v adresáři _saved_games_ uvedeném výše. Importuje _java.util.ArrayList_ kvůli atributům, které si to vyžadují.

**Launcher:** soubor Main, ve kterém běží spuštěný program. Importuje gui balíček se soubory, _javax.swing.\*_ a knihovny pro manipulaci programu při jeho ukončení. Vytváří gui třídy.

Třídy Launcher, Time, SaveAndLoad, MainMenu, Start, Load, HowToPlay a MainGame importují _java.util.logging.Logger_ pro použití loggovacích zpráv.