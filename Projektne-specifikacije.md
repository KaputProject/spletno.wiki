# Namen projekta

Namen našega projekta je razviti **moderno aplikacijo za spremljanje osebnih financ**, ki odpravi potrebo po ročnem vnašanju podatkov iz bančnih izpiskov.  
**Ciljna skupina** so posamezniki, ki si želijo boljši vpogled v lastno porabo, brez vsakodnevnega napora.

## Najpogostejši problemi uporabnikov

- Ročno vnašanje datumov, krajev, zneskov – *zamudno in naporno*  
- Nepravilnosti zaradi nesistematičnega sledenja  
- Nepregledni ali sploh neobstoječi mesečni pregledi  
- Nezmožnost hitrega vpogleda v porabniške vzorce in lokacije  

---

## 1.2 Opis rešitve

Naša rešitev je **aplikacija**, ki omogoča:

- Samodejno obdelavo bančnih izpiskov (*PDF*)
- Povezavo transakcij z lokacijami prek **Google Maps API**
- Intuitiven uporabniški vmesnik za **urejanje in pregled podatkov**

Sistem omogoča uporabniku boljši nadzor nad svojimi **porabniškimi navadami** ter lažje sprejemanje **finančnih odločitev**.

### Glavne značilnosti

- Samodejna ekstrakcija transakcij iz PDF  
- Pametna identifikacija lokacij iz transakcij  
- Hiter in enostaven pregled nad stroški po lokacijah, kategorijah in času  

---

## 1.3 Funkcionalne zahteve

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
