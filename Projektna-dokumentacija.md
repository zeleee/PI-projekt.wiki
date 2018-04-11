# Projektna dokumentacija
## PharmaCure aplikacija

Tim r17003.

Marina Bulić, 43347/14-R

Danijel Pintarić, 41880/13-R

Krešimir Zelenika, 41249/12-R.


### Sadržaj

* [1. O projektu](#1-o-projektu---autor-kre%C5%A1imir-zelenika)
* [2. Korisnički zahtjevi](#2-zadu%C5%BEenja-%C4%8Dlanova-tima---autor-kre%C5%A1imir-zelenika)
* [3. Korištene tehnologije](#3-kori%C5%A1tene-tehnologije---autor-kre%C5%A1imir-zelenika)
* [4. Projektni plan](#4-projektni-plan---autor-marina-buli%C4%87-kre%C5%A1imir-zelenika)
* [5. Projektni tim](#5-projektni-tim---autor-marina-buli%C4%87-kre%C5%A1imir-zelenika)
* [6. Metodika razvoja softvera](#6-metodika-razvoja-softvera---autor-kre%C5%A1imir-zelenika)
* [7. Terminski plan projekta](#7-terminski-plan-projekta---autor-marina-buli%C4%87)
* [8. Troškovi](#8-tro%C5%A1kovi---autor-marina-buli%C4%87)
* [9. Ponuda naručitelju](#9-ponuda-naru%C4%8Ditelju---autor-kre%C5%A1imir-zelenika)

### 1. O projektu - Autor: Krešimir Zelenika
Aplikacija PharmaCure je aplikacija koja je namijenjena olakšanju upravljanja ljekarni. Ona
omogućava lakši i jednostavniji proces dobavljanja, dostavljanja, kupovanja i naručivanja lijekova.
Pomoću ove aplikacije ljekarne će na brži i jednostavniji način obavljati sve svoje osnovne poslove.
Aplikacija će kontrolirati količine lijekova, kontrolirati će koji kupci mogu kupiti određene lijekove,
odnosno ima li određeni kupac recept za lijek ukoliko je lijek takve vrste. Aplikacija će također
kontrolirati količinu rezervacija te neće dopustiti rezervaciju više od određenog broja lijekova.

### 2. Zaduženja članova tima - Autor: Krešimir Zelenika
Funkcionalnosti aplikacije PharmaCure su sljedeće:
  1. Prijava, dodavanje, brisanje i ažuriranje zaposlenika, dodaja ljekarne – Marina Bulić
  2. Prodaja lijekova, dodavanje recepata – Krešimir Zelenika
  3. Nabava lijekova za određenu poslovnicu– Marina Bulić
  4. Pregled količine lijekova po poslovnicama i dodavanje lijekova– Danijel Pintarić
  5. Dostava lijekova na klijentovu adresu – Krešimir Zelenika
  6. Rezervacija lijekova za određenog klijenta– Danijel Pintarić

Napomena: Dodavanje lijekova je prebačeno sa Prodaje lijekova na Pregled količina. Razlog je i logičnost same funkcionalnosti, a i složenost, ili jednostavnost navedenih funkcionalnosti.

Prva funkcionalnost-ova funkcionalnost služi nam za razlikovanje korisnika, upravljanje korisnicima i poslovnim mjestima (ljekarnama). Ovim putem omogućavamo korisniku da ima pristup funkcionalnostima za koje ima prava pristupa.

Druga funkcionalnost-ova funkcionalnost je najbitnijih funkcionalnosti. Prodaja ovisi o stupnju osiguranja pacjenta, odnosno kupca u ljekarni. Tipovi osiguranja su osnovno, dopunsko i bez osiguranja. Isto tako za uzeti lijek preko recepta potrebno je da je taj lijek na receptu za tog korisnika. Ta će se provjera raditi preko Broja Osiguranja  pacjenta. Nakon što se taj lijek doda sa popisa recepata te se ispisuje račun, ispisati će se i prikladna cijena, ovisno o vrsti osiguranja.

Treća funkcionalnost-pregled količine i dodavanje lijekova u poslovnicu je treća funkcionalnost. Da bi lijekove imali, trebamo konstantno pratiti količinu na zalihi u određenoj poslovnici, te dodati lijek nakon što ga isporuče poslije naše narudžbe. Pregled količina vrši se ovisno o ID broju Poslovnice u kojoj se nalazi zaposlenik koji je pokrenuo ovu funkcionalnost, ali je isto tako moguće i pretražiti količine po drugim poslovnicama, u slučaju da lijeka nema na zalihi u našoj podružnici.

### 3. Korištene tehnologije - Autor: Krešimir Zelenika
Microsoft Visual Studio 2015

Microsoft Office

MS SQL Server

Microsoft Project 2016

Visual Paradigm Comunity Edition

### 4. Projektni plan - Autor: Marina Bulić, Krešimir Zelenika
Projektni plan sadrži detaljan opis aktivnosti svih članova tima, kao i vremenski raspon izrade te proračun. Za izradu aplikacije odabran je vodopadni model, što je bio najlogičniji izbor s obzirom na faze i korake izrade koji su slijedni, dakle razvijamo fazu po fazu. Također, svaka faza prethodi drugoj, odnosno nije moguće započeti novu bez završetka faze koja joj prethodi. Naš plan sadrži 5 faza: planiranje projekta gdje specificiramo zahtjeve i izrađujemo plan/proračun, modeliranje i izrada dijagrama što uključuje 5 različitih vrsta dijagrama, implementaciju, testiranje te isporuku i primjenu koja podrazumijeva izradu korisničke dokumentacije i publikaciju gotove aplikacije. Na slici ispod prikazan je vodopadni model naše aplikacije.

### 5. Projektni tim - Autor: Marina Bulić, Krešimir Zelenika
Projektni tim se sastoji od tri člana: Marina Bulić, Daniel Pintarić i Krešimir Zelenika . Svakom članu dodijelili smo ulogu i zadatke koje mora obaviti tokom izrade projekta. Prikaz članova i uloga se nalazi u tablici ispod: 

Član | Uloga | Opis posla
:--: | :--: | :--:
Marina Bulić | Voditelj tima | Snosi odgovornost za izradu plana i razvijanje projektnih planova, izrađuje proračun, nadzire poslove prilikom izrade projekta, prati napredak projekta, uklanja probleme nastale unutar tima, organizira sastanke. 
Daniel Pintarić| Član razvojnog tima | Analiza podataka, Dizajn aplikacije, Implementacija, Testiranje
Krešimir Zelenika | Član razvojnog tima | Analiza podataka, Dizajn aplikacije, Implementacija, Testiranje

Svaki član tima dobio je zaduženja koja mora odraditi tokom izrade.

#### 5.1 Radno vrijeme projektnog tima - Autor: Marina Bulić, Krešimir Zelenika
BASE CALENDAR - Dan | Standard - Sati
:--: | :--: 
Ponedjeljak | 9:00-12:00, 13:00-16:00
Utorak| 9:00-12:00, 13:00-16:00
Srijeda |  9:00-12:00, 13:00-16:00 
Četvrtak |  9:00-12:00, 13:00-16:00 
Petak|  9:00-12:00, 13:00-16:00  
Subota | Neradni dan  
Nedjelja | Neradni dan

Iznimke- Neradni dani | Sati
:--: | :--: 
Pon, 17.04.2017.| Neradni dan
Pon, 01.05.2017.| Neradni dan
Čet, 22.06.2017. |  Neradni dan

### 6. Metodika razvoja softvera - Autor: Krešimir Zelenika
Metodiku koju smo odabrali za razvoj softvera je vodopadni model.
Plan projekta izrađen je u Microsoft Project alatu, a svrha je prikaz korištenih resursa, radnji i aktivnosti, uvid u vremenski raspon projekta te financijske elemente.
![Vodopadni model](https://github.com/foivz/r17003/blob/master/Slike/vodopadni.png)
### 7. Terminski plan projekta - Autor: Marina Bulić
![Terminski plan](https://github.com/foivz/r17003/blob/master/Slike/plan1.jpg)
![Gantogram](https://github.com/foivz/r17003/blob/master/Slike/plan2.jpg)
### 8. Troškovi - Autor: Marina Bulić
U tablici je prikazan ukupan trošak projekta, te u druge dvije tablice troškovi po resursima i materijalima.
![Troškovi](https://github.com/foivz/r17003/blob/master/Slike/Tro%C5%A1kovi.png)

### 9. Ponuda naručitelju - Autor: Krešimir Zelenika
Našu ponudu naručitelju možete vidjeti i preuzeti preko linka priloženog [ovdje](https://github.com/foivz/r17003/blob/master/Ponuda_narucitelju.pdf) .