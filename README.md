# Wayfield

Navigacija vas je dovela do cilja. Biste li se znali vratiti na polazište bez nje?

Wayfield je HCI eksperiment o snalaženju u virtualnom gradu. Uspoređuje četiri načina navigacije i prati koliko brzo sudionici stignu do odredišta, kako se vraćaju na polazište i koliko precizno pamte lokaciju cilja.

**[Pokreni Wayfield](https://patrik157.github.io/wayfield-navigation-study/)** · Hrvatski i engleski · 20–25 minuta

## Sudjelovanje

Otvorite poveznicu na računalu, odaberite jezik i nastavite kao gost. Nakon kratke vježbe slijedi osam zadataka. Svako sučelje isprobat ćete dvaput, jednom na jednostavnoj i jednom na složenoj karti. Redoslijed se mijenja među sudionicima.

| Sučelje | Što vidite tijekom odlaska |
| --- | --- |
| Minikarta | Grad odozgo, svoj položaj, smjer pogleda i odredište |
| Lebdeća oznaka | Oznaku cilja vidljivu i kad ga zaklanjaju zgrade |
| Navigacijska staza | Liniju na tlu koja prati najkraći prohodan put |
| Strelice smjera | Uputu za sljedeće skretanje |

Za kretanje koristite **WASD**, za pogled **miš**, a za pauzu **Esc**. Ako je istraživač odabrao kontroler, upute u aplikaciji prilagodit će se tom odabiru.

Za sudjelovanje je potrebno unijeti ime i prezime. Istraživač ih može povezati s odgovorima i snimljenim putanjama. Nakon završne ankete pričekajte potvrdu da su rezultati poslani.

## Pregled rezultata

Nakon administratorske prijave otvorite **Analitiku**. Za usporedbu povrataka nakon različitih načina navigacije odaberite **Povratak** i ostavite uključena sva četiri sučelja. U kartici **Sudionici** možete otvoriti pojedinu šetnju, a u **Anketi** provjeriti koliko se često omiljeno sučelje poklopilo s najbržim.

![Usporedba vremena dolaska i toplinska karta kretanja u Wayfieldu](docs/analitika.png)

*Prikaz koristi izmišljene podatke iz 24 probne sesije.*

Toplinska karta prikazuje koliko su se dugo sudionici zadržavali u pojedinim dijelovima grada. Svako polje pokriva 2 × 2 metra. Za kartu se uvijek koristi jedan raspored ulica.

Za daljnju analizu dostupni su CSV s odabranim šetnjama i sažetak po sučelju. Kartu možete preuzeti kao SVG, a trenutačni prikaz ispisati ili spremiti kao PDF.

## Tehnički detalji

Aplikacija radi u pregledniku. Sučelje je napisano u Reactu i TypeScriptu, 3D prikaz koristi Three.js, a za kretanje i sudare koristi se Rapier. GitHub Pages poslužuje aplikaciju. Rezultati gostiju spremaju se u Supabase, dok lokalne probne sesije ostaju u pregledniku istraživača.
