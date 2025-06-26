# Projekt Dokumentáció – `square_app`

## Projekt célja

Ez a projekt a **Cubix által tartott *Szoftverfejlesztési eszközök és módszerek* tanfolyam** keretében készült, és célja, hogy **a tanfolyamon elsajátított témakörök gyakorlati alkalmazásán keresztül** egy működő szoftverfejlesztési folyamatot mutasson be.

A projekt egy egyszerű Flask-alapú webalkalmazás, amely egy megadott szám négyzetét számolja ki, de a funkción túl az alábbi területek demonstrálására szolgál:

* **Programozás**
* **Integrált fejlesztőkörnyezetek** (VS Code használata)
* **Verziókövetés** (Git + GitHub)
* **Integrációs eszközök** (GitHub Actions, Google Cloud)
* **Feladatkezelés** (GitHub Projects – kanban tábla)
* **Fejlesztési módszertanok** (iteratív, MVP alapú megközelítés)
* **Időbecslés** (Google Sheets naplózás alapján)
* **Dokumentumkezelés** (Markdown dokumentáció, GitHub Wiki)
* **Kódminőség** (`pylint` használatával mérve)
* **Kódellenőrzés** (statikus elemzés, tesztek)
* **Nem funkcionális tulajdonságok** (skálázhatóság, futtatás konténerben)
* **Szoftvertervezés** (egyszerű, jól értelmezhető moduláris szerkezet)
* **Tervezési minták** (pl. Singleton, Facade, Strategy)
* **Tesztelés** (`unittest`, integrációs tesztek)
* **Szoftverkiadás** (Docker image + Cloud Run deploy)
* **Linux környezet** (Google Cloud Shell és Compute Engine használata)
* **Személyiségfejlődés, önálló munkaszervezés**
* **Informatikai rendszerek gyakorlati működésének megértése**

---

## Tervezési minták

* **Létrehozási minta – Singleton:** egyetlen `Flask` példány kezeli az egész alkalmazást.
* **Strukturális minta – Facade:** egyszerűsített, egylapos webes felület.
* **Viselkedési minta – Strategy:** különválasztható logika a számítási műveletekhez (bővíthető: pl. négyzetgyök, szorzás stb.).

---

## Kódbázis struktúrája

```
square_app/
├── square.py              # A Flask alkalmazás fő fájlja
├── requirements.txt       # Minimális, production függőségek
├── dev-requirements.txt   # Lokális, teszteléshez szükséges csomagok
├── Dockerfile             # Docker konténer építéséhez
├── .dockerignore          # Build-ből kizárt fájlok (pl. tests/)
└── tests/                 
    └── test_square.py     # Egység- és webapp-tesztek
```

---

## Webalkalmazás funkciója

* A felhasználó megad egy számot, amit az alkalmazás négyzetre emel.
* Az eredményt azonnal visszakapja a webes felületen.
* Hibakezelés biztosított nem szám típusú inputokra is.

---

## Tesztelés

Tesztelés `unittest`-tel:

```bash
python -m unittest discover -s tests
```

**Lefedett esetek:**

* Pozitív szám
* Nulla
* Negatív szám
* Lebegőpontos érték
* Hibás input kezelése (pl. "abc")

---

## Kódminőség

* Statikus ellenőrzés `pylint` segítségével.
* Kezdeti érték: `8.12/10`, végső érték: `10.00/10`

---

## CI/CD folyamat (GitHub Actions)

* `push` eseményre automatikus tesztelés fut
* `dev-requirements.txt` → csak a CI futtatásához szükséges
* `Dockerfile` → csak a production konténer számára fontos

---

## Google Cloud Run és Docker használata

* Korlátozott megvalósítás
* problémákba ütközés
* hasznos tapasztalat a kód lokális és felhős megvalósítása közötti különbség

---

## Ráfordított idő és projektmenedzsment

* GitHub Projects board használata feladatkezelésre -> https://github.com/users/richardpatyi/projects/1
* GitHub Wiki használata dokumentációkezelésre 
* Google Sheets-ben dokumentált időráfordítás

---

## Személyes tanulságok

* Üzleti elemzőként is értékes tudás
* A Flask és a tesztelés jól kombinálható
* A Dockerfile, `.dockerignore` és Cloud Run ismerete praktikus, de nehéz megvalósítás
* A CI/CD és GitHub Actions jól segíti a hibamentes deployt
* Git és Linux parancsok használata fontos
* Jó tapasztalat volt végigvinni egy teljes fejlesztési ciklust

