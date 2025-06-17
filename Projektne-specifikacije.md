## 1. Namen projekta

Namen našega projekta je razviti aplikacijo za **avtomatsko spremljanje osebnih financ**, ki odpravi potrebo po ročnem vnašanju podatkov o posameznih transakcijah.

#### 1.1 Ciljne skupine uporabnikov:

- Osebe, ki imajo na eni izmed podprtih bank odprt račun

#### 1.2 Najpogostejši problemi uporabnikov

- Ročno vnašanje datumov, krajev, zneskov za posamezne transakcije, ki je *zamudno in naporno*  
- Pozabljanje vnosa posameznih transakcij, ki vodi do nekonsistentnih podatkov
- Nepregledni ali sploh neobstoječi mesečni pregledi  
- Nezmožnost hitrega vpogleda v uporabnikove lokacije in njihove transakcije
- Nezmožnost vpogleda v zgodovino transakcij glede na določen mesec ali leto

## 2. Opis rešitve

Naša rešitev je **aplikacija**, ki omogoča:

- Samodejno obdelavo bančnih izpiskov (razpoznavanje transakcij iz *PDF*)
  - To močno pospeši in delno avtomatizira vnašanje podatkov
- Avtomatska povezava transakcij z lokacijami prek **Google Maps API**
  - To omogoča lepši vpogled v to kam uporabnik plačuje oziroma od kot dobi denar
- Intuitiven uporabniški vmesnik za urejanje in vpogled v podatke
  - Omogoča uporabniku boljši vpogled z naprednim filtriranjem podatkov
- Prikaz podatkov z uporabo grafov in implementacija filtriranja glede na mesec ali leto
  - To omogoči prikaz porabe v preteklosti glede na neko obdobje
- Prikaz lokacij in porabe pri njih na zemljevidu
  - Interaktivno prikaže porabo na še en način

## 3. Funkcionalne zahteve projekta

### 3.1 Ključne funkcionalnosti

#### 3.1.1 Uvoz in obdelava bančnih izpiskov (PDF)
- Uporabnik lahko naloži PDF izpisek, iz katerega se transakcije avtomatsko razpoznajo.
- Sistem preveri, da transakcije niso podvojene in jih poveže z primerno lokacijo, nakar jih shrani v podatkovno bazo.

#### 3.1.2 Povezava transakcij z lokacijami
- Vse novo ustvarjene lokacije morajo biti povezane z lokacijo, kar lahko uporabnik stori ročno ali pa se zgodi avtomatsko med razpoznavanjem zapiska.
- Če sistem sistem pri razpoznavanju transakcije ne prepozna lokacije, se ta shrani kot neznano. Nato lahko uporabnik z uporabo Google Maps API z klikom na eden gumb ročno doda novo, ki se nato dodeli vsem uporabnikovim lokacijam z istim identifier-jem.

#### 3.1.3 Prikaz porabe in analitike
- Aplikacija omogoča vizualni prikaz porabe, filtrirane po različnih kriterijih:
  - po lokacijah,
  - po računih,
  - skozi čas (mesečno, letno).

#### 3.1.4 Upravljanje z lokacijami, transakcijami in računi
- Uporabnik lahko ročno doda, ureja ali odstrani lokacije, transakcije in račune.
- Spremembe se takoj odražajo v prikazani analitiki in na ostalih podstraneh.

#### 3.1.5 Prijava in uporabniški računi
- Uporabnik se lahko registrira in prijavi, pri čemer more izbrati unikatno uporabniško ime in email.
- V svojem profilu lahko ureja vse svoje podatke, spremeni profilno sliko in geslo

### 3.2 Sistemske zahteve

#### 3.2.1 Strojna oprema za server
- Minimalno: 1 jedrni CPU, 2 GB RAM
- Priporočeno: 4 jedrni CPU, 16 GB RAM

#### 3.2.2 Programska oprema
Vse kar potrebuje server da zažene našo aplikacijo je naložen `Docker`, saj se vse kar naš projekt potrebuje dobi preko njega.

Če želi uporabnik aplikacijo pognati brez `Dockerja`, mora imeti nameščeno sledečo programsko opremo:
- **[Node.js](https://nodejs.org/en/download/)**
- **[JDK 21](https://www.oracle.com/java/technologies/javase/jdk21-archive-downloads.html)** (za backend pri principih)
- **[MongoDB](https://www.mongodb.com/try/download/community)** (za shranjevanje podatkov)
- **[Git](https://git-scm.com/downloads)** (za kloniranje repozitorija)

#### 3.2.3 Zunanji vmesniki
- **[Google Maps API](https://developers.google.com/maps/documentation/javascript/place)** – za povezovanje transakcij z lokacijami
- **[ExchangeRate-API](https://www.exchangerate-api.com)** – za dostop do menjalnih tečajev valut

#### 3.2.4 Varnostne zahteve
- Uporaba JWT za avtentikacijo
- Šifriranje gesel