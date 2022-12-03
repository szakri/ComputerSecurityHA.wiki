A házi feladat megvalósítása során a CAFF webshop-hoz egy Angular frontend-et készítettünk. 

A felhasználót egy authentikációs képernyő fogadja, ahol tud regisztrálni, illetve bejelentkezni.

> <img src="https://github.com/szakri/ComputerSecurityHA/blob/frontend_dev/screenshots/auth.png" width=70%>

Sikeres authentikáció esetén automatikusan tovább navigál a főképernyőre, ahol a webshop-ban lévő CAFF fájlok előnézete látszik.

> <img src="https://github.com/szakri/ComputerSecurityHA/blob/frontend_dev/screenshots/main.png" width=70%>

Illetve itt található egy keresőmező is, amellyel név alapján tud a felhasználó keresni a CAFF fájlok között. Sikeres találat esetén egy szűrt lista jelenik meg.

> <img src="https://github.com/szakri/ComputerSecurityHA/blob/frontend_dev/screenshots/search.png" width=70%>

Egy CAFF fájlt kiválasztva a felhasználó a fájl részletes oldalára kerül. Itt is látható a CAFF fájl előnézete, jobb oldalt pedig az adatai: név, a feltöltő neve, az ára, és egy gomb a vásárláshoz (Purchase - ekkor a fájl automatikusan letöltődik). Illetve tartozik minden CAFF-hoz egy komment szekció is.

> <img src="https://github.com/szakri/ComputerSecurityHA/blob/frontend_dev/screenshots/details.png" width=70%>

Admin felhasználó esetén a részletező képernyőn a Purchase gomb mellett található egy törlésre (Delete) és egy módosításra (Modify) használható gomb.

> <img src="https://github.com/szakri/ComputerSecurityHA/blob/frontend_dev/screenshots/details_admin.png" width=70%>

Törlés esetén felugrik egy dialógus ablak, amelyben a felhasználó megerősítheti a törlési szándékát, vagy visszaléphet. Amennyiben törli, visszanavigál a főoldalra.

> <img src="https://github.com/szakri/ComputerSecurityHA/blob/frontend_dev/screenshots/delete.png" width=70%>

Módosítás esetén is felugrik egy dialógus ablak, ahol egy szövegmezőben módosíthatja a CAFF fájl nevét.

> <img src="https://github.com/szakri/ComputerSecurityHA/blob/frontend_dev/screenshots/modify.png" width=70%>

## Biztonság
A frontend https kéréseket keresztül kommunikál a backend-del. Ezen kívül bejelentkezés és regisztráció során a felhasználó kap egy JWT tokent, amelyet a frontend minden HTTP kérés fejlécébe beilleszt az 'Authorization' mező értékének, így biztosítva, hogy csak authentikált felhasználók tudjanak kéréseket küldeni a backend felé.