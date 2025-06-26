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
## Forráskód

---

# 📦 `square.py`

```python
"""A simple Flask app to square a number."""

from flask import Flask, request, render_template_string
import os

# 🔧 Flask alkalmazás példányosítása (Singleton)
app = Flask(__name__)

# 🧮 Függvény: szám négyzetre emelése
def square_number(number: float) -> float:
    """Returns the square of the given number."""
    return number ** 2

# 🖼️ HTML sablon beágyazva a Python fájlba (Facade minta)
HTML_TEMPLATE = """
<form method="POST">
  Number: <input name="number" type="number" step="any">
  <input type="submit" value="Calculate">
</form>
{% if result is not none %}
  <p>Result: {{ result }}</p>
{% endif %}
"""

# 🌐 Flask útvonal: /
@app.route("/", methods=["GET", "POST"])
def index():
    """Handles form input and displays the squared result."""
    result = None
    if request.method == "POST":
        try:
            number = float(request.form["number"])
            result = square_number(number)
        except (ValueError, TypeError):
            result = "Invalid input!"
    return render_template_string(HTML_TEMPLATE, result=result)

# 🚀 Alkalmazás indítása (Cloud Run-hoz optimalizálva)
if __name__ == "__main__":
    port = int(os.environ.get("PORT", 5000))  # Cloud Run uses PORT=8080
    app.run(debug=True, host="0.0.0.0", port=port)

```

---

## Webalkalmazás funkciója

* A felhasználó megad egy számot, amit az alkalmazás négyzetre emel.
* Az eredményt azonnal visszakapja a webes felületen.
* Hibakezelés biztosított nem szám típusú inputokra is.

![image](https://github.com/user-attachments/assets/11764c07-6b18-4089-97b8-5e8196f3b4c6)

---

## Tesztelés

# Kód

# ✅ Tesztelés – `test_square.py`

Az alábbi `unittest` modul alapú kódrészlet egység- és integrációs teszteket tartalmaz a `square.py` alkalmazáshoz.

---

## 📦 `tests/test_square.py`

```python
import unittest
from square import app, square_number

# 🔢 Unit tesztek: square_number függvény
class TestSquareFunction(unittest.TestCase):
    def test_positive_number(self):
        self.assertEqual(square_number(5), 25)

    def test_zero(self):
        self.assertEqual(square_number(0), 0)

    def test_negative(self):
        self.assertEqual(square_number(-3), 9)

    def test_float(self):
        self.assertAlmostEqual(square_number(2.5), 6.25)

# 🌐 Webapp tesztek: Flask route-ok
class TestFlaskApp(unittest.TestCase):
    def setUp(self):
        self.client = app.test_client()

    def test_get_request(self):
        response = self.client.get("/")
        self.assertEqual(response.status_code, 200)
        self.assertIn(b"Number", response.data)

    def test_post_valid_number(self):
        response = self.client.post("/", data={"number": "4"})
        self.assertIn(b"Result", response.data)
        self.assertIn(b"16", response.data)

    def test_post_invalid_input(self):
        response = self.client.post("/", data={"number": "abc"})
        self.assertIn(b"Invalid input", response.data)

# ▶️ Teszt futtatása
if __name__ == "__main__":
    unittest.main()
```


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
## Git és GitHub
* GitHub repository -> https://github.com/richardpatyi/square_app.git

**Git bash műveletek:**
* `initiate`
* `status`
* `add`
* `commit`
* `push`
* `tag' --> releasekészítés

---

## CI/CD folyamat (GitHub Actions)

* `push` eseményre automatikus tesztelés fut
* `dev-requirements.txt` → csak a CI futtatásához szükséges
* `Dockerfile` → csak a production konténer számára fontos

---

## Google Cloud Run és Docker használata

* korlátozott megvalósítás -> csak virtuális környezeten
* problémákba ütközés
* hasznos tapasztalat a kód lokális és felhős megvalósítása közötti különbség

---

## Ráfordított idő és projektmenedzsment

* GitHub Projects board használata feladatkezelésre -> https://github.com/users/richardpatyi/projects/1
* GitHub Wiki használata dokumentációkezelésre -> https://github.com/richardpatyi/square_app/wiki/Square-python-application
* Google Sheets-ben dokumentált időráfordítás

![image](https://github.com/user-attachments/assets/80e148c0-62c0-4764-b8d6-32cbb1975b57)


---

## Személyes tanulságok

* Üzleti elemzőként is értékes tudás
* A Flask és a tesztelés jól kombinálható
* A Dockerfile, `.dockerignore` és Cloud Run ismerete praktikus, de nehéz megvalósítás
* A CI/CD és GitHub Actions jól segíti a hibamentes deployt
* Git és Linux parancsok használata fontos
* Jó tapasztalat volt végigvinni egy teljes fejlesztési ciklust

