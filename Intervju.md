**1. Da li aplikacija treba da izgleda i funkcionise kao [Trello](https://trello.com/)**\
     _Trello je veoma dobra aplikacija ali je ujedno i previše napredna za svrhe koje su nam potrebne. Ideja definitivno jeste slična ali mnoge funkcionalnosti koje posjeduje Trello nisu potrebne za ovu aplikaciju._

**2. Posto je zadatak aplikacija za upravljanje personalnih taskova, zelim da provjerim da to nekim cudom ne znaci da se mora planirati da vise korisnika koristi isto radno mjesto (u biti, da nema timova koji dijele istu listu zadataka)?**\
     _Planirano je da aplikaciju koristi isključivo jedan korisnik. To je ujedno i jedna od karakteristika koja je razlikuje od Trello aplikacije. Dakle, ova aplikacija više služi kao personalni Trello, tj. riječ je isključivo o taskovima kojima može pristupiti korisnik koji ih je i kreirao._

**3. Ako je slucaj da ce biti vise, da li treba implementirati da mogu saradjivati, jedno drugo invite-at na projekte, da se mogu kreirati timovi, da se mogu kreirati uloge za korisnike i administrativne procedure?**\
     _Shodno odgovoru na pitanje 2, postoji samo jedan korisnik pa samim tim on je i administrator svih svojih taskova._

**4. Da li se mora implementirati autorizacija i autentifikacija korisnika**\
     _Da, mora._

**5. Da li ce se licni taskovi prezentovati karticama? Ako ne, kako zelite da vizualizirate zadatke?**\
     _Kada su u pitanju personalni taskovi ljudima generalno prvo padne na pamet upravo kartice ili tzv. sticky notes. Dakle, poželjno je da se personalni taskovi vizualiziraju na intuitivan i pregledan način a kartice upravo jesu jedan od njih. Naravno, ukoliko vi imate alternativni pristup koji smatrate da je također veoma dobar onda ste slobodni da ga koristite._

**6. Da li treba da se skupina logicki slicnih taskova mora skupiti u listu?**\
     _Taskovima je moguće pridružiti labelu/boju i na taj način korisnik sam sebi grupiše taskove na način koji on smatra pogodnim._

**7. Da li se mora osposobiti mogucnost da se kartice, ili njihov ekvivalent, prenose klikom misa i postavljaju u drugu listu?**\
     _Mogucnost mijenjanja pozicije kartice (u smislu labele, boje ili nešto slično) je neophodna ali nije neophodno da se isto realizuje preko Drag&Drop. Dovoljno je da se omogući funkcionalnost na recimo desni klik._

**8. Da li kartice treba samostalno kreirati, azurirati, gledati i brisati?**\
     _Kreiranje kartica isključivo radi korisnik. No, ažuriranje i brisanje kartica se može dešavati i automatski (na primjer ukoliko je na karticama iskazan vremenski rok)._

**9. Da li se liste kartica moraju kreirati, azurirati, gledati i brisati?**\
     _Listama kartica odnosno grupe kojima one eventualne mogu biti dodijeljene isključivo manipuliše korisnik koji koristi aplikaciju. Dakle, on i kreira i ažurira i briše liste/grupe._

**10. Da li treba omoguciti sljedece stvari unutar kartice:**\
*** Checklista** - _Da, može korisniku pomoći pri pregledu_
*** Dodavanje opisa zadatka** _Svakako_
*** Rok da se task uradi** _Da_
*** Postavljanje vizuelne labele na taskove** _Da, ali sa ovim nije neophodno previše komplikovati. Jedan dovoljan vid vizuelne labele može biti samo boja kartice_
*** Omoguciti upload fileova relevantnih za task** _Da_
*** Omoguciti kompatabilnost sa nekim eksternim APIem** _Zasad ne_
*** Eksterni emojis i stickeri** _Ne u smislu da ih korisnik može po volji koristiti ali da u smislu da aplikacija interno koristi neke stickere/emoji-e kao pomoćnu indikaciju. Na primjer, znak zvonceta kao indikacija da se bliži rok nekom tasku._

**11. Da li ce korisnik moci kreirati vise radnih mjesta (workspace)?**\
      _Poželjno je. Tada korisnik može imati workspace taskova vezanih za posao i recimo worskspace taskova koji su svakodnevni pristupni._ 

**12. Da li korisnik treba dobiti email notifikacije za rokove taskova?**\
      _Ne treba_

**13. Da li treba omogucit mijenjanje slike pozadine**\
      _Bilo bi veoma poželjno._

**15. Da li ce se workspace morati kreirati, azurirati, prikazivati i brisati?**\
      _Da_

**16. Da li treba ponuditi opcije za formatiranje, temu, font aplikacije i slicno?**\
      _Ne, ovo ostaje fiksno._

**17. Da li treba omoguciti kopiranje zadataka, listi zadataka i workspacea**\
      _Poželjno ali nije neophodno._

**18. Da li treba omoguciti arhiviranje zadataka, listi zadataka i workspacea (ne brisu se potpuno nego se samo "sakriju"). U biti moci cete vratiti podatke ako nesto pogrijesite.**\
      _Da!_

**19. Da li treba omoguciti exportovanje radne povrsine i dijeljenja iste sa drugima?**\
      _Ne, smatra se da su taskovi personalne i osjetljive prirode_

**20.Da li treba implementirati neku vrstu progress bara**\
      _Poželjno ali nije neophodno_

**21. Da li treba implementirati neku vrstu gantt tabele**\
      _Ne_

**22. Da li ce korisnik imati vise nivoa pristupa aplikaciji (Admin, usre, guest, itd.)**\
      _Korisnik je sam svoj gazda_

**23. Da li aplikacija treba da omoguci korisniku da promijeni vizuelni identit stranice**\
      _Nisam siguran da razumijem pitanje_

**24. Da li treba omoguciti pretragu taskova (search)**\
      _Da!_

**25. Da li aplikacija mora imati animacije?**\
      _Ne_

**26. Da li zelite da vam aplikaciju napravim ili da je naknadno odrzavam?**\
      _U zavisnosti od inicijalnog dizajna neće biti prevelike potrebe za održavanje_

**27. Kako zelite da se zove aplikacija?**\
      _PlsHelpMe_

**28. Da li zelite da aplikacija izgleda kako treba bez obzira na velicinu ekrana?**\
      _Naravno ali ovome ne morate davati više pažnje nego što je potrebno_