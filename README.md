<!-- PISA-APP README — format: https://github.com/Louis3797/awesome-readme-template -->

<div align="center">

  <h1>PISA-APP</h1>

  <p>
    Platforma web interactiva pentru vizualizarea si analiza rezultatelor evaluarilor PISA (2000–2018)
  </p>

  <p>
    <a href="https://github.com/contributors">
      <img src="https://img.shields.io/badge/autori-2-blue" alt="contributors" />
    </a>
    <a href="#">
      <img src="https://img.shields.io/badge/versiune-1.0.0-brightgreen" alt="version" />
    </a>
    <a href="#">
      <img src="https://img.shields.io/badge/PHP-8.x-777BB4?logo=php" alt="php" />
    </a>
    <a href="#">
      <img src="https://img.shields.io/badge/SQLite-3-003B57?logo=sqlite" alt="sqlite" />
    </a>
    <a href="#">
      <img src="https://img.shields.io/badge/Chart.js-4.x-FF6384?logo=chartdotjs" alt="chartjs" />
    </a>
    <a href="#">
      <img src="https://img.shields.io/badge/licenta-CC%20BY%204.0-lightgrey" alt="license" />
    </a>
  </p>

  <h4>
    <a href="SRS.html">Documentatie SRS (Scholarly HTML)</a>
    &nbsp;·&nbsp;
    <a href="#despre-proiect">Despre proiect</a>
    &nbsp;·&nbsp;
    <a href="#pornire-rapida">Pornire rapida</a>
  </h4>

</div>

<br />

---

## Cuprins

- [Despre proiect](#despre-proiect)
  - [Capturi de ecran](#capturi-de-ecran)
  - [Tehnologii folosite](#tehnologii-folosite)
  - [Functionalitati](#functionalitati)
  - [Paleta de culori](#paleta-de-culori)
- [Pornire rapida](#pornire-rapida)
  - [Cerinte prealabile](#cerinte-prealabile)
  - [Instalare](#instalare)
  - [Rulare locala](#rulare-locala)
  - [Initializare baza de date](#initializare-baza-de-date)
- [Utilizare](#utilizare)
  - [Modul Clasament](#modul-clasament)
  - [Modul Statistici](#modul-statistici)
  - [Modul Comparare](#modul-comparare)
  - [Panoul de administrare](#panoul-de-administrare)
  - [Export date si grafice](#export-date-si-grafice)
- [Cerinte sistem SRS](#cerinte-sistem-srs)
  - [Cerinte functionale](#cerinte-functionale)
  - [Cerinte non-functionale](#cerinte-non-functionale)
- [Structura proiectului](#structura-proiectului)
- [API Reference](#api-reference)
- [Roadmap](#roadmap)
- [Intrebari frecvente](#intrebari-frecvente)
- [Licenta](#licenta)
- [Contact](#contact)
- [Multumiri](#multumiri)

---

## Despre proiect

**PISA-APP** este o aplicatie web standalone care permite utilizatorilor sa exploreze, sa filtreze si sa compare rezultatele evaluarilor **PISA** (Programme for International Student Assessment) organizate de **OECD** pe intervalul 2000–2018.

Aplicatia ofera vizualizari grafice interactive ale performantelor scolare din peste 80 de tari participante, pe trei domenii (matematica, lectura, stiinte) si pe categorii de gen, printr-o interfata moderna in limba romana.

> Documentul complet de specificare a cerintelor (SRS) in format **Scholarly HTML** conform IEEE 830 este disponibil la [SRS.html](SRS.html).

### Capturi de ecran

<div align="center">

| Pagina principala | Clasament global |
|:-:|:-:|
| ![index](https://placehold.co/480x300/f5f5f7/1d1d1f?text=Pagina+Principala) | ![leaderboard](https://placehold.co/480x300/f5f5f7/1d1d1f?text=Clasament+Global) |

| Statistici tara | Comparare tari |
|:-:|:-:|
| ![stats](https://placehold.co/480x300/f5f5f7/1d1d1f?text=Evolutie+Statistici) | ![compare](https://placehold.co/480x300/f5f5f7/1d1d1f?text=Comparare+Tari) |

</div>

### Tehnologii folosite

<details>
  <summary>Frontend</summary>
  <ul>
    <li><a href="https://developer.mozilla.org/en-US/docs/Web/HTML">HTML5</a> — structura paginilor</li>
    <li>JavaScript ES6+ (vanilla, fara framework)</li>
    <li><a href="https://www.chartjs.org/">Chart.js 4.x</a> — grafice interactive (linie, bare, bare grupate)</li>
    <li>CSS3 cu variabile custom — design modern inspirat Apple</li>
    <li><a href="https://fonts.google.com/specimen/Inter">Google Fonts — Inter</a></li>
  </ul>
</details>

<details>
  <summary>Backend</summary>
  <ul>
    <li><a href="https://www.php.net/">PHP 7.4+ / 8.x</a> — API REST fara framework MVC</li>
    <li>Arhitectura pe straturi: Controller → Service → Repository → Database</li>
    <li>DTO-uri (Data Transfer Objects) pentru fiecare domeniu functional</li>
    <li>Parser CSV propriu (<code>CSVparser.php</code>)</li>
    <li>Exceptii personalizate (<code>CSVexception</code>, <code>SQLexception</code>)</li>
  </ul>
</details>

<details>
  <summary>Baza de date</summary>
  <ul>
    <li><a href="https://www.sqlite.org/">SQLite 3</a> — fisier local <code>pisa.db</code></li>
    <li>Factory pattern pentru abstractizarea stratului de date</li>
    <li>Prepared statements pentru toate interogarile (protectie SQL injection)</li>
  </ul>
</details>

<details>
  <summary>Initializare date (optional)</summary>
  <ul>
    <li><a href="https://openjdk.org/">Java JDK 11+</a> + <a href="https://maven.apache.org/">Apache Maven</a></li>
    <li>Script <code>db/src/main/java/db/db/Db.java</code> pentru popularea initiala a BD</li>
  </ul>
</details>

### Functionalitati

- **Clasament global** — tari ordonate descrescator dupa scorul mediu PISA, cu filtrare dupa an, domeniu si gen; top 3 evidentiat cu medalii
- **Evolutie statistici** — grafic interactiv al performantelor unei tari de-a lungul timpului (2000–2018)
- **Comparare multi-tari** — vizualizare simultana a pana la **5 tari** pe acelasi grafic cu codificare cromatica automata
- **Export flexibil** — descarcarea datelor in **CSV**, a graficelor in **WebP** (calitate 92%) sau **SVG** vectorial
- **Panou admin protejat** — import date din fisiere CSV si stergere baza de date, accesibile doar dupa autentificare
- **Design modern** — interfata cu font Inter, paleta de culori coerenta, componente reutilizabile

### Paleta de culori

| Rol | Culoare | Hex |
| --- | ------- | --- |
| Primar (actiuni, linkuri) | ![#0071e3](https://placehold.co/12x12/0071e3/0071e3) | `#0071e3` |
| Text principal | ![#1d1d1f](https://placehold.co/12x12/1d1d1f/1d1d1f) | `#1d1d1f` |
| Text secundar | ![#3d3d3f](https://placehold.co/12x12/3d3d3f/3d3d3f) | `#3d3d3f` |
| Fundal suprafete | ![#f5f5f7](https://placehold.co/12x12/f5f5f7/f5f5f7) | `#f5f5f7` |
| Borduri | ![#d2d2d7](https://placehold.co/12x12/d2d2d7/d2d2d7) | `#d2d2d7` |
| Accent rosu (alerte) | ![#c0392b](https://placehold.co/12x12/c0392b/c0392b) | `#c0392b` |
| Accent verde (succes) | ![#30d158](https://placehold.co/12x12/30d158/30d158) | `#30d158` |

---

## Pornire rapida

### Cerinte prealabile

- **Server web** cu suport PHP 7.4+ si extensia `sqlite3` activata (ex: XAMPP, WAMP, Laragon, sau Apache/Nginx pe Linux)
- **Browser modern**: Chrome 90+, Firefox 88+, Edge 90+, Safari 14+
- *(Optional)* **Java JDK 11+** si **Apache Maven** — doar pentru regenerarea bazei de date din sursa

Verifica instalarea PHP si SQLite:

```bash
php -v
php -m | grep sqlite3
```

### Instalare

Cloneaza proiectul:

```bash
git clone https://github.com/<user>/pisa-app.git
cd pisa-app
```

Nu exista dependente de instalat — proiectul nu foloseste npm, Composer sau alt package manager.

### Rulare locala

**Varianta 1 — server PHP built-in (recomandat pentru dezvoltare):**

```bash
php -S localhost:8080
```

Acceseaza [http://localhost:8080/frontend/index.html](http://localhost:8080/frontend/index.html)

**Varianta 2 — XAMPP / WAMP:**

1. Copiaza folderul proiectului in `htdocs/` (XAMPP) sau `www/` (WAMP)
2. Porneste Apache din panoul de control
3. Acceseaza `http://localhost/pisa-app/frontend/index.html`

**Varianta 3 — Apache/Nginx pe Linux:**

```bash
sudo cp -r . /var/www/html/pisa-app
sudo chmod 664 /var/www/html/pisa-app/pisa.db
sudo chown www-data:www-data /var/www/html/pisa-app/pisa.db
```

### Initializare baza de date

Baza de date `pisa.db` este inclusa in repository. Daca trebuie regenerata:

```bash
cd db
mvn compile exec:java -Dexec.mainClass="db.db.Db"
cd ..
```

Apoi importa datele CSV prin panoul admin (`/frontend/admin.html`).

---

## Utilizare

### Modul Clasament

1. Navigheaza la **Clasament** din bara de navigare
2. Selecteaza **Anul** de evaluare (2000, 2003, 2006, 2009, 2012, 2015, 2018)
3. Selecteaza **Domeniul**: Matematica / Lectura / Stiinte
4. Selecteaza **Genul**: Toti / Baieti / Fete
5. Apasa **Cauta** — tabelul se populeaza cu tarile ordonate descrescator
6. Primele 3 locuri sunt marcate cu medalii (aur / argint / bronz)

### Modul Statistici

1. Navigheaza la **Statistici**
2. Alege **Tara**, **Domeniul**, **Genul**, **Anul de start** si **Anul de sfarsit**
3. Apasa **Vizualizeaza** — graficul interactiv (linie + bare) se redeaza
4. Treci cu mouse-ul peste puncte pentru tooltip-uri cu valorile exacte

### Modul Comparare

1. Navigheaza la **Comparare**
2. Selecteaza o tara din dropdown si apasa **Adauga** (repeta pentru 2–5 tari)
3. Fiecare tara primeste un chip colorat — apasa **x** pentru a o elimina
4. Seteaza filtrul de domeniu, gen si intervalul de ani
5. Graficul cu bare grupate se actualizeaza automat

### Panoul de administrare

> Accesibil doar cu credentiale de administrator.

1. Navigheaza la **Admin** si autentifica-te (user + parola)
2. **Import CSV** — selecteaza un fisier `.csv` cu 7 coloane si apasa **Importa**
   - Format obligatoriu: `id, location, indicator, subject, time, value, location_code`
3. **Stergere date** — apasa **Sterge toate datele** si confirma in dialogul de confirmare
4. **Deconectare** — sesiunea se inchide si pagina revine la formular

### Export date si grafice

Pe paginile Clasament, Statistici si Comparare sunt disponibile trei butoane de export:

| Buton | Format | Descriere |
|-------|--------|-----------|
| Export CSV | `.csv` | Date brute returnate direct de API |
| Export WebP | `.webp` | Captura graficului la calitate 92% |
| Export SVG | `.svg` | Grafic vectorial scalabil |

---

## Cerinte sistem SRS

> Documentul complet SRS in format **Scholarly HTML** (IEEE 830 / ISO/IEC/IEEE 29148:2018) este disponibil la [SRS.html](SRS.html).

### Cerinte functionale

| ID | Functionalitate | Prioritate |
|----|----------------|-----------|
| FR-01 | Bara de navigare persistenta pe toate paginile | Inalta |
| FR-02 | Pagina principala cu descriere PISA si carduri de navigare | Inalta |
| FR-03 | Filtrare clasament dupa an, domeniu, gen | Inalta |
| FR-04 | Tabel clasament ordonat descrescator cu medalii top 3 | Inalta |
| FR-05 | Calcul medie combinata (ALL) pentru scoruri baieti + fete | Inalta |
| FR-06 | Filtrare statistici dupa tara, domeniu, gen, interval ani | Inalta |
| FR-07 | Grafic interactiv Chart.js (linie + bare) cu tooltips | Inalta |
| FR-08 | Validare interval ani (start <= sfarsit) pe client | Inalta |
| FR-09 | Selectie multipla 2–5 tari cu chips vizuale si eliminare | Inalta |
| FR-10 | Codificare cromatica automata per tara in grafic si chip | Medie |
| FR-11 | Grafic bare grupate pentru comparare multi-tari | Inalta |
| FR-12 | Export date brute in format CSV | Medie |
| FR-13 | Export grafic in format WebP (calitate 92%) | Medie |
| FR-14 | Export grafic in format SVG vectorial | Scazuta |
| FR-15 | Autentificare admin prin hash MD5 fata de tabelul `admins` | Inalta |
| FR-16 | Blocarea operatiilor admin fara autentificare (401) | Inalta |
| FR-17 | Validare structura CSV (exact 7 coloane) la import | Inalta |
| FR-18 | Upsert inregistrari la import (INSERT sau UPDATE bazat pe `id`) | Inalta |
| FR-19 | Confirmare obligatorie inainte de stergerea datelor | Inalta |
| FR-20 | Stergere date accesibila exclusiv utilizatorilor autentificati | Inalta |

### Cerinte non-functionale

| ID | Cerinta | Metrica |
|----|---------|---------|
| NFR-01 | Timp raspuns API <= 2s pentru pana la 80 tari | Masurabil prin devtools |
| NFR-02 | Redare grafic <= 1s dupa primirea datelor | Masurabil prin devtools |
| NFR-03 | Import CSV atomic (rollback la eroare partiala) | Fara date corupte in BD |
| NFR-04 | Export non-destructiv (nu modifica BD sau starea aplicatiei) | Verificat manual |
| NFR-05 | Toate interogarile SQL prin prepared statements | Audit cod — 0 concatenari directe |
| NFR-06 | Panou admin inaccesibil fara autentificare valida | Test cerere HTTP directa |
| NFR-07 | CORS restrictionat la domeniu propriu in productie | Verificat in response headers |

---

## Structura proiectului

```
pisa-app/
├── api/                        # Backend PHP (REST API)
│   ├── countries.php           # GET /api/countries
│   ├── leaderboard.php         # GET /api/leaderboard
│   ├── stats.php               # GET /api/stats
│   ├── years.php               # GET /api/years
│   ├── database.php            # POST /api/database (admin)
│   ├── database/               # Strat de date (Factory + SQLite)
│   ├── models/                 # Modele de date (MainModel, AdminModel)
│   ├── repositories/           # Acces date prin SQL
│   ├── services/               # Logica de afaceri
│   ├── functions/              # DTO-uri si entitati
│   ├── imports/                # Parser CSV
│   └── exceptions/             # Exceptii personalizate
│
├── frontend/                   # Frontend (HTML / JS / CSS)
│   ├── index.html              # Pagina principala
│   ├── leaderboard.html        # Clasament global
│   ├── stats.html              # Statistici tara
│   ├── compare.html            # Comparare tari
│   ├── admin.html              # Panou admin
│   ├── app.js                  # Initializare aplicatie
│   ├── api.js                  # Client API
│   ├── leaderboard.js          # Logica clasament
│   ├── stats.js                # Logica statistici + Chart.js
│   ├── compare.js              # Logica comparare + Chart.js
│   ├── export.js               # Export CSV / WebP / SVG
│   ├── admin.js                # Autentificare si operatii admin
│   └── style.css               # Stiluri unificate
│
├── db/                         # Initializare BD (Java / Maven)
│   ├── pom.xml
│   └── src/main/java/db/db/Db.java
│
├── pisa.db                     # Baza de date SQLite
├── pisa.csv                    # Date sursa PISA
├── SRS.html                    # Documentatie SRS (Scholarly HTML)
└── README.md                   # Acest fisier
```

---

## API Reference

### `GET /api/leaderboard.php`

| Parametru | Tip | Obligatoriu | Valori |
|-----------|-----|-------------|--------|
| `year` | integer | Da | 2000, 2003, 2006, 2009, 2012, 2015, 2018 |
| `indicator` | string | Da | `PISAMATH`, `PISAREAD`, `PISASCIENCE` |
| `gender` | string | Da | `ALL`, `BOY`, `GIRL` |
| `export` | boolean | Nu | `true` returneaza CSV |

```json
{
  "values": [
    { "location": "Singapore", "location_code": "SGP", "avg_score": 569.5 },
    { "location": "Finland",   "location_code": "FIN", "avg_score": 548.0 }
  ]
}
```

### `GET /api/stats.php`

| Parametru | Tip | Obligatoriu | Descriere |
|-----------|-----|-------------|-----------|
| `country_code` | string | Da | Cod ISO 3166-1 alpha-3 (ex: `ROU`) |
| `indicator` | string | Da | `PISAMATH` / `PISAREAD` / `PISASCIENCE` |
| `gender` | string | Da | `ALL` / `BOY` / `GIRL` |
| `start_year` | integer | Da | An de start al intervalului |
| `end_year` | integer | Da | An de sfarsit (>= start_year) |
| `export` | boolean | Nu | `true` returneaza CSV |

### `GET /api/countries.php` si `GET /api/years.php`

Fara parametri. Returneaza array-uri JSON cu tarile, respectiv anii disponibili.

### `POST /api/database.php`

| Camp | Tip | Obligatoriu | Descriere |
|------|-----|-------------|-----------|
| `user` | string | Da | Nume utilizator admin |
| `pass` | string | Da | Parola (hash MD5) |
| `operation` | string | Da | `update` (import) sau `delete` (stergere) |
| `file` | file multipart | Doar la `update` | Fisier CSV cu 7 coloane |

---

## Roadmap

- [x] Clasament global cu filtrare triaxiala
- [x] Grafic de evolutie statistici per tara
- [x] Comparare simultana a 2–5 tari
- [x] Export CSV, WebP, SVG
- [x] Panou admin cu import CSV si stergere date
- [ ] Inlocuire hash MD5 cu bcrypt / Argon2
- [ ] Restrictionare CORS la domeniu de productie
- [ ] Import CSV atomic cu rollback la eroare
- [ ] Suport date PISA 2022
- [ ] Caching server-side pentru performanta
- [ ] Design responsive pentru dispozitive mobile

---

## Intrebari frecvente

- **Pot folosi aplicatia fara conexiune la Internet?**

  Da, cu exceptia fontului Inter (Google Fonts) si a Chart.js (CDN). Descarca-le local si modifica referintele din fisierele HTML pentru mod complet offline.

- **Cum adaug un nou administrator?**

  Insereaza manual un rand in tabelul `admins` din `pisa.db`:
  ```sql
  INSERT INTO admins (user, hashed_pass) VALUES ('admin', md5('parola_ta'));
  ```

- **Ce format trebuie sa aiba fisierul CSV pentru import?**

  Exact 7 coloane in ordinea: `id, location, indicator, subject, time, value, location_code`. Separatorul este virgula.

- **De ce sunt maxim 5 tari la comparare?**

  Limita este impusa pentru lizibilitatea graficului — mai mult de 5 serii de date devin dificil de interpretat vizual.

- **Aplicatia functioneaza si pe mobil?**

  Interfata este optimizata pentru desktop (rezolutie minima 1024x768 px). Suportul mobil este planificat pentru o versiune viitoare.

---

## Licenta

Distribuit sub licenta **Creative Commons Attribution 4.0 International (CC BY 4.0)**.

Datele PISA sunt proprietatea **OECD** si sunt utilizate in conformitate cu termenii lor de utilizare deschisa.

---

## Contact

**Miron Armand-Ionel** — miron.armand@student.univ.ro

**Darabaneanu Liviu-Eugen** — darabaneanu.liviu@student.univ.ro

---

## Multumiri

- [OECD PISA](https://www.oecd.org/pisa/) — sursa datelor educationale
- [Chart.js](https://www.chartjs.org/) — biblioteca de vizualizare grafica
- [Shields.io](https://shields.io/) — badge-uri README
- [IEEE 830-1998](https://standards.ieee.org/ieee/830/1222/) — macheta SRS
- [Scholarly HTML W3C](https://w3c.github.io/scholarly-html/) — format raport SRS
- [awesome-readme-template](https://github.com/Louis3797/awesome-readme-template) — format README
