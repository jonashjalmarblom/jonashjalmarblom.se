# AGENTS.md

Vägledning för AI-kodagenter (Mistral Vibe m.fl.) som arbetar i det här repot.

## Projekt

Statisk webbsida för **Jonas Hjalmar Blom** (jonashjalmarblom.se) — leg. psykolog, fil. dr. i psykologi vid Karlstads universitet, författare och föreläsare. Ren HTML/CSS med små mängder vanilla JS. Ingen framework, ingen byggprocess, inga beroenden. Hostad på GitHub Pages med egen domän via `CNAME`.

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

## Verktyg

Ingen byggprocess. För bild-/videoarbete (via Homebrew): `ffmpeg` (videokomprimering), `rsvg-convert` i librsvg (SVG → PNG). `sips` (macOS, inbyggt) räcker för JPEG-resize.

**Favicon**: redigera `favicon.svg` ("JHB"-monogram, Georgia-serif — lokala woff2-fonter kan inte användas i SVG-favicons). Rendera om med:
```
rsvg-convert -w 32 -h 32 favicon.svg -o favicon-32.png            # tabbfikon
sed 's/rx="10"//' favicon.svg > /tmp/f.svg && rsvg-convert -w 180 -h 180 /tmp/f.svg -o apple-touch-icon.png  # iOS (hörnlös, iOS rundar själv)
```

## Status & kvarvarande uppgifter

Klart hittills (pushat till `main`, live på jonashjalmarblom.se):

- [x] CLAUDE.md ersatt av AGENTS.md; `.DS_Store` borttagen och gitignorad
- [x] Assets komprimerade: jonas.jpg 11 MB→260 KB (1920px), forvaltningen.png→jpg 4 MB→140 KB, du-hinner.jpg→104 KB (800px), forelasning.mp4 43 MB→6 MB (960x540, CRF 27, ljud borttaget — videon är muted)
- [x] Favicon "JHB": `favicon.svg` + `favicon-32.png` + `apple-touch-icon.png` (180px)
- [x] Favicon "JHB" live: `favicon.svg` + `favicon-32.png` + `apple-touch-icon.png` (180px), commit 9df6071

Kvar:

- [ ] Twitter-card-meta (`og:` finns, `twitter:` saknas) i `<head>`
- [ ] Beslut om oanvända `media-*.jpg` — ta bort eller behåll
- [ ] Flytta hosting till misshosting och peka domänen jonashjalmarblom.se dit (ersätter GitHub Pages)
- [ ] Efter innehållsändringar: uppdatera `<lastmod>` i sitemap.xml

Notera: assets serveras med `Cache-Control: max-age=14400` (4 h) — verifiera ändringar live med cache-buster (`?v=<slump>`) eller privat fönster.

## Session 2026-11-27 (Fil. dr.-uppdatering + kinesisk prototyp)

Klart och pushat till `main` (live på jonashjalmarblom.se):

- [x] Titel "doktorand" → "fil. dr. i psykologi / PhD in psychology" (SV/EN, hero + meta + JSON-LD), commit 14e8928
- [x] Introtexten i Om-sektionen kortade — CTF/Karlstads universitet bort, SV/EN (commit d9414da)
- [x] Kinesisk utgåva i Om-sektionen: `.zh-edition`-ruta med `images/du-hinner-kinesiska.jpg` (719px) + text "december 2026 — Taiwan, Hongkong & Macao / Taiwan, Hong Kong & Macau", margin 3.5rem, commits a486c40→d9414da→2a05f55
- [x] Prototyp `zh/index.html` (simplifierad kinesiska, `noindex`, ej länkad), commit e2b886b — förhands-URL: https://jonashjalmarblom.se/zh/
- [x] Kinesiska omslaget i `.zh-edition`: innehåll centrerat (`justify-content:center`, kolumn på mobil) + hover-animation `rotate(0) scale(1.06)` som på duhinner.se

Öppet / nästa session:

- [ ] meta description (rad 7) och JSON-LD `worksFor` (Karlstads universitet) nämner fortfarande KAU — uppdatera?
- [ ] "Go live" för `/zh/`: lägg till 🇹🇼 i språkväxlaren, ta bort `noindex`, in i sitemap.xml + hreflang
- [ ] Överväg även traditionell kinesiska (zh-Hant) — bokomslaget är på traditionell kinesiska (Taiwan)
- [ ] Kinesisk domän som pekar mot duhinner.se (separat uppgift senare)
- [ ] SSH till GitHub är konfigurerat (`~/.ssh/config` → `id_ed25519_github`), push fungerar från terminal/VS Code

## Session 2026-12-11 (kinesiska språkversioner live)

- [x] Tre kinesiska versioner live + flaggväxling i nav: `/zh/` (förenklad, 🇨🇳), `/zh-hant/` (traditionell/Taiwan, 🇹🇼), `/zh-hk/` (kantonesiska/HK, 🇭🇰) — `noindex` bort, hreflang (sv/en/zh-Hans/zh-Hant-TW/zh-Hant-HK/x-default), sitemap med lastmod 2026-12-11
- [x] Knappar/flaggor i nav på huvudsidan; zh-sidorna har hela flaggraden
- [x] Språkväljaren är nu en dropdown (aktuell flagga + ▾, öppnas på hover/focus) på alla 4 sidor; SV/EN byts via localStorage-länkar, commit 6a575c3
- [x] CSS-länken cache-bustad (`styles.css?v=20261211`) — Safari cachar CSS i 4 h (max-age=14400), vilket gjorde att dropdown-listan visades konstant tills cachen gick ut

Kvar:
- [ ] meta description (rad 7) + JSON-LD `worksFor` nämner fortfarande Karlstads universitet — beslut behövs
- [ ] Kinesisk domän som pekar mot duhinner.se (framtida)
- [ ] Översätt referenssidan duhinner.se/referenser till en/zh/zh-hant/zh-hk (själva sidan ligger i duhinner-repot; här finns bara redirecten du-hinner-referenser/) — senare, ej bråttom
