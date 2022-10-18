A tervezési fázisban el kellett készítenünk a rendszer architektúrális terveit, különböző ábrákat, szekvencia diagramokat és tesztelési tervét.

# Elkészült tervek

## Komponens diagram

![](https://github.com/szakri/ComputerSecurityHA/blob/develop/Documents/component.png)

A rendszer kilenc interfészt nyújt a felhasználók számára, ezek közül a törlés és módosítás csak az Admin felhasználóknak érhető el. **TODO további magyarázat esetleg**

## Use-case diagram

![](https://github.com/szakri/ComputerSecurityHA/blob/develop/Documents/security.png)

**TODO további magyarázat esetleg**

## Adatfolyam ábra

![](https://github.com/szakri/ComputerSecurityHA/blob/develop/Documents/system.png)

**TODO további magyarázat esetleg**

# Szekvencia diagrammok
## Komment
![](https://github.com/szakri/ComputerSecurityHA/blob/develop/Documents/Sequence%20diagrams/CommentFinal.png)
## Fájl tölrése
![](https://github.com/szakri/ComputerSecurityHA/blob/develop/Documents/Sequence%20diagrams/DeleteFilesFinal.png)
## Felhasználó törlése
![](https://github.com/szakri/ComputerSecurityHA/blob/develop/Documents/Sequence%20diagrams/DeleteUserDataFinal.png)
## CAFF módosítása
![](https://github.com/szakri/ComputerSecurityHA/blob/develop/Documents/Sequence%20diagrams/Modify.png)
## Előnézet
![ ](https://github.com/szakri/ComputerSecurityHA/blob/develop/Documents/Sequence%20diagrams/Preview.png)
## Vétel és keresés
![](https://github.com/szakri/ComputerSecurityHA/blob/develop/Documents/Sequence%20diagrams/Purchase%2C%20search.png)
## Bejelentkezés
![](https://github.com/szakri/ComputerSecurityHA/blob/develop/Documents/Sequence%20diagrams/Sign_in.png)
## Regisztrálás
![](https://github.com/szakri/ComputerSecurityHA/blob/develop/Documents/Sequence%20diagrams/Sign_up.png)

# Tesztelési terv

Az implementációs fázisban, ergo amikor már a projekt nagy része működőképes és átesett egy refaktoráláson, akkor szeretnénk elkezdeni a teszteket is implementálni. 

Első lépésként Unit teszteket fogunk implementálni, hiszen ezek a legkézenfekvőbbek és legegyszerűbbek, illetve nagy részük ki is generálható.

Második lépésként Integrációs teszteket fogunk írni. Sok különböző, de önmagában és működőképes komponense lesz a rendszerünknek, amiknek a viselkedése az integrációs tesztekkel kiválóan ellenőrizhető. Ezután a komponensek egymással való kommunikációját fogjuk tesztelni, ami le is fedi az általunk kézzel írni tervezett teszteket.

Ha ez mind megvan szeretnénk integrálni a SonarCloud-ot, amivel legfőképpen a biztonsági réseket és megbízhatóságot fogjuk ellenőrizni. 

A fejlesztés közben pedig minden csoporttagnak javasoljuk a SonarLint vagy más statikus kódellenőrző használatát a "code smell"-ek elkerülése végett. 