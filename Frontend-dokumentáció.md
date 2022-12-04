A házi feladat megvalósítása során a CAFF webshop-hoz egy Angular frontend-et készítettünk. Az egységes kinézet érdekében Angular Material-t használtunk.

Az oldal megnyitásakor a felhasználót egy authentikációs képernyő fogadja, ahol tud regisztrálni, illetve bejelentkezni. Sikertelen authentikáció esetén a felhasználót egy snackbar-on keresztül tájékoztatjuk a hibaüzenetről. Regisztráció esetén a bejelentkeztetés automatikusan megtörténik.

> <img src="https://github.com/szakri/ComputerSecurityHA/blob/frontend_dev/screenshots/auth.png" width=70%>

Sikeres authentikáció esetén automatikusan tovább navigál a főképernyőre, ahol a webshop-ban lévő CAFF fájlok előnézete látszik. A  jobb felső sarokban szereplő icon-ra kattintva jelentkezhet ki a felhasználó. Ekkor a bejelentkeztető oldalra irányítja vissza a felhasználót a rendszer.

> <img src="https://github.com/szakri/ComputerSecurityHA/blob/frontend_dev/screenshots/main.png" width=70%>

Itt található egy keresőmező is, amellyel név alapján tud a felhasználó keresni a CAFF fájlok között. Amennyiben létezik ilyen nevű fájl, egy szűrt lista jelenik meg a találatokkal. Az X (clear) ikonra kattintva újra megjelenik a teljes lista.

> <img src="https://github.com/szakri/ComputerSecurityHA/blob/frontend_dev/screenshots/search.png" width=70%>

Ezen az oldalon található egy feltöltés opció is a jobb felső sarokban. Erre kattintva egy dialógusablak jelenik meg az oldal felett, ahol lehet tallózni a feltölteni kívánt fájlt. Az Upload gombra kattintva a fájl feltöltődik és a dialógusablak bezár. A főoldalon található lista frissül a feltöltött fájllal. Hiba esetén a felhasználót snackbar-üzenetben értesítjük a hibáról.

> <img src="https://github.com/szakri/ComputerSecurityHA/blob/frontend_dev/screenshots/upload.png" width=70%>

Egy CAFF fájlt kiválasztva a felhasználó a fájl részletes oldalára kerül. Itt is látható a CAFF fájl előnézete, jobb oldalt pedig az adatai: név, a feltöltő neve, az ára, és egy gomb a vásárláshoz (Purchase - ekkor a fájl automatikusan letöltődik). Illetve tartozik minden CAFF-hoz egy komment szekció is. A komment elküldése esetén a meglévő kommentek listája automatikusan frissül.

> <img src="https://github.com/szakri/ComputerSecurityHA/blob/frontend_dev/screenshots/details.png" width=70%>

Admin felhasználó esetén a részletező képernyőn a Purchase gomb mellett található egy törlésre (Delete) és egy módosításra (Modify) használható gomb.

> <img src="https://github.com/szakri/ComputerSecurityHA/blob/frontend_dev/screenshots/details_admin.png" width=70%>

Törlés esetén felugrik egy dialógus ablak, amelyben a felhasználó megerősítheti a törlési szándékát, vagy visszaléphet. Amennyiben törli, visszanavigál a főoldalra.

> <img src="https://github.com/szakri/ComputerSecurityHA/blob/frontend_dev/screenshots/delete.png" width=70%>

Módosítás esetén is felugrik egy dialógus ablak, ahol egy szövegmezőben módosíthatja a CAFF fájl nevét.

> <img src="https://github.com/szakri/ComputerSecurityHA/blob/frontend_dev/screenshots/modify.png" width=70%>

## Biztonság
A frontend https kéréseket keresztül kommunikál a backend-del. Ezen kívül bejelentkezés és regisztráció során a felhasználó kap egy JWT tokent, amelyet a frontend minden HTTP kérés fejlécébe beilleszt az 'Authorization' mező értékének, így biztosítva, hogy csak authentikált felhasználók tudjanak kéréseket küldeni a backend felé. Authentikáció nélkül az oldalak elérése is le van korlátozva, ha valaki az URL módosításával próbálkozna, úgy a bejelentkeztető oldalra navigál a rendszer.

A fejlesztés végén ellenőriztettük a TypeScript kódot a SonarQube statikus analízis eszközzel, ennek eredménye látszik az alábbi képen.

> <img src="https://github.com/szakri/ComputerSecurityHA/blob/frontend_dev/Documents/ts_1.PNG" width=70%>

Javítottuk a bug-okat és kód smell-eket, illetve felülvizsgáltuk a Security Hotspot-ot.

> <img src="https://github.com/szakri/ComputerSecurityHA/blob/frontend_dev/Documents/ts_2.PNG" width=70%>