# A magyar kiadás változásai

[English](CHANGELOG-fork.md) | **Magyar**

A fork változtatásai a ZEsarUX 13.1-hez képest (az upstream `main` ág
fejlesztői változata; a v13.1-B1-hu.1 a 13.1 Beta 1-re épül). A ZEsarUX saját változásai a
[src/Changelog_hu](src/Changelog_hu) fájlban vannak (angolul:
[src/Changelog](src/Changelog)).

## Kiadatlan

### Fordítás

- **Optimalizált Windows-fordítás** (`-O2`): eddig a csomag optimalizálás
  nélkül fordult, és a Next emulációja lassú gépen nem érte el az 50 FPS-t
  (a mérésben 36–42 helyett 50 FPS).

### Virtuális billentyűzet

- **Újrarajzolt ZX Spectrum Next billentyűzet**: a fénykép helyett rajz, a
  Next valódi billentyűzete alapján (a gombok fölötti szavak, a NEW/STOP
  típusú kétszavas gombok, a blokkgrafikák, a BLACK keretben), ugyanabban a
  méretben és a gombok ugyanazon a helyen. Készítője:
  `tools/keyboards/next.py`.
- **PNG billentyűzetképek**: a program a `keyboards` mappában először a
  `.png` képet keresi (ugyanazzal a névvel), és csak ha nincs, a `.bmp`-t.
  A PNG beolvasása saját, a programban már meglévő miniz tömörítővel; a
  palettás, a szürke, az RGB és az RGBA PNG-k is jók (8 bit, legfeljebb 256
  szín).
- Az újrarajzolt képek (a közös gépek, a CPC 464 és a Next) **másfélszer
  nagyobb felbontásban**, PNG-ként: 1620 pixel szélesek (a CPC 1920), vagyis
  a gép eredeti képének háromszorosai. Így a 150% is éles (kettőből egy
  pixel), és a nagyobb méretek is élesek maradnak. A `keyboards` mappa ezekkel
  a képekkel kb. 6 MB-tal kisebb lett.
- **Két új méret: 250% és 300%** a Súgó menüben és a címsorra dupla
  kattintással (100 → 125 → 150 → 175 → 200 → 250 → 300 → 100%). A 300% az
  újrarajzolt képeknél képpontról képpontra mutatja a képet. A dupla kattintás
  a képernyőre nem férő méretet átugorja, és 100%-ra vált.
- **Minden billentyűzetkép PNG**: a többi gép képe is (veszteség nélkül, a
  színek és a paletta sorrendje változatlan). A `keyboards` mappa így
  20 MB-ról 6,8 MB-ra csökkent. Az upstream új BMP-képei továbbra is
  működnek.
- Javítva: a gomb sárga kiemelése néha ott maradt a virtuális billentyűzet
  ablakában, amíg az egér vissza nem került rá. Most eltűnik, amikor az egér
  kimegy az ablakból, és amikor az ablak háttérbe kerül vagy bezárul.

### Egér

- **A gép képébe kattintva nem nyílik meg a főmenü** (se bal, se jobb
  gombbal). Az asztalra, a felső sávra vagy a gombokra kattintva, illetve
  F5-tel továbbra is megnyílik. Eddig a gép képébe kattintás is megnyitotta,
  hacsak nem volt bekapcsolva a Kempston egér vagy a fénypisztoly.

### Sebesség

- **Az ablakok mozgatása nem akasztja meg az emulációt** (SDL2): húzás közben
  az ablak a helyén marad, csak egy keret követi az egeret (a címsor a
  célpozíciót mutatja), és az ablak az egérgomb elengedésekor kerül a helyére.
  A keretet a videokártya rajzolja a kész képre. Eddig minden egérlépésnél az
  összes ablak újrarajzolódott, sőt álló egérnél is képkockánként a húzott
  ablak teljes tartalma: Next géppel, ZX Desktoppal és nagy ablakkal (virtuális
  billentyűzet) a sebesség 24–33 fps-re esett, most 50 marad. A
  `--no-window-drag-outline` kapcsolóval az ablak húzás közben is
  újrarajzolódik, mint régen, de ez is gyorsabb lett: csak az érintett
  terület rajzolódik újra, és a címsor frissítése nem rajzolja újra az ablak
  tartalmát.

- **Gyorsabb Windows-build (LTO):** a fordító a teljes programot egyben
  optimalizálja, így az utasításonként meghívott sok kis függvényt is be tudja
  építeni. Viktor mérése szerint Windowson a 28 MHz-es Next kb. 20%-kal
  kevesebb CPU-t használ (egy magra vetítve kb. 49% helyett kb. 39%).

- **Csak a változott képrész megy fel a videokártyára** (SDL2): eddig minden
  képkockában az egész ablak képe felment (ZX Desktoppal Full HD-n 8 MB), most
  csak a 32×32 képpontos darabok közül azok, amelyek változtak (a Next-en ZX
  Desktoppal kb. 1 MB). Windowson kicsi a nyereség (kb. 0,3 ms/képkocka), mert
  a videokártya gyorsan veszi fel a képet. Kikapcsolható:
  `--sdl-full-texture-upload`.

- **Az alsó állapotsor szövege nem tűnik el** a menü megnyitásakor vagy egy
  ablak mozgatása után. (A gyorsítások óta a menü megnyitásakor a kép nem
  rajzolódik újra teljesen, és az állapotsor törlése után a szövege csak ott
  jelent meg újra, ahol megváltozott.)

### Hang

- **Nem csúszkál a hang magassága** (jó minőségű hang): a hangpuffer
  szintjét tartó sebességigazítás eddig ±2%-ig húzhatott, és 1–2 másodperc
  alatt reagált. Egy rendszerakadás (Windowson néhány kihagyott képkocka)
  után így a hang 10–20 másodpercig akár 1,4%-kal (kb. negyed félhanggal)
  mélyebben szólt, és hallhatóan fel-le csúszott. Most legfeljebb ±0,5%
  (kb. 9 cent), és lassan változik: egy lassú rész követi az emulátor és a
  hangkártya órájának állandó eltérését, egy kicsi (±0,2%) a pillanatnyi
  ingadozást, a puffer szintjét kb. 4 másodpercre átlagolja, és a cél körüli
  ±10%-on belül nem igazít.

### ZX Spectrum Next

- **A Next CTC-je nem késik a megszakítások miatt**: a CTC nem kapta meg
  a megszakítás elfogadásának idejét (a visszatérési cím mentése, a vektor
  olvasása), így sok megszakításnál lassabban járt. Az NXModPlayer
  (másodpercenként kb. 35 000 megszakítás) emiatt 2,3%-kal lassabban és
  mélyebben szólt, mint a JNEXT-ben. Most a CTC pontosan 28 MHz-ről jár.
- **A Next NextReg-regiszterei a valódi géphez hasonlóan olvashatók
  vissza** (a VHDL és a JNEXT alapján, egy írás/visszaolvasás teszttel
  összevetve): az NR 0x03 7. bitje a 9 bites palettaírás félállapota (nem a
  beírt bit), az NR 0x09 3. bitje 0 és a scanline-erősség a képkocka elején
  érvényesül, az NR 0x22 6–3. bitje 0 és a 7. (INT) csak olvasható, az NR
  0xC0 4. bitje 0, az NR 0xCA (UART-megszakítások) 0; az NR 0x06 2. és az
  NR 0x0A 7–5. bitje csak konfigurációs módban írható; a nem létező bitek
  nem tárolódnak (0x0B, 0x12/0x13 – a Layer 2 bankja így nem mutathat a
  2 MB fölé –, 0x2F, 0x4C, 0x68, 0x6A, 0x6E/0x6F, 0x70, 0x71, 0x85, 0x89,
  0x8A, 0x8F, 0xC4, 0xC6, 0xCC, 0xCE, 0xD8). Reset után a 0x7F és a
  0x82–0x89 a valódi gép alapértékét kapja.
- **A Next NR 0x64 regisztere (a copper sor-eltolása) működik**: a
  sorszámláló a kép első soránál az NR 0x64 értékéről indul, és ezt
  használja az NR 0x1E/0x1F olvasása, a sor-megszakítás és a copper WAIT
  utasítása is (mint a valódi gépen). Eddig az NR 0x64-nek nem volt hatása.
- **A Next 60 Hz-en is fut** (NR 0x05 2. bit, a firmware `50_60hz`
  beállítása): eddig a Next 60 Hz-es beállítással is 50 Hz-es, 312/311
  soros képkockákkal ment, így a programok és a zene a 60 Hz-re állított
  gépen kb. 20%-kal lassabbak voltak. Most a valódi géphez hasonlóan a
  képkocka elején vált: 264 sor (8 kioltott, 32 szegély, 192 kép, 32
  szegély), a sorszámláló és a sor-megszakítás ehhez igazodik, a Pentagon
  időzítés mindig 50 Hz-es. A kép ugyanott marad, mint 50 Hz-en; a 60 Hz-en
  hiányzó 24-24 keretsort fent és lent a legközelebbi keretsor tölti ki, így
  nincs fekete sáv. Másik gépre váltva a saját 50/60 Hz-es beállítás
  visszajön.
- **A Next processzora valós időben 3,5 MHz-en fut**: a képkocka hossza a
  valódi gépé (VGA 0, 28 MHz-es órajel): +3-as időzítéssel 50 Hz-en
  20 259 µs, 60 Hz-en 17 198 µs. Eddig a ZEsarUX fix 20 ms-os képkockát
  vett, így a hangok kicsit eltértek (az időzítés javítása után +1,3%-kal,
  60 Hz-en +3,2%-kal magasabbak lettek volna).
- **A hang nem némul el a hangmeghajtó újraindítása után** (SDL2, jó
  minőségű hang): ha a meghajtó futás közben újraindult (pl. a Next
  időzítésének váltásakor vagy az emuláció sebességének állításakor), és
  közben csend volt, a hangeszköz szünetelő állapotban maradt.
- **A Next képidőzítése az NR 0x03 szerint** (48K, 128K/+2, +2A/+3,
  Pentagon): eddig a ZEsarUX csak 3,5 MHz-en váltott időzítést, és minden
  turbóváltás visszaállította a 48K-sat, így a NextZXOS alatt (amely
  28 MHz-en állítja be) a Next mindig 224 T-s sorokkal és 312 soros
  képkockákkal futott a +3-as 228 T és 311 sor helyett (a sorszámláló 3,5
  MHz-en 2 sorral többet mért, mint egy KS3). Most a valódi géphez hasonlóan
  a képkocka elején vált, a turbóváltás után is megmarad, és a ZSF-ből is
  visszajön; a 128K és a 48K BASIC a saját időzítését kapja. Az időzítés
  csak a 7. bittel, felhasználói zár nélkül változik, a 3. bit a zárat
  váltja, a 7. bit nem olvasható vissza. Tesztprogram a KS3-hoz:
  `src/tests/next/nrtest` (NextReg-visszaolvasás és sorszámláló).
- **A Next DMA-ja a valódi gép idejével fut** (egy KS3-on mért értékek
  alapján, a 3.02 és a 3.03 core-ral): bájtonként az olvasás és az írás
  ciklushossza (2/3/4 órajel), előosztóval (prescaler) legalább
  előosztó × 32 db 28 MHz-es órajel a processzor sebességétől függetlenül;
  folyamatos módban a processzor áll, és nem fogad megszakítást, löketes
  (burst) módban előosztóval közben fut. Eddig minden azonnal lement, így a
  DMA-val lejátszott minták (pl. hangok a DAC-on) egy kattanássá rövidültek.
  A blitterre (zxnDDMA) is érvényes. A DMA portja visszaolvasható (állapot,
  számláló, címek). Tesztprogram a KS3-hoz: `src/tests/next/dmatest`.
- **Windowson a 28 MHz-es Next már nem néma**: a jó minőségű hang
  órajelének számítása Windowson túlcsordult (ott a `long` 32 bites), ha a
  Next 28 MHz-en futott. Ilyenkor egyetlen hangminta sem készült, és minden
  elnémult, pl. az NXModPlayer is. 14 MHz-ig nem jött elő, Linuxon soha.
  A „Next DAC” ablak címe sem „Következő DAC” többé.
- **CTC és teljes hardveres IM2 megszakításvezérlő a Next-en** (a VHDL, ill.
  a JNEXT alapján):
  - új a **CTC** (Z80 CTC-szerű, 4 csatornás időzítő/számláló a
    0x183B–0x1B3B portokon): időzítő és számláló mód, 16-os és 256-os
    előosztó, a csatornák láncolása (egy csatorna nullára futása a
    következőt lépteti), megszakítás engedélyezése a NextReg 0xC5-tel;
  - **hardveres IM2 mód** (NextReg 0xC0 0. bit): minden forrás (vonal-
    megszakítás, CTC csatornák, ULA) a saját vektorán jelentkezik, a VHDL
    szerinti prioritással; amíg egy kezelő fut (RETI-ig), az alacsonyabb
    prioritású források várnak;
  - működnek a NextReg **0xC8/0xC9** állapotbitjei (1 beírása törli), a
    **0x20** (olvasva az állapot, írva feltétel nélküli megszakítás), és a
    0xC0 olvasva a CPU megszakítási módját is mutatja;
  - pulzus módban (alapállapot) a CTC is a szokásos megszakítást adja.
  Ettől szól például az **NXModPlayer** (eddig néma volt és megállt). Teszt:
  `src/tests/tbblue_ctc_im2.py` (21 eset). A CTC, az IM2 és a DFFD port
  állapota a ZSF-mentésbe is bekerül (új, 200-as blokk; a régebbi ZEsarUX
  figyelmeztet rá, de betölti a mentést), így visszatöltés után is szól a
  lejátszó. Még hiányoznak az UART-megszakítások.
- **Next lapozás a valódi gép szerint** (a JNEXT, vagyis a VHDL alapján):
  - működik a **lapozászár** (a 7FFD port 5. bitje, pl. 48K BASIC-ben):
    zárás után a 7FFD, 1FFD és DFFD írása hatástalan, a NextReg 0x08 7. bitje
    feloldja, olvasva a zár fordítottját adja;
  - új a **DFFD port**: a régi, 128K-s lapozással is elérhető a 128K fölötti
    memória (a bank 7 bites);
  - a **NextReg 0x8E** írása már nem törli az árnyékképernyő, a zár és a
    lemezmotor bitjét, és a zárat megkerüli; olvasva a portok mostani
    állapotát adja (eddig a legutóbb beírt értéket);
  - a +3 **csupa RAM** módjából kilépve a felső 16K a beállított bankra
    áll vissza (eddig a 0-s bankra);
  - a DFFD írása nem választ AY-regisztert. Teszt:
    `src/tests/tbblue_paging.py` (31 eset).
- **A kurzorbillentyűk a Next-en billentyűként működnek** (Caps Shift + 5,
  6, 7, 8), ahogy a valódi gépen, a joystick beállított típusától
  függetlenül. Eddig az emulált joystickot mozgatták, és mivel a Next
  firmware-e alapból Kempstont állít be, a 48K/128K BASIC-ben és a csak
  billentyűzetet olvasó programokban nem működtek. A régi viselkedés
  bekapcsolható a csak joystickot olvasó játékokhoz: Beállítások → Hardver →
  Joystick → *Kurzorbillentyűk joystickként (Next)*, ill.
  `--tbblue-cursor-keys-joystick`.
- **A Next egere teljesebb**: a Kempston egér (Beállítások → Hardver → Egér
  → Kempston egér) a Next-en a görgőt és a középső gombot is továbbítja, ahogy
  a valódi Next (a gombok portjának 7–4. bitje a görgő számlálója, a 2. bit a
  középső gomb). A Next 0x0A regiszterének gombcsere-bitjét (bal és jobb gomb
  felcserélése) is figyelembe veszi. Nyitott menünél a görgő a menüé marad.
- **Az AY a Next-en a 128K-val azonos hangerővel szól** (jó minőségű hang):
  a Next mindhárom AY chipje be van kapcsolva (TurboSound), és eddig minden
  chip a chipek számával osztva szólt, így egy csak egy chipet használó
  program (például a NextBASIC PLAY-je) a 128K hangerejének harmadával. Most a
  chipek hangja összeadódik, mint a valódi Next-en (a klasszikus hangon nem
  változott).
- **A Next DAC-jai a középértékről (0x80) indulnak**, és oda állnak vissza
  újraindításkor is, ahogy a valódi Next-en. Eddig 0-ról indultak: a nem
  használt DAC-ok a legkisebb értéken álltak, ami rejtett eltolást és nagyobb
  pattanást okozott a DAC első írásakor.
- **A Next ROM-jában alapból nincs turbókorlátozás**: a „Turbó korlátozása a
  ROM-ban” (Beállítások → Hardver → CPU) alapból ki van kapcsolva, így a
  NextBASIC `RUN AT 3`-ja valóban 28 MHz-en fut (eddig a ROM-ban 14 MHz-re
  korlátozódott). A mentett beállítás megmarad: aki eddig elmentette a
  korlátozást, annál a menüben egyszer ki kell kapcsolni. A `--help` szövege
  is javítva (a `--tbblue-max-turbo-rom` alapértéke 4).
- **A Next blittere (zxnDDMA, core 3.03)**: a Next DMA-ja megkapta a 3.03-as
  core új parancsait (csak a 0x6B porton): 24 bites fizikai címek (`$D7`,
  `$DB`), téglalap másolása (sorhossz, sorok száma, sorlépés: `$E3`, `$E7`,
  `$EB`, `$EF`), átlátszó szín (`$F3`), kitöltés (`$F7`), Layer 2-es X,Y cél
  256×192-es és 320×256-os módban, a rejtett Layer 2 képernyő (0x13-as
  regiszter), a módok kapcsolója (`$DF`), és a `$C3` ezeket törli. A
  System/Next 26.11a `docs/zxnDDMA/zxnddma.gde` leírása szerint készült. A
  Next ezért mostantól **3.03.03-as core-nak** mutatja magát (eddig 3.02.03).
  Az átvitel, ahogy a ZEsarUX DMA-ja eddig is, nem fogyaszt processzoridőt,
  ezért az időt mérő programok a valódinál gyorsabbnak látják. A DMA `$CF`
  (load) parancsa mostantól visszatölti a kezdőcímeket, ahogy a valódi gépen:
  enélkül a csak `$CF $87`-tel ismételt átvitel ott folytatódott, ahol az
  előző véget ért. A disztribúció kilenc zxnDDMA-példaprogramja fut. Teszt:
  `src/tests/tbblue_zxnddma.py`.

### Háttértár

- **Az MMC- és IDE-kép tartós írásakor csak a megváltozott szektorok
  kerülnek a lemezre**: a program megjegyzi, melyik 512 bájtos szektorba írt
  a gép, és a másodpercenkénti mentéskor csak ezeket írja a fájl megfelelő
  helyére (a .hdf fejléce után), az egymás mellettieket egyben. Eddig minden
  változáskor a teljes képet kiírta: egy 2 GB-os Next-kártyánál egy mentés
  vagy a beállítások változtatása 2 GB írást és érezhető megakadást okozott,
  most néhány kilobájtot (a NextBASIC SAVE például 2,5 KB). Ha a fájl
  hiányzik vagy kisebb a vártnál, a program a régi módon a teljes képet írja.
- Az 1 GB-nál nagyobb kép figyelmeztetése ennek megfelelően: „Az 1 GB-nál
  nagyobb MMC lassabban töltődik be, és ugyanennyi memóriát foglal” (a kép
  továbbra is egészben a memóriába töltődik).

### Upstream

- Beolvasztva az upstream 2026-12-30-i állapota (7 commit): a MIDI-felvétel
  menüje (Audio Chip to .mid) a felvétel indítása, leállítása, szüneteltetése
  és a mentés után bezárul. A felvétel a forkban továbbra is működik az AY
  lejátszóval is.
- Beolvasztva az upstream 2026-12-29-i állapota (18 commit): a számológép
  kiemeli az utoljára megnyomott műveletet; a TV-beállítások módosítás közben,
  azonnal hatnak; jobb véletlen sorrend az AY lejátszóban; a Turbo Vision
  stílus színei; átfogalmazott figyelmeztetés a Veszélyzónában.
- Beolvasztva az upstream 2026-12-27-i állapota (35 commit): az emulált kép
  az asztal hátterén is megjeleníthető (`--daviddesktop-render-emulated-display`,
  csak Spectrum, alapból kikapcsolva; nagy ablaknál nagyon lassú); az emulált
  képernyő ablaka 50/60 Hz-es váltáskor is átméretezi magát; átrendezett
  asztalméret-beállítások; az AY lejátszó a Hang menü elejére került; az „AY
  beszéd” új neve „AY hangminták”; az Extra alkalmazásoknak saját ikonja van,
  és ugyanaz nem tölthető be kétszer; a memóriazóna váltása nem zárja be a
  többi menüt; a tömör CPU-statisztikában nem maradnak ott régi számjegyek.
  Az AY sztereó beállítása továbbra is az AY-keverőben van.
- Beolvasztva az upstream 2026-12-19-i állapota (38 commit): **az
  Ablakváltó új neve Programdokk** (Process Dock), és programok tűzhetők ki
  rá (jobb kattintás: *Kitűzés a Programdokkra*; `--process-switcher-pin-window`):
  a kitűzött programra kattintva megnyílik, akkor is, ha nincs nyitva; Extra
  alkalmazások: induláskor betölthetők (`--extra-app-load`), a nyitva hagyottak
  a beállításokkal együtt mentődnek; Next: Radastan képmód (128×96, 16 szín);
  hibaüzenet, ha a Fájlkezelőben nem sikerül a másolás; ZXInfo-böngésző az új
  API-val. A fork Programdokkja továbbra is jobb alul van. A Programdokk
  „védett” beállítása eddig „rögzítve” volt, hogy ne keveredjen a kitűzéssel.
- Beolvasztva az upstream 2026-12-14-i állapota (36 commit): **a ZEsarUX
  verziója 14.0-RC** (a fork így „14.0-RC-hu.1”-ként jelenik meg); kilépéskor
  beállítható, hogy induláskor újranyíljanak-e az ablakok; Extra
  alkalmazások: a parancsértelmező bővült (képernyő, egér, AY-hangerő,
  memória kiolvasása), betöltéskor nem nyílik meg az információs ablak;
  Scorpion: javított Kempston joystick és TR-DOS-portok, TRD-lemezzel nem
  omlik össze; TS2068: az EXROM mind a nyolc 8 KB-os helyen látszik; TSConf:
  a DAC alapból bekapcsolva; PCW: javított hangminta-túlcsordulás; javított
  fájlválasztó az egyedi ROM-nál; bővült GYIK. Az AY sztereó beállítása
  továbbra is az AY-keverőben van.
- Beolvasztva az upstream 2026-12-07-i állapota (19 commit): a ZX Desktop
  ikonjainak mozgatásakor rács látszik, az új ikon és fájlhivatkozás az egér
  helyére kerül, jobb fájltípus-szűrők; Scorpion: normál sebességen az
  utasításlehívás páros ütemre igazodik; Extra alkalmazások: hangjelzés,
  kikapcsolható billentyűismétlés. A Smart Load szűrőlistájában a fork
  `pt3` és `vt2` kiterjesztése megmaradt.
- Beolvasztva az upstream 2026-12-02-i állapota (11 commit): az **Extra
  alkalmazások** két menüpontja az Extrák menüben (*Extra alkalmazások
  listája*, *Extra alkalmazás betöltése*); az alkalmazások saját
  ablakméretet és címet adhatnak meg, hangot adhatnak ki (TONE), nagyobb
  tömböket és szövegkezelést kaptak; javítva az ablakok helyének mentése.
- Beolvasztva az upstream 2026-12-01-i állapota (23 commit): két új FX
  videóeffekt (*Sphere*, *Fire*), javított *Magnetic Field* és *Pixelate*,
  az effektek jól követik az egeret; **Extra alkalmazások** (kísérleti,
  Extrák menü: kis Forth-programok saját ablakban; a felület magyarul
  is). Az effektek neve – mint a többi FX-effekté – angolul marad.
- Beolvasztva az upstream 2026-11-28-i állapota (4 commit): **gépleírás**
  (*Gép leírása* a Hibakeresés menüben és a ZX Desktop ikonjainak helyi
  menüjében: rövid ismertető az éppen futó gépről); mind a 75 gép leírása
  magyarul is; a BaseConf szövegmódjának betűkészlete memóriazónaként a
  hibakeresőben.
- Beolvasztva az upstream 2026-11-27-i állapota (14 commit): a beépített
  **Next SD-kártyakép** (`tbblue.mmc`, 64 MB) a 26.11a disztribúció
  (NextZXOS 2.10a, firmware 1.46; eddig NextZXOS 2.06H); Linux AppImage és
  Docker build (`--enable-appimage`, `--enable-docker`); ha egy lemez- vagy
  kártyakép nem írható, az üzenet: „… A tartós írás kikapcsolva” (a fork
  szektoronkénti MMC/IDE írása is így jelzi).
- Beolvasztva az upstream 2026-11-25-i állapota (38 commit): a **Next-en
  teljes képernyőn** nem kapcsolja ki a keretet (ott nem lehet); a
  **pisztoly és a Spectrum Doodler** helye jó a külön ablakban megjelenő
  gépképen is (a fork nagyításával, az ablakhoz igazítással és a
  görgetéssel együtt); ZX Desktop nélkül a gép helyén a téma háttérszíne
  látszik, ha a kép ablakban van; **bármelyik gép képernyője menthető SCR
  fájlba**, és a nem Spectrum gépek ZSF-mentéseiben SCR előnézet van
  (*ZSF mentése képernyővel*, `--zsf-no-save-scr`, magyarul is); javított
  BMP-fejléc; pillanatkép a memóriában Jupiter Ace-en, Sam Coupé-n és
  Z88-on is; a Master System kazetta saját memóriája; MK14 keret nélkül;
  Linux AppImage előkészítése. A fork saját README-je nem változott.
- Beolvasztva az upstream 2026-11-22-i állapota: az **MK14** kijelzője
  szimulált valódi képpel jelenik meg, és kisebb a processzorterhelés, amíg
  a *Színpaletták* ablak nyitva van.
- Beolvasztva az upstream 2026-11-21-i állapota: **ikon másolása** a ZX
  Desktop ikonjainak helyi menüjében (*Ikon másolása*, magyarul is), a
  rácshoz igazításnál az ikonok nem csúsznak a felső szél fölé. Ezzel a
  2026-11-20-i behozatal forráskód-változásai is bekerültek (azok az előző
  commitból kimaradtak).
- Beolvasztva az upstream 2026-11-20-i állapota: a vektoros betűkészlet
  hiányzó jelei (`[ \ ] ^ _ { | } ~`), új képernyőképek, a README-ben a
  DAVID Desktop név (a fork saját README-je nem változott).
- Beolvasztva az upstream 2026-11-19-i állapota: **Next: a hardveres IM2
  mód ULA-megszakítása** (a vektor az NR 0xC0-ból, az engedélyezés az
  NR 0xC4-ből, és új megszakítás csak a RETI után jön), a **Layer 2
  vágóablakának jobb széle** 320×256-os és 640×256-os módban; az ATM Turbo
  gyorsmentése (ZSF) és hibakeresője; Covox a BaseConf gépen; **az ikonok
  rácshoz igazítása** a ZX Desktopon (*Ikonok rácshoz igazítása*, magyarul
  is).

## v13.1-B1-hu.1 – 2026-11-18

A fork második kiadása, a ZEsarUX 13.1 Beta 1-re építve.

### Magyar felület

- Az upstream új *Emulált kijelző* beállításai (a gépkép a bal felső sarokba
  rögzítve vagy külön ablakban; korábban *Videókimenet*) magyarul.
- A fordítás a négy fork közös szójegyzékéhez igazítva:
  - *Browse*: Böngészés → **Tallózás** (a böngésző nevű ablakok, pl.
    Kazettaböngésző, maradnak);
  - *Cartridge*: cartridge → **kártya**, ROM-nál **ROM-kártya** (pl. *Kártya
    betöltése*, *Kártya kivétele*, *Timex kártya*);
  - a *Display* menü: Kijelző → **Megjelenítés** (gyorsbillentyű: j; a
    képernyőt jelentő „kijelző” marad, pl. *Emulált kijelző*);
  - *Stop emulation in menus*: megállítás → leállítás; *Autofire*: automata
    tűz → automatikus tűz; *Disabled save settings*: tiltva → kikapcsolva.
- A Transtape *Simulate reset press* menüpontja és ablakcíme „Reset gomb
  megnyomása” és „Reset gomb” (eddig „Újraindító gomb”), egyezően az ablak
  „OK. Reset gomb megnyomva” szövegével.

### Billentyűzet

- **Windowsos billentyűzetkiosztás a menükben is**: bekapcsolt beállítás
  mellett a menük és a szövegmezők (fájlnevek, keresés, számok...) azt a
  karaktert kapják, amit a rendszer ír, ahogy az emulált gép is. Magyar
  billentyűzeten a Shift+2 fájlnévben is `"`-t, az AltGr+V `@`-t ír; az
  ékezetes betűk ékezet nélkül mennek át. Az Enter, az Esc, a Backspace, a
  kurzorbillentyűk, a Tab, az F-billentyűk és a Ctrl vagy bal Alt
  kombinációk ugyanúgy működnek, mint eddig.

### Virtuális billentyűzet

- **Újrarajzolt billentyűzetképek**, ugyanazokkal a rajzokkal, mint az
  EightyOne forkban: Spectrum 16K/48K, Spectrum+ és 128, +2, +2A/+3, ZX80
  (alatta az INTEGRAL FUNCTIONS felirattal), ZX81 (TK82C, TK83, CZ1000),
  Timex Sinclair 1000 (saját, TIMEX feliratú képpel), TS1500, TK85, Jupiter
  Ace, TC2048 és TS2068. 1080 pixel szélesek, közvetlenül ebben a méretben
  rajzolva, így a 200% pixelre éles. A billentyűk helye az eddigi
  táblázatokból a rajzok billentyűire áthelyezve. A 16K a 48K képét mutatja,
  ahogy az EightyOne-ban. A spanyol 48+/128, az Inves és a többi gép képe
  nem változott.
- **Öt méret** a Súgó menüben és a címsorra dupla kattintással: 100%, 125%,
  150%, 175% és 200% (eddig 100, 150 és 200%), mint az EightyOne-ban.
- A Spectrum+ és a 128 képén a `!` kicsit vastagabb, a `'` kicsit vékonyabb,
  a `@` és a `#` a betűtípus saját arányaiban (eddig összenyomva, illetve
  széthúzva).
- **Újrarajzolt Amstrad CPC 464 billentyűzet** (a CPC 4128 is ezt
  mutatja): az eddigi fénykép helyett rajz, ugyanabban a méretben (1280×490),
  az EightyOne-os képek stílusában. A gombok helye a fényképről mérve, a
  billentyűtábla az új helyekre számolva; az L alakú ENTER mindkét része
  kattintható. A feliratok vastag betűsek, hogy kicsinyítve se
  mosódjanak el; a kis jelek (`*` `+` `-` `=` `_` `<` `>`) normál méretűek.
  Készítője: `tools/keyboards/cpc464.py`.
- A képek a `tools/keyboards/make_zesarux_keyboards.py` szkripttel
  készülnek az EightyOne fork rajzaiból (`Source/KBPics/svg`).
- Az ablak első megnyitáskor a 200%-os méretre igazodik a képhez. A
  rajzolt képek arányosan magasabbak, mint a régiek, ezért egy korábban
  elmentett ablakméretnél a kép mellett üres sáv maradhat. A címsorra
  duplán kattintva az ablak újra a képhez igazodik.

### Upstream

- Beolvasztva az upstream 2026-11-18-i állapota: a **ZX Desktop új neve
  DAVID Desktop** (az angol felületen), az ATM Turbo memóriazónái a
  hibakeresőhöz, kisebb javítások. A magyar felületen a név továbbra is
  **ZX Desktop** (Viktor döntése); a fordítások az új angol szövegekhez
  igazítva, így magyarul maradnak. A fork saját angol szövegei (pl. a gépkép
  méretének súgója, a ZX Desktop gombjának tooltipje) is DAVID Desktopot
  írnak. A parancssori kapcsolók (`--enable-zxdesktop` stb.) és a mentett
  beállítások nem változtak.
- Beolvasztva az upstream 13.1 Beta 1 (2026-11-17): **ATM Turbo 1/2 és ATM
  Turbo 2+/3 virtuális billentyűzet**, és a BMP-képek sorkitöltésének
  javítása (a néggyel nem osztható szélességű képek ferdén jelentek meg;
  a fork billentyűzet-méretezője is így olvassa a képet). A program verziója
  mostantól 13.1-B1-hu.1-ként jelenik meg. Az upstream új, egész szorzós
  billentyűzet-méretezése helyett a fork sajátja maradt (100–200%,
  bármilyen ablakméret, simítás, tárolt kép).

### Hang

- Megszűnt a *Jó minőségű hang* beállítás: ahol elérhető (az SDL2
  hangmeghajtóval, ez az alapértelmezett, és ez megy Windowson), mindig a
  jó minőségű hang szól. Eddig is alapból be volt kapcsolva, és nincs ok
  visszatérni a régi 8 bites hangra. Azokon a gépeken, amelyeknek még
  nem állítja elő a hangját, a klasszikus hangjukat alakítja át rá. A
  `--classic-audio` parancssori kapcsoló teszteléshez megmaradt, de már
  nem kerül a beállításfájlba.

### AY lejátszó és AY keverő

- **Pro Tracker 3 modulok** (`.pt3`, és a Vortex Tracker II szövegmodulok:
  `.vt2`) az AY lejátszóban, ugyanúgy, mint az `.ay` fájlok: a lejátszó
  saját szálán, bármelyik gépen, címmel, szerzővel, pontos hosszal és az
  ismétlés helyével, elhalkulással, tekeréssel, a keverővel, a hangchip
  ablakokkal és `.mid` felvétellel. Okos betöltéssel megnyithatók,
  felvehetők a lejátszási listába (mappával is), és szerepelnek a
  fájlszűrőkben. A lejátszó a Fuse forkból jön (a ZXTune alapján). A
  TurboSound modulokból egyelőre csak az első chip szól. Jó minőségű hang
  (az SDL2 hangmeghajtó) kell hozzájuk.
- Az **AY keverő** minden gépen megnyitható (*Hang > AY keverő*), azokon is,
  amelyekben nincs AY chip (48K, ZX81...): az AY lejátszó bármelyik gépen
  szól, és a zenéje a keverőn megy át.
- A **hangchip ablakok** (regiszterek, zongora, kotta, a chip adatai) AY chip
  nélküli gépen is megnyithatók, amíg az AY lejátszóban van dal; ilyenkor a
  lejátszó chipjét mutatják.
- A **Hangchipből .mid** az AY lejátszó zenéjét is rögzíti, AY chip nélküli
  gépen is: amíg a lejátszóban van dal, annak a chipjét rögzíti.

### Ablak és gépkép

- Ha az emulált kijelző külön ablakban van, a gépkép mérete nem nagyítja
  fel a ZX Desktop ikonjait és gombjait a bal felső sarokban (a gépkép
  helyén): amíg a kijelző ablakban van, az a terület 100%-os, és a kijelző
  visszarögzítésekor visszaáll a beállított méret.
- **Az ablakban lévő emulált kijelző mérete** külön beállítás: 100%, 125%,
  150% vagy 200% (*Főablak > Méret ablakban*, `--emulated-display-scale`),
  a rögzített gépkép méretétől függetlenül. Amíg a kijelző ablakban van, a
  nagyítógombok ezt állítják, és az ablak a képhez igazodik; nagyobb méretre
  csak akkor vált, ha az ablak elfér. A nem egész pixeleket adó méreteket a
  *Gépkép simítása* simítja.
- Ha a kijelző ablakban volt, a ZX Desktop nélküli teljes képernyőn fekete
  maradt a kép (a ZX Desktop kikapcsolása bezárta az ablakot, de a program
  ablakosnak hitte a kijelzőt); most ilyenkor a gépkép tölti ki a
  képernyőt, és visszatéréskor az ablak újra megnyílik.
- Az ablakban lévő emulált kijelző nem lassítja felére a gépet: eddig minden
  képkockában az egész képet újrarajzolta, és ettől az emuláció a fele
  sebességre esett vissza (lassú gépelés, elvesző billentyűk, lassú
  billentyűismétlés). Most csak a megváltozott pontokat rajzolja.
- Az upstream új ablakos kijelző beállításai magyarul és a fork rajzolásával:
  *Kép igazítása az ablakhoz* (a kép az ablak méretét követi, simítással,
  ha a *Gépkép simítása* be van kapcsolva), *Képarány megtartása* és
  *Automatikus átméretezés* (gépváltáskor az ablak a beállított méretű
  képhez igazodik). Igazítás mellett a nagyítógombok az ablakot méretezik
  100/125/150/200%-os képhez, és a kép követi.
- Amstrad CPC-n és ZX Spectrum Nexten (TBBlue) ablakos kijelzőnél a gép
  képe a bal felső sarokban is megmaradt (dupla kép); most csak az
  ablakban látszik.
- Ablakos kijelzőnél a gépváltáskor (Automatikus átméretezés mellett, vagy a
  nagyítógombokkal) az emulált kijelző fölötti ablakok, például a
  képernyőmódot kiíró nyitóüzenet, üres kék téglalappá váltak; most az
  átméretezés után minden ablak újrarajzolódik.
- A gépkép simítása (nem egész pixeleket adó méreteknél, például 125%)
  kevesebb processzoridőt visz: csak a gépkép területét dolgozza fel, nem
  másolja minden képkockában a teljes ablak képét.
- Nyitott menünél az egér mozgatása nem lassítja le a gépet: a menü minden
  egérmozdulatnál (a kijelölt sor minden változásánál) újrarajzolta a teljes
  képernyőt és az egész ZX Desktopot, amitől a gép a valós sebesség alá
  esett, és a hang akadozott. Többfeladatos módban a képernyő úgyis
  frissül minden képkockában, így ez most elmarad.
- A menü megnyitása és bezárása, egy ablak aktiválása (kattintás a
  fejlécére vagy a gépre) és egy ablak bezárása nem akasztja meg a gépet:
  ezek mind újrarajzolták az egész ZX Desktopot, és többnyire a teljes
  gépképet is. Most (SDL2 kijelzőn) a gép rétege mindig naprakész, így
  elég a menük helyén újra összekeverni a két réteget. A ZX Desktop csak
  akkor rajzolódik újra, ha a kinézetét befolyásoló dolog változott
  (beállítás, ikon, gomb). A menük bezárás-gombja a felső sorban mentett
  háttér visszarakásával tűnik el. Kattintáskor csak a gép körüli keret
  rajzolódik újra. A menük és ablakok rajzolása is gyorsabb lett, mert a
  méretüket nem számolja újra minden pixelnél.
- További akadások megszűntek multitask mellett:
  - A menü **tooltipjének** bezárásakor eddig minden ablak kétszer
    rajzolódott újra, és még a teljes képernyő és az egész ZX Desktop is.
    Most csak az ablakok rajzolódnak újra, egyszer.
  - A menü **gyorsbillentyűinél** és a **fájlválasztó** megnyitásakor sem
    rajzolódik újra a teljes képernyő és a ZX Desktop.
  - Egy **ikon húzásakor** a ZX Desktop egérmozdulatonként csak ott
    rajzolódik újra, ahol az ikon volt és ahová került: a teljes
    újrarajzolás nálam kb. 25 ms volt, ez most kb. 4 ms.
  - Az elengedett ikon nem marad ott, ahol elengedtük, ha utána máshová
    kerül.
- A ZX Desktop ikonjai alatt a nyitott ablakot jelző csík és az alsó gombsor
  (meghajtók, kazetta, lemez) is frissül a menük bezárása után.

## v13.1-SN-hu.1 – 2026-11-06

A fork első kiadása.

### Magyar felület

- **Magyar** nyelv negyedikként a menükben (*beállítások > Általános > Nyelv*,
  `--language hu`): menük, ablakcímek, üzenetek, kérdések, súgószövegek,
  buboréksúgók, a ZX Desktop gombjai, a fájlválasztó, a felső menüsor és a
  lábléc.
- A menük gyorsbillentyűi a magyar szavak betűi; a fordításban megjelölt
  betűt követik.
- Magyar ékezetes betűk a menük betűkészleteiben (ZX Spectrum, AtariTOS és a
  többi), minden betűn ugyanott az ékezettel.
- Magyar dokumentációs fájlok (`README_hu`, `Changelog_hu`, `FEATURES_hu`,
  `INCLUDEDTAPES_hu`, `LICENSES_info_hu`).

### Billentyűzet

- **Windowsos billentyűzetkiosztás** (*beállítások > Hardver > Billentyűzet*,
  `--windows-layout`; Spectrumon, ZX80-on, ZX81-en, QL-en és Amstrad CPC-n,
  SDL meghajtóval): amit begépelsz, az jelenik meg az emulált gépen, bármilyen
  a billentyűzeted kiosztása. Magyar billentyűzeten a Shift+2 `"`-t, az
  AltGr+V `@`-t ír, és így tovább; a gép szükséges billentyűkombinációját a
  program nyomja le (például Spectrumon Symbol shift+P, ZX81-en SHIFT+P). A
  Spectrumon kiterjesztett módot igénylő jelek (`[ ] { } \ | ~ ©`) a megfelelő
  billentyűsorrenddel íródnak be. Az ékezetes magánhangzók ékezet nélkül
  mennek át; QL-en a QL saját ékezetes betűi jelennek meg. CPC-n a nyomva
  tartott billentyű ismétel, a számbillentyűzet a saját billentyűit adja.
  Akkor is működik, ha a virtuális billentyűzet ablaka az aktív.
- **Bal Alt = Caps Shift a számoknál** (alapból bekapcsolva): a bal Alt + 0–9
  Caps Shift + számot ad (EDIT, kurzorbillentyűk, DELETE...). Egyik Alt sem
  Symbol shift; az a Ctrl.
- **Számbillentyűzet** azokon a gépeken, amelyeknek nincs (Spectrum,
  ZX80/81...): a számok, a tizedespont és az Enter a fő billentyűzetéként
  működik; a `+ - * /` is, és kikapcsolt Num Locknál a 2 4 6 8 a
  kurzorbillentyűk.
- **Billentyűismétlés ZX80/81-en** (beállítás, alapból kikapcsolva,
  `--zx8081-key-repeat`): ezeknek a gépeknek a ROM-ja nem ismétli a
  billentyűket; a beállítással a nyomva tartott billentyű ismétel.
- QL: gyors gépelésnél nem kezd el magától ismételni egy betű (az ismétlés
  késleltetése minden új billentyűnél újraindul).
- A billentyűket a gépnek továbbadó ablakok azokat a billentyűket is
  átengedik, amelyek csak a CPC-n, a PCW-n és a SAM-on vannak (például a
  számbillentyűzetük).

### Hang

- **Jó minőségű hang** (*beállítások > Hang > Jó minőségű hang*, alapból
  bekapcsolva; `--classic-audio` kikapcsolja): 48 kHz-es, 16 bites,
  sávkorlátozott hang, ugyanúgy előállítva, mint a Fuse-ban. A beeper
  változásai pontosan a saját T-állapotukban kerülnek be (Blip_Buffer a
  Fuse-ból), az AY chip hangja a Fuse módján készül, és a hang a Fuse
  szűrőin megy át (ULA, 48K hangszóró, TV). Működik a Spectrumokon, az
  Amstrad CPC-n, a ZX80-on, a ZX81-en, a QL-en és a DAC-okkal (Specdrum,
  Covox, Next). Kiegyenlítő puffer, kattanás helyett elhalkulás és
  alkalmazkodó mintavételi sebesség tartja egyenletesen a hangot.
- A Sinclair és Amstrad Spectrumok a valódi képfrissítési sebességükkel
  futnak (48K: 50,08 Hz, 128K/+2/+2A/+3: 50,02 Hz), így a sebesség és a
  hangmagasság a valódi gépekével egyezik.
- Javítások az SDL hangkimenetben: a rövid hangok (például a billentyűkattanás)
  néha kétszer szóltak; az SDL időzítő Windowson lassabban járt (2–3%), ami
  kihagyásokat okozott; a hangeszköz valóban bezárul, amikor a meghajtó leáll.
- Az AY chip regiszterei reset után 0-k, mint a valódi chipen.

### AY lejátszó

- **Új ablakelrendezés**: információs sorok, szintjelzők, gombsorok és külön
  beállításlista.
- A dalok **saját Z80-on és saját AY chipen, a hang szálán** szólnak, az
  emulált géptől függetlenül: a futó program megy tovább, a hangja a zenével
  együtt hallatszik, és gépváltáskor a dal szól tovább. Az Amstrad CPC-s
  dalokat is felismeri és így játssza le, a CPC lassítása nélkül.
- **A dalok hosszát megméri** (külön Z80-on, a háttérben), és fájlban tárolja,
  azzal együtt, hogy hol ismétlődik a zene. Az ismeretlen hosszú dalok 5 percig
  szólnak, és elhalkulnak; az ismétlődő dalok a végükön elhalkulnak, mint a
  Fuse forkban.
- **Tekerés** ±10 másodperccel, és lejátszási mód sor: *1 szám / Lista /
  Ismétlés*.
- Az inicializáló rutin nélküli dalok (INIT = 0) is megszólalnak.
- A lejátszó hangereje és sztereó beállítása követi az AY keverőt és az
  emulátor kimeneti hangerejét.

### AY keverő

- Új **AY keverő** ablak: sztereó mód (ABC, ACB, BAC, BCA, CBA, CAB, mono,
  egyéni, bal/közép/jobb helyekkel), csatornánként hangerő, panoráma és be/ki
  kapcsoló; **Fő hangerő** sor (az emulátor kimeneti hangereje). A játékok és
  az AY lejátszó is ezekkel a beállításokkal szólnak. Az Amstrad CPC-n és az
  ATM Turbón a sztereó mód nincs többé rögzítve: a keverőben választott mód
  érvényes.
- **`.mix` fájlok**: a keverő beállításai a dal mellé menthetők (`Dal.mix`,
  vagy egy fájl 3. dalához `Dal.3.mix`), és a dallal együtt automatikusan
  betöltődnek. A formátum ugyanaz, mint a Fuse forkban.

### Ablak, gépkép mérete és teljes képernyő (SDL2)

- **A főablak megtartja a méretét**, amikor a gép, a nagyítás, a border vagy
  a lábléc változik; a ZX Desktop kitölti az ablak többi részét. A menük, az
  ikonok és a szövegek minden gépen ugyanakkorák.
- **A gépkép mérete** 100%, 125%, 150% vagy 200% (a nagyítógombok, *Gépkép
  mérete*, `--machine-scale`); a legnagyobb, amelyik elfér. Választható
  **simítás** azokhoz a méretekhez, amelyek nem adnak egész pixeleket
  (`--machine-smooth`).
- A főablak **megjegyzi a helyét és a méretét** (és hogy maximalizálva volt-e);
  az első indításkor maximalizálva nyílik. Ha a mentett hely egyik képernyőn
  sem látszik, maximalizálva nyílik.
- ZX Desktop: a felső gombsor sorokba törik, az alsó gombsor a gép alatti
  sáv bal szélén van, az ikonok átrendeződnek, ha rossz helyre kerülnének;
  az ikonok húzással átrendezhetők.
- **Teljes képernyő** ZX Desktoppal (ugyanaz az elrendezés, mint ablakban)
  vagy anélkül: ilyenkor a gépkép **kitölti a képernyőt** éles simítással
  (egyenletes pixelek, megtartott képarány).
- A teljes képernyő gomb minden nyomásra vált (a váltás után 3 másodpercig
  nem reagált).
- Új F-billentyű műveletek: nagyítás és kicsinyítés (a gépkép mérete) és a
  ZX Desktop be/ki (alapból F8, F7 és F9).
- Az **Ablakváltó** (Process switcher) a jobb alsó sarokban marad (eddig bal
  alul volt, ahol most az alsó gombsor van), a teljes képernyő be- és
  kikapcsolása után is.

### Virtuális billentyűzet

- A billentyűzet képe az ablak méretéhez igazodik; három méret a Súgó
  menüben: az eredeti kép **100%-a, 150%-a és 200%-a**; az ablak címsorára
  duplán kattintva lépeget közöttük.
- Nagy felbontású billentyűzetképek (az eredeti kétszerese), simított
  méretezéssel.
- A program a képet egyszer méretezi és eltárolja, így a virtuális
  billentyűzeten lenyomott gombok nem lassítják az emulációt.

### Windows

- **A beállítások a `%APPDATA%\ZEsarUX` mappában** (Roaming\ZEsarUX): a
  beállításfájl, a menükereső indexe, az AY dalok hossza és a keverő
  mentései. A korábbi változatok fájljai a felhasználói mappából az első
  alkalommal átmásolódnak ide.
- Számbeállító ablakok: a csúszka csak lenyomott egérgombbal követi az
  egeret.
- A Windowsos változat fordítása Linuxról/WSL-ből, MinGW-w64-gyel
  (`src/build-windows-cross.sh`).
