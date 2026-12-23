# 🌿 Claude Emlékeztető – Műszak Vezetés 2.0

Ez a fájl az új app projektjegyzete. Olvasd el figyelmesen, mielőtt dolgozni kezdesz!
(Utoljára frissítve: 2026. 12. 23. – 🌿 Zöld audit; 📚 Tudástár; korábban: összecsukható Öntözés, Auditok, „Én felelek”, modern kinézet, évenkénti tárolás, téli öntözési szünet, 1 audit-feladat/kert)

---

## A felhasználóról

- János, kertészeti műszakvezető (Két Kertész Kft.), kb. 15 kolléga dolgozik alá
- Samsung Galaxy Tab S11 Ultra-t és telefont használ → minden legyen tableten/telefonon kényelmes
- Nem programozó, de gyorsan tanul → mindent egyszerűen, lépésenként magyarázz
- Magyarul kommunikál, laza hangnem, emojik oké; az app is teljesen magyar
- Ha valami nincs pontosan megadva: kérdezz, ne találgass
- Az appot csak ő használja (egyfelhasználós)

---

## Technikai alapok

- **Repo:** `njanospeter-ctrl/muszak-vezetes-2` (GitHub) – Claude közvetlenül ide commitol és pushol (Claude GitHub App telepítve, csak erre a repóra)
- **Élő oldal (GitHub Pages, main ág gyökere):** https://njanospeter-ctrl.github.io/muszak-vezetes-2/ – push után 1–2 perc múlva frissül
- **Egyetlen fájl:** `index.html` (HTML + CSS + JS, csak Firebase CDN + Google Fonts). Kivétel: a `konyvtar/` mappa (pdf.js 4.10.38 legacy, mammoth 1.13.1, SheetJS 0.20.3, pdfmake 0.2.23) – a Tudástár és a zöld audit riport tölti be, csak amikor kell
- **Firebase projekt:** `kertesz-app` (config az index.html-ben, nyilvános adat)
- **Belépés:** Firebase Auth, e-mail + jelszó (János saját felhasználója). Bejelentkezve marad.
- **Adat (tárolás 2. verzió, évenkénti bontás – a Firestore 1 MB/dokumentum korlát miatt):**
  - **`v2/adatok`** → `{ adat: {alapadatok…, evek:['2026','2027'], tarolas:2}, mentve }` – dolgozók, kertek, autók, notesz, sablonok, beállítások
  - **`v2/ev_<év>`** → `{ adat: {auditok, feladatok, igenyek, munkanaplo, penzugyek}, mentve }` – évbe sorolás: auditok/munkanapló/pénzügyek `datum`, feladatok/igények `letrehozva` szerint (ha nincs: idei év)
  - A memóriában (`adat`) minden egyben van, a modulok kódja ezt nem érzékeli. `szetbont()` bontja szét mentéskor; csak a változott dokumentumot írja (előbb az éveket, utoljára az alapot). Betöltéskor az alap `evek` listája alapján minden év betöltődik és összefésülődik (id szerint duplamentesen). Régi, egy dokumentumos formát betöltéskor automatikusan átalakít.
  - Irányítóközpont: 📦 Adatméret kijelző (a legnagyobb dokumentum %-a, ~1 MB-hoz); 70% felett 🟠 figyelmeztetés
  - Az éjszakai mentésnél / bármilyen külső olvasásnál az összes `v2/ev_*` dokumentumot is olvasni kell!
- **Firestore szabályok (élesben):**
  ```
  match /app/adatok { allow read, write: if true; }                 ← RÉGI app, még nyitott!
  match /v2/{dok} { allow read, write: if request.auth != null; }   ← új app, csak belépve
  ```
- **A régi app** a `njanospeter-ctrl/muszak-vezetes` repóban fut tovább (`app/adatok`), ahhoz nem nyúlunk.

### Kód felépítése (index.html)
- Egy `<script type="module">` tartalmaz mindent. Az `onclick`-ből hívott függvények `window.xxx`-ként vannak kitéve.
- `adat` = a teljes adat objektum; `uresAdat()` = alapstruktúra.
- `window.ment()` = mentés (1 mp késleltetéssel). `valtozott('üzenet')` = mentés + újrarajzolás + értesítés.
- `window.OLDALAK.<id> = (elem) => {...}` = egy menüpont kirajzolása. `oldalRajzol()`, `oldalValt(id)`.
- Segédek: `uid()`, `esc()` (HTML-escape – MINDIG használd felhasználói szövegnél!), `maiDatum()`, `datumFmt()`, `napokKozott()`, `modalNyit(cim, tartalom, gombok)`, `modalZar()`, `mezo()`, `input()`, `ertek()`, `pipa()`, `szam()`, `ertesit()`, `kereso()`/`illik()`, `ugrik(oldal, id)` (a kártyákon `id="elem-<id>"`).
- `figyelmeztetesek()` = az Irányítóközpont listája (szint 1 🔴 / 2 🟠 / 3 🟡).
- CSS változók: `--zold`, `--zold-vilagos`, `--zold-halvany`, `--zold-accent`, `--piros`, `--narancs`, `--nap`… Bitter + Source Sans 3 betűtípus.

### Fejlesztési szokások
- Blokkonként haladunk; minden blokk után: `node --check` a module scriptre, tesztelés Playwrighttal (stubolt Firebase-zel, próbaadatokkal), aztán commit + push.
- Valódi belépést Claude nem tud tesztelni (jelszót nem ír be) – János teszteli élesben.
- A `confirm()`/`alert()` használható (élesben működik).

---

## Menüpontok – állapot

| Menü | Állapot | Megjegyzés |
|------|---------|------------|
| 🏠 Irányítóközpont | ✅ kész | Figyelmeztetések szintek szerint (kattintható), 7 napos teendők, nyitott igények, régi adatok áthozása gomb |
| 👷 Dolgozók | ✅ kész | Méretek, fix/mozgó brigád, jogsi, ruhakiosztás (1 év után 🟡) |
| 🌳 Kertek | ✅ kész | Cím, kapcsolattartó, gondozók (pipálós), 👤 „Én felelek” jelölő (szűrő: Összes / Enyém / Helyettesé; a címkére koppintva vált) |
| 💧 Öntözés | ✅ kész | Vezérlők + zónák kertenként; össz perc = zónák összege; vége = indulás + össz; hibás zóna 🔴 – de téli szünetben (nov. 30. – márc. 15., `oentozesiSzunet()`) NEM jelenik meg az Irányítóközpontban, csak az Öntözés oldalon. Kertek és vezérlők összecsukhatók (alapból csukva; nyitottak: localStorage `mv2-ontozes-nyitva`, eszközönként); figyelmeztetésről ugorva a kert és a hibás vezérlő kinyílik |
| 🚗 Autók | ✅ kész | Műszaki (30 nap), olajcsere (1000 km), gumi évszak (nyári nov–feb, téli márc–okt), szerviz; gyors km-frissítés |
| ✅ Feladatok | ✅ kész | Gyors felvétel, csoportok határidő szerint, ismétlődés (heti/kétheti/havi/éves), visszanyitáskor a következő példány törlődik |
| 📬 Igények | ✅ kész | Kertenként, tételek pipálással, haladás, lezárás |
| 📓 Munkanapló | ✅ kész | „Ma” gyors mező, hónapok szerint, keresés kiemeléssel |
| 🗒️ Notesz | ✅ kész | Kategóriák (Általános, Kertekről, Ötletek, Átbeszélős cuccok + bővíthető), kitűzés, keresés |
| 📚 Tudástár | ✅ kész | Szabályzatok, irányelvek: PDF/Word/Excel/kép feltöltése + helyben írt szöveg; kategóriák, kitűzés, keresés a dokumentumok szövegében (ékezet nélkül is), teljes képernyős néző, letöltés, küldés, új verzió |
| 💰 Pénzügyek | ✅ kész | Nálam lévő pénz, kezdő összeg + limit, kiadás/bevétel, ÁFás számla leadás követése |
| 📋 Auditok | ✅ kész | Kert / Autó / Telephely / 🌿 Zöld + ⚙️ Sablonok fül; ❌/✅/⭐/n/a (üresen indul, kitöltetlen → kérdez, n/a-ként ment); grafikon, trend, PDF, szerkesztés; ❌ → célonként 1 „🔍 Csak ellenőrzés” feladat (pontlistával) |

### Adatmodell (v2/adatok → adat)
```
dolgozok:   {id, nev, telefon, nadrag_meret, polo_meret, cipo_meret, kesztyu_meret, jogositvany, brigad_tipus:'fix'|'mozgo', ruha_datum, ruha_kiosztasok:[{id, datum, tipusok:[]}]}
kertek:     {id, nev, cim, kapcsolattarto, kapcsolattarto_tel, gondozok:[dolgozoId], en_felelek (bool; ha nincs megadva = igen), vezerlok:[{id, nev, tipus, indulas, ossz_perc, megjegyzes, zonak:[{id, szam, nev, tipus, perc, megjegyzes, hibas}]}]}  (a régiből jött frekvencia/utolso_elvegzett mező is megvan, nem használjuk)
autok:      {id, nev, rendszam, muszaki, jelenlegi_km, olajcsere_km, gumi_meret, gumi_tipus, szerviz_szukseges, szerviz_megjegyzes}
feladatok:  {id, nev, helyszin, hatarido, ismetlodes:''|'heti'|'ketheti'|'havi'|'eves', statusz:'aktív'|'kész', kesz_datum, kovetkezo_id, megjegyzes, letrehozva}
igenyek:    {id, cim, kert_id, hatarido, megjegyzes, lezart, lezarva, letrehozva, tetelek:[{id, nev, mennyiseg, kesz}]}
munkanaplo: {id, datum, ido, szoveg}
notesz_kategoriak: [string], notesz_jegyzetek: {id, cim, kategoria, szoveg, kituzve, letrehozva, modositva}
penzugyek:  {id, tipus:'kiadás'|'bevétel', osszeg, datum, nev, kert, afas, szamla_datum, leadva_kinek, megjegyzes}
penzugy_beallitas: {kezdo_osszeg, limit}
auditok:    {id, tipus:'kert'|'auto'|'telephely', cel_id (kert/autó id, telephelynél ''), datum, felelosok:[dolgozoId], ertekelesek:[{temakor, pont, ertek: 1|3|5|'na'}], osszatlag (null ha mind n/a), megjegyzes, letrehozva, + kert: fenntarto_jelen, autó: km, telephely: zoldhulladek (%)}
zöld audit: szintén az auditok listában, de más szerkezettel: {id, tipus:'zold', cel_id (kert), datum, auditor, megjegyzes, belso, fotok (bool), pontszam (0–100), temak:[{nev, suly, biztonsag (a balesetveszély pont indexe), kihagy:''|'nincs'|'most', pontok:[{nev, ertek:1–5|'na', megall, javaslat, belso, prio:'A'|'B'|'C', valasztott, kesz (dátum)}]}], letrehozva}
audit_sablonok: {kert|auto|telephely: [{temakor, pontok:[string]}]}  (ha nincs, ALAP_SABLONOK a kódban; az audit a saját pontjait tárolja, így a sablon változása a régieket nem érinti)
audit_beallitas: {h1, h2}  (zöldhulladék %: 🟠 h1, 🔴 h2; alap 80/90)
feladatok auditból: EGY feladat célonként (kert/autó/telephely), mindig a legutolsó audit alapján – nev 'Audit javítások (N pont)', + ellenorzes:true, audit_id, audit_cel ('kert:<id>' / 'auto:<id>' / 'telephely:'), audit_pontok:[{temakor, pont, teendo, ismetlo}], felelos (nevek), ismetlo_hiba (bármelyik pont az előző auditon is ❌); határidő = audit + 7 nap. `auditTeendokFrissit(tipus, celId)`: törli a cél nyitott audit-feladatát, és a legutolsó audit ❌-eiből újat csinál (ha az már ki van pipálva, nem); mentéskor és audittörléskor fut
athozva (ISO), notesz_alap_kesz (bool)
```

### Áthozott / tiszta lap
- Áthozva a régiből: dolgozók (13), kertek (10, öntözéssel: 19 vezérlő), autók (3)
- Tiszta lappal: feladatok, igények, munkanapló, notesz-jegyzetek, pénzügyek, auditok (a régiek tesztadatok voltak)
- Éles indulás: 2027. január

---

## Saját kertek (en_felelek)
- János helyettese néhány kertet visz, ezek gyakran cserélődnek → minden kert fel van víve, és pipálja, melyik az övé
- 🏢 Iroda és Telephely = közös hely (`kozosKert()`, név alapján): mindig sajátnak számít, nem váltható, címke „Mindenkié”
- Betöltéskor a kertek `gondozok` listájából kiszűri a már nem létező dolgozó-id-ket (és ment)
- Az Irányítóközpontban CSAK a saját kertekhez tartozó dolgok látszanak: hibás zónák, kert-audit figyelmeztetések, igények (kert_id), feladatok (ha a helyszín egy nem saját kert neve) – segédek: `sajatKert(k)`, `sajatKertId(id)`, `sajatHelyszin(nev)`
- A többi menüben (Kertek, Öntözés, Auditok, Feladatok, Igények) minden kert ugyanúgy kezelhető

## Kinézet
- „Modern kinézet” réteg a CSS végén (`✨ MODERN KINÉZET`): világos üveghatású fejléc, lebegő oldalmenü, Plus Jakarta Sans (címek) + Inter (szöveg), lekerekítettebb kártyák/gombok, mélyebb smaragdzöld. Szándékosan eltér a régi apptól.

## Auditok – részletek
- Figyelmeztetések: utolsó audit > 30 nap → 🟡 (soha nem auditált célra nincs figyelmeztetés); utolsó átlag < 2.5 → 🟠; telephely zöldhulladék ≥ h1 🟠, ≥ h2 🔴
- Átlag: ❌=1, ✅=3, ⭐=5, n/a nem számít; színek: < 2.5 piros, < 3.5 narancs, egyébként zöld
- Felelősök: kertnél a kert gondozói előre bejelölve; telephelynél csak a mozgó brigádosok listázva; autónál bárki
- Autó audit km-állása frissíti az autó jelenlegi_km-ét, ha nagyobb
- PDF: új ablak + böngésző nyomtatás („Mentés PDF-ként”)

## 🌿 Zöld audit – részletek (függvények: `za…`)
- Mást mér, mint a Kert audit: nem a munkát, hanem a kert ÁLLAPOTÁT; kb. negyedévente, egyelőre céges használatra, később ügyfélnek is mutatható
- 9 témakör, 44 szempont, SZÓ SZERINT a céges Word-sablonból (János kérése: egyezzen az eredetivel, ne rövidítsd/írd át), súlyok összege 100 (`ZA_SABLON`; a Sablonok fülön nem szerkeszthető)
- Pontszám: (témaátlag − 1) / 4 × súly, osztva az ÉRTÉKELT témakörök súlyával → csupa 1 = 0, csupa 5 = 100. „Nincs a kertben” / „Most nem értékelhető” kiesik. A „nincs” a következő auditra öröklődik
- Összehasonlítás (előző, ill. ~1 évvel korábbi) csak a mindkét auditban értékelt témakörökön
- 1–2 pontnál megállapítás + javaslat kell (hiány esetén kérdez); prioritás: 1→A (30 nap), 2→B (90 nap), 3→C ha van szöveg; a balesetveszély 1–2 ponton mindig A és „azonnal”
- Irányítóközpont: nyitott balesetveszély 🔴, lejárt teendő 🟠, 100 napnál régebbi audit 🟡. Feladatot NEM hoz létre, a teendők az auditban pipálhatók
- Félbehagyott új audit: localStorage `mv2-zold-piszkozat` (eszközönként)
- Riport: valódi PDF (pdfmake + LiberationSans), előnézet, küldés `navigator.share`-rel; a 🔒 belső megjegyzések csak külön pipára kerülnek bele. Fotó nincs benne, János külön csatolja

## Tudástár – részletek
- NEM az `adat`-ban van (az „Adatok letöltése” JSON-ban nincs benne, és az Adatméretbe sem számít)
- `v2/tudastar` → `{ elemek: {<id>: {id, cim, kategoria, kituzve, tipus:'pdf'|'word'|'excel'|'kep'|'egyeb'|'szoveg', fajlnev, meret, oldalak, fajl_id, fajl_darab, szoveg_id, szoveg_darab, letrehozva, modositva}}, kategoriak:[] }` – `merge: true`-val, tételenként íródik
- `v2/tud_<csomag>_<n>` → `{ b: Bytes }` ~0,95 MB-os darabok. A fájl és a kinyert szöveg (UTF-8, PDF-nél oldalanként `\f`) is egy-egy csomag. Csomag soha nem módosul: új verzió = új csomag, a régi törlődik. A mostani `v2/{dok}` szabály ezeket is lefedi
- Azért Firestore és nem Firebase Storage, mert a Storage-hoz fizetős (Blaze) csomag kell. Korlát: 20 MB/fájl, összesen 1 GB ingyen; várhatóan 10–20 kisebb anyag lesz
- Gyorstár: IndexedDB `mv2-tudastar`, kilépéskor ürül
- Szkennelt PDF, kép, régi .doc: csak a címére lehet keresni; a .doc-ot nem is tudja megmutatni
- Küldés: `navigator.share`; amit a böngésző nem enged (Word, Excel), azt letölti

## Később
- Éjszakai automatikus adatmentés fájlba, amit Claude reggel olvas (napi összefoglalóhoz) – pl. GitHub Actions; Claude-nak írnia nem kell az appba
- Élesítéskor a régi app `app/adatok` szabályát lezárni / a régi appot kivezetni
- Esetleg: karbantartási terv kertenként, többfelhasználós mód (kollégák) – csak ha János kéri
