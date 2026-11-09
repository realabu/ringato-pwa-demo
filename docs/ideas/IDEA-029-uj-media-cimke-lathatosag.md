---
id: "IDEA-029"
title: "Új médiatartalom jelzése az első tényleges listamegjelenésig"
area: "Médiatár és felfedezés UX"
lane: "mvp-review"
status: "elemzett"
moscow: "Should"
effort_size: "M"
effort_min_days: 4
effort_max_days: 10
user_value: 5
operations_value: 3
revenue_value: 3
communication_value: 4
risk: "közepes"
estimate_confidence: "alacsony"
rice_reach: null
rice_impact: null
rice_confidence: null
rice_effort: null
related_milestones: ["MF05","MF06","MF10"]
created: "2026-11-09"
updated: "2026-11-09"
origin: "Szabad szöveges felhasználói ötlet – 2026-11-09"
communication_angle: "Fedezd fel, ami új a Ringató médiatárban – az Új jelzés addig segít, amíg ténylegesen meg nem pillantod."
---

# Új médiatartalom jelzése az első tényleges listamegjelenésig

## Eredeti felvetés

> Az újonnan felkerült media tartalmakat új címkével lehetne ellátni amíg a user nem látta őket korábban a képernyőn a listában legalább

## Megoldandó probléma

A médiatárba újonnan felkerült videók és hanganyagok elveszhetnek a régebbi tételek között. Az egyszerű, publikálási dátumra épülő „Új” címke nem veszi figyelembe, hogy **az adott felhasználó ténylegesen találkozott-e már a tétellel a médiatár listájában**. A kért szemantika szerint **nem kell lejátszani vagy megnyitni** a tartalmat; elegendő, ha korábban valóban látható volt a képernyőn, a listában. A listára történő adatelőtöltés, cache, renderelés vagy a képernyőn kívüli elem nem számít megtekintésnek.

A bevezetéskori régi katalógus nem válhat tömegesen „újjá”; a felhasználók korábbi listamegtekintéseiről ugyanis nincs bizonyíték. Ezért kell átlátható bevezetési alapszabály és későbbi, ténylegesen megfigyelt listamegjelenés.

## Megoldási változatok

- **A – Eszközön megjegyzett „Új” címke.** A megadott bevezetési határ után publikált, még nem látott médiaelemeken megjelenik az „Új” jelvény. A ténylegesen képernyőre görgetett kártyák ID-ja helyi, nem érzékeny listamegtekintési állapotba kerül. Ugyanazon böngészőben az újabb megnyitáskor már nincs jelvény. Másik készülék vagy böngészőadat-törlés esetén nincs szinkron.
- **B – Fiókhoz kötött, többeszközös láthatóság (javasolt célállapot).** A kártyák valódi képernyős megjelenésének visszajelzése felhasználóhoz és stabil médiatartalom-azonosítóhoz kötött, deduplikált szerveroldali „látta a listában” rekordként tárolódik. Így ugyanazon család fiókjának másik készülékén sem tér vissza az „Új” címke. Az első tényleges megjelenés még jelölten látható, a következő listanézetben már nem.
- **C – Újdonságok felfedezése.** A és/vagy B mellett opcionális „Még nem láttad” szűrő vagy külön „Újdonságok” blokk a főoldalon, egyértelmű feliratokkal; esetleges időrendi rendezés és nem tolakodó számláló. **Nem** kapcsolódik automatikus pushküldéshez, lejátszási idő méréséhez vagy marketingprofilozáshoz.

**Ajánlott első lépcső:** A rövid UX-próba, utána B, ha valóban fontos a többeszközös konzisztencia. B méretét a tényleges MF10 API és tárolási szerkezet auditja után kell eldönteni.

## Technikai hatás, előzetes hipotézis

- **„Új” fogalma:** csak ténylegesen publikált és az adott felhasználó számára a médiatárban elérhető tétel lehet új. Az upload-dátum, piszkozat, jövőbeni publikálás és jogosulatlan prémium tartalom nem jelent felhasználónak látható új elemet. Elsődlegesen stabil média-ID + első publikálási időpont; puszta cím vagy fájlnév nem elég.
- **Látottnak jelölés:** IntersectionObserver-jellegű viewport-figyelés, például legalább **50% láthatóság legalább 800 ms-ig**, kizárólag aktív és látható böngészőfülön, tényleges médiasor-/kártyamegjelenésnél. A küszöb **UX-hipotézis**, készüléktesztben finomítandó. Felszínre nem került, virtualizált, előtöltött, háttérben vagy más overlay alatt rejtett elem nem számít látottnak. A lista tetején rögtön megjelenő tétel természetesen számít, ha teljesül a feltétel.
- **A jelvény eltűnésének időpontja:** az első látható megjelenésen ne villanjon el azonnal; a tényleges megtekintéskor a seen-állapot rögzül, **a következő listamegjelenéstől / navigációtól** tűnik el, nem kötelező a tartalomra kattintani. Frissítés vagy visszalépés után már ne legyen újra „Új”.
- **Perzisztencia:** A-ban helyi, kevés adatot tartalmazó ID-készlet (nem a védett média streamje). B-ben authhoz kötött és csak saját felhasználó számára olvasható/írható szerveroldali esemény vagy preferenciarekord, batchelt és deduplikált seen-bejelentéssel, több eszközön állapotegyeztetéssel. A tárolási növekedést/megőrzést mérni kell; ne legyen végtelen, ellenőrizetlen user_meta JSON-gyűjtemény. Kijelentkezéskor kliensből felhasználóspecifikus állapot törlendő.
- **Bevezetési alapvonal:** a funkció élesítésének időpontja előtt publikált tételek alapból ne kapjanak utólag tömegesen „Új” címkét. Ha Virág szeretne egy közelmúltbeli kezdőkészletet is kiemelni, csak külön jóváhagyott időablakot vezessünk be. Meglévő médiatartalom címének/borítójának szerkesztése önmagában ne jelölje újra a tételt.
- **Bizalmi és szerkesztési határok:** a jelvény felirata, magyarázó/üres állapota WordPress ACF Free-ből jön. A látta-státuszt nem a WordPress szerkesztői tartalommező tárolja. Az MF10 prémium média hozzáférés, PlaybackGrant, kedvencek és lejátszási sor változatlanok; a jelzéshez nem kell lejátszást mérni.

## Kockázatok és függőségek

- A viewport-figyelés félreértheti a gyors görgetést, háttérlapot vagy takaró modalt: ezért érdemes minimális láthatóság és dwell-feltételt vizsgálni, nem pusztán React-mountot vagy API-fetch-et.
- B verzió adatkezelést, tárolási volumennövekedést és többeszközös versenyhelyzeteket hoz; a lista-megtekintés aktivitási adat, csak a funkcióhoz szükséges mértékben tárolható. Az adatkezelési tájékoztató és megőrzés az adatkezelő feladata.
- Régi média első élesítéskor ne legyen mind „Új”. Az időzített, módosított, újra publikált, letiltott, majd ismét engedélyezett médiák újként jelölésének szabályát külön tesztelni kell.
- A böngészőben csak lokálisan tárolt A állapot más készüléken nem következetes; a B tárolás hálózati hibájánál ne állítsuk bizonytalan eredményről, hogy minden eszközön szinkronban van.
- Az „Új” státusz ne csábítson jogosulatlan prémium lejátszásra; felületi információ, nem jogosultság vagy előfizetési állapot.

## Példa elfogadási feltétel

- Újonnan publikált, jogosultan listázott médiaelem az első médiatári listamegjelenéskor jól olvasható **„Új”** jelvényt kap; az előző, régi katalógus nem válik automatikusan teljesen „újjá”.
- A felhasználó **nem nyitja meg és nem játssza le** a médiát, csak a kártyát ténylegesen látja a képernyőn a megadott láthatósági feltétellel: legközelebbi listamegjelenéskor a jelvény már hiányzik.
- A kártya a lista alján, képernyőn kívül van, csak előtöltődött, vagy háttérlapon jelenik meg: a jelvény **megmarad**. Gyors átgörgetéskor a tesztelt dwell-feltétel dönt.
- Az első képernyős listanézetben az „Új” jelvény nem villan el pillanatszerűen; új lapnyitás, frissítés és oda-vissza navigálás után az egyszer már igazoltan látott kártya nem jelenik meg újként.
- B változat esetén ugyanazon bejelentkezett felhasználó második készülékén is megszűnik az „Új”, idegen fiók állapota nem szivárog át. Több párhuzamos seen-bejelentés nem dupláz vagy okoz ideiglenes hibás visszaállást.
- A WordPressben publikált/eltávolított és szerkesztett médiák esetén az új státusz determinisztikus, a szerkesztett cím/borító nem válik új feltöltéssé. Az „Új” címke felirata ACF Free-ből, build nélkül módosítható.
- Kijelentkezéskor nem marad idegen fiókhoz tartozó jelzés, és a media streaming jogosultságokon vagy a már meglévő lejátszási működésen nem változik semmi.

## Előzetes ráfordítás és értékelés

- **Besorolás:** `mvp-review` – egyszerű felfedezési UX-jelölt, MoSCoW **Should**, státusz **elemzett**, **nem** elfogadott MVP-scope.
- **Előzetes M (4–10 AI-val támogatott fejlesztői munkanap)** a B szerveroldali, többeszközös megoldás **durva hipotézise**; az A lokális pilot ennél kisebb lehet. Nem megrendelés, határidő vagy árajánlat. A privát MF10 implementációs repó auditja nélkül becslési bizonyosság alacsony.
- **Szubjektív értékhipotézisek (1–5):** felhasználó **5**, üzemeltetés **3**, bevétel **3**, kommunikáció **4**. Kockázat **közepes** (B-verziónál szerveres seen-állapot és adatkezelés).
- **RICE nincs**: hiányoznak a tényleges reach, impact, confidence és effort bemenetei. A UX-döntéshez először egyszerű prototípus és eszközteszt kell.

## Virágnak szóló rövid ajánlat

Amikor felteszel egy új dalt, mondókát vagy videót, a családok médiatárában egy kedves kis **„Új”** címke jelzi. A jelzés addig marad, amíg az adott család valóban meg nem pillantja a listában. Nem kell a tartalmat elindítani vagy végignézni – így könnyebb észrevenni az új feltöltéseket, miközben senkire sem teszünk plusz nyomást.

## Negyedéves kommunikációs lehetőség

„Nézd, mi újdonság a Ringató médiatárban!” – egyszerű, visszafogott termékfunkciós kommunikáció a megfelelő bevezetés után, nem külön pushkampány vagy vállalt negyedéves szállítás.

## Következő ellenőrzendő lépés

A jelenlegi MF10 médiatárlisták és WordPress média-publikálási metaadatok tényleges ellenőrzése; A változat viewport- és session-kezelési próbája mobilon; első bevezetési időhatár és a megszűnés időpontjának UX-tesztje. B változat csak a többeszközös elvárás és a hiteles per-user adattárolás, jogosultság és tárolási költség ellenőrzése után külön scope-döntéssel.

## Kapcsolódás a fejlesztéshez

**Duplikációvizsgálat:** az IDEA-002 saját/tematikus lejátszási listák, az IDEA-013 tanító médiacímkék és az IDEA-005 audioformátumok **nem** a felhasználó listán látott tartalmainak megkülönböztetését kezelik; nincs azonos ötlet, ezért önálló IDEA-029. A D06/MF13 értesítéslista „ÚJ” jelölése és kurzorlogikája más adatkör, nem használható automatikusan médiamegtekintési bizonyítéknak.

**MF05/MF06/MF10:** a meglévő médiatár katalógusa, a saját médiaoldal és az MF10 védett Bunny Stream alap az érintett modul. A média láthatósági jelzése nem jogosultsági ellenőrzés, lejátszási adat, követés vagy új push; a WordPress / ACF Free szabály csak szerkesztői szövegekre érvényes.

A jóváhagyott MF01–MF14 és D01–D13 változatlan. Az IDEA-publikálás **nem** jelent React/Core módosítást, MVP-scope változást, automatikus termékbevezetést vagy külső költségjóváhagyást.
