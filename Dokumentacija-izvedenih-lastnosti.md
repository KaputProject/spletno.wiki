## Izvedene lastnosti ("features")

### 1. Avtentikacija uporabnika (JWT)

Omogoča varno prijavo uporabnikov in zaščito API poti.

**Način implementacije in uporaba:**
- Uporablja JWT žetone za avtentikacijo (`backend/middleware/authenticate.js`).
- Ob prijavi ali registraciji se izda JWT.
- Zaščitene poti zahtevajo "header" `Authorization: Bearer <token>`,
- Middleware preveri JWT žeton in doda uporabnika v `req.user`, ki se nato uporablja za preverjanje, če je uporabnik lastnik in če ima dovoljenje izvajanje dane operacije.

---

### 2. Upravljanje uporabnikov

Omogoča registracijo, prijavo, posodobitev profila in izbris uporabniškega računa.

**Način implementacije**
- Končne točke:
    - `POST /users` (registracija)
    - `POST /users/login` (prijava)
    - `GET /users` (seznam uporabnikov, samo admin za administracijski uporabniški vmesnik)
    - `GET /users/:id` (prikaz profila)
    - `PUT /users/:id` (posodobitev profila)
    - `DELETE /users/:id` (izbris uporabnika)
- Gesla so shranjena s pomočjo bcrypt
- JWT se vrne ob registraciji in prijavi

**Uporaba:**
- Uporabniki se lahko registrirajo, prijavijo in upravljajo svoj račun preko spletnega vmesnika

---

### 3. Upravljanje računov

Omogoča uporabnikom ustvarjanje, ogled, posodobitev in izbris bančnih računov.

**Način implementacije:**
- Končne točke:
    - `GET /accounts`
    - `POST /accounts`
    - `GET /accounts/:id`
    - `PUT /accounts/:id`
    - `DELETE /accounts/:id`
- Vsak račun je povezan z uporabnikom in ima več izpiskov

**Uporaba:**
- Uporabniki lahko ustvarijo več bančnih računov, ki jih lahko uporabljajo za natančnejše sledenje svojih financ
- Ustvarjajo in urejajo jih lahko preko spletnega vmesnika, pod zavihkom `Accounts`, ter na strani podrobnosti določenega računa

---

### 4. Upravljanje izpiskov

Omogoča upravljanje bančnih izpiskov za posamezne račune. Ti združujejo vse uporabnikove transakcije za določeno leto in mesec, kar uporabniku omogoča lepši pregled nad podatki.

**Način implementacije**
- Končne točke:
    - `GET /statements`
    - `POST /statements`
    - `GET /statements/:id`
    - `PUT /statements/:id`
    - `DELETE /statements/:id`
- Podpira nalaganje in razčlenjevanje izpiskov (PDF nalaganje prek `/statements/upload`)

**Uporaba:**
- Uporabniki lahko ustvarijo izpiske za svoje račune, ki jih lahko nato uporabljajo za pregled transakcij, združenih za določen mesec v nekem letu

---

### 5. Upravljanje transakcij

Omogoča upravljanje finančnih transakcij znotraj računov in izpiskov.

**Način implementacije**
- Končne točke:
    - `GET /transactions`
    - `POST /transactions`
    - `GET /transactions/:id`
    - `PUT /transactions/:id`
    - `DELETE /transactions/:id`
    - `POST /transactions/parse` (za razčlenjevanje transakcij iz PDF izpiskov)
- Transakcije so povezane z računi, izpiski in po potrebi lokacijami.
- Če ne obstaja izpisek, kateremu bi spadala ta transakcija se ta ustvari samodejno ob dodajanju transakcije.

**Uporaba:**
- Uporabniki lahko preko spletnega vmesnika dodajajo, urejajo in brišejo transakcije
- Transakcijam lahko uporabniki dodelijo lokacije
- Prav tako se uporabi `parse`, ko se obravnavajo posamezne transakcije, ki so bile prepoznane iz PDF izpiskov

---

### 6. Upravljanje lokacij

Omogoča upravljanje uporabnikovih lokacij, ki so povezane s transakcijami.

**Način implementacije**
- Končne točke:
    - `GET /locations` (seznam lokacij)
    - `POST /locations` (ustvarjanje lokacije)
    - `GET /locations/:id` (prikaz lokacije)
    - `PUT /locations/:id` (posodobitev lokacije)
    - `DELETE /locations/:id` (izbris lokacije)
- Lokacije so povezane s transakcijami in uporabniki.

**Uporaba:**
- Uporabniki lahko ustvarijo, urejajo in brišejo lokacije preko spletnega vmesnika
- Ko ustvarijo lokacijo, se preveri, če že obstajajo transakcije z istim `identifier`-jem, in če so, se ta lokacija dodeli tem transakcijam

---

### 7. Geolokacijska iskanja
 
Omogoča iskanje lokacij na podlagi bližine ali znotraj določenega poligona.

**Način implementacije:**
- Končne točke:
    - `GET /locations/nearby`
    - `POST /locations/polygon`
- Uporablja geolokacijske poizvedbe na modelu `location`.
- Obe končni točki prejmeta določene parametre, kot so koordinate točk za poligon oziroma točka in polmer za iskanje lokacij v bližini.

**Uporaba:**
- Uporabniki lahko poiščejo lokacije v bližini določenih koordinat ali znotraj določenega poligona preko spletnega vmesnika na podstrani `Locations`

---

### 8. Statistika uporabnika

Ponuja statistiko o uporabnikovih računih, transakcijah in lokacijah.

**Način implementacije:**
- Končna točka:
    - `GET /users/:id/statistics`
- Strežnik združi potrebne podatke o prilivih/odlivih po računih, lokacijah in izpiskih, ter jih preoblikuje v bolj kompaktno obliko.
- Ti podatki se nato prikažejo na spletnem vmesniku, kjer jih lahko uporabnik tudi enostavno filtrira glede na časovno obdobje ali račun.

**Uporaba:**
- Uporabniki lahko dostopajo do svojih statističnih podatkov preko spletnega vmesnika na podstrani `Dashboard`
- Tam jih lahko tudi filtrirajo glede na neko časovno obdobje ali račun

---

### 9. Povezava z zunanjo storitvijo za prepoznavanje transakcij iz izpiskov

Omogoča nalaganje PDF izpiskov in avtomatsko prepoznavanje transakcij preko zunanje storitve.

**Način implementacije in uporaba:**
- Končna točka:
    - `POST /statements/upload` (nalaganje PDF izpiska, ta prejme razčlenjene podatke ter jih pretvori v transakcije - `transactions/parse`).
- Backend pošlje datoteko na zunanji strežnik (glej `PRINCIPI_URL` v `.env`).
- Prejete transakcije se obdelajo in samodejno shranijo v bazo, po tem ko so z njimi povežejo lokacije.

**Uporaba:**
- Uporabniki lahko naložijo bančni izpisek v PDF formatu preko spletnega vmesnika na podstrani `Accounts`
- Po tem so preusmerjeni na stran, ki kaže transakcije, ki imajo povezane lokacije in tiste, ki jih še nimajo.

---

### 10. Prikaz lokacij v obliki "Heatmap"

Omogoča vizualizacijo uporabnikovih lokacij na zemljevidu z uporabo "Heatmap" prikaza, kjer barva predstavlja koliko je uporabnik zapravil na tisti lokaciji.

**Način implementacije:**
- Uporablja knjižnico `react-google-maps/api` za prikaz zemljevida, na katerem nato nastavi `heatMapLayer`.
- Ta uporablja za prikaz podatke iz že filtriranih lokacij, ki so bile pridobljene iz baze podatkov.
- Filtriranje glede na časovno obdobje se izvede na uporabniškem vmesniku.

**Uporaba:**
- Uporabniki lahko na podstrani `Locations` prikažejo svoje lokacije na zemljevidu z uporabo "Heatmap" vizualizacije, tako da kliknejo na gumb `Show Heatmap`.
- Po tem se prikeže v levem zgornjem kotu zavihek, ki ima dva "slider"-ja, ki omogočata filtriranje prikazanih lokacij glede na časovno obdobje.