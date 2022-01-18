Welcome to the TeTRiS wiki!
Tetris
Feladat megfogalmazás:
A Tetris játék felépítése Androidra. A játékban 4 kockából felépülő alakzatok jönnek lenne a játéktér tétjéről és zuhannak az aljára. A játék véget ér, ha elérik a játéktér plafonját. Ha vízszintesen sort alkotnak a kockák akkor az a sor törlődik, minden kocka fölötte lejjebb esik és a pontszámláló értéke megnő. A játékos tudja forgatni az alakzatokat, jobbra és balra mozgatni és gyorsabban lehúzni a játéktér aljára.
 
 
 
 
Jegyzőkönyv


Győrben összeült a csapatunk, hogy felvegyük az ügyféllel a kapcsolatot, az ügyfél egy androidos tetris játékot szeretne mely egy hagyományos kinézetű legyen.
Megrendelői igények:
A megrendelőkért bejelentkező felületet is.

Kinézeti igények:

•	színes
•	alakzatokbók áll
•	egyszerű dizájn

játék menete:

•	sor alkotás
•	sor törlés
•	nő a pontszám

Játék működése:

•	végtelen
•	sor törlés/alakzatok elhelyezése = pozitív
•	ismétlődő pozitív =függőség

szoftver igény:

•	Az Android alapon java környezet - csapatunk közös megegyezés alapján az Android studio alkalmazását fogja csapatunk használni a fejlesztés során, melybe a megrendelő is beleegyezett. 
•	A játék alacsony erőforrású legyen.
•	Szoftverek beszerzésében „bérlésébe” az ELTE segédkezet.

pénz ügyi források és határidők:

•	A játék elkészítésénél felmerült erőforrásokat és költségeket a megrendelő álltja.
•	A játék elkészítéséhez négy hónap állrendelkezésre, a megrendelővel folyamatosan értekezünk a projekt által felmerült problémákat és igények.


Megoldás terve

A program lokális regisztrációra és bejelentkezésre biztosít lehetőséget. Az ehhez szükséges adatokat egy fájlban tároljuk, amihez nem szükséges engedélyt kérni, mert a programhoz tartozó fájlba írjuk bele, nem pedig egy tetszőleges könyvtárban létrehozott hagyományos szövegfájlban. A bejelentkezés során kiválaszthatjuk, hogy a programból való kilépés után is bejelentkezve szeretnénk-e maradni. Ez egy egyetlen számból álló adat, ami megadja, hogy a játékosok listájában hányadik játékost kell automatikusan bejelentkeztetni. A bejelentkezési adatokkal ellentétben ez egy nagyon egyszerűen tárolható és feldolgozható adat, ezért nincs szükség arra, hogy fájlban tároljuk. Ehelyett a SharedPreferences-ben kerül tárolásra, ami tökéletes erre a célra. A program ellenőrzi az itt eltárolt számot, ami alapból -1. Amennyiben valóban -1 az értéke, nem történik automatikus bejelentkezés, és a bejelentkező képernyő jelenik meg. Ezzel szemben, ha ettől eltérő értéket olvas be (ebben az esetben 0 vagy annál nagyobb pozitív szám lehetséges), a bejelentkező képernyő megjelenítése nélkül a főmenübe navigál minket, az bejelentkezett felhasználó pedig a SharedPreferences-ből kiolvasott érték alapján kerül meghatározásra. A főmenüben lehetőségünk van kijelentkezni, új játékot kezdni és megtekinteni a ranglistát. A kijelentkezés gomb null-ra állítja a bejelentkezett játékost, -1-re a SharedPreferences-ben tárol értéket és visszavisz a bejelentkezőképernyőre. A ranglista gomb egy görgethető listában megmutatja a játékosokat a helyezésükkel és pontszámukkal együtt, természetesen megfelelő sorrendbe rendezve. A játék kivitelezéséhez kis LinearLayout-okat használunk, amik úgy vannak pozícionálva, hogy a tetris darabkáit alkossák együttesen. Először logikusabbnak tűnne ImageView-okat használni, aminek a háttérszínét valamilyen színre álítjuk, vagy akár egy képet teszünk bele, viszont a továbbfejleszthetőség szempontjából a LinearLayout jobb választás. A LinearLayout háttérszínét is, sőt, a háttérképét is úgya úgy változtathatjuk, mint az ImageView-ét, viszont az ImageView-val ellentétben a LinearLayout-ba akármilyen elemet elhelyezhetünk, ezért ha valamilyen okból szüveget szeretnénk írni a darabkára, vagy bármilyen hasonló módosítást szeretnénk eszközölni, a LinearLayout nagyon könnyen lehetővé teszi mindezt.

Osztályok leírása

A játékosoknak létrehoztunk egy osztályt (Player), valamint egy statikus osztály is bekerült a programba (GlobalClass), aminek az célja az, hogy az abban található metódusokat minden activityről el tudjuk érni, hiszen vannak olyan dolgok, amit több activity is meg szeretne tenni. Ennek az osztálynak köszönhetően nincs szükség ugyan azt a metódust több osztályba is bemásolni. Ezzel sok kóddupliációt előztünk meg és hatékonyabbá tettük a kódot. 
A Player osztálynak egyetlen konstruktora van, ami bekéri a felhasználó nevét, jelszavát titkosítottan, valamint a rekordját. Ezen kívül getterek és setterek vannak bene. A felhasználónévnek és a jelszó hashének csak getterje van, ugyanis nincs lehetőség a későbbi megváltoztatásra. A GlobalClass-ból megkaphatjuk a játékosok listáját, a ranglistát, és hogy ki van bejelentkezve. Hozzá is adhatunk a listához új játékost (ez a regisztrációnál történik meg), valamint beállíthatjuk, hogy ki van bejelentkezve. A jelszó titkosítását elvégző metódus, valamint a bejelentkezési adatokat beolvasó/elmentő metódusok is itt vannak implementálva, mivel ezeket sok helyen használjuk.
 
 

Tesztelési terv

A Player ostályhoz számos tesztet írtunk, hogy megbizonyosodjunk róla, hogy megfelelően működik. Leellenőriztük a felhasználónév getterét a konstruktor helyes működésével együtt. ezt úgy értük el, hogy a konstruktor segítségével létrehoztunk egy játékost "valaki" néven, majd ellenőriztük, hogy ugyan ezt a stringet kapjuk-e vissza, ha lekérjük a játékos felhasználónevét a getter használatával. Hasonlóképpen ártunk el a jelszóval és a getHihscore/setHighscore metódusokkal. A GlobalClass osztályban is ellenőrzésre kerültek a metódusok. Egy hash generáló segítségével ellenőriztük, hogy a titkosító metódus helyesen működik-e. A játékos hozzáadását és a játékosok lekérését, adat mentését/beolvasását és a ranglista előállítását is értelemszerűen teszteltük.

Javadoc

/**
 * class for players
 * <p>
 *     This class lets you store players as an object
 * </p>
 */

/**
 * Constructor
 * @param username the name chosen by the player when registering
 * @param passwordHash the payer's password encoded in MD5
 * @param highscore the player's highscore, which is 0 by default
 */

/**
 *returns the player's username
 * @return the player's username
 */

/**
 *returns the player's password hash
 * @return the player's password encoded in MD5
 */

/**
 *returns the player's highscore
 * @return the player's highscore
 */

/**
 *sets the player's highscore
 * @param score the player's highscore
 */

/**
 * Class for operations used by multiple activities
 */

/**
 * ArrayList of all players
 */

/**
 * The player who's currently logged in
 */

/**
 * returns the ArrayList of all players
 * @return the ArrayList of all players
 */

/**
 * adds a player to the list
 * @param player the player we want to add
 */

/**
 * returns the player currently logged in
 * @return the player currently logged in
 */

/**
 * sets the player currently logged in
 * @param player the player currently logged in
 */

/**
 * encodes the password in MD5
 * @param s the password
 * @return the encoded password
 */

/**
 * returns the list of players sorted by their highscores
 * @return the leaderboard
 */

/**
 * saves every player with their data
 * @param c context
 * @param s the data we want to save
 */

/**
 * reads the saved data
 * @param c context
 * @return the saved data
 */

/**
 * this is where the game takes place
 */

/**
 * the representation of the board
 */

/**
 * the type of the current piece
 */

/**
 * the position of the current piece's first tile and its rotation
 */

/**
 * places a new piece on the board
 */

/**
 * starts the timer that moves down the current piece every second
 */

/**
 * returns whether the current piece can descend or not
 * @return whether the current piece can descend or not
 */

/**
 * descends the current piece
 */

/**
 * retrurns whether or not the current piece can be moved right
 * @return whether or not the current piece can be moved right
 */

/**
 * moves the current piece right
 */

/**
 * returns whether or not the current piece can be moved left
 * @return whether or not the current piece can be moved left
 */

/**
 * moves the current piece left
 */

/**
 * disables the pieces that have already reached the bottom
 */

/**
 * removes completed lines
 */

/**
 * saves current highscore
 */

/**
 * requests a new game after losing
 */

/**
 * returns whether or not the current piece can be rotated
 * @return whether or not the current piece can be rotated
 */

/**
 * rotates the current piece
 */

/**
 * this is the leaderboard activity
 */

/**
 * sets the enabled attribute of the login button
 */

/**
 * this is the main menu activity
 */

/**
 * sets the enabled attribute of the register button
 */



