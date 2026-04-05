# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Projekt

Statisk webbsida för **Jonas Hjalmar Blom** (jonashjalmarblom.se), hostad på GitHub Pages. Ren HTML/CSS med minimal vanilla JS, ingen JavaScript-framework eller byggprocess.

## Struktur

Sidan är en **single-page site** — allt innehåll finns i `index.html`. De separata HTML-filerna som tidigare existerade är borttagna.

```
index.html          ← Hela sidan (hero, om, föreläsningar, media, forskning, böcker, kontakt)
css/styles.css      ← All styling (inga externa CSS-filer utöver Google Fonts)
images/             ← jonas.jpg, du-hinner.jpg, forvaltningen.png, media-fof.jpg, media-dn.jpg, media-kau.jpg
video/              ← forelasning.mp4 (playbackRate 0.6, muted, autoplay loop)
```

## Design

- Typografi: Cormorant Garamond (rubriker) + Inter (brödtext) via Google Fonts
- Färger: off-white bakgrund `#FAFAF8`, text `#2B2B2B`, accentfärg skogsgrön `#4D6B5B`
- Diagonala sektionsövergångar via `clip-path`
- Navigationen är fixed och innehåller språkväxlaren

## Tvåspråkighet (SV/EN)

Sidan är fullt tvåspråkig med en CSS+JS-lösning:

- `<html lang="sv">` — standardspråk är svenska
- CSS döljer inaktivt språk: `html[lang="en"] .lang-sv { display: none; }` och vice versa
- Inline text: `<span class="lang-sv">...</span><span class="lang-en">...</span>`
- Styckeblock: `<div class="lang-sv">...</div><div class="lang-en">...</div>`
- Knapp i navbaren växlar språk och sparar val i `localStorage`
- JS i botten av `<body>` återställer sparat språk vid sidladdning

## I media-karusell

Tre artikelkort med horisontell scroll-snap-karusell (prev/next-knappar + dots):
- `images/media-fof.jpg` — Forskning & Framsteg
- `images/media-dn.jpg` — Dagens Nyheter
- `images/media-vadvivet.jpg` — Vad Vi Vet (podcast)

Kortbilder: `width: 280px`, `height: 100%`, `object-fit: cover`, `object-position: top center`.
Nya mediekort läggs till som `<div class="media-card">` i `#media-track` och en ny `.dot` i `#media-dots`.

## Återstår att göra

- [x] Ladda upp `images/jonas.jpg`
- [x] Ladda upp `images/du-hinner.jpg` och `images/forvaltningen.png`
- [x] Ladda upp `video/forelasning.mp4`
- [x] Skapa Formspree-konto (ID: xlgpolap)
- [x] Implementera tvåspråkighet (SV/EN)
- [x] I media-sektion med karusell (F&F, DN, KAU)
- [ ] Ladda upp alla filer till misshosting och peka domänen jonashjalmarblom.se dit
