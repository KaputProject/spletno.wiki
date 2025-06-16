## Namen projekta

Namen našega projekta je razviti aplikacijo za **avtomatsko spremljanje osebnih financ**, ki odpravi potrebo po ročnem vnašanju podatkov o posameznih transakcijah.

#### Ciljne skupine uporabnikov:

- Osebe, ki imajo na eni izmed podprtih bank odprt račun

#### Najpogostejši problemi uporabnikov

- Ročno vnašanje datumov, krajev, zneskov za posamezne transakcije, ki je *zamudno in naporno*  
- Pozabljanje vnosa posameznih transakcij, ki vodi do nekonsistentnih podatkov
- Nepregledni ali sploh neobstoječi mesečni pregledi  
- Nezmožnost hitrega vpogleda v porabniške vzorce in lokacije
- Nezmožnost vpogleda v zgodovino transakcij glede na določen mesec ali leto

## Opis rešitve

Naša rešitev je **aplikacija**, ki omogoča:

- Samodejno obdelavo bančnih izpiskov (razpoznavanje transakcij iz *PDF*)
  - To močno pospeši in delno avtomatizira vnašanje podatkov
- Povezavo transakcij z lokacijami prek **Google Maps API**
  - h
- Intuitiven uporabniški vmesnik za **urejanje in pregled podatkov**

Sistem omogoča uporabniku boljši nadzor nad svojimi **porabniškimi navadami** ter lažje sprejemanje **finančnih odločitev**.

### Glavne značilnosti

- Samodejna ekstrakcija transakcij iz PDF  
- Pametna identifikacija lokacij iz transakcij  
- Hiter in enostaven pregled nad stroški po lokacijah, kategorijah in času  

## Funkcionalne zahteve

### Ključne funkcionalnosti

- Nalaganje PDF izpiskov  
- Samodejna analiza transakcij in identifikacija lokacij  
- Možnost dodajanja ali urejanja lokacij  
- Vizualizacija porabe (časovne in prostorske analize)  
- Sistem opozoril za nenavadne vzorce porabe  

### Sistemske zahteve

- Podpora za obdelavo PDF datotek  
- API povezljivost z Google Maps  
- Backend podprt z relacijsko bazo (npr. **PostgreSQL**)  
- Web UI (npr. **ReactJS** ali podobno)  
- GitLab integracija za CI/CD in upravljanje zadev  
