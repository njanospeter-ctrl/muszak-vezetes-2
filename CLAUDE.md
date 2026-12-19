# 🌿 Claude Emlékeztető – Műszak Vezetés 2.0

Ez a fájl az új app projektjegyzete. Olvasd el figyelmesen, mielőtt dolgozni kezdesz!
(Utoljára frissítve: 2026. 12. 19.)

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
- **Egyetlen fájl:** `index.html` (HTML + CSS + JS, külső könyvtár nélkül, csak Firebase CDN + Google Fonts)
- **Firebase projekt:** `kertesz-app` (config az index.html-ben, nyilvános adat)
- **Belépés:** Firebase Auth, e-mail + jelszó (János saját felhasználója). Bejelentkezve marad.
- **Adat:** egyetlen Firestore dokumentum: **`v2/adatok`** → `{ adat: {...}, mentve: ISO }`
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
| 🌳 Kertek | ✅ kész | Cím, kapcsolattartó, gondozók (pipálós) |
| 💧 Öntözés | ✅ kész | Vezérlők + zónák kertenként; össz perc = zónák összege; vége = indulás + össz; hibás zóna 🔴 |
| 🚗 Autók | ✅ kész | Műszaki (30 nap), olajcsere (1000 km), gumi évszak (nyári nov–feb, téli márc–okt), szerviz; gyors km-frissítés |
| ✅ Feladatok | ✅ kész | Gyors felvétel, csoportok határidő szerint, ismétlődés (heti/kétheti/havi/éves), visszanyitáskor a következő példány törlődik |
| 📬 Igények | ✅ kész | Kertenként, tételek pipálással, haladás, lezárás |
| 📓 Munkanapló | ✅ kész | „Ma” gyors mező, hónapok szerint, keresés kiemeléssel |
| 🗒️ Notesz | ✅ kész | Kategóriák (Általános, Kertekről, Ötletek, Átbeszélős cuccok + bővíthető), kitűzés, keresés |
| 💰 Pénzügyek | ✅ kész | Nálam lévő pénz, kezdő összeg + limit, kiadás/bevétel, ÁFás számla leadás követése |
| 📋 Auditok | ⏳ KÖVETKEZŐ | Lásd lent |

### Adatmodell (v2/adatok → adat)
```
dolgozok:   {id, nev, telefon, nadrag_meret, polo_meret, cipo_meret, kesztyu_meret, jogositvany, brigad_tipus:'fix'|'mozgo', ruha_datum, ruha_kiosztasok:[{id, datum, tipusok:[]}]}
kertek:     {id, nev, cim, kapcsolattarto, kapcsolattarto_tel, gondozok:[dolgozoId], vezerlok:[{id, nev, tipus, indulas, ossz_perc, megjegyzes, zonak:[{id, szam, nev, tipus, perc, megjegyzes, hibas}]}]}  (a régiből jött frekvencia/utolso_elvegzett mező is megvan, nem használjuk)
autok:      {id, nev, rendszam, muszaki, jelenlegi_km, olajcsere_km, gumi_meret, gumi_tipus, szerviz_szukseges, szerviz_megjegyzes}
feladatok:  {id, nev, helyszin, hatarido, ismetlodes:''|'heti'|'ketheti'|'havi'|'eves', statusz:'aktív'|'kész', kesz_datum, kovetkezo_id, megjegyzes, letrehozva}
igenyek:    {id, cim, kert_id, hatarido, megjegyzes, lezart, lezarva, letrehozva, tetelek:[{id, nev, mennyiseg, kesz}]}
munkanaplo: {id, datum, ido, szoveg}
notesz_kategoriak: [string], notesz_jegyzetek: {id, cim, kategoria, szoveg, kituzve, letrehozva, modositva}
penzugyek:  {id, tipus:'kiadás'|'bevétel', osszeg, datum, nev, kert, afas, szamla_datum, leadva_kinek, megjegyzes}
penzugy_beallitas: {kezdo_osszeg, limit}
auditok: []   ← még üres, az Auditok blokkban jön
athozva (ISO), notesz_alap_kesz (bool)
```

### Áthozott / tiszta lap
- Áthozva a régiből: dolgozók (13), kertek (10, öntözéssel: 19 vezérlő), autók (3)
- Tiszta lappal: feladatok, igények, munkanapló, notesz-jegyzetek, pénzügyek, auditok (a régiek tesztadatok voltak)
- Éles indulás: 2027. január

---

## Következő: 📋 Auditok blokk
- Régi app logikája (referencia: `muszak-vezetes` repo index.html): kert audit (38 pont, 7 témakör, 1–5 vagy n/a) + autó audit, témakör-átlagok, összátlag, PDF export (a „hozni kell” lista NEM kerül a PDF-be), utólag szerkeszthető, gondozó hozzárendelés, fenntartó jelen volt-e, teendők az auditból (ismétlődő jelölés).
- Régi figyelmeztetés: dolgozó auditja 1 hónapnál régebbi → figyelmeztetés.
- Mielőtt építesz: kérdezd meg Jánost, mit tartson meg / mit változtasson a régi audithoz képest (pl. pontrendszer – egy korábbi beszélgetésben ❌/✅/⭐ háromállású pontozás is szóba került).

## Később
- Éjszakai automatikus adatmentés fájlba, amit Claude reggel olvas (napi összefoglalóhoz) – pl. GitHub Actions; Claude-nak írnia nem kell az appba
- Élesítéskor a régi app `app/adatok` szabályát lezárni / a régi appot kivezetni
- Esetleg: karbantartási terv kertenként, többfelhasználós mód (kollégák) – csak ha János kéri
