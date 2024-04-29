 # Specifikacija softverskih zahtjeva za Sustav upravljanja gradskim prijevozom putnika 

 ##### **Kolegij:** Programsko inženjerstvo  
 ##### **Akademska godina:** 2023/24  
 ##### **Autor:** Leonardo Mihalina  
 ##### **Datum:** 24.3.2024.  


 ## 1. UVOD 
 ### &emsp;  1.1. Svrha  

Ovaj dokument predstavlja specifikaciju softverskih zahtjeva za softver namijenjen upravljanjem gradskim prijevozom putnika.  Specifikacija zahtjeva je izrađena na temelju inicijalnih korisničkih zahtjeva dostavljenih od strane zaposlenika Autobusnog kolodvora Varaždin. Ciljana skupina specifikacije zahtjeva su projekt menadžeri koji će biti zaduženi za upravljanje dinamikom izrade rješenja, dizajneri i programeri koji trebaju osmisliti i implementirati softversko rješenje te testeri koji će provjeriti ispunjava li rješenje postavljene zahtjeve. Osim kao podloga za daljnji razvoj, svrha dokumenta uključuje i ugovor između naručitelja(zaposlenika Autobusnog kolodvora Varaždin) i izvođača(odabranog poduzeća), pa ciljana skupina obuhvaća i naručitelje.

Sama struktura dokumenta se temelji na predlošku definiranom u dokumentu IEEE 830-1998 Recommended Practice for Software Requirements Specifications.
 
 ### &emsp;  1.2. Opseg

Gradskim prijevozom putuje velik broj putnika različitih dobnih skupina. Često je tim putnicima putovanje autobusom jedini način kako doći do njihova odredišta. Iz tog razloga ključno je da  kvaliteta usluge Autobusnog kolodvora Varaždin dostiže vrlo visoku razinu. Jedan od ključnih faktora koji utječu na kvalitetu usluge je vođenje poslovanja samog autobusnog kolodvora. Zaposlenici trenutno provode cijelo poslovanje  „na papiru“, no budući da to za sobom donosi niz nedostataka i problema, željeli bi digitalizirati poslovanje i prijeći na za to posebno namijenjen softver. Najočitiji problemi su: dugotrajnost i monotonost vođenja poslovanja odnosno unosa podataka, nedostatak izvještaja o poslovanju, pristupanje podacima moguće je samo u uredu u kojem se nalaze papiri s podacima, stvaranje gužve radi kupovine karata i nemogućnost putnika da pregledno vide vozni red. 

S obzirom na opisane probleme i očekivanja korisnika, predlaže se izrada novog softverskog rješenja nazvanog Sustav upravljanja gradskim prijevozom putnika, koje bi zamijenilo postojeće vođenje poslovanja „na papiru“. Potrebno je naglasiti da softver obuhvaća isključivo vođenje poslovanja od strane zaposlenika Autobusnog kolodvora Varaždin, odnosno softver nije predviđen za uporabu od strane putnika, primjerice za prijavu putnika ni kupovinu karata. 

### &emsp;  1.3. Definicije, akronimi i skraćenice

* **Računalni operater** - u ovom dokumentu se odnosi na zaposlenike kolodvora zadužene za bilo kakav rad na računalu
* **Vozni park** - parkiralište na kojem se nalaze svi autobusu u vlasništvu kolodvora
* **Vozna linija** - autobusna stajališta odnosno putanje kroz koje autobusi prolaze i zaustavljaju se radi prijevoza, ukrcavanja i iskrcavanja putnika 
* **Vozni red** - Raspored koji govori kada i na kojim autobusnim stajalištima će se zaustaviti autobusi radi ukrcavanja i iskrcavanja putnika 

### &emsp;   1.4. Reference
1. “830-1998 - IEEE Recommended Practice for Software Requirements Specifications.” IEEE, 1998. 
[Online]. Available: http://ieeexplore.ieee.org/servlet/opac?punumber=5841 
2. Dokument opisa problemske domene 

### &emsp;  1.5. Struktura dokumenta
U **poglavlju 2** Sustav upravljanja gradskim prijevozom putnika stavljamo u kontekst i opisujemo interakciju s korisnicima, ali i drugim sustavima, softverskim rješenjima, hardverom i komunikacijskim tehnologijama. Nakon toga, na sažet način opisujemo osnovne funkcije koje će Sustav upravljanja gradskim prijevozom putnika obavljati, karakteristike korisnika koji će koristiti softver te ograničenja koja mogu utjecati na sam razvoj softverskog rješenja.

U **poglavlju 3** definiramo funkcionalne zahtjeve za Sustav upravljanja gradskim prijevozom putnika  na onoj razini detalja koja je dovoljna dizajnerima i programerima da započnu sa osmišljavanjem i implementacijom rješenja, te testerima da osmisle testne slučajeve.

U **poglavlju 4** definiramo nefunkcionalne zahtjeve za Sustav upravljanja gradskim prijevozom putnika koje dizajneri i programeri trebaju uzeti u obzir prilikom osmišljavanja arhitekture te odabira implementacijskih tehnologija i pristupa.

U **poglavlju 5** vizualiziramo način interakcije korisnika s Sustav upravljanja gradskim prijevozom putnika-om na način da skiciramo grafičko korisničko sučelje.

## 2. OPĆENITI OPIS
### &emsp;  2.1. Perspektiva proizvoda
Sustav upravljanja gradskim prijevozom putnika je zamišljen kao samostalno softversko rješenje koje će zamijeniti postojeći sustav vođenja poslovanja autobusnog kolodvora „na papiru“. Softversko rješenje biti će samostalni novoizrađeni sustav koji bi trebao sadržavati klijentsku aplikaciju koja će se izvoditi na računalu zaposlenika. Softver će biti u interakciji s poslužiteljem u kolodvoru na kojem će se nalaziti DBMS sa svim relevantnim podacima za upravljanje. Izravna interakcija sa drugim sustavima koji nisu sastavni dio Sustav upravljanja gradskim prijevozom putnika-a nije predviđena. Nadalje, Sustav upravljanja gradskim prijevozom putnika nema potrebu za izravnim korištenjem hardverskih ili komunikacijskih tehnologija. Predviđeno je da bilo kakva uporaba takvih resursa bude odrađena od strane operacijskog sustava ili “runtime” okruženja.

### &emsp;  2.2. Funkcije proizvoda
Budući korisnici softverskog rješenja Sustav upravljanja gradskim prijevozom putnika očekuju od softvera slijedeće mogućnosti:

* Prijavu zaposlenika u sustav
* unos vozila u vozni park, autobusnih stanica, voznih linija i voznih redova
* mogućnost izrade strukturiranog izvještaja o voznom parku, stanicama, linijama i voznom redu
* praćenje posljednje stanice koju je autobus posjetio
* evidentiranje ukrcavanja i iskrcavanja putnika u autobus
* na temelju praćenih podataka generirati i prikazati statističke podatke

### &emsp;  2.3. Karakteristike korisnika
Korisnici koji će koristiti softversko rješenje Sustav upravljanja gradskim prijevozom putnika su menadžer i računalni operateri.  S obzirom da postoje dvije vrste korisnika, možemo reći i da postoje dvije vrste korisničkih uloga: menadžer i računalni operater. Računalni operater će biti zadužen za vođenje poslovanja kolodvora te će imati mogućnosti prijave u sustav, unos podataka, prikaz izvješća, praćenje posljednje lokacije autobusa i evidentiranje ukrcavanja i iskrcavanja putnika. Menadžer će imati zadatak nadgledati vođenje poslovanja od strane računalnih operatera te će imati sve mogućnosti koje imaju zaposlenici uz dodatnu mogućnost kreiranja, brisanja te uređivanja korisničkih računa i prava pristupa. Zaposlenici i menadžer  posjeduju srednju razinu računalne i tehničke pismenosti.  

### &emsp;  2.4. Ograničenja
Budući da se radi o više korisničkih uloga, biti će potrebna prijava u sustav radi njegova korištenja. Prijava u sustav je nužna radi sigurnosnih razloga te prikupljanja statističkih podataka od strane samog sustava. S obzirom da se radi o sustavu za upravljanje poslovanjem, softver neće biti javno dostupan za instalaciju, nego će se instalacijski paket nalaziti na menadžerovom računalu koji će po potrebi instalirati softver na željena računala. Također, sustav će biti u izravnoj interakciji s GPS sustavom kako bi omogućio praćenje lokacija vozila te s postojećim sustavom za kupovinu karata kako bi omogućio automatsku verifikaciju karata te praćenje putnika u vozilima. S obzirom na problemsku domenu i karakteristike rješenja, nije uočeno postojanje dodatnih ograničenja: ne radi se o sigurnosno kritičnoj domeni; hardverske karakteristike današnjih računala su više nego dovoljne za rad sa softverom; zakonski i korporativni propisi i regulative ne utječu na razvoj sustava. Od izvođača se očekuje da razvoj softverskog rješenja Bus Sustav upravljanja gradskim prijevozom putnika bude u skladu sa dobrim praksama struke, međutim, naručitelj ne postavlja specifična ograničenja s obzirom na metodološki pristup, alate i tehnologiju izrade.

### &emsp; 2.5. Pretpostavke i ovisnosti
 Budući da su podaci o voznom parku, autobusnim stanicama, voznim linijama i voznim redovima podložni promjenama te postoji mogućnost dodavanja nove kategorije podataka, tijekom razvoja softvera može se dogoditi promjena odnosno dodavanje novih zahtjeva. Osim toga, u vremenskom periodu izrade softverskog rješenja Bus Sustav upravljanja gradskim prijevozom putnika se ne očekuju takve izmjene u odabranoj tehnologiji ni promjene u zakonskoj regulativi kakve bi izazvale promjene na razini softverskih zahtjeva.  

### &emsp; 2.6 Ostalo
Nema potrebe za elaboracijom dodatnih aspekata.

# 3. SPECIFIČNI FUNCKIONALNI ZAHTJEVI

| Identifikator | FZ-1 |
|-|-|
| Zahtjev | Sustav će omogućiti pristup samo autentificiranim korisnicima |
| Obrazloženje | Sustav upravljanja gradskim prijevozom putnika mora ograničiti pristup osjetljivim podacima(vozni park, vozni red, vozne linije i autobusne stanice) tako da ih samo ovlaštene osobe(menadžer i računalni operatori) smiju čitati, mijenjati i brisati. |
| Način provjere | Upis ispravnih korisničkih podataka treba rezultirati uspješnom autentifikacijom te omogućiti korisniku daljnji rad u sustavu. U slučaju unosa pogrešnih korisničkih podataka autentifikacija treba biti neuspješna te daljnji rad u sustavu biti nemoguć. |
| Prioritet | 1 |
| Izvor | Zaposlenici Autobusnog kolodvora Varaždin |

| Identifikator | FZ-2 |
|-|-|
| Zahtjev | Sustav će omogućiti ručni unos potrebnih podataka |
| Obrazloženje | Prilikom uvođenja sustava potrebno je u sustav unijeti sve  važne podatke koji će omogućavati poslovanje kolodvora što uključuje definiranje vozila u voznom parku, autobusnih stanica, voznih linija i voznog reda. |
| Način provjere | Nakon unosa potrebnih podataka, ti isti podaci trebaju biti trajno zapisani i vidljivi u Sustavu upravljanja gradskim prijevozom putnika. |
| Prioritet | 2 |
| Izvor | Zaposlenici Autobusnog kolodvora Varaždin |

| Identifikator | FZ-3 |
|-|-|
| Zahtjev | Sustav će omogućiti uređivanje unesenih podataka |
| Obrazloženje | S obzirom da se vozni redovi, vozne linije i ostali prethodno navedeni podaci mogu mijenjati, potrebno je omogućiti unos novih i  mijenjanje postojećih podataka potrebnih za vođenje  poslovanja kolodvora. |
| Način provjere | Promjene nastale unosom novih, uklanjanjem i uređivanjem postojećih podataka trajno su zapisane i vidljive u sustavu. |
| Prioritet | 2 |
| Izvor | Zaposlenici Autobusnog kolodvora Varaždin |

| Identifikator | FZ-4 |
|-|-|
| Zahtjev | Sustav će omogućiti prikaz unesenih podataka  |
| Obrazloženje | Zaposlenici kolodvora moraju  svakom trenutku vidjeti autobuse koji se nalaze u voznom parku, autobusne stanice, vozne redove i vozne linije koji su prethodno uneseni u sustav radi vođenja poslovanja kolodvora. |
| Način provjere | Svi podaci trebaju biti vidljivi zaposlenicima. |
| Prioritet | 2 |
| Izvor | Zaposlenici Autobusnog kolodvora Varaždin |

| Identifikator | FZ-5 |
|-|-|
| Zahtjev | Sustav će omogućiti pretraživanje, filtriranje i sortiranje unesenih podataka |   |
| Obrazloženje | Zbog velike količine podataka koja će se s vremenom još više povećavati, zaposlenicima je potrebna mogućnost da pretraže, filtriraju i sortiraju podatke po željenim kriterijima radi lakše snalažljivosti među podacima. |
| Način provjere | Poredak prikaza podataka se mijenja ovisno o unesenim kriterijima. |
| Prioritet | 4 |
| Izvor | Zaposlenici Autobusnog kolodvora Varaždin |

| Identifikator | FZ-6 |
|-|-|
| Zahtjev | Sustav će omogućiti izradu izvještaja s odabranim podacima   |
| Obrazloženje | S obzirom da zaposlenici često raspravljaju o linijama i voznom redu autobusa,  sustav treba nuditi mogućnost odabira željenih podataka koje će promatrati te izrade izvještaja s odabranim podacima u pdf formatu. |
| Način provjere | Generiran je pdf dokument sa željenim podacima. |
| Prioritet | 3 |
| Izvor | Zaposlenici Autobusnog kolodvora Varaždin |

| Identifikator | FZ-7 |
|-|-|
| Zahtjev | Sustav će omogućiti praćenje posljednje lokacije autobusa   |
| Obrazloženje | Radi sigurnosnih i logističkih razloga zaposlenici moraju u svakom trenutku znati gdje se nalazi koji autobus. Preciznost lociranja treba biti razini stanice, odnosno sustav treba pratiti i zapisivati u kojem se trenutku na kojoj autobusnoj stanici nalazio pojedini autobus. |
| Način provjere | Podaci o posljednjoj lokaciji svakog autobusa trebaju biti trajno zapisani i vidljiva u Sustavu upravljanja gradskim prijevozom putnika. |
| Prioritet | 5 |
| Izvor | Zaposlenici Autobusnog kolodvora Varaždin |

| Identifikator | FZ-8 |
|-|-|
| Zahtjev | Sustav će omogućiti praćenje putnika koji ulaze i izlaze iz autobusa |
| Obrazloženje | Radi izbjegavanja gužvi, prodaja karata će se vršiti na kiosku prije same vožnje autobusom te će se kupljenje karte moći skenirati na skeneru u autobusima. Skener će skenirati kartu i evidentirati putnika u autobusu putem komunikacije sa sustavom te zapisivanjem evidentiranih podataka u njegovu bazu podataka. Putnik će kartu ponovo skenirati prilikom izlaza iz autobusa kako bi se evidentirao izlazak. Time će se pratiti koji su putnici putovali kojim autobusom, koliko ih je bilo ukupno te koliko ih je bilo u svakom određenom trenutku vožnje.  |
| Način provjere | Podaci o putnicima u svakom autobusu kod svake vožnje trebaju biti trajno zapisani i vidljivi u Sustavu upravljanja gradskim prijevozom putnika. |
| Prioritet | 5 |
| Izvor | Zaposlenici Autobusnog kolodvora Varaždin |

| Identifikator | FZ-9 |
|-|-|
| Zahtjev | Sustav će pratiti statističke podatke |
| Obrazloženje | Osim prethodno unesenih podataka od strane zaposlenika sustav treba na temelju prethodno praćenih podataka o lokacijama autobusa te ukrcavanju i iskrcavanju putnika  sam generirati statističke podatke u svrhu praćenja i poboljšanja poslovanja kolodvora. Navedeni podaci trebaju uključivati: vozne linije sa najvećim i najmanjim zakašnjenjima, linije s najvećim brojem putnika, prosječno kašnjenje autobusa u odnosu na vozni red, prosječna iskorištenost kapaciteta autobusa i najčešće i najmanje korištene stanice od strane putnika. Sustav treba podatke pratiti svaki radni dan za svaku obavljenu vožnju na svakoj voznoj liniji.   |
| Način provjere | Statistički podaci trebaju biti trajno zapisani i vidljivi u Sustavu upravljanja gradskim prijevozom putnika. |
| Prioritet | 4 |
| Izvor | Zaposlenici Autobusnog kolodvora Varaždin |

| Identifikator | FZ-10 |
|-|-|
| Zahtjev | Sustav će omogućiti prikazivanje praćenih statističkih podataka. |
| Obrazloženje | Sve podatke koje je sustav unio u bazu podataka treba na organiziran način prikazati zaposlenicima. Sustav će prikazivati generirane podatke pomoću izvještaja u pdf formatu.   |
| Način provjere | Generiran je pdf dokument sa statističkim podacima. |
| Prioritet | 4 |
| Izvor | Zaposlenici Autobusnog kolodvora Varaždin |

### &emsp; 3.1. Dinamika realizacije zahtjeva 
U inicijalnoj verziji softvera biti će realizirani samo zahtjevi s najvećim prioritetom: To uključuje: 
* **FZ-1** Sustav će omogućiti pristup samo autentificiranim korisnicima 
* **FZ-2** - Sustav će omogućiti ručni unos podataka o voznom parku,  autobusnim stanicama, voznim linijama i voznom redu 
* **FZ-3** - Sustav će omogućiti uređivanje unesenih podataka 
* **FZ-4** - Sustav će omogućiti prikaz unesenih podataka  
* **FZ-6** - Sustav će omogućiti izradu izvještaja s odabranim podacima  

U narednim verzijama planirana je realizacija ostalih zahtjeva:
* **FZ-5** - Sustav će omogućiti pretraživanje, filtriranje i sortiranje unesenih podataka
* **FZ-7** - Sustav će omogućiti praćenje posljednje lokacije autobusa
* **FZ-8** - Sustav će omogućiti praćenje putnika koji ulaze i izlaze iz autobusa
* **FZ-9** - Sustav će pratiti statističke podatke
* **FZ-10** - Sustav će omogućiti prikazivanje praćenih statističkih podataka.

# 4. NEFUNCKIONALNI ZAHTJEVI
### &emsp; 4.1 Izgled softvera

**NZ-1** - Sustav će interakciju s korisnikom provoditi preko grafičkog sučelja <br>
**NZ-2** - Sustav će pratiti formalan*korporativni stil grafičkog sučelja <br>
**NZ-3** - Sustav će koristiti plavu paletu boja. (radi konzistentnosti s brendiranjem poduzeća) 

### &emsp; 4.2 Performanse softvera

**NZ-4** - Sustav će biti dostupan 24 sata na dan 365 dana u godini.
 
### &emsp; 4.3 Izvođenje softvera i okruženje

**NZ-5** - Sustav treba raditi na računalima s instaliranim Windows 10 ili novijim operacijskim sustavom.

### &emsp; 4.2 Sigurnost i privatnost

**NZ-6** - Sustav će samo računalnim operatorima i menadžerima omogućiti pristup.

# 5. SKICE ZASLONA
### &emsp;  5.1 Skica zaslona za prijavu u sustav
[![image](https://github.com/foivz/pi2024-zadace-lmihalina/assets/162357694/1bf69622-40a1-4758-bfd1-054fee7ff20b)](https://github.com/foivz/pi2024-zadace-lmihalina/assets/162357694/1bf69622-40a1-4758-bfd1-054fee7ff20b)

### &emsp;  5.2 Skica zaslona za prikaz voznog parka
[![image](https://github.com/foivz/pi2024-zadace-lmihalina/assets/162357694/1e1150c9-ead4-45f3-ba57-48eecf722a35)](https://github.com/foivz/pi2024-zadace-lmihalina/assets/162357694/1e1150c9-ead4-45f3-ba57-48eecf722a35)


### &emsp;  5.3 Skica zaslona za prikaz voznih linija
[![image](https://github.com/foivz/pi2024-zadace-lmihalina/assets/162357694/971cc4c6-2001-443b-a986-ee781aa6926f)](https://github.com/foivz/pi2024-zadace-lmihalina/assets/162357694/971cc4c6-2001-443b-a986-ee781aa6926f)


### &emsp;  5.4 Skica zaslona za prikaz detalja vozne linije 1
[![image](https://github.com/foivz/pi2024-zadace-lmihalina/assets/162357694/92a3452c-9d37-4e5a-933d-341e927f7d5b)](https://github.com/foivz/pi2024-zadace-lmihalina/assets/162357694/92a3452c-9d37-4e5a-933d-341e927f7d5b)

### &emsp;  5.5 Skica zaslona za uređivanje voznih linija
[![image](https://github.com/foivz/pi2024-zadace-lmihalina/assets/162357694/2680b778-dd28-48ae-86b1-56357a4f1323)](https://github.com/foivz/pi2024-zadace-lmihalina/assets/162357694/2680b778-dd28-48ae-86b1-56357a4f1323)

### &emsp;  5.6 Skica zaslona za prikaz svih provedenih vožnji 
[![image](https://github.com/foivz/pi2024-zadace-lmihalina/assets/162357694/aeb6d11e-5ae0-41de-ae3f-bd63db8a53b2)](https://github.com/foivz/pi2024-zadace-lmihalina/assets/162357694/aeb6d11e-5ae0-41de-ae3f-bd63db8a53b2)
