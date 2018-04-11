# Tehnička dokumentacija
## PharmaCure aplikacija

Tim r17003.

Marina Bulić, 43347/14-R

Danijel Pintarić, 41880/13-R

Krešimir Zelenika, 41249/12-R


### Sadržaj

* [1. Uvod](1-uvod---autor-kre%C5%A1imir-zelenika)
  * [1.1 Zahtjevi aplikacije](#11-zahtjevi-aplikacije)
  * [1.2 Svrha](#12-svrha---autor-kre%C5%A1imir-zelenika)
  * [1.3 Opseg](#13-opseg---autor-kre%C5%A1imir-zelenika)
  * [1.4 Definicija, akronimi i kratice](#14-definicije-akronimi-i-kratice---autor-kre%C5%A1imir-zelenika)
  * [1.5 Potrebni alati](#15-potrebni-alati---autor-kre%C5%A1imir-zelenika)
  * [1.6 Reference](#16-reference---autor-kre%C5%A1imir-zelenika)
  * [1.7 Opis Aplikacije](#17-opis-aplikacije---autor-kre%C5%A1imir-zelenika)
     * [1.7.1 Perspektiva proizvoda](#171-perspektiva-proizvoda---autor-kre%C5%A1imir-zelenika)
     * [1.7.2 Funkcionalnosti Aplikacije](#172-funkcionalnosti-aplikacije#172-funkcionalnosti-aplikacije---autor-marina-buli%C4%87-kre%C5%A1imir-zelenika)
     * [1.7.3 Korisnički zahtjevi](#173-korisni%C4%8Dki-zahtjevi#172-funkcionalnosti-aplikacije---autor-marina-buli%C4%87-kre%C5%A1imir-zelenika)
     * [1.7.4 Ograničenja](#174-ograni%C4%8Denja---autor-marina-buli%C4%87)
  * [1.8 Specifični zahtjevi](#18-specifi%C4%8Cni-zahtjevi)
     * [1.8.1 Zaposlenik](#181-zaposlenik---autor-marina-buli%C4%87-kre%C5%A1imir-zelenika)
     * [1.8.2 Administrator](#181-administrator---autor-marina-buli%C4%87-kre%C5%A1imir-zelenika)
  * [1.9 Nefunkcionalni Zahtjevi](#19-nefunkcionalni-zahtjevi)
     * [1.9.1 Korisničko sučelje](#191-korisni%C4%8Dko-su%C4%8Delje---autor-marina-buli%C4%87)
     * [1.9.2 Upotrebljivost](#192-upotrebljivost---autor-marina-buli%C4%87)
* [2. Opis Dizajna Sustava](#2-opis-dizajna-sustava)
  * [2.1 Arhitektura aplikacije](#21-arhitektura-aplikacije---autor-marina-buli%C4%87-kre%C5%A1imir-zelenika)
  * [2.2 Dijagram Slučajeva Korištenja](#22-dijagram-slu%C4%8Dajeva-kori%C5%A1tenja---autor-kre%C5%A1imir-zelenika)
  * [2.3 Dijagram Aktivnosti](#23-dijagram-aktivnosti----autor-marina-buli%C4%87)
     * [2.3.1 Nabava lijekova za određenu poslovnicu](#231-nabava-lijekova-za-odre%C4%91enu-poslovnicu---autor-marina-buli%C4%87)
     * [2.3.2 Prodaja Lijekova](#232-prodaja-lijekova---autor-kre%C5%A1imir-zelenika)
     * [2.3.3 Rezervacija Lijekova za određenog klijenta](#233-rezervacija-lijekova-za-odre%C4%91enu-poslovnicu---autor-danijel-pintari%C4%87)
  * [2.4 Dijagram Slijeda](#24-dijagram-slijeda---autor-marina-buli%C4%87)
     * [2.4.1 Nabava lijekova za određenu poslovnicu](#241-nabava-lijekova-za-odre%C4%91enu-poslovnicu---autor-marina-buli%C4%87)
     * [2.4.2 Prodaja Lijekova](#242-prodaja-lijekova---autor-kre%C5%A1imir-zelenika)
     * [2.4.3 Rezervacija Lijekova za određenog klijenta](#243--rezervacija-lijekova-za-odre%C4%91enog-klijenta---autor-danijel-pintari%C4%87)
  * [2.5 Era Model](#25-era-model---autor-marina-buli%C4%87-kre%C5%A1imir-zelenika-danijel-pintari%C4%87)
     * [2.5.1 Ograničenja](#251-ograni%C4%8Denja---autor-marina-buli%C4%87-kre%C5%A1imir-zelenika)
       * [2.5.1.1 Trigger 1](#2511-triger-1---autor-marina-buli%C4%87)
       * [2.5.1.2 Trigger 2](#251-ograni%C4%8Denja---autor-kre%C5%A1imir-zelenika)
  * [2.6 Dijagram Klasa](#26-dijagram-klasa---autor-marina-buli%C4%87-kre%C5%A1imir-zelenika-danijel-pintari%C4%87)
* [3. Ostali Artefakti](#3-ostali-artefakti---autor-marina-buli%C4%87-kre%C5%A1imir-zelenika)
  * [3.1 Sposobnost Dorade](#31-sposobnost-dorade)
  * [3.2 Sigurnost](#33-sigurnost)
  * [3.3 Prenosivost](#33-prenosivost)
* [4. Testovi](#4-testovi---autor-danijel-pintari%C4%87)



## 1. Uvod - Autor: Krešimir Zelenika
Projekt smo započeli u sklopu kolegija Programsko inženjerstvo. Cilj aplikacije je olakšanje korisnicima upravljanje ljekarnama. Ovaj dokument prikazuje tehničku dokumentaciju projekta PharmaCure. Ovo poglavlje osmišljeno je kako bi dalo dalo uvid i pregled specifikacija softverskih zahtjeva. Pri tome smo koristili IEEE Std 830-1998.

Tehnička dokumentacija se sastoji od:

-Specifikacija zahtjeva

-Dijagram slučajeva korištenja (Use Case)

-Dijagram aktivnosti (Activity)

-Dijagram slijeda (Sequence)

-Dijagram klasa (Class)

-ERA model baze podataka

#### 1.1 Zahtjevi aplikacije
-Računalo
-Windows 7, Windows 8, 8.1, Windows 10,
-Intel Pentium or higher,
-RAM: 2GB,
-Internet.

#### 1.2 Svrha - Autor: Krešimir Zelenika
Svrha ovog dokumenta je detaljan opis konkretnih softverskih problema koje je potrebno riješiti da bi se poslovni proces mogao odvijati bez problema. Softverski zahtjevi navedeni u poglavlju će se odnositi na program „PharmaCure“. Specifikacija zahtjeva je namijenjena svim korisnicima i razvojnom timu.


#### 1.3 Opseg - Autor: Marina Bulić, Krešimir Zelenika
PharmaCure je aplikacija namijenjena za upravljanje ljekarnama. Cilj je pomoći u svakodnevnom funkcioniranju ljekarni, pregledu recepata, lijekova, te prava koja određeni pacijenti imaju. Da bi se pristupilo funkcionalnostima aplikacije potrebno se prvo prijaviti, odnosno registrirati kao korisnik. Nakon prijave, otvaraju se mogućnosti Prodaje, Nabave, Pregleda popisa, Pregleda količine i Dostave lijekova, uz to ima i dodavanje zaposlenika, recepata i poslovnica. Aplikacija zahtijeva internetsku vezu kako bi uspostavila vezu s bazom podataka. Pritiskom na F1 prikazuje se opcija "Pomoć".


#### 1.4 Definicije, akronimi i kratice - Autor: Krešimir Zelenika
**Pojam:	Definicija**

Zaposlenik:	Osoba koja pristupa sustavu kroz registraciju (preko administratora), odnosno prijavu

Administrator:     Osoba koja ima sve funkcionalnosti naše aplikacije. (Dodavanje Zaposlenika, pacijenata i recepata)

Modul za bazu podataka:       Prikazuje nam .dll datoteku DBCon koja nam služi za komuniksciju sa bazom podataka.

#### 1.5 Potrebni alati - Autor: Krešimir Zelenika
Za izradu ovog projekta potrebni su nam sljedeći alati:

•	Visual Paradigm Community Edition

•	Microsoft Visual Studio 2015 Community Edition

•	Microsoft SQL Server 2014

•	Microsoft Word 2016


#### 1.6 Reference - Autor: Krešimir Zelenika
IEEE Software Engineering Standards Committee, "IEEE Std 830-1998", IEEE Recommended Practice for Software Requirements Specifications”, October 20, 1998.

HZZO Lista lijekova.


#### 1.7 OPIS APLIKACIJE - Autor: Krešimir Zelenika

U ovom poglavlju se opisuju bitni faktori aplikacije i njeni zahtjevi.


##### 1.7.1 Perspektiva proizvoda - Autor: Krešimir Zelenika
Sustav odnosno aplikacija sastoji se od dva dijela, baze podataka i funkcionalnosti koje omogućuju rad nad bazom. Baza podataka nije lokalna već online, na serveru. Tokom svog rada aplikacija izmjenjuje podatke ili ih kreira.


###### 1.7.2 Funkcionalnosti aplikacije - Autor: Marina Bulić, Krešimir Zelenika
  1. Prijava, dodavanje, brisanje i ažuriranje zaposlenika, dodaja ljekarne – Marina Bulić
  2. Prodaja lijekova, dodavanje recepata – Krešimir Zelenika
  3. Nabava lijekova za određenu poslovnicu– Marina Bulić
  4. Pregled količine lijekova po poslovnicama i dodavanje lijekova– Danijel Pintarić
  5. Dostava lijekova na klijentovu adresu – Krešimir Zelenika
  6. Rezervacija lijekova za određenog klijenta– Danijel Pintarić

Napomena: Dodavanje lijekova je prebačeno sa Prodaje lijekova na Pregled količina. Razlog je i logičnost same funkcionalnosti, a i složenost, ili jednostavnost navedenih funkcionalnosti.

###### 1.7.3 Korisnički zahtjevi - Autor: Marina Bulić
Postoje dva tipa korisnika koji su u interakciji s aplikacijom. Oni imaju iste zahtjeve za rad s aplikacijom, a to su računalo te računalna periferija. Kao što je već navedeno korisnik s kreiranim računom može koristiti sve funkcionalnosti aplikacije koje odgovaraju njegovom tipu korisnika. Korisnik može dodavati lijekove, i vršiti prodaju, nabavu, pregled količina, rezervacije, i organizirati dostave lijekova. Administrator uz sve gore navedene može dodavati nove poslovnice (ljekarne), zaposlenike, klijente, te recepte. Razlog zašto smo samo administratoru dali pravo da dodaje klijente i recepte je kako bi simulirali stvaran sustav, odnosno, kada se dolazi u ljekarnu recept i klijent već moraju biti u bazi, što ljekarnik (odnosno zaposlenik) samo provjerava. Ovdje ćemo izdvojiti tri funkcionalnosti za koje smo odlučili raditi detaljne dijagrame.

Prva funkcionalnost-ova funkcionalnost služi nam za razlikovanje korisnika, upravljanje korisnicima i poslovnim mjestima (ljekarnama). Ovim putem omogućavamo korisniku da ima pristup funkcionalnostima za koje ima prava pristupa.

Druga funkcionalnost-ova funkcionalnost je najbitnijih funkcionalnosti. Prodaja ovisi o stupnju osiguranja pacijenta, odnosno kupca u ljekarni. Tipovi osiguranja su osnovno, dopunsko i bez osiguranja. Isto tako za uzeti lijek preko recepta potrebno je da je taj lijek na receptu za tog korisnika. Ta će se provjera raditi preko Broja Osiguranja  pacijenta. Nakon što se taj lijek doda sa popisa recepata te se ispisuje račun, ispisati će se i prikladna cijena, ovisno o vrsti osiguranja.

Treća funkcionalnost-pregled količine i dodavanje lijekova u poslovnicu je treća funkcionalnost. Da bi lijekove imali, trebamo konstantno pratiti količinu na zalihi u određenoj poslovnici, te dodati lijek nakon što ga isporuče poslije naše narudžbe. Pregled količina vrši se ovisno o ID broju Poslovnice u kojoj se nalazi zaposlenik koji je pokrenuo ovu funkcionalnost, ali je isto tako moguće i pretražiti količine po drugim poslovnicama, u slučaju da lijeka nema na zalihi u našoj podružnici.

###### 1.7.4 Ograničenja - Autor: Marina Bulić
Aplikacija je vezana samo za Windows tehnologije i treba imati instaliranu .NET 4.0. Framework. Prilikom izrade ove aplikacije najveća prepreka mogla bi biti dostupnost podataka. Rad ove aplikacije neće imati smisla bez dobre baze podataka. Stoga ako ne budemo bili u mogućnosti dobiti relevantne i ažurne podatke aplikacija neće biti dobra i njeno korištenje neće imati smisla.

#### 1.8 SPECIFIČNI ZAHTJEVI

##### 1.8.1 Zaposlenik - Autor: Marina Bulić, Krešimir Zelenika
Nakon što se zaposlenik prijavi u aplikaciju ponuđene su mu mogućnosti:
-Popis Lijekova - Gdje vidi sve popise lijekova te njihov kratak opis i kategorije. Popis se može sortirati po 
                  kategorijama i pretraživati po imenu lijeka

-Pregled količine lijekova - Ovdje zaposlenik može pregledati sve lijekove, i količine tih lijekova, po poslovnicama, kada 
                             se forma učita prikazuje se poslovnica kojoj zaposlenik pripada, te je omogućeno 
                             pretraživanje lijekova

-Nabava Lijekova - Sa ovom funkcionalnošću naručujemo lijekove za zaposlenikovu poslovnicu. Isto tako ukoliko je količina 
                 nekog lijeka u poslovnici manja od minimalnog broja ti lijekovi se ispisuju posebno, kako bi zaposlenik 
                 lakše uočio manjke. Iz ovog popisa Lijekovi se mogu dodati u poslovnicu.

-Dostava Lijekova - Pomoću ove funkcionalnosti zabilježavamo klijente i lijekove kojima su potrebni, ovdje isto tako 
                     vidimo popis klijenata, te nakon odabira klijenta prikazuje se adresa, te popis lijekova za koje je 
                     potrebna dostava.

-Prodaja Lijekova - Jedna od najbitnijih funkcionalnosti naše aplikacije. Prodaja funckionira kao i svaka prodaja. Artikli 
                     se stavljaju u košaricu, te se prilikom kupnje izdaje račun sa svim stavkama iz košarice te se 
                     ispisuje ukupna cijena. Cijena Lijekova varira ovisno o tipu osiguranja pacijenta, odnosno o receptu, 
                     ukoliko ga pacijent (klijent) ima. Klijent kada kupuje lijek daje našem zaposleniku Broj Osiguranja, 
                     po tom broju osiguranja Zaposlenik vidi napisane recepte te razinu osiguranja, može odabrati lijek sa 
                     recepta te ga dobiti sniženo ili besplatno, ovisno o razini osiguranja.
                     Recept se izdaje samo za jedan lijek ali može biti veće količine!

-Odjavi se - Zaposlenik izlazi iz aplikacije te se vraća na stranicu prijave.

##### 1.8.2 Administrator - Autor: Marina Bulić, Krešimir Zelenika
Administrator uz sve funkcionalnosti koje ima Zaposlenik ima dodane još četiri funkcionalnosti.

-Dodavanje Zaposlenika - Dodaje novog Zaposlenika u bazu. isto tako može i ažurirati postojećeg Zaposlenika te vidi popis 
                         svih Zaposlenika, te ih može pretraživati.

-Dodavanje Poslovnica - U ovoj funkcionalnosti Administrator može dodati novu poslovnicu. Ta poslovnica imati će ID koji 
                        se automatski generira u bazi, te sve podatke sa adresom unesenim od strane Administratora. Isto 
                        tako je moguće vidjeti popis svih poslovnica, te ih pretražiti.

-Dodavanje Klijenta - U ovoj funkcionalnosti dodaje se Klijent, te njegova prava u bazu. Ova nam funkcionalnost služi samo 
                      za upis u bazu iz razloga što u stvarnom sustavu ovo ne spada u poslove ljekarne.

-Dodavanje Recepta - U ovoj funkcionalnosti dodaje se recept na klijenta. Ova nam funkcionalnost služi samo 
                      za upis u bazu iz razloga što u stvarnom sustavu ovo ne spada u poslove ljekarne.

#### 1.9 NEFUNKCIONALNI ZAHTJEVI

##### 1.9.1 Korisničko sučelje - Autor: Marina Bulić
Pri razvoju korisničkog sučelja korišteno je razvojno okruženje Microsoft Visual Studio 2015 Community Edition. Dizajn prati funkcionalnosti aplikacije što dovodi do efikasnijeg i bržeg rada.


##### 1.9.2 Upotrebljivost - Autor: Marina Bulić
Kako bi korisnicima olakšali rad s aplikacijom za njih je spremljena pomoć koju mogu vidjeti pritiskom tipke F1 u bilo kojem dijelu aplikacije te tako saznati sve bitne informacije i upute za rad s aplikacijom.

### 2. Opis Dizajna Sustava
Ovdje ćemo obraditi opis dizajna sustava. Pokazati ćemo arhitekturu sustava, dizajn dijagrama slučajeva korištenja, dijagrama aktivnosti, dijagrama slijeda, Klasa i Era model.

#### 2.1 Arhitektura aplikacije - Autor: Marina Bulić, Krešimir Zelenika

Aplikacija PharmaCure koristiti će troslojnu arhitekturu (three layer architecture). To bi značilo da se aplikacija adrži od tri sloja: Presentation Layer, Business Layer i Data Layer. Presentation Layer, ili prezentacijski sloj služi nam za vizualnu interakciju sa korisnikom same aplikacije. Ovaj sloj se većinom sadrži od formi, te objekata za unošenje i akcije (button i textbox), te objekata za prikaz podataka (datagridview). Akcijama (osim onih za izlazak i povratak) komuniciramo sa Business Layerom, te mu po potrebi prosljeđujemo parametre potrebne za njegov zadatak. Business Layer, ili sloj poslovne logike je drugi sloj koji naša aplikacija ima, on prima podatke poslane iz prezentacijskog sloja, te ih obrađuje. Također, ovaj sloj šalje upite koji su potrebni za komunikaciju našeg Data Layera sa bazom podataka aplikacije, te isto tako vraća rezultate upita prezentacijskom sloju. Data Layer je sloj komunikacije sa bazom podataka. Ovaj sloj nam omogućava da pošaljemo svoje upite našoj bazi podataka, te na taj način zapisujemo i ispisujemo podatke kroz aplikaciju.

![ThreeLayerArchitecture](https://github.com/foivz/r17003/blob/master/Slike/threeLA.png)

#### 2.2 Dijagram slučajeva korištenja - Autor: Krešimir Zelenika
U dijagramu slučajeva korištenja, definirali smo sve slučajeve korištenja, tj sve korisničke zahtjeve koje smo dobili od naručitelja aplikacije. Ovim dijagramom smo pokazali sve zahtjeve korisnika te kako su oni međusobno povezani i kako utječu jedni na druge. Kao što smo već prije naveli korisničke zahtjeve, oni su vezani za upravljanje ljekarnama. Funkcionalnosti koje slučajevi korištenja moraju imati su: 
* Prijava, dodavanje, brisanje i ažuriranje zaposlenika, dodaja ljekarne
* Prodaja lijekova, dodavanje recepata
* Nabava lijekova za određenu poslovnicu
* Pregled količine lijekova po poslovnicama i dodavanje lijekova
* Dostava lijekova na klijentovu adresu
* Rezervacija lijekova za određenog klijenta

Evo kako smo te izradili u dijagramu slučajeva korištenja:

![UseCasePC](https://github.com/foivz/r17003/blob/master/Slike/useCasePC.jpg)


Zaposlenik prije nego što želi da se logirati u softver tj. aplikaciju PharmaCure, prethodno mora biti registriran, tj. njegovi korisnički podaci se moraju nalaziti u bazi. U slučaju da zaposlenik nije registriran, zatražuje administratora da ga registrira. Administrator sustava dodaje zaposlenika u bazu te je nakon toga zaposleniku omogućen ulaz u aplikaciju, sa podacima koje mu je dao administrator. Za logiranje korisnika u sustav, potrebno je korisničko ime i lozinka koje korisnik sam izabere ili mu ih administrator dodijeli. Da bi se mogao logirati u sustav, zaposleniku je neophodna internet veza. Internet veza je potreba zato što se korisnik logira preko aplikacije koja instalirana na njegovom računalu, dok se baza podataka nalazi na internet serveru. Kada je ulogiran u sustav, zaposleniku je omogućen rad sa softverom. Naravno, zaposlenik ima pristup onim podacima i smije izvršavati one radnje za koje je svojom lozinkom i korisničkim imenom dobio ovlasti. Naš sustav ima dva učesnika: zaposlenika i administratora. Naš dijagram slučajeva ima četiri vrste veza između pojedinih slučajeva korištenja i aktivnosti. To su veze generalizacije, asocijacije, uključivanja i proširivanja.

#### 2.3 Dijagram aktivnosti  - Autor: Marina Bulić
Pomoću diagrama aktivnosti ćemo prikazati kako će se odvijati aktivnosti vođene unutarnjom logikom procesiranja. Ovim dijagramima se ne prikazuju detaljno sve aktivnosti unutar nekog procesa. Ovaj dijagram služi za prikazivanje stanja i prijelaza između stanja, a ta stanja nazivamo aktivnostima, a svaki od tih prijelaza mora imati početak i završetak u nekom stanju, ne mogu se nalaziti u nekom stanju između.

#### 2.3.1 Nabava lijekova za određenu poslovnicu - Autor: Marina Bulić
Zaposlenik aktivira prikaz forme FrmStanje kako bi mu se ista prikazala na ekranu te se iz baze podataka učitaju svi lijekovi koje poslovnica ima. Lijekovi se prvo spremaju u listu. Nakon toga se lijekovi ispisuju u logSve, odnosno datagrid kontrolu. Lijekovi kojih ima manje od 10 se još dodatno zapisuju u logMin , odnosno textbox kontrolu. Zaposlenik mora kliknuti na gumb na formi FrmStanje te mu se prikazuje nova forma FrmNabava gdje unosi naziv i količinu određenog lijeka. Naziv se odabire iz padajućeg izbornika, a količinu zaposlenik unosi u textbox. Zaposlenik može dodati više lijekova u narudžbu. Ako zaposlenik unese količinu koja je 0 ili negativni broj prikazuje mu se poruka greške te mora potvrditi tu poruku i ponovno unijeti podatke. Ako je sve u redu, zaposlenik potvrdi svoju narudžbu pritiskom na gumb  te se podaci narudžbe zapisuju u bazu podataka. Zaposleniku se prikaže poruka uspjeha te nakon što potvrdi tu poruku se zatvara FrmNabava i dealociraju objekti.
![](https://github.com/foivz/r17003/blob/master/Slike/adNabava_pojednostavljeno.jpg)
#### 2.3.2 Prodaja Lijekova - Autor: Krešimir Zelenika
U ovom dijagramu pokazali smo kako se odvija aktivnost za funkcionalnost Prodaje Lijekova. Nakon što zaposlenik aktivira ovu otvara se nova forma, odmah se učitaju svi lijekovi iz baze podataka, a nakon unosa Broja Osiguranja klijenta također se ispisuju i svi lijekovi za koje su pacijentu napisani recepti. Nakon toga ukoliko se klijent odluči za kupnju lijekovi se kupuju, mogu se kupiti svi lijekovi koji se nalaze na listi se dodaju u košaricu, upisuje im se količina te ih se stavlja na račun i u bazu šalje novi broj na skladištu (lijekovi su prodani). Ukoliko se pacijent odluči odustati od kupnje, ili je kupnju obavio, forma Prodaje se zatvara. 
![Prodaja Lijekova AD](https://github.com/foivz/r17003/blob/master/Slike/adProdajaLijekova.jpg)

#### 2.3.3 Rezervacija Lijekova za određenu poslovnicu - Autor: Danijel Pintarić

Zaposlenik aktivira prikaz forme "FrmRezervacijaPopis" kako bi mu se prikazale sve nearhivirane rezervacije te tada ima  na izbor funckionalnosti (dodavanje nove rezervacije, izmjena podataka o postojećoj, arhiviranje postojeće ili pretraživanje rezervacije). Prilikom inicijalizacije aplikacije odmah se iz modula za bazu podataka izvršava upit kojim se dohvaćaju sve rezervacije koje nisu arhivirane te se iste prikazuju u datagridview kontroli u formi "FrmRezervacijaPopis". Forma "FrmRezervacija" ima 2 načina rada, ukoliko je odabrana funkcionalnost za unos nove rezervacije tada su sve textbox kontrole prazne, a ukoliko se mijenjaju podaci o postojećoj rezervaciji tada su textbox kontrole popunjene podacima od odabrane rezervacije. Klikom na "spremi" u formi "FrmRezervacija" provjeravaju se podaci te ukoliko su dobri spremaju se u bazu, a u suprotnom se korisniku prikazuje poruka o grešci u obliku MessageBox-a te se unos podataka ponavlja. Ukoliko je odabrana funkcionalnost arhiviranja rezervacije, jednostavno se izvrši upit u bazu te se ponovno osvježi prikaz podataka (datagridview). Ukoliko pretražujemo rezervaciju, trebamo odabrati te ispravno ispuniti tekst pretrage (bilo da se radi o pretragi prema ID-u ili prema nazivu klijenta). Klikom na gumb "Povratak" vraćamo se u formu izbornik, a klikom na "Izlaz" dealociramo sve objekte te izlazimo iz aplikacije.

![](https://raw.githubusercontent.com/foivz/r17003/master/Slike/AD_rezervacijaLijeka.jpg?token=APehdFl8snu2IbRFLoP_0-Qxun8xcATfks5ah0c1wA%3D%3D)

#### 2.4 Dijagram slijeda - Autor: Marina Bulić
U dijagramima smo detaljno opisali koje se poruke i radnje obavljaju između zaposlenika i sustava prilikom korisničkog zahtjeva za nekom funkcionalnošću danog sustava, tj. Naše aplikacije PharmaCure. U dijagramima koje ćemo sada navesti, slijedno se može pratiti kako se pojedine poruke izmjenjuju unutar sustava te kako se ispunjava korisnički zahtjev po koracima koji su ovim dijagramima detaljno objašnjeni.

#### 2.4.1 Nabava lijekova za određenu poslovnicu - Autor: Marina Bulić
Poruke se razmjenjuju između zaposlenika,  aplikacije, modula za komunikaciju s bazom podataka i baze podataka. Prvo zaposlenik pošalje poruku aplikaciji da pokrene formu FormaStanje. Aplikacija inicijalizira formu i vraća poruku zaposleniku, odnosno prikaže se forma. Zatim modul za bazu podataka šalje poruku odnosno upit bazi podataka. Baza podataka izvršava upit te  vraća rezultat upita modulu za bazu podataka koji dohvati taj rezultat upita i vrati ga aplikaciji. Aplikacija spremi lijekove u listu te se prikažu korisniku na ekranu. Zatim korisnik pokreće novu formu FormaNabava pristiskom na gumb te aplikacija iniciijalizira tu formu i vrati poruku zaposleniku, odnosno prikaže se forma. Nakon toga zaposlenik unosi podatke, a aplikacija provjerava unos. Sve dok su podaci neispravni, narudžba se neće izvršiti. Aplikacija će vraćati zaposleniku poruku neuspjeha kod neispravnih podataka. Ako su podaci ispravni aplikacija obavještava modul da pošalje upit za narudžbu bazi podataka. Baza podataka zapisuje podatke narudžbe u bazu te vraća rezultat upita modulu. Modul dohvaća taj rezultat te aplikacija korisniku prikazuje poruku uspjeha. Kada korisnik potvrdi tu poruku zatvara se FormaNabava i dealociraju objekti.
![](https://github.com/foivz/r17003/blob/master/Slike/sNabava.jpg)
#### 2.4.2 Prodaja Lijekova - Autor: Krešimir Zelenika
U ovom dijagramu slijeda vidimo poruke između Zaposlenika, Aplikacije, modula za komunikaciju s bazom podataka, i bazom podataka. Cijela razmijena počinje tako da Zaposlenik pokrene formu, te pošalje poruku aplikaciji da inicializira formu. Nakon toga se forma prikazuje i vraća se povratna poruka. Nakon toga aplikacija samostalno pošalje poruku za dohvat lijekova, Modul šalje upit bazi podataka te baza nakon što taj upit izvrši vraća rezultate modulu koji te podatke daje aplikaciji. Nakon toga aplikacija ispisuje popis lijekova u listu koju Zaposlenik može vidjeti.
Kada zaposlenik unese broj osiguranja pacjenta, ponavlja se proces, uz izmjenu da se pretražuju lijekovi pisani na recept, za tog specifičnog korisnika. Nakon toga moguće je dodati lijek u košaricu, odnosno u listu unutar aplikacije, te nakon dodavanja lijekove sa liste kupiti. Kada se lijekovi kupe šalje se poruka koja mijenja stanja kupljenih lijekova na količini u bazi podataka, te se lista svih lijekova ponovno osvježi. Kada je korisnik gotov sa kupnjom izlazi forma se zatvara, te aplikacija dealocira objekte forme koje je predhodno inicializirala.
![](https://github.com/foivz/r17003/blob/master/Slike/sProdaja.jpg)

#### 2.4.3  Rezervacija lijekova za određenog klijenta - Autor: Danijel Pintarić

![](https://github.com/foivz/r17003/blob/master/Slike/sd_Rezervacija%20lijeka%20za%20odre%C4%91enog%20klijenta.jpg?raw=true)

### 2.5 ERA model - Autor: Marina Bulić, Krešimir Zelenika, Danijel Pintarić
ERA model je model podataka koji će se koristi u našoj aplikaciji. Na temelju ERA modela izraditi ćemo bazu podataka koju će koristiti aplikacija. Kako radimo zajedničko rješenje, morali smo raspisati sve entitete koji su potrebni za sve funkcionalnosti, te njima pridružiti potrebne atribute. Nakon raspisivanja smo taj model napravili u MS SQL Serveru (slika ispod) te je iz tog modela generirana SQL skripta te izrađena baza podataka koju naša aplikacija koristi.

![](https://github.com/foivz/r17003/blob/master/Slike/ERAv2.png?raw=true)

#### 2.5.1 Ograničenja - Autor: Marina Bulić, Krešimir Zelenika
##### 2.5.1.1 Triger 1 - Autor: Marina Bulić
Kako bi se omogućilo automatsko ažuriranje količine lijekova odabrane poslovnice, napravljen je trigger naziva tgg_dostupnost koji se aktivira dodavanjem stavki narudžbi. SQL Server ne podržava for each row pa je stoga implementiran kursor pomoću kojega se sa while petljom izvršava povećavanje količine dostupnosti lijekova.
![trigger1](https://github.com/foivz/r17003/blob/master/Slike/triger.png)

##### 2.5.1.2 Triger 2 - Autor: Krešimir Zelenika
Kako bi se omogućilo automatsko ažuriranje količine lijekova odabrane poslovnice, napravljen je trigger naziva tgg_smanjenje_kolicine koji se aktivira dodavanjem stavki računa. 
![trigger2](https://github.com/foivz/r17003/blob/master/Slike/TGG2.png)
### 2.6. Dijagram klasa - Autor: Marina Bulić, Krešimir Zelenika, Danijel Pintarić

Dijagram klasa prikazuje koncept u kojem se nalazi skup objekta slične strukture, ponašanja i veza, dok klasa označava opis skupa objekata koji dijele iste atribute, operacije odn. metode, veze i semantiku. U dijagramu klasa pokazat ćemo koje sve klase koristimo sa svim pripadnim atributima, metodama i vezama u aplikaciji PharmaCure. Veze koje smo napravili smo koristili, ili zaključili preko osnovnih zahtjeva funkcionalnosti. Očekuje promjene u budućnosti koje ćemo vidjeti kroz programiranje aplikacije.

![](https://github.com/foivz/r17003/blob/master/Slike/classdiagram.jpg?raw=true)

### 3. Ostali Artefakti - Autori: Marina Bulić, Danijel Pintarić, Krešimir Zelenika
 
#### 3.1 Sposobnost Dorade
Svi blokovi koda unutar klasa su komentirani. To znači da je mogućnost dorade i snalaženja u kodu pojednostavljena.

#### 3.2 Sigurnost
Baza se nalazi na odvojenom serveru. Osim te baze postoji backup baza podataka na računalu developera.

#### 3.3 Prenosivost
Uz aplikaciju napravljen je i setup, što bi značilo da je korisniku aplikacije omogućena instalacija softwarea na bilo kojem računalu koje podržava ovu aplikaciju. Sistemske zahtjeve možete pronaći iznad.

### 4. Testovi - Autor: Danijel Pintarić

Za ovaj projekt napravljeni su jedinični testovi. Testirana je funkcionalnost "Rezervacija lijeka za određenog klijenta", točnije testirani su upiti koje se vrše nad tom funkcionalnošću. Testiran je upit koji vraća zadnji ID rezervacije dok se kreira nova rezervacija, upit koji unosi nepostojeći lijek u rezervaciju, upit koji unosi već postojeći lijek u rezervaciju te upit koji dohvaća sve rezervacije koje nisu arhivirane.

Isječak koda kod unosa već postojećeg lijeka u određenu rezervaciju.
![](https://github.com/foivz/r17003/blob/master/Slike/testovi_isjecakkoda.png?raw=true)

Očekivana iznimka kod unosa već postojećeg lijeka u određenu rezervaciju.
![](https://github.com/foivz/r17003/blob/master/Slike/test_postojeci_lijek.png?raw=true)

Očekivana iznimka kod unosa nepostojećeg lijeka u određenu rezervaciju.
![](https://github.com/foivz/r17003/blob/master/Slike/test_nepostojeci_lijek.png)


Uspješno testirani svi testovi.

![](https://github.com/foivz/r17003/blob/master/Slike/testovi_sviuspjesno.png?raw=true)