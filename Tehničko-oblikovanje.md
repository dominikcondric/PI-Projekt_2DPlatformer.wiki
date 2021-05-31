# **Organizacija koda**
## Zahtjevi i ciljevi
Cilj našeg projekta je stvoriti funkcionalnu igricu, koja će imati koherentnu priču od početka do kraja, te koja će se moći odigrati i biti cjelovita u zahtjevima koje smo postavili. Ti zahtjevi su : 

1. Arhitekturu koda koja će omogućiti optimizirano mijenjanje levela te dodavanje stvari(neprijatelji i ostali razni predmeti) u iste
2. Stvaranje zanimljivih 2D levela pomoću programa Tiled u kojima će biti zabavno, ali i donekle i zahtjevno igrati
3. Karakteriziranje i modeliranje glavnog lika naše igre, koje će imati razne moći(pucanje projektila, udaranje mačem) i bit će lagan i intuitivan za kontroliranje
4. Korisnik će moći kontrolirati lika i ispucavati projektile po pretisku tipke
5. Karakteriziranje i modeliranje zanimljivih neprijatelja
6. Osmišljavanje umjetne inteligencije u neprijateljima koja će reagirati na igrača i dobro s njime komunicirati
7. Svi entiteti će biti animirani
8. Igra ću pratiti ugodna glazba te će sve radnje imati zvučne efekte
9. Priča koja će imati više završetaka
10. Estetski zadovoljajući pixel art stil

Prvo što smo odlučili napraviti u projektu je koristiti LibGDX okruženje koje sadrži sve potrebne klase, sučelja te komunikaciju s OpenGl-om većinski obavlja za nas.
Između prve i druge kontrolne zadaće radili smo na tome da razdijelimo kod na modularne cjeline, kako bi svatko mogao raditi na svom dijelu koda i implementirati u igricu bez diranja drugih dijelova igrice. Time smo znatno olakšali budući posao i postavili odlične temelje za daljnje razvijanje igre. To smo napravili pomoću sljedećih klasa. Klasa koju smo naslijedili iz LibGDX okruženja je **Game**, a sučelja su : **Screen**, **Disposable**, **ContactListener**. Nadalje, smo koristili neke pakete od LibGDX-a, poput **graphics** koji komunicira s OpenGl-om, **box2D** koji simulira 2D fiziku, **math** za matematičke problema te **utils**, koji sadrži razne pomoćne metode. Oni su nam uvelike olakšali svaki dio razvijanja. Također smo koristili Tiled aplikaciju za konstruiranje levela, što nam je uvelike olakšalo taj dio posla i omogućio da se fokusiramo na bitne dijelove dizajniranja levela. Sve o Tiled-u je opisano tu [link](https://github.com/dominikcondric/PI-Projekt_2DPlatformer/wiki/Tiled).
## Klase
### Klasa Platformer 
Klasa **Platformer** je main klasa te joj je posao samo postaviti _screen_ na klasu **MainMenuScreen**. Screenovi su naslijeđeni iz **Game** klase koju nasljeđuje **Platformer** klasa te nam oni omogućuju razdjeljivanje igrice na više dijelova koji svatko obavlja svoj dio npr. Glavni menu(**MainMenuScreen**), screen u kojemu će se vrtiti igrica (**GameScreen**) i drugi koje još nismo implementirali no hoćemo u budućnosti, poput Game Over screena.

### Klasa MainMenuScreen
Klasa **MainMenuScreen** ima osnovan GUI koji omogućuje početak nove igre, nastavljanje stare ili zatvaranja programa. Ukoliko pritisnemo _new game_ ili _resume game_ prebacuje nas u **GameScreen** klasu. Ona također implementira **Screen** sučelje koje u sebi sadrži razne metode poput render, resize, dispose, itd.. Metoda render se koristi za crtanje na ekran, metoda resize za podešavanje veličine stage-a (klasa koja se bavi veličinom gledišta i rješava ulazne događaje) te metoda dispose koja se rješava svih stvari koje smo stvorili nakon što se maknemo s trenutnog screena.

### Klasa GameScreen 
Klasa **GameScreen** također implementira **Screen** sučelje, te iz njega koristi dispose i render metode. Svrha ove klase je postavljanje kamere koristeći graphics paket, dohvaćanje Tiled datoteka koje imaju informacije o pločama koje grade mapu, te za sada se bavi postavljanjem entiteta(neprijatelja i igrača) u scenu.
Ova klasa u render metodi postavlja scenu koju će prikazivati, tako da zove getActiveScene metodu iz klase **SceneManager**, koju ću kasnije detaljnije objasniti.

### Klasa Scene
Klasa **Scene** stvara fizički svijet koristeći box2D paket te u svom konstruktoru primajući Tiled mapu joj dodjeljuje fizičke karakteristike poput tog ako je čvrsta ili prozirna te postavlja gravitaciju. U metodi render dodaje poziva render metode svih entiteta koji su dodani u svijetu, a u update metodi poziva sve update metode entiteta(o kojima ćemo govoriti kasnije) te ih uništava odnosno miče iz svijeta ako su postavljeni da budu uništeni iz određenog uvjeta kojeg smo postavili.

### Klase SceneTrigger, EnemyTrigger i PlayerLocationTrigger
Klase EnemyTrigger i PlayerLocationTrigger nasljeđuju SceneTrigger klase te koriste za promjenu iz jedne scene u drugu ako je neki uvjet ispunjen. Za PlayerLocationTrigger je to određena pozicija u svijetu, a za EnemyTrigger je to ako je neki neprijatelj uništen. Oni boolean metodu isTriggered stave na true ako je uvjet ispunjen , te tako **SceneManager** zna kada mijenjati scenu.

### Klasa SceneManager
Klasa **SceneManager** postavlja aktivnu scene u setActiveSvene metodi, te prati okidače za promjenu scena u update metodi.

### Klasa Entity
Klasa **Entity** je apstraktna klasa namijenjena za nasljeđivanje od raznih klasa koje će biti entiteti. Ona sadrži addToWorld metodu koja stvara fizičko tijelo entiteta i postavlja ga u svijet, render metodu, koja crta teksturu tog entiteta, update metodu koja osigurava da se tekstura entiteta uvijek crta preko njegovog fizičkog tijela te isSetToDestroy boolean metodu  koja vraća boolean ovisan o tome jeli entitet postavljen da bude uništen.

### Klasa Player
Klasa **Player** je zadužena za stvaranje igrača, njegove animacije, te omogućuje kontrolu od strane korisnika. U svojem konstruktoru postavlja teksturu za igrača, te puni polja okvira za animacije koristeći TextureRegion, TextureAtlas i Animation klase. Slike iz kojih izvlačimo određene okvire za određene radnje(trčanje, skakanje) smo stvorili koristeći GDXTexturePacker aplikaciju koja napravi datoteku s lokacijama slika i njihovim veličinama čime ih je lako dodati u polja okvira. U svojoj addToWorld metodi stvara fizičko tijelo i njegovu veličinu. U update metodi provjerava za ulaz s tipkovnice čime se lik pomiče u svijetu ili puca projektil. Animacije rade tako da imamo Enum sa stanjima lika, pomoću kojih onda postavljamo pravu animaciju za pravo stanje.

### Klasa Enemy
Klasa **Enemy** je apstraktna klasa koja enkapsulira sve različite neprijatelje(za sada su to Slime i Ranged Guard). Ona sadrži primarno apstraktne metode ali i par metoda koje ce biti korištene u svim Enemy podklasama(kao npr. getDirection()).
Dodan je dodatni senzor hitbox, te funkcije za kretanje u smjerovima koje su dinamičke(vrjednosti brzine kretnje i velicina senzora se mogu mjenjati u samim podklasama).

### Klasa Slime
Klasa **Slime** je većinom dovršena, u njoj je implementiran kompletno jedan od neprijatelja koji se pojavljuje u ranijim levelima igre. Slime je klasični low level enemy u ovakvim tipovima igre.
Slime ima implementirani pathfinding, on prati playera kada mu uđe u vision senzor, te ga prati onda dok god nece pasti ako bude dalje pratio playera.
To je implementirano putem 2 varijable contactsLeft i contactsRight koje se inkrementiraju svaki put kada dva edgeboxa s donje ljeve i desne strane dotaknu dio platforme te se dekrementiraju kada taj kontakt zavrsi, ukoliko nema vise kontakata onda se slime nece kretati dalje u tom smjeru i postati ce neaktivan.
Također je implementirano da ako dotakne Playera on ce playeru sniziti HP, te ako ga player napadne poziva se onhit() metoda koja slimeu snizava HP, ako je HP=0 onda ga se uništava(postavlja se settodestroy()).

### Klasa RangedGuard
Klasa **RangedGuard** implementira neprijatelja, čuvara koji patrolira ljevo desno dok ne dođe do zida ili ruba pa se okrene i krece natrag, pathfinding sistem na koji ovo funkcionira je sličan kao kod Slime klase s dodatkom 2 senzor edgeboxa koji gledaju za kontakte s zidovima.
Kada player ude u vision guard se okrene prema playeru i puca arrow sa određenim cooldown. U buducnosti ce biti implementiran da ide direktno prema playeru a ne samo ljevo ili desno. 

### Klasa Fireball
Klasa **Fireball** se odnosi na projektil kojeg igrač može ispucati pritiskom na slovo f. Dodijeljena mu je animacija vatrene kugle i kada se pritisne f projektil se stvori desno ili lijevo od igrača s obzirom na kojoj strani smo ispucali, te putuje brzinom dok ne udari u neki fizički objekt nakon čega nestaje. Metode su mu slične klasi **Player**, samo prilagođene, te naravno nema mogućnosti ručnog pomicanja od strane korisnika kao što se može igrač. Dodana je onHit metoda koja postavi projektil za uništenje.

### Klasa CollisionListener
Klasa **CollisionListener** implementira **ContactListener** sučelje, kojemu je zadatak praćenje sudara između objekata u fizičkog svijetu. To radi metodom beginContact koja provjerava kontakte između 2 tijela, te ako su jedno od ta tijela projektil ili neprijatelj pozove njihovu onHit metodu, ili ako je jedno od ta dva tijela enemy sensor hitbox onda gleda je li ga dotakao player pa potom aktivira kretanje NPCa,
s razvojem aplikacije bit će dodavano više funkcionalnosti.

## Klasa SceneAnimation
Klasa **SceneAnimation** koristi se za skriptno animiranje scena. Potrebno ju je naslijediti te implementirati animate() metodu u kojoj se izvodi sekvenca događaja dok se animacija ne izvrši.

## Klasa Hud
Klasa **Hud** predstavlja sučelje koje informira igrača o statistikama glavnog lika te pruža grafičko sučelje za izbornik prilikom pauziranja igre. Također je u planu iskoristiti klasu za dijaloške okvire kako bi korisniku prenijeli priču unutar igre. Dok je igra pokrenuta vidljiv je život lika predstavljen sa _ProgressBar_ klasom te mogućnosti glavnog lika sa njihovim pripadajućim _cooldown_-ovima predstavljenim sa _Image_ i _Label_ klasama. Pritiskom na _Escape_ tipku, pozadina se prigušuje te se prikazuje izbornik s kojim se može interaktirati te izaći ili nastaviti igru.

## WBS
![Imgur](https://imgur.com/af2z6VL)
![Imgur](https://imgur.com/l94pjqZ)