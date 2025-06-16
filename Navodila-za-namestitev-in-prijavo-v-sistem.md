## Uporabniki

Uporabniki lahko aplikacijo začnejo uporabljati tako, da gredo na spletno stran naše aplikacije, nakar kliknejo gumb Sign Up

![Sign Up Gumb](images/sign-up-button.png)

To jih preusmeri na stran za registracijo, kjer morajo vnesti svoje podatke, kot so uporabniško ime, ime, priimek in datum rojstva. Pravtako imajo možnost, da vnesejo svoj `identifier`, ki ga dobijo iz svojih izpiskov. 

Ta je potreben za pravilno delovanje samodejnega razpoznavanja tranzakcij iz izpiskov, ampak ni obvezen, saj lahko brez njega uporabniki še vedno ročno vnašajo podatke.

Prav tako morajo vnesti geslo, ter ga še enkrat potrditi. 

Po uspešni registraciji so preusmerjeni na `Dashboard`, če pa se pojavi napaka, se prikaže sporočilo in uporabnik ostane na strani za registracijo, da lahko popravi napake.

#### Povzetek
- Dostop do spletne strani preko linka
- Klik na gumb Sign Up
- Izpolnitev obrazca za registracijo
- Potrditev registracije

![Registracija](images/registration.png)

## Razvijalci

Razvijalci lahko aplikacijo v celoti preizkusimo tako, da si naložimo `Docker` in zaženemo `docker-compose up` v mapi projekta.

Če pa jo želimo pognati brez `Dockerja`, lahko sledimo spodnjim navodilom:

1. Namestimo si `Node.js`, `npm` in `JDK 21`.
2. Kloniramo repozitorija za [spletno aplikacijo](https://github.com/KaputProject/spletno) in [razpoznavalnik](https://github.com/KaputProject/principi) (Principi programskih jezikov)

Najprej zaženemo server za razpoznavalnik:
- Odpremo repozitorij `principi` v Intellij IDEA
- Kopiramo datoteko `.env.example` v `.env` in izpolnimo prazna polja
- Navigiramo do datoteke `src/main/kotlin/Main.kt`
- Kliknemo `Run Current File`.

Nato še spletna aplikacija:
- Odpremo repozitorij `spletno` v JetBrains WebStorm
- Sledimo naslednjim korakom (v 2 različnih terminalih):
```bash
cd backend
# Kopiramo datoteko `.env.example` v `.env` izpolnimo prazna polja

npm install

npm run dev
```

```bash
cd frontend
# Kopiramo datoteko `.env.example` v `.env` izpolnimo prazna polja

npm install

npm start
```
