---
id: "IDEA-032"
title: "Családi zenés aktivitásnapló, saját statisztikák és játékos haladási út"
area: "Családi élmények, aktivitás és játékos motiváció"
lane: "later-feature"
status: "elemzett"
moscow: "Should"
effort_size: "L"
effort_min_days: 11
effort_max_days: 25
user_value: 5
operations_value: 3
revenue_value: 4
communication_value: 5
risk: "magas"
estimate_confidence: "alacsony"
rice_reach: null
rice_impact: null
rice_confidence: null
rice_effort: null
related_milestones: ["MF04","MF07","MF08","MF10"]
created: "2026-12-19"
updated: "2026-12-19"
origin: "Szabad szöveges felhasználói ötlet – 2026-12-19"
communication_angle: "„A mi közös zenés utunk” – a foglalkozások és otthoni játékok kedves, saját családi emlékezete."
---

# Családi zenés aktivitásnapló, saját statisztikák és játékos haladási út

## Eredeti felvetés

> eszembe jutott még funkció... hogy az ügyfeleknek statisztikát lehetne mutatni, hány foglalkozáson vettek részt, meg az appot mennyit használták meg beírhatnák kézzel is ha foglalkozáson voltak vagy otthon zenésen játszottak a gyerekkel és akkor látnák mennyi ideje meg mennyire következetesen csinálják. egy képzeletbeli játékos skálát is ki lehetne találni nekik amin halad előre a gyerek fejlődése. ez is arra ösztönözhetné őket, hogy ne hagyjanak ki alkalmakat, gyűjthetnének badge-eket, hogy milyen dalokat - mondókákat tanultak már meg vagy mennyit

## Megoldandó probléma

A családoknak nincs egy saját, visszatekinthető felületük, ahol összeállna a Ringató-foglalkozásokon átélt közös idő, az otthoni zenés játék, az alkalmazásban felfedezett tartalmak és a már ismert mondókák élménye. Az ilyen napló erősíthetné a kapcsolatot és a szokások kialakítását úgy, hogy a gyerekek és családok nem versenyeznek egymással.

**Fő szemantikai különbség:** a saját családi aktivitás **nem** a gyermek mérhető, objektív fejlődése. A kért képzeletbeli haladási skála kizárólag kedves, metaforikus „zenés utazás”, nem fejlődési életkori norma, pedagógiai diagnózis vagy készségmérés. A szülő által kézzel rögzített tevékenység nem azonos a rendszerben ténylegesen igazolt helyszíni beléptetéssel, és nem jogosíthat kedvezményre vagy jegyre automatikusan.

Ez a javaslat különbözik az IDEA-007 hűségjutalomtól, az IDEA-017 Zeneovi-modultól, az IDEA-018 pedagógiai naplótól, az IDEA-019 matricagyűjteménytől és az IDEA-030 üzemeltetői webanalitikától: **saját családi emlék- és tevékenységnapló**, amely opcionálisan később kapcsolódhat azokhoz.

## Megoldási változatok

- **A – Egyszerű, privát családi napló (első pilot).** A bejelentkezett felnőtt lássa az igazolt Ringató-látogatások számát, és felvehessen kézzel dátumozott „otthon énekeltünk / mondókáztunk / együtt zenéltünk” bejegyzéseket, választható rövid megjegyzéssel. A kézi és automatikus adatok külön jelölést kapnak. Heti/havi naptár vagy könnyen érthető összegzés, játékos skála és gyermekprofil nélkül. Saját bejegyzés javítható és törölhető.
- **B – Családi „zenés utunk” statisztika és játékos haladás (javasolt első teljes változat).** Az A mellett családi aktivitás-idővonal, folytatható heti szokásjelző, a Ringató app használatának **opcionális, aggregált** kimutatása, és a szülő által megjelölhető „ismerjük / szeretjük / most próbáltuk” dalok és mondókák katalógusa. Kedves, szakaszos felfedezőút és saját jelvények: például „Első közös mondóka”, „Három zenés hét”, „Öt kedvenc dal”. A skála **közös élményben való előrehaladás**, nem „fejlettségi szint”. Nincs ranglista, korosztályi lemaradás vagy napi használatra sürgetés.
- **C – Személyre szabható családi emlékkönyv és motiváció.** Önkéntes célkitűzések, szünetbarát időszakok, nyomtatható élménykártyák / IDEA-019 gyűjtőalbum, pedagógus által kurált mondóka-tematikák, és csak külön adatkezelési döntéssel opcionális többgyermekes nézet. A korosztályhoz vagy gyermek fejlődéséhez rendelt automatikus pontszám és kockázatos viselkedésalapú célzás **nem része** ennek a változatnak; bármilyen valós pedagógiai fejlődéskövetés külön IDEA-018 kutatási és szakmai kapu.

## Technikai hatás, előzetes hipotézis

- **Családszintű alapmodell:** a D04 szerinti egy WP-fiókhoz tartozó `family_id` kezeli a privát naplót és a család összesítését. Az MVP-ben nincs gyermeknév, születési dátum, külön személyre szabott fejlődési profil vagy több szülő fiókjának automatikus összevonása. Családi változatot csak a későbbi, külön engedélyezett adatmodell bővíthet.
- **Hiteles események:** MF07/MF08 tényleges, sikeres, eseményazonosítóhoz kötött és D03 szerint idempotens beléptetési bejegyzései számítanak „igazolt Ringató-látogatásnak”. Ugyanazon foglalkozásra visszatérés nem növeli a számlálót; foglalás, vásárlás, el nem használt jegy, törölt esemény önmagában **nem részvétel**. A meglévő D02/D03/D05 üzleti és foglalási szabályok érintetlenek.
- **Kézi bejegyzések:** az appban szabadon rögzíthető, múltbeli dátumozott naplóelem kategóriával (például otthoni éneklés, közös játék, nem digitális Ringató-foglalkozás), opcionálisan ismert katalógustételhez kötve. Egyértelmű „saját feljegyzés” megjelölés, saját fiók/család hozzáférés, szerkesztés és törlés, ésszerű hossz- és mennyiségkorlát. Kézi „foglalkozáson voltunk” megadása **nem generálhat** beléptetési előzményt, bérletlevonást, pénzügyi jogosultságot vagy igazolt részvételi jutalmat.
- **Apphasználat külön dimenzió:** a feltételezett „használat” lehet megnyitott napok, tudatosan elindított médiaalkalmak vagy hozzávetőleges aktív idő; a választott definíciót és adatforrást előbb igazolni kell. Az MF10 lejátszásesemények nem igazolják a gyermek tanulását; a háttérben futó, ismételt autoplay és képernyőidő hajszolása ne növelje korlátlanul az előrehaladást. Első körben **nem feltétlenül szükséges az idő percenkénti követése**, inkább átlátható, önkéntes, helyben/saját fiókban összesített aktivitásnapszám. Az IDEA-030 GA4 adatokat nem használhatjuk automatikusan privát családi naplóhoz.
- **Mondóka- és dallista:** a WordPress médiatartalom stabil ID-ja és a Virág által szerkeszthető címkék (például játék, mondóka, dal) alapján a szülő saját maga jelöli, hogy „ismerjük”, „kedvenc”, „most tanuljuk”. Nem objektív vizsga, és nem követeljük a gyermek tényleges tudásának bizonyítását. Nem másolunk dalszövegeket/zenéket az új naplóba.
- **Játékos rendszer:** szerkeszthető, előre meghatározott, alacsony nyomású családi élményállomások, például „Első közös ritmus”, „Három különböző mondókát kipróbáltunk”, „Négy hétből kettőn együtt énekeltünk”. Javasolt **rugalmas** szokásjelző, nem megszakíthatatlan napi streak; betegség, szabadság vagy családi kihagyás nem okoz szégyent, visszavonást, alacsonyabb „fejlettségi” pontot. Jelvényhez nem kapcsolunk automatikus kupont, kedvezményt, külső célzást vagy nyilvános versenyt.
- **Adatkezelés és UI:** a saját napló/megjelölések szigorúan privát, authenticated backend API-n keresztül, gyermekadatok minimális kezelésével, célhoz kötött megőrzési és törlési eljárással; a megőrzési/jogalapi kérdést az adatkezelőnek jóvá kell hagynia. Minden szerkesztői magyarázat, felirat, kihíváskártya, grafikához tartozó szöveg és ikon a jóváhagyott WordPress/ACF Free szerkesztői struktúrából; az aktivitásadatok nem kerülnek nyilvános content API-ba. Frontend a profilnál vagy a saját főoldalon opcionális, egyértelműen privát blokkot jelenít meg.

## Kockázatok és függőségek

- **Gyermekfejlődésnek látszó mérés:** az élményszintet nem szabad életkorhoz, gyermek-képességhez, eltérő fejlődési ütemhez vagy terápiás/pedagógiai normához kötni. „A gyermek fejlődött 27%-ot” típusú állítás téves és káros lehet. A skálát nevezzük például „Közös zenei kalandunknak”, fiktív állomásokkal.
- **Nyomás és képernyőidő:** az „ne maradj le” típusú megszakítás nélküli streak, nyilvános ranglista és lejátszásperceket hajszoló jutalom a gyermekes környezetben kerülendő. Pozitív, rugalmas motiváció szükséges; manuális naplóvezetésnek nem szabad kötelező házi feladattá válnia.
- **Hamis teljesítménybizonyíték:** a kézzel beírt aktivitás csak önbevallás. Nem jelenhet meg hitelesített jegy-/jelenléti rekordként; önbevallásért nem jár automatikus WooCommerce-kupon, új bérletalkalom vagy pénzértékű jutalom. Az igazolt tevékenység D03 szerint egyszer számít.
- **Családi személyes adatok:** szabad szövegben véletlenül megadható gyermeknév vagy érzékeny megjegyzés. Inkább rövid, strukturált kategóriák és opcionális, limitált megjegyzés; szöveg nélkül is működő napló. Jogosultság, fiókváltás, törlés, export, tárolási idő és több készülék tesztelendő; külső analitika nem kapja meg az egyéni naplókat.
- **Ingyenes vs prémium média:** az „ismerjük ezt a dalt” jelölés nem jogosít lejátszásra a D10/MF10 prémiumvédelem megkerülésével, és nem várható el minden tartalom ismerete. Más fiók tevékenységei soha ne jelenjenek meg.
- **Túl széles első verzió:** statisztika, kézi napló, teljes alkalmazástelemetria, gyermekprofil, gamification és fizikai jutalom együtt nagy scope. Kis, privát családi pilot után növeljük a funkcionalitást.

## Példa elfogadási feltétel

- A bejelentkezett család kizárólag saját **hiteles** MF07/MF08 beléptetéseinek összesítését látja, a vásárlást/foglalást nem számolja látogatásnak. Ugyanazon esemény újrabelépése, dupla callback, visszavont vagy hibás rekord nem duplázza a statisztikát.
- A család felvehet, módosíthat és törölhet saját, nem hitelesített „otthoni éneklés” vagy „kézzel feljegyzett részvétel” eseményt. Ez a statisztikában külön kategória, az adminban és a jegyrendszerben sem lesz hiteles check-in.
- A hét/hónap nézet világosan elkülöníti az igazolt foglalkozásokat, a szülői feljegyzéseket és az opcionális apphasználati összesítéseket. Üres múlt esetén támogató üzenet van, nem nullás „fejlődési pontszám”.
- A szülő megjelöl három dalt/mondókát „ismerjük” vagy „szeretjük” státusszal, és ezekből opcionális, saját gyűjteményjelvény keletkezhet. Az állapot több eszközről a saját fiókkal látható, másik családból nem.
- A játékos skála fiktív, nem diagnosztikai és nem életkori viszonyítás; nincs nyilvános ranglista vagy „lemaradás” jelzés. Kihagyott hetek után a család folytathatja a gyűjtést, a korábbi jelvények nem vesznek el.
- Apphasználatot csak világos metrika és külön jóváhagyott adatkezelési feltételek mellett mérhetünk; a perc/stream autoplay önmagában nem jelent tanulást. Ne legyen aktivitásbónusz a hosszú képernyőidőért.
- Szerkesztői feliratok és jelvénynevek WordPress/ACF Free-ből változtathatók. Privát naplóadatok és gyermekhez köthető megjegyzések nem jelennek meg a publikus content API-n, szülői hozzáférés és logout-cache takarítás tesztelt.
- Önbevallott adatból nincs jegy-/bérletbeváltás, kupon, pénzügyi kedvezmény vagy admin által elfogadottnak látszó részvétel; a D02/D03/D04/D05 és az IDEA-007 hűségjutalom jogosultsági határa érvényes.

## Előzetes ráfordítás és értékelés

- **Besorolás:** `later-feature`, MoSCoW **Should**, állapot **elemzett** – ígéretes későbbi családi élményfunkció, de **nem** automatikusan vállalt MVP-bővítés vagy megrendelés.
- **L (11–25 AI-val támogatott fejlesztői munkanap)** csak a B változat elképzelt első integrált prototípusának **alacsony bizonyosságú nagyságrendi hipotézise**, a privát `nmarton/ringato-dev` kód, tárolási mód és szolgáltatói költségek auditja nélkül. Az A kézi pilot kisebb, a C fejlesztés, gyermekprofil és nyomtatás önállóan nagyobb lehet. A sáv nem vállalt határidő vagy forintár.
- **Szubjektív, validálatlan értékbecslés (1–5):** felhasználó **5**, üzemeltetés **3**, bevétel **4**, kommunikáció **5**. **Kockázat: magas** (gyermekadatok, túlzott motiváció, hiteles/önbevallott adatok összemosása). RICE nincs, mert hiányzik minden megalapozott bemenet.
- **Ajánlott sorrend:** A – egyszerű privát családi napló és igazolt részvételi összesítés → B – saját mondóka-/dalgyűjtemény, rugalmas szokásjelző és nem versengő jelvények → opcionálisan C. A valódi gyermekfejlődési megfigyelés továbbra is IDEA-018 szakmai/adatkezelési kutatási kérdés.

## Virágnak szóló rövid ajánlat

A családok visszanézhetnék, hány Ringató-foglalkozáson vettek részt, és egyszerűen feljegyezhetnék az otthoni közös énekléseket, mondókázásokat is. Egy kedves, privát „A mi zenés utunk” felületen látnák, mennyi közös élményt gyűjtöttek, mely dalokat szeretik, és milyen játékos állomásokon járnak. Ez nem a gyerekek összehasonlításáról vagy méréséről szól, hanem a szülőknek adna kedvet a folytatáshoz.

## Negyedéves kommunikációs lehetőség

„A mi zenés utunk” – egy családi pillanatokból álló privát emlékkönyv és játékos élménygyűjtés. Csak megvalósítás és megfelelő adatkezelési jóváhagyás után kommunikálható; nem vállalt kampány vagy szállítási dátum.

## Következő ellenőrzendő lépés

A meglévő MF07/MF08 esemény-jogosultság és tényleges check-in adatok, MF10 médiaazonosítók, valamint a D04 `family_id` és az auth-védelem auditja. Virággal és néhány önkéntes szülővel szűk pilot: pontosan mely 3–4 saját adat hasznos, milyen kézi bejegyzés egyszerű, a szokásjelző motivál-e nyomás nélkül, és milyen „ismerjük” dallista választható. Külön tisztázni az adatok kezelését és megőrzését, a családi vs gyerekszintű határt, a pontszerzés értelmét, majd csak jóváhagyás után fejlesztés és mobilos teszt.

## Kapcsolódás a fejlesztéshez

- **IDEA-007:** igazolt családi jelenlétből épített hűségsorozatok és esetleges kuponok; az IDEA-032 saját élménynaplója *nem* azonos hűségjutalommal, és önbevallott játék nem számít kuponjogosultságnak.
- **IDEA-017:** Zeneovi-specifikus, pedagógiai kontextusú játékos haladás; az IDEA-032 általános Ringató-családi összesítés, Zeneovi tagság, tanári értékelés és gyermekprofil nélkül.
- **IDEA-018:** érzékeny pedagógiai megfigyelési/fejlődési napló; az új játékos skála csak fiktív „zenés út”, **nem tényleges fejlődési mérés**.
- **IDEA-019:** nyomtatható oklevelek és fizikai/digitális matricák; későbbi kiegészítő jutalomformátum, az IDEA-032 családi aktivitásnapló nélkül is külön működhet.
- **IDEA-014:** szülői tudásjátékok/kvízek, nem azonos a szülő által szabadon kipipált dalokkal; **IDEA-030:** GA4 alapú *üzemeltetői* aggregált analitika, amely nem jogosít saját családi viselkedésadatok átvételére.
- **MF04/D04, MF07/D03, MF08/D05 és MF10/D10:** egy fiók/család, hiteles és duplikációvédett jelenlét, foglalási logika, védett médiatár az érintett alapok. Az elfogadott szabályok és a kötelező WordPress/ACF Free szerkesztés változatlanok. **Az ötletlap automatikus publikálása nem módosít specifikációt, kódot, adatkezelési döntést vagy szerződést.**
