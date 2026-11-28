---
id: "IDEA-030"
title: "Adatvédelmi szempontból szabályozott felhasználói analitika (GA4 vagy alternatíva)"
area: "Mérés, UX és termékfejlesztés"
lane: "later-feature"
status: "elemzett"
moscow: "Should"
effort_size: "M"
effort_min_days: 4
effort_max_days: 10
user_value: 3
operations_value: 5
revenue_value: 4
communication_value: 3
risk: "magas"
estimate_confidence: "alacsony"
rice_reach: null
rice_impact: null
rice_confidence: null
rice_effort: null
related_milestones: ["MF01","MF02","MF04","MF05","MF10"]
created: "2026-11-28"
updated: "2026-11-28"
origin: "Szabad szöveges felhasználói ötlet – 2026-11-28"
communication_angle: "„A családok visszajelzése és a használati tapasztalatok alapján fejlesztjük a Ringató appot” – belső termékfejlesztési téma, nem nyilvánosan megígért követési funkció."
---

# Adatvédelmi szempontból szabályozott felhasználói analitika (GA4 vagy alternatíva)

## Eredeti felvetés

> Felhasználói analitika például Google analytics

## Megoldandó probléma

Jelenleg nincs az ötlettárban egységes, ellenőrizhető javaslat arra, hogy Virág vagy a fejlesztő milyen képernyőket használnak a családok, hol hagynak abba folyamatokat, mely tartalmi kategóriák népszerűek, és milyen fejlesztés javítana a felhasználói élményen. A Google Analytics 4 (GA4) kézenfekvő lehetőség, de nem szabad automatikusan telepítendő, minden adatot gyűjtő eszközként kezelni. A PWA érzékeny családi, jegy-, üzenet- és médiatartalomadatai kívül maradnak az analitikán; a normál WordPress-weboldal és az `/app/` mérése nem okozhat duplázást.

## Megoldási változatok

- **A** – Adatminimalizált, saját aggregált mérés. Havi szinten néhány, már szerveroldalon biztonságosan aggregálható mutató (például regisztrációszám, programoldal-használati összesítés, technikai hibakategória) személyhez kötött eseménynapló vagy külső követő nélkül; adatvédelmi vizsgálat és csak szükséges mutatók. Nem tekintjük egyenértékűnek a teljes webanalitikával.
- **B** – Feltételekhez kötött GA4 integráció (ajánlott megvizsgálandó). A meglévő WordPress és PWA mérés felülvizsgálata, környezetenkénti konfiguráció, szükséges hozzájárulás szerinti scriptindítás, SPA-navigációt figyelembe vevő egyszeres page_view és egy rövid, személyes adat nélküli eseményszótár. Egyszerű, Virág számára érthető összesítő nézet.
- **C** – Mélyebb termékfunnel-analitika. A jóváhagyott B után regisztráció–programlista–foglalás–vásárlási átadás és médiatár-felfedezés aggregált útvonalelemzése, kísérletezés és mérési dashboard. Eseményenkénti adatminimalizálás, érvényes hozzájárulás és külön fejlesztési scope nélkül nem kapcsolható be.

## Technikai hatás, előzetes hipotézis

- A döntés első lépése audit: van-e már a WordPressen GA4, Google Tag Manager vagy más követőkód; milyen consent banner/hozzájáruláskezelés működik, és hogyan érinti a `/app/`-ot. Ugyanazt a navigációt vagy vásárlási átadást nem szabad két analitikai integrációnak kétszer jelentenie.
- PWA SPA: útvonalváltásnál egyszeres, szűrt page_view; query paraméterekből, deep-linkekből és címekből minden token, nonce, QR-azonosító, üzenetazonosító, keresett személyes szöveg vagy más privát adat eltávolítása. Nem javasolt teljes, nyers URL-ek automatikus átadása.
- Minimális eseménykészlet: nézetkategória, bejelentkezési/regisztrációs folyamat *aggregált* siker-hiba, programkártya-részletre váltás, médiakategória, legális/engedélyezett checkout-átadás és technikai hibák. Ne kerüljön a GA4-ba név, e-mail, telefonszám, gyermekadat, családazonosító, üzenetszöveg, QR, rendelés- vagy jogosultság-ID, védett stream URL vagy finom részvételi profil.
- A mérés csak a jóváhagyott adatkezelési és hozzájárulási döntések szerint indulhat; ellenőrizendő a jogalap, szükséges consent, szolgáltató, adatfeldolgozás/adattovábbítás, adatmegőrzés, visszavonás és a gyermekes felhasználók fokozott adatvédelmi szempontjai. Hozzájárulás visszavonása után az opcionális kliensanalitika leáll, nem küld utólag sorba állított eseményt.
- Éles és tesztkörnyezet elkülönítése, csak jogosult admin hozzáférés, konfiguráció titokkezelése, fejlesztői debug mód és regressziós teszt. WordPress ACF Free a szerkesztői magyarázatokhoz; mérési azonosító/üzemi konfiguráció ellenőrzött admin-beállításként, nem véletlenül nyilvános szerkesztői tartalomban.

## Kockázatok és függőségek

- Adatvédelem: gyermekes családok és a privát kommunikáció ténye együtt érzékeny következtetésekhez vezethet. Nem szabad GA4-ba azonosítható személyes vagy privát eseményadatot küldeni; mérés csak jóváhagyott adatkezelési feltételekkel.
- A SPA oldalletöltésének és navigációjának dupla mérését a WordPressbe telepített meglévő plugin vagy GTM okozhatja, ezért a mérés előtt adapter-audit és duplázási teszt kell.
- Consent-hiány, böngésző-követésblokkolás, iOS PWA sajátosság, offline használat és eltérő készülékműködés miatt nem teljes körű adat; a dashboardban nem szabad 100%-os felhasználói lefedettséget ígérni.
- Az analitika nem jogosít fel egyéni gyermek-, üzenet- vagy jelenléti viselkedésprofil építésére, marketinges célzásra vagy automatikus személyre szabott pushra.

## Példa elfogadási feltétel

- Dokumentált mérési terv sorolja fel a célmutatókat, egyes események pontos személytelen payloadját, a mérést engedélyező feltételeket, a megőrzést és a hozzáférő szerepköröket; jogi megfelelőség felülvizsgálva.
- Egy SPA-navigáció egy oldalmegtekintésként jelenik meg; frissítés, Back, deep link, WordPressből PWA-ba belépés, webshopra átadás és visszatérés nem okoz véletlen kétszerezést.
- Az elfogadott consent nélküli (vagy visszavont) helyzetben nem fut opcionális GA4 mérés. A privát üzenet, ticket/QR, rendelés, név és gyermekadat sem az eseménymezőkben, sem URL-ben nem szivárog ki.
- A staging adatai nem kerülnek az éles riportokba; Virág összefoglaló mutatókat és a mérési korlátok magyarázatát is látja; böngészőkövetés-blokkolás mellett is működik a PWA.
- A média streamje, jogosultsága, WordPress vendégcheckout és a korábban elfogadott autentikációs és vásárlási szabályok változatlanok.

## Előzetes ráfordítás és értékelés

- **Besorolás:** later-feature; MoSCoW Should; státusz elemzett, **nem jóváhagyott fejlesztési megrendelés vagy módosított MVP-scope**.
- **Durva méretezési hipotézis:** M (4–10 AI-val támogatott fejlesztői munkanap) a B-változat prototípusára. A privát forráskód és a külső integráció konkrét auditja nélkül alacsony bizonyosságú; nem vállalt határidő vagy forintár, szolgáltatói/jogi/üzemeltetési költségek nélkül.
- **Szubjektív értékhipotézisek (1–5):** felhasználó 3, üzemeltetés 5, bevétel 4, kommunikáció 3; kockázat magas. RICE nem számolható megfelelő valós Reach/Impact/Confidence/Effort adatok nélkül.

## Virágnak szóló rövid ajánlat

Átláthatóan láthatnád, melyik részeket használják a családok, és melyik fejlesztés segítené őket a legtöbbet. Először néhány hasznos, összesített mutatót határoznánk meg, majd ellenőriznénk, hogy a Google Analytics vagy egy adatminimalizált alternatíva felel meg jobban. A személyes üzenetek, gyermekadatok és jegyek adatai nem kerülnének a mérőrendszerbe.

## Negyedéves kommunikációs lehetőség

„A családok visszajelzése és a használati tapasztalatok alapján fejlesztjük a Ringató appot” – belső termékfejlesztési téma, nem nyilvánosan megígért követési funkció. Csak jóváhagyott későbbi kommunikációs téma, nem publikált ígéret vagy vállalt negyedév.

## Következő ellenőrzendő lépés

Auditálni a meglévő WordPress analitikai plugineket, consent-folyamatot és a PWA session/router működését; Virággal kiválasztani 5–8 valóban hasznos, aggregált KPI-t; jóváhagyott adatkezelési feltételekkel mérési prototípus és negatív személyesadat-kiszivárgási teszt.

## Kapcsolódás a fejlesztéshez

Önálló új ötlet, korábbi analitikai ötletlap nem található. Az IDEA-029 médiatárban látott kártyákhoz kapcsolódó állapot **nem** automatikus analitika-adatforrás, az IDEA-025/026 push célzása szintén nem jogosít viselkedésprofil építésére. MF01/MF02 SPA, MF04 fiók, MF05 programok és MF10 média érintettek, de minden korábban jóváhagyott D- és MF-szabály változatlan.

Az elfogadott MF01–MF14, D01–D13 és a WordPress/ACF Free szerkesztői követelmények változatlanok; az ötletlap publikálása nem automatikus kód-, adatkezelési vagy üzleti döntés.
