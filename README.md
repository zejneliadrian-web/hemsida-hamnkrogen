# Hamnkrogen &ndash; Falkenberg

Ny, uppdaterad webbplats för Hamnkrogen i Falkenberg. Byggd som en ren statisk sajt (HTML/CSS/JS, inga byggverktyg krävs) med samma sidstruktur och layout som den befintliga sajten på hamnkrogenfalkenberg.se.

## Struktur

```
index.html         Hem
meny.html           Meny (lunch, helg, kväll, dryck)
hander.html         Händer @ Hamnkrogen (temakvällar)
catering.html       Catering (paket &amp; priser)
drive-thru.html     Drive Thru
konferenser.html    Konferenser (Skyddsrummet, möte-paket + formulär)
om-oss.html         Om oss
css/style.css       Allt av design/layout (färger, typsnitt, komponenter)
js/main.js          Mobilmeny, sticky header, formulär-feedback
```

"Boka bord" länkar till EasyTable (samma bokningssystem som idag) och "Hotellet" länkar vidare till hamngatan27.se, precis som på nuvarande sajt.

## Förhandsgranska lokalt

Sajten är helt statisk, så du kan antingen öppna `index.html` direkt i webbläsaren, eller starta en enkel lokal server (rekommenderas, då vissa webbläsare blockerar vissa funktioner för `file://`-sidor):

```bash
python3 -m http.server 8000
```

Öppna sedan http://localhost:8000 i webbläsaren.

## Innehåll att uppdatera innan lansering

Följande platshållare bör bytas ut mot restaurangens egna material:

- **Bilder** &ndash; `gallery-grid` på startsidan och bakgrunderna i hero-sektionerna använder just nu dekorativa CSS-mönster/ikoner istället för foton. Byt ut mot egna foton av lokalen, hamnen och maten.
- **Menyer (PDF)** &ndash; knapparna "Ladda ner ... (PDF)" på `meny.html` pekar just nu på `#`. Länka till de faktiska PDF-filerna (veckomeny, helgmeny, kvällsmeny, drinkmeny) när de finns tillgängliga.
- **Rätter på dagens lunch** &ndash; exempelrätterna på `meny.html` bör bytas ut löpande mot veckans faktiska meny.
- **Nyhetsbrev &amp; kontaktformulär** &ndash; formulären i `js/main.js` visar just nu bara en bekräftelse i gränssnittet. Koppla dem till en riktig tjänst (t.ex. Mailchimp, ett formulär-API eller e-postutskick från servern) innan lansering.
- **Öppettider kväll/bar** &ndash; exakta kvällstider fanns inte tillgängliga på nuvarande sajt och har därför lämnats generella ("se aktuell meny"). Fyll i exakta tider i footern på alla sidor.

## Design

- Färgpalett: guld/beige accent (`#b5996f`) mot mörk botten (`#1b1b19`) och ljus krämfärg (`#f7f2e9`), i linje med den befintliga sajtens branding.
- Typsnitt: **Cormorant Garamond** (rubriker) och **Jost** (brödtext) via Google Fonts &ndash; samma typsnittspar som används idag.
- Responsiv layout med mobilmeny (hamburgermeny under 780px).
