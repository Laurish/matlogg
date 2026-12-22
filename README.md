# Matlogg

En liten app för att logga **energi, protein och kroppsmått**. Appens egen kod ligger i
[index.html](index.html). Inget byggsteg behövs. Dina uppgifter sparas lokalt i
webbläsarens `localStorage` på din enhet, och kan valfritt synkas mellan enheter via ett
moln-konto (fliken **Mål → Moln-synk**).

## Köra appen

Öppna `index.html` i webbläsaren (dubbelklick), eller besök den hostade versionen (GitHub Pages).
Loggning och skafferi fungerar offline. Molnsynk, AI och uppslag av nya streckkoder kräver internet.
Från den hostade versionen kan appen **installeras på hemskärmen** (mobil och dator):
Android/Chrome: meny → "Installera app" · iPhone/Safari: Dela → "Lägg till på hemskärmen".

## Funktioner

- **Idag** – logga måltider per måltidstyp, se dagens kcal/protein mot dina mål. Dagens måltider
  ligger direkt under lägg till-kortet.
  - **AI-uppskattning** av kcal/protein från fritext — eller från ett **foto** av maten (📷 Foto:
    AI:n föreslår beskrivning, kcal och protein). Kräver egen Anthropic API-nyckel, sparas bara lokalt.
    Fotot krymps i telefonen innan det skickas och sparas ingenstans.
  - **Snabbval** av tidigare loggade måltider, med **favoriter** (★) som alltid ligger kvar —
    stjärnmärk t.ex. restaurangrätter du ofta äter.
  - **Sök bland allt du ätit** – sökrutan i Snabbval letar i hela historiken, även bland ingredienser
    ("kvarg" hittar frukostskålen kvargen ingick i), och lägger till träffen med ett tryck.
  - **Kopiera från en annan dag** – hämta gårdagens lunch, hela gårdagen, samma dag förra veckan
    eller valfri dag med ett tryck.
  - **Bygg från skafferiet** – välj livsmedel + mängd, appen räknar ut och summerar flera ingredienser till en måltid.
  - Välj inmatningsmetod per måltid: **AI ✨ / Skafferi / Manuellt** — bara den valda metodens
    verktyg visas, så kortet hålls rent.
  - Redigera eller ta bort loggade måltider. Borttagningar och tillägg kan **ångras** direkt i
    notisen (i stället för "Är du säker?"-rutor) — fångar också ett råkat dubbeltryck på ett snabbval.
  - **Måltider i delar** – AI:n delar upp det den uppskattar ("kebab med ris" → kebab + ris) och
    delarna sparas med måltiden. **Finns en del i skafferiet räknar appen med dina värden** — AI:n
    väljer bara livsmedel och mängd (t.ex. "Ris (okokt) 70 g"), och mängden går att ändra efteråt.
    Det som inte finns i skafferiet blir en fri del med AI:ns uppskattning. När du redigerar går
    varje del att döpa om, ändra eller ta bort, och nya delar kan läggas till — skriv namnet (AI:n
    letar i skafferiet) eller välj direkt ur skafferiet. **Dela upp i separata rader** gör om en
    ihopsatt måltid till en rad per del — motsatsen till "slå ihop", och går att ångra. En äldre
    måltid utan delar kan delas upp med **Dela upp i delar**.
- **Kropp** – registrera vikt och midjemått, se grafer med glidande medel.
- **Trender** – veckoöversikt (mån–sön med dagens dag markerad) samt snitt och utveckling
  över 7 / 30 / 90 dagar, och **målträff**: hur många av de loggade dagarna protein- och energimålet
  nåtts, plus hur många dagar i rad du nått proteinmålet.
- På mobilen byter du dag genom att **svepa** vänster/höger på Idag-fliken. Snabbval- och
  kopiera-korten går att fälla ihop, och dagens totalsumma visas under måltidslistan.
  Tal kan skrivas med **komma eller punkt** (1,5 och 1.5 betyder samma sak); felskrivna tal
  ("6OO" med bokstaven O) stoppas med besked. Tema, vald inmatningsmetod, AI-modell och
  ihopfällda kort är **per enhet** och synkas inte — att ändra dem räknas inte som en ändring
  av målen, så de kan aldrig skriva över nyare mål från en annan enhet.
- **Mål** – dagliga kcal-/proteinmål och kroppsmål (mållinjer i graferna). Valfri **hyllning med
  ljud** när dagens proteinmål nås (kan slås av/på).
- **Skafferi** – eget livsmedelsbibliotek med näringsvärden per 100 g / 100 ml / styck. Förfyllt med
  vanliga baslivsmedel som du kan ändra, ta bort eller återställa.

> **Kokt vs okokt:** baslivsmedel där man portionerar på rå/torr vara (ris, pasta, potatis, kyckling)
> anges som **okokt/rå** – väg upp innan tillagning. Vissa finns även som "(kokt)" om du hellre väger efter.

## Skanna en vara på mobilen

1. Öppna **Skafferi → Skanna streckkod** i den installerade appen eller på dess https-adress.
2. Tillåt kameran och håll förpackningens streckkod vågrätt i ramen. Du kan också skriva
   siffrorna under strecken och trycka på **Hämta**. EAN-8, EAN-13 och UPC-A stöds.
3. Kontrollera namn, kcal, protein och enhet mot förpackningen. Appen föreslår per 100 g
   eller per 100 ml utifrån förpackningsinformationen. Rätta eller fyll i det som saknas.
4. Tryck på **Lägg till i skafferiet**. Varan går nu att använda under **Idag → Skafferi**.
   Du kan söka efter varan med namn eller streckkod. En redan sparad kod känns igen lokalt.

Kamerabilden behandlas lokalt med [ZXing 0.23.0](https://github.com/zxing-js/library)
([licens](zxing.LICENSE.txt)). Appen skickar streckkoden till
[Open Food Facts](https://world.openfoodfacts.org/) för produktuppslag. Produktdata kommer
från Open Food Facts och dess bidragsgivare under [ODbL](https://opendatacommons.org/licenses/odbl/1-0/).
Uppgifter kan saknas eller vara fel. Ingen AI-nyckel behövs.

## Säkerhetskopiering

Eftersom data ligger i `localStorage` (knutet till hur appen öppnas) bör du då och då
**Exportera säkerhetskopia** längst ner i appen. Backup-filen (`matlogg-backup-ÅÅÅÅ-MM-DD.json`)
kan importeras och slås ihop med befintliga data. Appen kontrollerar filen och visar en
sammanfattning innan du bekräftar. Måltider med samma id hoppas över. Befintliga mätningar,
livsmedel och mål kan uppdateras. Synk för vidare även raderingar. Exportera därför en
fristående kopia med jämna mellanrum även när synken fungerar. På telefonen
öppnas dela-arket så att du kan spara filen i Filer/iCloud/Drive; på datorn laddas den ner.
API-nyckeln ingår **inte** i exporten. Backup-filerna är `.gitignore`:ade eftersom de innehåller personlig data.

## Tester

Appen behöver varken npm eller byggsteg – men det finns en testsvit som laddar `index.html`
i en simulerad webbläsare och trycker på appen som en användare gör:

```
npm install     # en gång, hämtar jsdom
npm test
```

Den bevakar mobilflödena där fel är **tysta** – sådant som lägger data på fel datum utan att
något kraschar, och som är svårt att provocera fram för hand: dygnsbyte medan appen ligger
fryst i bakgrunden, utkast som räddas när mobilen dödar fliken, skillnaden mellan ett tryck
och en dragning, och bakgrundssynk som ritar om mitt i en fingertryckning.

> **Den ersätter inte att prova på telefonen.** jsdom räknar ingen CSS, så inget om utseende
> eller träffytor testas. Pekgesterna är simulerade – att *logiken* svarar rätt betyder inte
> att iOS Safari skickar exakt de händelserna. Streckkodstestet använder en simulerad
> videobild med riktig avkodning. Testerna för synk använder lokala testdata.
> Testa också kamerabehörighet, fokus, offlinefunktion och synk på de enheter du använder.

Kör testerna innan du bumpar `APP_VERSION` / `CACHE_VERSION`.

## Installation och uppdateringar

För att kunna nå appen från **flera enheter** (t.ex. mobilen) och
**installera den som app** (egen ikon på hemskärmen, eget fönster) behöver den serveras över **https**:

- **Lokalt test:** kör en enkel server på datorn, t.ex. `python -m http.server --bind 127.0.0.1`,
  och öppna `http://localhost:...`. (localhost räknas som säkert, så installation funkar där.)
- **På nätet:** lägg filerna på en gratis statisk värd med https – t.ex. GitHub Pages, Netlify eller
  Cloudflare Pages. Då blir den installerbar var som helst.

Browsers tillåter PWA-installation bara i ett "säkert sammanhang" (https eller localhost), därför
syns ingen installationsknapp när filen öppnas direkt via `file://`.

Appen har nu en **service worker** (`sw.js`) som registreras automatiskt när den serveras över
http(s). Den cachar appfilerna så att appen fungerar helt offline och blir installerbar.
Vid ny release, uppdatera `APP_VERSION` och `CACHE_VERSION` tillsammans.
Publicera även `supabase.min.js`, `zxing.min.js`, `zxing.LICENSE.txt`, manifest och ikoner.
Håll lokala säkerhetskopior utanför det som publiceras.

⚠️ **Obs:** `localStorage` är knutet till *origin*. Data du loggat via `file://` följer inte
automatiskt med till `http://localhost` eller en webbadress. Byter du sätt att öppna appen:
exportera en säkerhetskopia först och importera den på det nya stället.

## Synk mellan enheter

Öppna **Mål → Moln-synk** och logga in med samma konto på alla dina enheter.
Synken hämtar molnets data, slår ihop poster och skickar upp ändringar. Senaste ändringen
per post gäller. Dina uppgifter finns kvar lokalt om du loggar ut. Använd en egen
webbläsarprofil för Matlogg.

Teknisk bakgrund och SQL för Supabase finns i [TODO.md](TODO.md).
