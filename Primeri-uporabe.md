Pri vseh primerih uporabe je predpostavljeno, da ste že prijavljeni v spletno aplikacijo.

## 1. Prilagoditev statistike glede na račun ali časovno obdobje

Pomemben del aplikacije je vpogled v uporabnikovo statistiko. Ta se privzeto prikaže združena za vse podatke skupaj, ampak se lahko prilagodi glede na 2 kriterija, račun in časovno obdobje.

### 1.1 Koraki izvedbe
* V navigacijskem stolpcu na levi strani kliknite na `Dashboard`.
* V desnem zgornjem kotu izberite željen račun in časovno obdobje.

Takoj po izbiri se statistika avtomatsko prilagodi in prikaže le podatke, ki ustrezajo izbranim kriterijem.

### 1.2 Rezultat

Pred izbiro:
![Pred izbiro](images/dashboard-before-selection.png)

Po izbiri:
![Po izbiri](images/dashboard-after-selection.png)

## 2. Nalaganje bančnega izpiska za avtomatsko razpoznavanje transakcij

Uporabnik lahko naloži bančni izpisek v PDF formatu, ki ga aplikacija samodejno obdela in razpozna transakcije, katerim avtomatsko dodeli uporabnikove že znane lokacije, kjer je to mogoče.

### 2.1 Koraki izvedbe
* V navigacijskem stolpcu na levi strani kliknite na `Accounts`, in kliknite na račun, za katerega nalagate izpisek.
* Kliknite na gumb `Upload PDF`, ki se nahaja desno od napisa `Statements`.
![Upload PDF Gumb](images/upload-pdf-button.png)

* Izberite PDF datoteko, ki jo želite naložiti, in kliknite `Upload`.

### 2.2 Rezultat
Po uspešnem nalaganju se prepoznane transakcije prikažejo v dveh stolpcih, v levem so tisti z znanimi lokacijami, v desnem pa tiste brez.
![Rezultat nalaganja](images/parsed-transactions.png)

## 3. Dodajanje lokacije k transakciji prepoznani iz PDF izpiska

Ker je na vsakem uporabnikovem izpisku skoraj zagotovo neka, prej še ne znana lokacija, lahko to uporabnik doda z samo nekaj kliki. Ta lokacija se nato dodeli vsem transakcijam z istim `identifier`-jer, kar poskrbi da se lokacija dodeli tudi ostalim transakcijam, ki so bile prepoznane prej.

### 3.1 Koraki izvedbe
* V navigacijskem stolpcu na levi strani kliknite na `Transaction`, in kliknite na transakcijo, kateri želite dodeliti lokacijo.
* Kliknite na gumb `Create a new Location from "identifier"`, ki se nahaja pod napisom `Location unknown`.
![Create Location Gumb](images/create-location-button.png)
* Izberite lokacijo na zemljevidu ali z vnosom naslova in po želji uredite ostala polja, kot so ime in opis lokacije.
![Create Location Form](images/create-location-form.png)
* Kliknite na gumb `Create Location`, da shranite novo lokacijo.

### 3.2 Rezultat

Po uspešnem dodajanju lokacije transakciji smo preusmerjeni na stran o podrobnostih lokacije, kjer lahko vidimo vse transakcije, ki so bile na novo povezane z njo.
![Rezultat dodajanja lokacije](images/location-details.png)