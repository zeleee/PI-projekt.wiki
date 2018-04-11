# Korisnička dokumentacija
## PharmaCure aplikacija

## Sadržaj
* [1. Uvod](#1-uvod)
  * [1.1 Korisnički podaci](#11-korisni%C4%8Dki-podaci)
  * [1.2 Prijava](#12prijava)
  * [1.3 Početni prikaz](#13-pocetni-prikaz)
* [2. Funkcionalnosti aplikacije](2-funkcionalnosti-aplikacije)
  * [2.1 Popis lijekova](#21-popis-lijekova)
    * [2.11.1 Pretraživanje lijekova](#211-pretra%C5%BEivanje)
    * [2.11.2 Unos novog lijeka](#212-unos-novog-lijeka)
    * [2.11.3 Promjena podataka o određenom lijeku](#213-promjena-podataka-o-odre%C4%91enom-lijeku)
  * [2.2 Prodaja lijekova](#22-prodaja-lijekova)
  * [2.3 Količina lijekova po poslovnicama](#23-koli%C4%8Dina-lijekova-po-poslovnicama)
  * [2.4 Nabava lijekova](#24-nabava-lijekova)
  * [2.5 Kreiraj narudžbu](#25-kreiraj-narud%C5%BEbu)
  * [2.6 Dostava lijekova](#26-dostava-lijekova)
  * [2.7 Dodavanje klijenta](#27-dodavanje-klijenta)
  * [2.8 Dodavanje poslovnice](#28-dodavanje-poslovnice)
  * [2.9 Dodavanje djelatnika](#29-dodavanje-djelatnika)
  * [2.10 Dodavanje recepata](#210-dodavanje-recepata)
  * [2.11 Rezervacija lijeka](#211-rezervacija-lijeka)
    * [2.11.1 Pretraga lijeka](#2111-pretraga-lijeka)
    * [2.11.2 Određena rezervacija](#2112-odre%C4%91ena-rezervacija)
    * [2.11.3 Odabir klijenta](#2113-odabir-klijenta)
    * [2.11.4 Odabir lijeka](#2114-odabir-lijeka)


### 1. Uvod

Projekt je započet u sklopu kolegija Programsko inženjerstvo. Cilj aplikacije je olakšanje korisnicima upravljanje ljekarnama.

#### 1.1 Korisnički podaci


**Korisničko ime Administrator: pero**

**Lozinka: pero123**

--------------------------------------------
**Korisničko ime Zaposlenik: LjekarnaAna**

**Lozinka: 123456Ana**

--------------------------------------------
#### 1.2 Prijava

Prilikom pokretanja aplikacije pokreće se početna forma koja zahtijeva unos korisničkog imena i lozinke.
Ukoliko se upiše pogrešno korisničko ime ili lozinka, pojavi se poruka o grešci. 

![kor_login](https://github.com/foivz/r17003/blob/master/Slike/kor_login.png)

#### 1.3 Početni prikaz

Ukoliko je unos dobar, otvara se izbornik forma dok se prethodna forma za prijavu zatvara. Pritiskom na gumb odjava vraćamo se na početnu formu "prijava". Osim gumba za odjavu na formi "izbornik" imamo ostale gumbe preko kojih pristupamo funkcionalnostima aplikacije.

![kor_main](https://github.com/foivz/r17003/blob/master/Slike/kor_main.png)

## 2. Funkcionalnosti aplikacije

#### 2.1 Popis lijekova

Pritiskom na gumb u iborniku "Popis lijekova" otvara se forma sa svim lijekovima u našoj bazi podataka. Pritiskom na gumb "Povratak" vraćamo se na prethodno otvoreni izbornik. Pritiskom na gumb "Pretraži" može se pretraživati baza lijekova. Moguće je dodati i novi lijek ili promijeniti podatke o postojećem lijeku.

![](https://github.com/foivz/r17003/blob/master/Slike/kor_lijekovi_popis.png?raw=true)

##### 2.1.1 Pretraživanje

Lijekovi se mogu pretraživati prema ID-u ili nazivu (potrebno je pritisnuti gumb "Pretraži"), no obavezno je nešto upisati u tekst pretrage inače će biti prikazana greška unosa. Greška unosa se još može javiti ukoliko odaberemo ID za pretragu te upišemo neko slovo jer ID je brojčana vrijednost stoga je potrebno upisivati isključivo brojke.

![](https://github.com/foivz/r17003/blob/master/Slike/kor_lijekovi_pretraga.png?raw=true)

##### 2.1.2 Unos novog lijeka

Ukoliko je odabrana mogućnost unos novog lijeka tada nam se otvara forma koju trebamo ispuniti podacima te ukoliko smo sve ispravno popunili tada možemo klikom na "Spremi" unijeti novi lijek u bazu podataka.

![](https://github.com/foivz/r17003/blob/master/Slike/kor_lijekovi_novi.png?raw=true)

##### 2.1.3 Promjena podataka o određenom lijeku

U ovom načinu rada možemo mijenjati određene podatke o lijeku.

![](https://github.com/foivz/r17003/blob/master/Slike/kor_lijekovi_odredeni.png?raw=true)

#### 2.2 Prodaja lijekova

Prvo što ovdje moramo napraviti je unijeti ID Korisnika. Nakon toga nam se ispisuju svi artikli koje on ima u košarici za prodaju, ukoliko ima takvih, ukoliko ne Košarica se ispiše prazna. Ovdje također možemo i dodati novi račun (koji može biti košarica za dostavu i košarica za prodaju). Lijek možemo dodati na dva načina, kao lijek s recepta ili bilo koji lijek iz baze s punom cijenom. Lijek s recepta dodajemo jedan po jedan ili sve sa popisa s desne strane, dok za bilo koji lijek upisujemo količinu, odaberemo lijek iz padajućeg izbornika te stisnemo tipku dodaj. Svaki puta kada se stanje u košarici promijeni računa se cijena, koja je prikazana u donjem desnom kutu. U cijenu je automatski uračunat i popust koji imaju lijekovi uzeti preko recepta. Pritiskom na tipku Povratak vraćamo se na glavni prozor.

![kor_prodaja](https://github.com/foivz/r17003/blob/master/Slike/kor_prodaja.png)

#### 2.3 Količina lijekova po poslovnicama

Forma koji nam služi za pregled količine lijekova. Pritiskom na gumb "Povratak" vraćamo se na izbornik. Odabirom naziva poslovnice te naziva lijeka možemo u obliku izvještaja te grafa vidjeti zalihe lijekova po poslovnicama.

![Početni prikaz forme](https://github.com/foivz/r17003/blob/master/Slike/kor_kolicina_2.png?raw=true)

![Prikaz forme prilikom odabira poslovnice i lijeka](https://github.com/foivz/r17003/blob/master/Slike/kor_kolicina3.png?raw=true)

#### 2.4 Nabava lijekova

Pritiskom na gumb "Nabava lijekova" otvara se forma koja prikazuje sve dostupne lijekove poslovnice korisnika koji je prijavljen u aplikaciju te lijekove koje treba naručiti, odnosno onih kojih ima manje od 10.

![kor_pregled_Lijekova_poslovnice](https://github.com/foivz/r17003/blob/master/Slike/kor_pregled_lijekova_poslovnice.png)

#### 2.5 Kreiraj narudžbu

Pritiskom na gumb "Napravi narudžbu" se otvara forma gdje se dodaju lijekovi u 'košaricu' odnosno narudžbu. Pritiskom na gumb Dodaj lijek se dodaje novi lijek u košaricu te je potrebno upisati željenu količinu za svaki koji se dodaje inače će se prikazati poruka greške. Svakim upisom nove količine se automatski ažurira ukupna cijena narudžbe te se prikazuje na ekranu. Na kraju je potrebno pritisnuti gumb Pošalji narudžbu te se automatski ažuriraju količine naručenih lijekova za poslovnicu.

![kor_dodavanje_lijekova_u_narudzbu](https://github.com/foivz/r17003/blob/master/Slike/kor_dodavanje_lijekova_u_narudzbu.png)

#### 2.6 Dostava lijekova
Pritiskom tipke Dostava Lijekova otvara se prozor, na oku sličan prozoru za prodaju lijekova. Razlika se nalazi u tipu košarice, odnosno razlika je u tome što se na ovom prozoru radi sa košaricom za dostavu. Sami rad je sličan kao i rad sa Prodajom (pročitati iznad). Pritiskom na tipku Povratak vraćamo se na glavni prozor.
![kor_dostava](https://github.com/foivz/r17003/blob/master/Slike/kor_dostava_lijekova.png)

#### 2.7 Dodavanje klijenta

Pritiskom na tipku "Dodaj klijenta" otvara se prozor koji na sebi ima s lijeve strane polja teksta za dodavanje klijenta i tipke za spremanje i brisanje. s Desne strane prozora nalazi se popis svih klijenata. Pritiskom na tipku povratak vraćamo se na glavni prozor.
![kor_dodavanje_klijenata](https://github.com/foivz/r17003/blob/master/Slike/kor_dodavanje_klijenta.png)

#### 2.8 Dodavanje poslovnice

Pritiskom na tipku dodaj poslovnicu otvara se novi prozor. Na prozoru vidimo pregled svih poslovnica, moguće je dodavanje novih te brisanje i ažuriranje postojećih. 
![kor_pregled_poslovnica](https://github.com/foivz/r17003/blob/master/Slike/kor_pregled_poslovnica.png)

Pritiskom na gumb Dodaj otvara se forma za unos podataka o novoj poslovnici. Potrebno je popuniti polja naziv, država, grad, ulica i broj i pritisnuti gumb Spremi promjene. U slučaju ne ispravnog unosa prikazuje se poruka greške. U slučaju odustajanja od unosa, pritisak na gumb Povratak vraća na pregled poslovnica.

![kor_dodavanje_poslovnice](https://github.com/foivz/r17003/blob/master/Slike/kor_dodavanje_poslovnica.png)

Odabirom poslovnice iz tablice i pritiskom na gumb Ažuriraj otvara se forma za ažuriranje. Na formi su prikazani podaci poslovnice koja se treba ažurirati. Pritiskom na gumb Spremi promjene se zatvara forma, a promjena je odmah vidljiva u prikazu svih poslovnica.
![kor_azriranje_poslovnice](https://github.com/foivz/r17003/blob/master/Slike/kor_azuriranje_izabrane_poslovnice.png)

#### 2.9 Dodavanje djelatnika

Odlaskom na prozor Dodavanja zaposlenika vidimo sličan raspored. Pritiskom na gumb Dodaj Zaposlenika otvara se pregled svih zaposlenika. Osim pregleda zaposlenika  moguće je dodati novog te ažurirati ili izbrisati odabranog zaposlenika iz tablice.
![kor_pregled_zaposlenika](https://github.com/foivz/r17003/blob/master/Slike/kor_pregled_zaposlenika.png)

Odlaskom na dodavanje otvara se forma sa slike ispod. Unose se sljedeći podaci: korisničko ime,lozinka i odabire se naziv poslovnice iz padajućeg izbornika. Mora se unijeti svaki podatak i pritisnuti gumb Spremi promjene, inače se pojavljuje poruka greške. Pritisak na gumb Povratak zatvara unos zaposlenika i vraća prethodni prikaz svih zaposlenika.
![kor_dodavanje_zaposlenika](https://github.com/foivz/r17003/blob/master/Slike/kor_dodavanje_zaposlenika.png)

Odabirom željenog zaposlenika u tablici i pritiskom na gumb Ažuriraj otvara se forma za ažuriranje. Na formi su prikazani podaci zaposlenika koji se treba ažurirati. Pritiskom na gumb Spremi promjene se zatvara forma, a promjena je odmah vidljiva u prikazu svih zaposlenika.
![kor_azuriranje_zaposlenika](https://github.com/foivz/r17003/blob/master/Slike/kor_azuriranje_izabranog_zaposlenika.png)

#### 2.10 Dodavanje recepata

Odlaskom na Dodavanje Recepta sa Glavnog prozora otvara se novi prozor. Prvo mora unijeti ID Korisnika. Nakon toga s lijeve strane ima popis lijekova koje može propisati tom klijentu. Ispod u padajućem izborniku vidi sva osiguranja koja su omogućena klijentu za odabrani lijek. Pritiskom na tipku Povratak Vraća se na Glavni Prozor.
![kor_dodavanje_recepta](https://github.com/foivz/r17003/blob/master/Slike/kor_dodavanje_recepata.png)

Pritiskom na tipku Dodaj odlazimo na prozor dodavanja osiguranja određenom lijeku. S lijeve strane vidimo sve Lijekove, a s desne Popis svih lijekova i osiguranja za te lijekove. Ispod u Padajućem izborniku odabiremo osiguranja koja odabrani lijek lijevo nema. Pritiskom na tipku Dodaj dodajemo odabrane vrijednosti, dok s tipkom Obrisi Brisemo lijekove i osiguranja iz desne tablice.
![kor_dodavanje_osiguranja](https://github.com/foivz/r17003/blob/master/Slike/kor_dodavanje_osiguranja.png)

#### 2.11 Rezervacija lijeka 

Zadnja funkcionalnost jest dodavanje rezervacije lijeka za određenog klijenta. Na formi imamo prikaz popisa svih dostupnih rezervacija (onih nearhiviranih) te imamo mogućnost dodavanja nove rezervacije (gumb "Dodaj rezervaciju") ili izmjene podataka o postojećoj rezervaciji (gumb "Izmijeni podatke"). Pritiskom na "povratak" vraćamo se u prozor za odabir ostalih funkcionalnosti, a pritiskom na gumb "izlaz" izlazimo iz aplikacije. Pritiskom na gumb "Arhiviraj" stavljamo rezervaciju pod zastaru te nam se ona više neće pojavljivati u popisu.

Mogućnosti funkcionalnosti "Rezervacija"
![](https://github.com/foivz/r17003/blob/master/Slike/kor_rezervacija.png?raw=true)

##### 2.11.1 Pretraživanje

Rezervacije se mogu pretraživati prema ID-u ili nazivu klijenta (potrebno je pritisnuti gumb "Pretraži"), no obavezno je nešto upisati u tekst pretrage inače će biti prikazana greška unosa. Greška unosa se još može javiti ukoliko odaberemo ID za pretragu te upišemo neko slovo jer ID je brojčana vrijednost stoga je potrebno upisivati isključivo brojke.

![](https://github.com/foivz/r17003/blob/master/Slike/kor_rezervacija_pretraga.png?raw=true)

Prikaz greške ukoliko je tekst pretrage prazan.
![](https://github.com/foivz/r17003/blob/master/Slike/kor_rezervacija_greska.png)

##### 2.11.2 Određena rezervacija

Forma ima 2 načina rada, ukoliko je odabrana neka rezervacija ili ukoliko je odabrana nova rezervacija. U formi su omogućene mogućnosti: odabir klijenta (gumb "...", pokraj "Ime i prezime klijenta"), dodavanje lijeka (gumb "Dodaj lijek") i brisanje lijeka (gumb "Obrisi lijek") iz određene rezervacije..

![](https://github.com/foivz/r17003/blob/master/Slike/kor_rezervacija_odredjena.png?raw=true)

##### 2.11.3 Odabir klijenta

Kod odabira lijeka ugrađena je mogućnost odabira te pretraživanja određenog klijenta prema ID-u ili nazivu. Pritiskom na gumb "Odaberi klijenta" se klijent odabere te se tada ponovno otvara forma za prikaz određene rezervacije.

![](https://github.com/foivz/r17003/blob/master/Slike/kor_rezervacija_klijent.png?raw=true)

##### 2.11.4 Odabir lijeka

Kod odabira lijeka potrebno je upisati količinu lijeka koji se želi rezervirati, ukoliko je unos prazan javlja se greška unosa. Ukoliko se izbor lijeka želi pospremiti u bazu podataka odaberemo gumb "Spremi", a u suprotnom "Odustani".

![](https://github.com/foivz/r17003/blob/master/Slike/kor_rezervacija_lijek.png?raw=true)

-------------------------------------------------------------------------
-------------------------------------------------------------------------
**Marina Bulić** je opisala i dodala slike za funkcionalnosti: Prikaz lijekova, Nabava Lijekova, Dodaj Poslovnicu i Dodaj Zaposlenika.

**Krešimir Zelenika** je opisao i dodao slike za funkcionalnosti: Prodaja Lijekova, Dostava Lijekova, Dodaj Klijenta i Dodaj Recept.

**Danijel Pintarić** je opisao  i dodao slike za funkcionalnosti: Rezervacija lijeka za određenog klijenta, pregled količine lijekova po poslovnicama te popis lijekova.