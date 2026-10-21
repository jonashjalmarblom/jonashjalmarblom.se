# AGENTS.md

Vägledning för AI-kodagenter (Mistral Vibe m.fl.) som arbetar i det här repot.

## Projekt

Statisk webbsida för **Jonas Hjalmar Blom** (jonashjalmarblom.se) — leg. psykolog, doktorand vid Karlstads universitet, författare och föreläsare. Ren HTML/CSS med små mängder vanilla JS. Ingen framework, ingen byggprocess, inga beroenden. Hostad på GitHub Pages med egen domän via `CNAME`.

## Filstruktur

```
index.html                 ← Hela sidan: hero, om, föreläsningar, texter, forskning, böcker, kontakt
css/styles.css             ← All styling inkl. @font-face
images/                    ← jonas.jpg (hero, 1920px), du-hinner.jpg, forvaltningen.jpg (bokomslag, 800px), media-*.jpg (ej använda)
video/forelasning.mp4      ← Bakgrundsvideo i föreläsningssektionen
fonts/                     ← Lokala woff2-filer: Cormorant Garamond (normal + italic), Inter
du-hinner-referenser/      ← Omdirigeringssida → duhinner.se/referenser
CNAME                      ← Eigen domän för GitHub Pages
favicon.svg, favicon-32.png, apple-touch-icon.png ← "JHB"-monogram, accentgrön bakgrund
robots.txt, sitemap.xml    ← SEO
```

## Hårda begränsningar

- **Single-page**: allt innehåll ligger i `index.html`. Lägg inte till separata sidor om inte användaren ber om det.
- **GitHub Pages**: `index.html` måste ligga kvar i roten. Alla sökvägar till assets är relativa — flytt inte om `css/`, `images/`, `video/` eller `fonts/`.
- **Ingen byggprocess**: ändringar ska fungera genom att öppna `index.html` direkt i en webbläsare. Verifiera ändringar så, det finns inga tester.

## Sektioner (index.html)

Nav + sju sektioner med omväxlande ljus/mörk bakgrund:

1. `#hem` — Hero med fullbleed-foto (`images/jonas.jpg`)
2. `#om-jonas` — Presentation (ljus)
3. `#forelasningar` — Bakgrundsvideo, `autoplay muted loop`, `playbackRate = 0.6` (mörk)
4. `#skrivande` — Substack-sektion "Texter" (ljus)
5. `#forskning` — Forskning om framtida jaget, Day Preconstruction Method (mörk)
6. `#bocker` — Du Hinner! (2025) och Förvaltningen (2018) (ljus)
7. `#kontakt` — Formulär via Formspree, formulär-ID `xlgpolap` (mörk)

## Design

- Typografi: Cormorant Garamond (rubriker) + Inter (brödtext), **självhostade** via `@font-face` i `css/styles.css` — inga externa font-CDN:er.
- Färger (CSS-variabler i `styles.css`): bakgrund `#FAFAF8`, text `#2B2B2B`, accent skogsgrön `#4D6B5B`.
- Diagonala sektionsövergångar via `clip-path` på `::before`/`::after` — förändra inte sektionsordningen utan att kolla-divider-reglerna (ca rad 213–263 i `styles.css`).
- Navigationen är fixed med hamburgermeny via ren CSS (checkbox-hacket `#nav-toggle`).

## Tvåspråkighet (SV/EN)

Sidan är fullt tvåspråkig med en CSS+JS-lösning:

- Standardspråk är svenska: `<html lang="sv">`
- CSS döljer inaktivt språk: `html[lang="en"] .lang-sv { display: none; }` och omvänt
- All text förekommer parvis: `<span class="lang-sv">…</span><span class="lang-en">…</span>` inline, eller `<div class="lang-sv">…</div><div class="lang-en">…</div>` för block
- `toggleLang()` (inline script i botten av `<body>`) växlar språk och sparar valet i `localStorage`; sparat språk återställs vid sidladdning
- **Vid all ny text: lägg alltid till både `lang-sv` och `lang-en`.**

## Substack-sektionen

Senaste inlägget hämtas klient-side via `api.rss2json.com` från två feeds:

- SV: `jonashjalmarblom.substack.com/feed` → `#substack-post-sv`
- EN: `flaneteur.substack.com/feed` → `#substack-post-en`

## Kända oanvända assets

`images/media-fof.jpg`, `images/media-dn.jpg` och `images/media-vadvivet.jpg` hör till en borttagen mediasektion (ersatt av Substack-sektionen i commit 242323b). Ta bort dem först om användaren godkänner det.

## Kvarvarande uppgift

- Ladda upp alla filer till misshosting och peka domänen jonashjalmarblom.se dit (ersätter GitHub Pages).
