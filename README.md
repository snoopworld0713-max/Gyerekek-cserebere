# Kicsiből az 1 Millióig – GitHub Pages + Decap admin

Valóban ingyenes csomag: GitHub Pages tárhely + Decap CMS admin felület.
Nyilvános oldal: https://snoopworld86.github.io/Gyerekek-cserebere/
Admin felület: https://snoopworld86.github.io/Gyerekek-cserebere/admin/

## Fájlok

- `index.html` – a nyilvános oldal (sötét kinézet, gyerekkártyák, csere-napló)
- `data.json` – minden adat: aktuális érték, gyerekek, induló tételek, napló
- `admin/index.html` + `admin/config.yml` – Decap CMS admin
- `images/uploads/` – ide kerülnek az adminban feltöltött képek
- `.nojekyll` – GitHub Pages beállítás, ne töröld

## Feltöltés a meglévő tárolóba

1. Nyisd meg a GitHubon a `snoopworld86/Gyerekek-cserebere` tárolót.
2. Töltsd fel ennek a csomagnak a fájljait a tároló gyökerébe (a régieket felülírva):
   `index.html`, `data.json`, `.nojekyll`, az `admin` mappa és az `images` mappa.
3. Commit után pár percen belül frissül az oldal. A Pages beállítás maradhat:
   Settings → Pages → Deploy from a branch → `main` / root.

## Admin bejelentkezés (egyszeri beállítás, ingyenes)

A Decap CMS önmagában ingyenes, de a GitHub-bejelentkezéshez közvetítő kell.
A legegyszerűbb ingyenes út a Decap Turbo Free csomagja (1 oldal, 1 felhasználó, bankkártya nélkül):

1. Regisztrálj: https://decapcms.org/turbo/
2. Kösd össze a GitHub-fiókodat (Decap Turbo GitHub App), és csak a
   `Gyerekek-cserebere` tárolót engedd neki.
3. Hozz létre egy oldalt (site) ezekkel:
   - Repo: `snoopworld86/Gyerekek-cserebere`
   - Branch: `main`
   - Config path: `admin/config.yml`
   - Admin interface URL: `https://snoopworld86.github.io/Gyerekek-cserebere/admin/`
4. Másold ki a Site ID-t, és írd be az `admin/config.yml` fájlban a
   `turbo_site_id` helyére, majd commitold.
5. Nyisd meg az admin címet, jelentkezz be, szerkeszd az adatokat, ments.
   Minden mentés commit a tárolóba, az oldal automatikusan frissül.

## Használat

- Új csere/eladás után az adminban frissítsd az „Aktuális érték” mezőt,
  és adj hozzá egy bejegyzést a csere-naplóhoz.
- A gyerekek kártyáin az állapot is állítható (Elérhető / Tárgyalás alatt / Elcserélve / Eladva).
- Vezetéknév, iskolanév, lakhely és elérhetőség szándékosan nincs az oldalon.
  Az ajánlatokat a szülő kezeli.
