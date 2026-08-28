[🇬🇧 English](README.md) | 🇭🇺 Magyar

# My Website

Statikus, vanilla HTML/CSS/JavaScript és jQuery alapú személyes weboldal, amely egy bemutatkozó (About) oldalból és három kisebb interaktív modulból áll: napi jóslat (Predict), szóhangulat rejtvényjáték (Guess) és egy kép galéria (Gallery), valamint egy visszajelzés űrlap (Feedback).

## Technológiák

- HTML5, CSS3 (saját CSS változókkal, sötét/világos témával)
- Vanilla JavaScript
- jQuery 3.7.1 (CDN-ről betöltve)
- JSON alapú statikus adattárolás (`data/data.json`)

Build eszköz, csomagkezelő vagy szerver oldali kód nincs a projektben, tisztán kliensoldali statikus site.

## Projekt struktúra

```
data/
  data.json           Jóslatok, kitalálandó szavak és galéria képek listája

images/                Ikonok, hero képek, háttérképek

scripts/
  about.js             Comfort zone hover logika az About oldalon
  feedback.js           Feedback űrlap validáció
  gallery.js             Galéria kép váltás (előre/hátra)
  global.js               Sötét/világos téma kezelése, localStorage mentéssel
  guess.js                 Szó kitaláló játék logikája
  predict.js                Napi jóslat megjelenítése

sites/
  feedback.html         Visszajelzés oldal
  gallery.html            Galéria oldal
  guess.html               Kitaláló játék oldal
  predict.html             Jóslat oldal

styles/
  styles.css              Globális stílusok, komponensek, media query-k

index.html               Kezdőlap (About)
.gitignore
```

## Indítás

Mivel a projekt statikus fájlokból áll, elméletileg elég megnyitni az `index.html`-t böngészőben. A `$.getJSON` hívások (Predict, Guess, Gallery oldalakon) viszont `fetch`/AJAX kérést indítanak a `data/data.json` fájlra, amit a legtöbb böngésző `file://` protokoll esetén CORS védelem miatt blokkol. Emiatt a projektet helyi webszerverről ajánlott futtatni.

Néhány egyszerű lehetőség:

**VS Code Live Server kiegészítővel:**

```
Jobb klikk az index.html-en -> Open with Live Server
```

**Python beépített szerverével** a projekt gyökeréből:

```bash
python3 -m http.server 8080
```

**Node.js `http-server` csomaggal:**

```bash
npx http-server -p 8080
```

Ezután a böngészőben a `http://localhost:8080` címen érhető el az oldal.

## Navigáció

Az `index.html` a gyökérben van, a többi aloldal a `sites/` mappában. A navigáció a fő menüben (`nav`) minden oldalon azonos, relatív útvonalakkal hivatkozik egymásra, ezért fontos, hogy a mappastruktúra ne változzon.

## Oldalak és funkciók

**About (`index.html`)** — a projekt bemutatása, illetve egy "Comfort Zone" szekció, ahol az öt kis ikon fölé húzva a jobb oldali szöveg lecserélődik egy hozzá tartozó hosszabb, megnyugtató szövegre (`about.js`). Az egérrel lejjebb vinni visszaállítja az eredeti tartalmat.

**Predict (`sites/predict.html`)** — az "Ask" gombra kattintva a `data/data.json` `predictions` tömbjéből jelenít meg egy szöveget. A kiválasztás a mai nap dátumának utolsó számjegye alapján történik, tehát naponta más-más jóslat jelenik meg (`predict.js`).

**Guess (`sites/guess.html`)** — betű kitaláló játék 18 karakteres, 3x6-os táblával. A program a `data/data.json` `guesses` tömbjéből választ véletlenszerűen egy szót induláskor. A játékosnak egyesével kell karaktereket beírnia, 10 élettel indul, és minden helytelen tipp csökkenti az életek számát (`guess.js`).

**Gallery (`sites/gallery.html`)** — a `data/data.json` `pics` tömbjében található külső képlinkeket listázza, "Left" és "Right" gombokkal lehet körkörösen lapozni közöttük (`gallery.js`).

**Feedback (`sites/feedback.html`)** — visszajelző űrlap név, üzenet, téma (datalist javaslatokkal), elégedettség (rádiógombok), kedvenc szín, hírlevél feliratkozás és preferált kapcsolatfelvételi dátum mezőkkel. Beküldéskor kliensoldali validáció fut le (`feedback.js`): kötelező név, legalább 10 karakteres üzenet, érvényes téma a listából, kiválasztott elégedettségi szint és dátum. Hibás mezők piros kerettel, helyes mezők zöld kerettel jelennek meg, illetve az űrlap alján összegző üzenet látható.

**Téma váltás (`global.js`)** — a fejlécben lévő `hero` képre kattintva vált sötét és világos téma között. A választás `localStorage`-ban tárolódik, így oldalváltás vagy újratöltés után is megmarad. A világos témában a fekete-fehér ikonok színfilterei automatikusan invertálódnak.

## Adatforrás (`data/data.json`)

A fájl három objektumot tartalmaz egy tömbben:

- `predictions` — szöveges jóslatok tömbje (index: a nap dátumának utolsó számjegye alapján választva)
- `guesses` — kitalálandó szavak listája a Guess játékhoz
- `pics` — külső kép URL-ek listája a galériához

Fontos, hogy a `guesses` tömbben szereplő szavak hossza illeszkedjen a `guess.html` táblájának celláihoz (jelenleg 18 cella van definiálva), különben a hosszabb szavak nem férnek ki, illetve a rövidebbeknél üres cellák maradnak.

## Ismert korlátok, javasolt fejlesztési irányok

- A galéria képei külső, harmadik féltől származó linkek, ezek elérhetősége és jogtisztasága nincs garantálva, saját tárhelyre érdemes lenne áthelyezni őket.
- A Feedback űrlap nem küld adatot sehova, csak kliensoldali validációt és visszajelzést mutat, backend integráció nélkül az adatok nem mentődnek el.
- A Guess játék jelenleg nem kezeli, ha a véletlenszerűen kiválasztott szó hosszabb, mint a tábla celláinak száma.
- A `file://` protokollon keresztüli megnyitás nem működik megfelelően a JSON betöltés miatt, helyi szerver szükséges a teszteléshez.

## Licenc

Személyes/oktatási célú projekt — jelenleg nincs újrafelhasználásra licencelve.
