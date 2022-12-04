# Futtatás

### Alapok

A csapatban mindenki Windows-on dolgozik. CMAKE és GCC telepítése és CLion használatával készült.

### Használat

Build CMake-el, akár CLion-on belül. DLL és Lib fájl generálható Visual Studio-val.

### Futtatás
Paraméternek bemeneti fájl. Ha nincs második paraméter, akkor csak validál.

`./parser_demo.exe ../caff_files/1.caff`

Második paraméternek, kimenet megadásával.

`./parser_demo.exe ../caff_files/1.caff output.gif`

Fontos, hogy az elérési útban ne legyen "space", különben nem működik.

DLL használata esetén `int main(int argc, char** argv)`  a belépő pont, ahol 3 paramétert kell beadni és a 2. a bemeneti fájl helye a 3. pedig a kimenet helye.

# Működés

A parser kinyer bizonyos információkat a CAFF fájlból.
- Szerző
- Kreálás ideje.
- Felbontás

Megnézi, hogy a leírásnak megfelelő-e a CAFF.
Ellenőrzi, hogy a CIFF frame-ek mérete megegyezik. 

### Ciff parser (ciff.cpp)

Kinyeri a következő adatokat: kép szélesség, kép magasság, kép címkék és kép adat. Ezen kívül képes is validálni az adatokat. A következő dolgokat ellenőrzi: Magic fejléc, fejléc méret, dimenzió egyezések, pozitív szélesség/magasság, hossz túllépés, valid címkék.

### Caff parser (caff.cpp)

Kinyeri a következő adatokat: szerző, létrehozás dátuma, szélesség, magasság, képek és címkék. A parser ezen kívül még validálja a következőket: frame mennyiség, egyező magasságok/szélességek, megfelelő fejléc méret/mennyiség, negatív méretű bemenet mezők, blokk méret túlcsordulás, blokk id-k.

### Külső könyvtár

A gif-ek generálásához (kis módosításokkal túlindexelés ellen), az alábbi könyvtárt használtuk:

https://github.com/charlietangora/gif-h

# Egyéb védelem

Használjuk a `-fstack-protector-all` g++ kapcsolót a C++ fordításhoz (buffer owerflow ellen segít védekezni).

Ha ez miatt lassan fordul, használja a  `-fstack-protector` kapcsolót helyette (ez csak sérülékenynek titulált metódusokat védi).

# Gif

Elkészült gif-ek találhatók a caff-ok mellett.

