Welcome to the szamitogep_biztonsag-barmilehet wiki!


1. Bevezetés
2. Követelmények

* a. Funkcionális követelmények 
     * felhasználóknak kell tudni regisztrálni és belépni 
     * felhasználóknak kell tudni CAFF fájlt feltölteni, letölteni, keresni 
     *  felhasználóknak kell tudni CAFF fájlhoz megjegyzést hozzáfűzni 
     *  CAFF feldolgozási képesség 
     *  c/c++ nyelven implementálás 
     *  CAFF fájlból előnézet generálása megjelenítéshez 
     *  webes kliens megvalósítása 
* b. Biztonsági követelmények és célok 
     * Bizalmasság 
     * Integritás
     * Elérhetőség
     * Autentikáció
     * Autorizáció
     * Auditálás
* c. Threat assessment
     * Assetek megállapítása
          * Emberi
              * Felhasználó
              * Adminisztrátor
          * Fizikai
              * Webszerver (Webáruház)
              * Adatbázis (Webáruház és felhasználó adatok)
              * Hálózati eszközök (Kommunikáció a szerver, adatbázis és a kliensek közt)
              * Kliens (Számítógép, mobil…)
          * Logikai
              * Adatok
                   * Webáruházhoz kapcsolódó adatok
                        * CAFF file-ok
                        * Hozzászólások
                   * Felhasználók adatai
                        * Belépési
                        * Személyes
              * Autentikációs komponens
              * Felhasználói adatkezelő
              * Webáruház adatkezelő
              * Hozzáférés védelem
                   * Idő
     * Támadó modell kidolgozása
          * Megszemélyesítés
              * Felhasználó, adminisztrátort
                   * extra jogok
              * Felhasználó másik felhasználót 
                   * Információk róla
                   * Kommentek által a hírnév bemocskolása
                   * Vásárol a másik nevében
          * Hamisítás (tampering)
              * Rendelések meghamisítása
                   * Ingyen termékek vásárlása
              * Hozzászólások meghamisítása ezzel csökkentve vagy növelve a termék hírnevét
              * Sikertelen authentikációt sikeressé módosítani
          * Tevékenység letagadás
              * Vásárlás letagadása
              * Hozzászólás letagadása
          * Információ kiszivárogtatás
              * Felhasználók adatai
                   * Vásárlásaik
                   * Személyes információk
                   * Belépési adatok
          * Szolgáltatás-megtagadása (denial of service)
              * Webáruház
              * Adattárház
              * Authentikáció
          * Jogosultság szint emelése
              * Felhasználóról, adminisztrátorrá
* c. Szükséges biztonsági követelmények

3. Tesztelési tervek
* Natív komponens
* Funkcionális tesztek
* Penetration teszt
* Manuális kód felülvizsgálat
    * Kritikus komponensekre figyelve

4. Architectúrális tervek
* Usecase
* A rendszer struktúrája
* Adatfolyam diagram
* A rendszer viselkedése


# 2. Követelmények

**2.1. Funkcionális követelmények**

2.1.1 Felhasználói funkcionalitás

* A felhasználó képes magát regisztrálni a webshop felületén
* A felhasználó képes belépés után a webshopban képeket keresni.
* A regisztrált felhasználó képes belépni a webshopba
* A regisztrált felhasználó képes a webshopba képeket feltölteni
* A regisztrált felhasználó képes a webshopból képeket vásárolni
* A regisztrált felhasználó képes a feltöltött képeihez megjegyzéseket adni
* A regisztrált felhasználó képes módosítani a korábban feltöltött képeit
* A regisztrált felhasználó képes törölni a korábban feltöltött képeit
* A regisztrált felhasználó képes kijelentkezni a webshopból
* Az admin felhasználó képes mások által feltöltött képek módosításra
* Az admin felhasználó képes mások által feltöltött képek törlésére
* Vásárlás funkció nem kerül megvalósításra.

2.1.2 Szerver oldali funkcionalitás
* A szerver képes CAFF animált képek fogadására
* A szerver képes CAFF animált képek tárolására
* A szerver képes CAFF animált képek küldésére
* A szerver képes CAFF animált képekből előnézeti képet generálni
* A szerver képes a CAFF képek feldolgozására c / c++ parser segítségével.
2.1.3 Kliens oldali funkcionalitás

* A kliens képes a webshop UI-t megjeleníteni
* A kliens képes a webshoppal interakcióba lépni
* A kliens input validációt hajt végre

**2.2. Biztonsági követelmények és célok**

A webshop funkcionalitásából eredően az alkalmazás biztonsági követelményeit a következő hat nagy kategóriába soroljuk: 

2.2.1 Bizalmasság
* A regisztrált felhasználók személyes adatait csak ők maguk ismerhetik meg.

2.2.2. Integritás
* A regisztrált felhasználók csak a saját személyes adataikat módosíthatják.
* A regisztrált felhasználók által adott megjegyzéseket csak ők maguk módosíthatják és törölhetik, illetve az adminisztrátor, senki más.

2.2.3. Elérhetőség
* A regisztrált felhasználók a CAFF fájlokat mindig képesek letölteni.
* A regisztrált felhasználók mindig tudnak CAFF fájlokat feltölteni.
* A regisztrált felhasználók mindig képesek módosítani az általuk feltöltött CAFF fájlokat.
* A regisztrált felhasználók mindig tudnak CAFF fájlokat keresni.
* A regisztrált felhasználók mindig képesek a publikus CAFF fájlokhoz megjegyzéseket hozzáfűzni.
* A regisztrált felhasználók mindig képesek módosítani a saját megjegyzéseiket.
* Az adminisztrátorok mindig képesek törölni, vagy módosítani egy CAFF fájlhoz fűzött megjegyzést.

2.2.4. Autentikáció
* A webáruházat csak bejelentkezés után használhatját a regisztrált felhasználó.
* A korábban nem regisztrált felhasználók számára lehetőség van a regisztrációra.

2.2.5. Autorizáció
* A regisztrált felhasználó nem módosíthat egy másik regisztrált felhasználó által feltöltött képet.
* A regisztrált felhasználó nem törölheti egy másik regisztrált felhasználó kommentjeit, kivéve, ha a saját CAFF fájljához fűzött megjegyzésről van szó.

2.2.6 Auditálás
* A felhasználók tevékenységeit naplózni kell.

**2.3. Threat assessment**

* Threat assessment
    * Assetek megállapítása
        * Emberi
            * Felhasználó
            * Adminisztrátor
        * Fizikai
            * Webszerver (Webáruház)
            * Adatbázis (Webáruház és felhasználó adatok)
            * Hálózati eszközök (Kommunikáció a szerver, adatbázis és a kliensek közt)
            * Kliens (Számítógép, mobil…)
        * Logikai
            * Adatok
                * Webáruházhoz kapcsolódó adatok
                    * CAFF file-ok
                    * Hozzászólások
                * Felhasználók adatai
                    * Belépési
                    * Személyes
            * Autentikációs komponens
            * Felhasználói adatkezelő
            * Webáruház adatkezelő
            * Hozzáférés védelem
                * Idő
    * Támadó modell kidolgozása
        * Megszemélyesítés
            * Felhasználó, adminisztrátort
                * extra jogok
            * Felhasználó másik felhasználót 
                * Információk róla
                * Kommentek által a hírnév bemocskolása
                * Vásárol a másik nevében
        * Hamisítás (tampering)
            * Rendelések meghamisítása
                * Ingyen termékek vásárlása
            * Hozzászólások meghamisítása ezzel csökkentve vagy növelve a termék hírnevét
            * Sikertelen authentikációt sikeressé módosítani
        * Tevékenység letagadás
            * Vásárlás letagadása
            * Hozzászólás letagadása
        * Információ kiszivárogtatás
            * Felhasználók adatai
                * Vásárlásaik
                * Személyes információk
                * Belépési adatok
        * Szolgáltatás-megtagadása (denial of service)
            * Webáruház
            * Adattárház
            * Authentikáció
        * Jogosultság szint emelése
            * Felhasználóról, adminisztrátorrá

**2.4. Szükséges biztonsági követelmények**
* Jelszó alapú autentikáció
* Szerepkörök meghatározása:
    * Nem regisztrált felhasználó
    * Regisztrált felhasználó
    * Admin
* Megfelelő autorizáció
* Tevékenységek naplózása
* Jelszavak biztonságos tárolása

# 3. Tesztelési tervek
* Natív komponens
    * Cpplint statikus elemző használata
    * Afl fuzzing megvalósítás
    * Valgrind dinamikus analízis
* Funkcionális tesztek
    * Regisztráció
    * Belépés
    * Feltöltés
    * Letöltés
    * Keresés
    * Authorizáció
* Penetration teszt
    * Kiegészíti a manuális és automatizált teszteket
* Manuális kód felülvizsgálat
    * Kritikus komponensekre figyelve
        * Fájl feltöltés
        * Autentikáció
        * Autorizáció

# 4. Architectúrális tervek

**4.1 Usecase**

![usecase diagram](https://github.com/Rentag/szamitogep_biztonsag-barmilehet/blob/master/doc/usecase.png)

**4.2 A rendszer struktúrája**

![component diagram](https://github.com/Rentag/szamitogep_biztonsag-barmilehet/blob/master/doc/komponens.png)

* Felhasználó kezelő: Ez a komponens felelős az új felhasználók regisztrálásáért, valamint a már regisztrált felhasználók ki- és bejelentekeztetéséért.
* CAFF kezelő: A CAFF fájlokkal és a hozzájuk tartozó műveletek feldolgozásáért felel. A bejelentkezett felhasználóknak lehetősége van CAFF fájlok keresésére, feltöltésére, törlésére, valamint megjegyzések írására. CAFF fájl módosítására azonban csak admin felhasználóknak nyújt lehetőséget.
* CAFF szolgáltatás: A vezérlőben található üzleti logikát tartalmazza, biztosítja a kapcsolatot a perzisztenciával, az adatok teljes körű menedzselését és ellenőrzését végzi.
* Felhasználó menedzser: A felhasználó kezelést IdentityUser segítségével valósítjuk meg, és a Felhasználó kezelő irányítja.
* Bejelentkezés menedzser: A felhasználók bejelentkeztetését, és az azonosság nyilvántartását a SignInManager osztály felügyeli, amely a felhasználó típusára specializált és aszinkron műveleteket biztosít.
* Napló: A rendszerben végrehajtott műveleteket és azok időpontjait tárolja.
* Adatbázis: Az entitásokat egy adatbázis modell (DbContext) felügyeli, amelyben eltároljuk az adatbázis táblákat (DbSet)

**4.3 Adatfolyam diagram**

![Dataflow diagram](https://github.com/Rentag/szamitogep_biztonsag-barmilehet/blob/master/doc/Adatfolyam%20diagram.png)

**4.4 A rendszer viselkedése**

A rendszer viselkedését az alábbi szekvencia diagramok mutatják be:

![login sequence diagram](https://github.com/Rentag/szamitogep_biztonsag-barmilehet/blob/master/doc/login.png)

![createCAFF sequence diagram](https://github.com/Rentag/szamitogep_biztonsag-barmilehet/blob/master/doc/letrehoz.png)

![updateCAFF sequence diagram](https://github.com/Rentag/szamitogep_biztonsag-barmilehet/blob/master/doc/modosit.png)

![comment sequence diagram](https://github.com/Rentag/szamitogep_biztonsag-barmilehet/blob/master/doc/megjegyzes.png)

![buying sequence diagram](https://github.com/Rentag/szamitogep_biztonsag-barmilehet/blob/master/doc/vasarol.png)

![delete sequence diagram](https://github.com/Rentag/szamitogep_biztonsag-barmilehet/blob/master/doc/torol.png)