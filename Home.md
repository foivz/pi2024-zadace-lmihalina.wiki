 # Specifikacija softverskih zahtjeva za Bus Station Manager

 ##### **Kolegij:** Programsko inženjerstvo  
 ##### **Akademska goidna:** 2023/24  
 ##### **Autor:** Leonardo Mihalina  
 ##### **Datum:** 24.3.2024.  


 ## 1. UVOD 
 ### &emsp;  1.1. Svrha  

Ovaj dokument predstavlja specifikaciju softverskih zahtjeva za softver namijenjen upravljanjem gradskim prijeovozom putnika.  Specifikacija zathjeva je izrađena na temelju inicijalnih korisničkih zathjeva dostavljenih od strane zaposlenika Autobosnog kolodvora Varaždin. Ciljana skupina specifikacije zahtjeva su projekt menadžeri koji će biti zaduženi za upravljanje dinamikom izrade rješenja, dizajneri i programeri koji trebaju osmisliti i implementirati softversko rješenje te testeri koji će provjeriti ispunjava li rješenje postavljene zahtjeve. Osim kao podloga za daljnji razvoj, svrha dokumenta uključuje i ugovor između naručitelja(zaposlenika Autobusnog kolodvora Varaždin) i izvođača(odabranog poduzeća), pa ciljana skupina obuhvaća i naručitelje.

 ### &emsp;  1.2. Opseg

Gradskim prijevozom putuje velik broj putnika različitih dobnih skupina. Često je tim putnicima putovanje autobusom jedini način kako doći do njihova odredišta. Iz tog razloga ključno je da  kvaliteta usluge Autobusnog kolodvora Varaždin dostiže vrlo visoku razinu. Jedan od ključnih faktora koji utječu na kvalitetu usluge je vođenje poslovanja samog autobusnog kolodvora. Zaposlenici trenutno provode cijelo poslovanje  „na papiru“, no budući da to za sobom donosi niz nedostataka i problema, željeli bi digitalizirati poslovanje i prijeći na za to posebno namijenjen softver. Najočitiji problemi su: dugotrajnost i monotonost vođenja poslovanja odnosno unosa podataka, nedostatak izvještaja o poslovanju, pristupanje podacima moguće je samo u uredu u kojem se nalaze papiri s podacima, stvaranje gužve radi kupovine karata i nemogućnost putnika da pregledno vide vozni red. 

S obzirom na opisane probleme i očekivanja korisnika, predlaže se izrada novog softverskog rješenja nazvanog Bus Station Supervisor, koje bi zamijenilo postojeće vođenje poslovanja „na papiru“. Potrebno je naglasiti da softver obuhvaća isključivo vođenje poslovanja od strane zaposlenika Autobusnog kolodvora Varaždin, odnosno softver nije predviđen za uporabu od strane putnika, primjerice za prijavu putnika ni kupovinu karata. 

### &emsp;  1.3. Definicije, akronimi i skraćenice

### &emsp;   1.4. Reference

### &emsp;  1.5. Struktura dokumenta

## 2. OPĆENITI OPIS
### &emsp;  2.1. Perspektiva proizvoda
Bus Station Supervisor je zamišljen kao samostalno softversko rješenje koje će zamijeniti postojeći sustav vođenja poslovanja autobusnog kolodvora „na papiru“. Softversko rješenje biti će samostalni novoizrađeni sustav koji bi trebao sadržavati klijentsku aplikaciju koja će se izvoditi na računalu i zaposlenika. Softver će biti u interakciji s poslužiteljem u kolodvoru na kojem će se nalaziti DBMS sa svim relevantnim podacima za upravljanje. Izravna interakcija sa drugim sustavima koji nisu sastavni dio Evaluation Manager-a nije predviđena. Nadalje, Bus Station Supervisor nema potrebu za  izravnim korištenjem hardverskih ili komunikacijskih tehnologija. Predviđeno je da bilo kakva uporaba takvih resursa bude odrađena od strane operacijskog sustava ili “runtime” okruženja.

### &emsp;  2.2. Funkcije proizvoda
Budući korisnici softverskog rješenja Bus station Supervisor očekuju od softvera slijedeće mogućnosti:

* Prijavu zaposlenika u sustav
* unos vozila u vozni park, autobusnih stanica, voznih linija i voznih redova
* mogućnost izrade strukturiranog izvještaja o voznom parku, stanicama, linijama i voznom redu
* praćenje posljednje stanice koju je autobus posjetio
* evidentiranje ukrcavanja i iskrcavanja putnika u autobus
* na temelju praćenih podataka generirati i prikazati statističke podatke

### &emsp;  2.3. Karakteristike korisnika
Korisnici koji će koristiti softversko rješenje Bus Station supervisor su menadžer  računalni operateri.  S obzirom da postoje dvije vrste korisnika, možemo reći i da postoje dvije vrste korisničkih uloga: menadžer i računalni operater. Računalni operater će biti zadužen za vođenje poslovanja kolodvora te će imati mogućnosti prijave u sustav, unos podataka, prikaz izvješća, praćenje posljednje lokacije autobusa i evidentiranje ukrcavanja i iskrcavanja putnika. Menadžer će imati zadatak nadgledati vođenje poslovanja od strane računalnih operatera te će imati sve mogućnosti koje imaju zaposlenici uz dodatnu mogućnost kreiranja, brisanja te uređivanja korisničkih računa i prava pristupa.   Zaposlenici i menadžer  posjeduju srednju razinu računalne i tehničke pismenosti.  

### &emsp;  2.4. Ograničenja
Budući da se radi o više korisničkih uloga, biti će potrebna prijava u sustav radi njegova korištenja. Prijava u sustav je nužna radi sigurnosnih razloga te prikupljanja statističkih podataka od strane samog sustava. S obzirom da se radi o sustavu za upravljanje poslovanjem, softver neće biti javno dostupan za instalaciju, nego će se instalacijski paket nalaziti na menadžerovom računalu koji će po potrebi instalirati softver na željena računala. S obzirom na problemsku domenu i karakteristike rješenja, nije uočeno postojanje dodatnih ograničenja: ne radi se o sigurnosno kritičnoj domeni; interakcija s drugim sustavima nije izravna i ne utječe u značajnoj mjeri na razvoj samog softverskog rješenja; hardverske karakteristike današnjih računala su više nego dovoljne za rad sa softverom; zakonski i korporativni propisi i regulative ne utječu na razvoj sustava. Od izvođača se očekuje da razvoj softverskog rješenja Bus Station Supervisor bude u skladu sa dobrim praksama struke, međutim, naručitelj ne postavlja specifična ograničenja s obzirom na metodološki pristup, alate i tehnologiju izrade.

### &emsp; 2.5. Pretpostavke i ovisnosti
 Budući da su podaci o voznom parku, autobusnim stanicama, voznim linijama i voznim redovima podložni promjenama te postoji mogućnost dodavanja nove kategorije podataka, tijekom razvoja softvera može se dogoditi promjena odnosno dodavanje novih zahtjeva. Osim toga, u vremenskom periodu izrade softverskog rješenja Bus Station Supervisor se ne očekuju takve izmjene u odabranoj tehnologiji ni promjene u zakonskoj regulativi kakve bi izazvale promjene na razini softverskih zahtjeva.  
