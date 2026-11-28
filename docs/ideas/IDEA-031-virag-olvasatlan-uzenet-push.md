---
id: "IDEA-031"
title: "Automatikus push Virágnak, ha egy beérkező üzenet öt perc múlva is olvasatlan"
area: "Személyes üzenetek és adminértesítések"
lane: "later-feature"
status: "elemzett"
moscow: "Should"
effort_size: "M"
effort_min_days: 4
effort_max_days: 10
user_value: 4
operations_value: 5
revenue_value: 3
communication_value: 4
risk: "közepes"
estimate_confidence: "alacsony"
rice_reach: null
rice_impact: null
rice_confidence: null
rice_effort: null
related_milestones: ["MF04","MF12","MF13"]
created: "2026-11-28"
updated: "2026-11-28"
origin: "Szabad szöveges felhasználói ötlet – 2026-11-28"
communication_angle: "„Figyelmesebb kommunikáció – Virág akkor kap jelzést, amikor valóban szükséges” – belső üzemeltetési haszon, nem a családoknak küldött automatikus marketingüzenet."
---

# Automatikus push Virágnak, ha egy beérkező üzenet öt perc múlva is olvasatlan

## Eredeti felvetés

> Automatikus Push Viragnak ha új üzenete érkezett es 5 perce már nem nézte meg

## Megoldandó probléma

A szülők személyes üzeneteire Virág WordPressben vagy a saját staff PWA üzenetnézetében válaszol. Ha épp más dolga van, az új üzenet sokáig észrevétlen maradhat. A kérés értelmezése: **az üzenet beérkezése után öt perccel** csak akkor kapjon Virág automatikus push-emlékeztetőt, ha az üzenet addig még olvasatlan. Az öt perc önmagában nem azt jelenti, hogy Virág öt perce nem nyitotta meg az alkalmazást; a hiteles read/unread állapot dönt.

## Megoldási változatok

- **A** – Csak olvasatlansági emlékeztető a WordPress adminban. A beérkező szülői üzeneteknél belső, olvasatlan jelvény és időalapú kiemelés; push nélkül. Meglévő MF12 olvasottsági adatból, háttérküldő nélkül.
- **B** – Késleltetett, egyszeri push Virág feliratkozott eszközére (javasolt első megvalósítás). A szerver az új, szülőtől érkező üzenet után időzít egy ellenőrzést körülbelül öt percre; közvetlenül küldés előtt az MF12/Better Messages olvasottsági adatát ellenőrzi. Csak továbbra is olvasatlan állapotnál küld egy rövid, személyes szöveget nem tartalmazó push-t, biztonságos staff üzenetnézetre mutató linkkel.
- **C** – Összevont és beállítható emlékeztetők. Több olvasatlan üzenet egyetlen értesítésben, csendes órák, szerkeszthető késleltetés (kezdetben 5 perc), opcionális második figyelmeztetés és staff preferenciák. Csak külön engedélyezett, jól szabályozott munkafolyamatban, mert gyakori push zajos lehet.

## Technikai hatás, előzetes hipotézis

- Az MF12 D11 Better Messages REST/AJAX beszélgetési modelljét és szerveres read/unread információját használja. Az eredménynek összehangoltnak kell lennie mindkét olvasási felületen: Virág WordPress-admin üzeneteiben és a kizárólag neki elérhető `/app/staff/messages` nézetben. Nem elegendő annyit mérni, hogy megnyílt a böngészőlap, és a chatképernyő 10 másodperces pollingja nem alkalmas a háttérben lévő eszköz pushkiváltására.
- Az üzenet létrejöttekor `message_id` / `thread_id` alapján egy rövid életű, egyszeri ütemezési feladat keletkezik `received_at + 5 perc` esedékességgel. A küldőoldali idempotens retry ne hozzon létre két feladatot; azonos valódi üzenet ne küldjön két push-t. Lehetséges WordPress Action Scheduler vagy ellenőrzött valós cron; a csak látogatáshoz kötött WP-Cron nem garantál percre pontos érkezést. Elmaradt/újrafutott job és időzónakezelés tesztelendő.
- Esedékességkor frissen ellenőrizni kell: a BM-ben az üzenet valóban szülőtől érkezett; címzettje a WordPressben beállított Virág-fiók; olvasatlan; még hozzáférhető (nem törölt), nem saját üzenet; Virág push-feliratkozása aktív. Az olvasottá válás WP adminban vagy staff PWA-ban megakadályozza a küldést. Üzenetek összevonása esetén a thread- és olvasottsági állapotot ismét ellenőrizni kell.
- Az MF13 meglévő VAPID/Service Worker/opt-in és eszközkezelés célzott újrahasznosítása; **nem marketingkampány**, nem WordPress-címzettcsoporthoz rendelt promóció, és nem szülőknek küldött push. Meg kell vizsgálni, hogy a Virág-fiók regisztrálhat-e megfelelő staff push-eszközt a jelenlegi kódban; ezt nem szabad feltételezni.
- Értesítésszöveg adatminimalizálva, például „Új, még nem olvasott üzeneted van a Ringatóban” – üzenettörzs, küldő neve, gyermekadat vagy e-mail nélkül, mert a zárolt képernyő más számára látható lehet. Megnyitás után hitelesítés/jogosultság-ellenőrzés és csak Virág staff beszélgetései; nem adható át raw BM token vagy más személyes adat a push payloadban.
- A feliratok, magyarázatok és szerkesztői szabályok WP-admin/ACF Free követelmény szerint kezelendők; a késleltetési logika, olvasottsági ellenőrzés és audit szerveroldali.

## Kockázatok és függőségek

- Az olvasottság szemantikája eltérhet a WordPress Better Messages és az app nézetében: pontosan dokumentálandó, mikor tekintendő „megnézettnek” a beszélgetés; az adminlista megnyitása nem feltétlenül egyenlő a konkrét üzenet elolvasásával.
- Versenyhelyzet: a push küldésének pillanatában vagy közvetlenül előtte Virág elolvashatja az üzenetet. A küldés előtti friss ellenőrzés csökkenti, de a kézbesítés közben létrejövő rövid versenyhelyzet miatt nem ígérhető, hogy olvasás után sosem érkezik meg egy már úton lévő push.
- WP-Cron csak forgalomnál aktiválódva késleltethet; az ötperces küszöb jobb esetben **minimum várakozási szabály**, az OS push megérkezési ideje nem garantált. Valós ütemező és mobilteszt nélkül nem lehet pontos 5 perces kézbesítést ígérni.
- Több üzenet sorozatban tömeges, duplikált értesítéshez vezethet; rate limit, thread-szintű összefogás vagy felületi visszafogás szükséges, gyermek-/családi személyes tartalmak és célzott fiókhozzáférés védelmével.
- Virág eszközén megtagadott vagy nem támogatott pushengedély esetén nincs OS push; a beérkezett üzenet a meglévő WP/PWA felületen továbbra is látszik. Az új funkció nem változtatja meg a felnőtt–Virág privát chat jogosultsági szabályait.

## Példa elfogadási feltétel

- Új szülői üzenet után 4 perc 59 másodpercnél nincs értesítés; az 5. perc utáni ütemezett ellenőrzés egy push-t küld, **ha a hiteles üzenetállapot még olvasatlan**, és Virág megfelelő eszköze feliratkozott. Az OS tényleges megjelenése késhet.
- Virág az üzenetet az 5 perc letelte előtt elolvassa WP Better Messagesben vagy a `/app/staff/messages` oldalon: nincs késleltetett push. Bejelentkezett admin kezdőoldal megnyitása olvasási tény nélkül ne törölje a figyelmeztetést.
- Nem vált ki push-t Virág saját küldött üzenete, másik admin/staff fiók beszélgetése, törölt üzenet vagy nem neki címzett beszélgetés. Két ugyanolyan cron-run vagy retry ugyanahhoz az üzenethez nem jelent két küldést.
- Ötperces időablakon belül több üzenet és több thread esetén a választott deduplikáció/összevonás kiszámítható; a push tartalma nem szivárogtat üzenetszöveget vagy személyes adatot.
- Értesítésre koppintva a jogosult Virág-fiók staff üzenetnézete nyílik; lejárt session után előbb biztonságos login, más fiókban nem nyílik meg privát tartalom. Push-opt-out és böngésző-tiltás után nincs további küldés.
- Valós iOS/Android PWA, két eszköz, WordPress-adminos olvasás, appos olvasás, háttérben lévő alkalmazás, cron késés, részleges hálózati hiba és idempotens retry tesztelt.

## Előzetes ráfordítás és értékelés

- **Besorolás:** later-feature; MoSCoW Should; státusz elemzett, **nem jóváhagyott fejlesztési megrendelés vagy módosított MVP-scope**.
- **Durva méretezési hipotézis:** M (4–10 AI-val támogatott fejlesztői munkanap) a B-változat prototípusára. A privát forráskód és a külső integráció konkrét auditja nélkül alacsony bizonyosságú; nem vállalt határidő vagy forintár, szolgáltatói/jogi/üzemeltetési költségek nélkül.
- **Szubjektív értékhipotézisek (1–5):** felhasználó 4, üzemeltetés 5, bevétel 3, kommunikáció 4; kockázat közepes. RICE nem számolható megfelelő valós Reach/Impact/Confidence/Effort adatok nélkül.

## Virágnak szóló rövid ajánlat

Ha valamelyik szülő üzenetet ír, Virágnak nem kell folyamatosan az adminfelületet figyelnie. Ha öt percig nem olvasta el az üzenetet, a telefonján diszkrét emlékeztetőt kaphat. Ha közben már megnézte, nem érkezik fölösleges értesítés; a személyes üzenet tartalma a zárolt képernyőn sem jelenik meg.

## Negyedéves kommunikációs lehetőség

„Figyelmesebb kommunikáció – Virág akkor kap jelzést, amikor valóban szükséges” – belső üzemeltetési haszon, nem a családoknak küldött automatikus marketingüzenet. Csak jóváhagyott későbbi kommunikációs téma, nem publikált ígéret vagy vállalt negyedév.

## Következő ellenőrzendő lépés

A `nmarton/ringato-dev` MF12 Better Messages read/unread és staff routing auditja; megvizsgálni az MF13 staff eszközregisztrációját; az 5 perces due job, üzenet és thread deduplikáció, WP vs PWA olvasottság tesztje; feliratkozott teszteszközzel pilot, külön MVP/későbbi scope-jóváhagyás után.

## Kapcsolódás a fejlesztéshez

Az IDEA-025 automatikus eseményemlékeztető és az IDEA-026 időzíthető célcsoportos kampány **nem** azonos ezzel: itt egyetlen kijelölt staff-fiók privát üzeneteinek szerveroldali, ötperces olvasatlansága a kiváltó ok. MF12/D11 Better Messages olvasottsági adata és a 2026-10-19-i `/app/staff/messages` Virág-fiókhoz kötött jogosultsági pontosítás az alap; MF13/D06 push-előfizetési infrastruktúra újrahasznosítható, de a kézi kampányszabályok nem módosulnak. Az IDEA-030 analitika nem gyűjthet privát üzenet- vagy olvasottsági adatot.

Az elfogadott MF01–MF14, D01–D13 és a WordPress/ACF Free szerkesztői követelmények változatlanok; az ötletlap publikálása nem automatikus kód-, adatkezelési vagy üzleti döntés.
