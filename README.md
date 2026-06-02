# Gira Futbolera — Homepage Redesign Concepts

Five homepage redesign concepts for [Gira Futbolera](https://girafutbolera.com.ar/) (stadium tours in
Buenos Aires & Montevideo), produced from a UX/interface audit of the live site. Open `index.html` to
toggle between all five.

## View

- **Live:** _(Vercel URL goes here)_
- **Local:** `python3 -m http.server 8000` → open `http://localhost:8000`
- Deep-link a concept with a hash: `…/#clean-light`

### Switcher shortcuts
`1`–`5` jump to a concept · `←` / `→` prev / next · `D` / `M` desktop / mobile preview · **Open** pops the
current concept full-screen.

## The five concepts

| # | Concept | Direction | Optimised for |
|---|---------|-----------|---------------|
| 1 | **Premium Dark** (`#premium-dark`) | Near-black editorial, single emerald accent, hairline detail (Linear/Stripe register) | Trust, restraint |
| 2 | **Stadium Poster** (`#stadium-poster`) | Bold sports-magazine scale, electric green, black/white blocks | Brand energy |
| 3 | **Clean Light** (`#clean-light`) | Airbnb/GetYourGuide booking layout, sticky booking card | Conversion & clarity |
| 4 | **Matchday Ticket** (`#matchday-ticket`) | Perforated-ticket motif on stadium-night navy, ADMIT ONE stamp | Memorability |
| 5 | **Cinematic** (`#cinematic`) | Full-bleed dark, neon lime, glassmorphism panel, sticky book dock | "Wow" / video-forward, done lean |

## What every concept fixes (from the audit)

- **Type system** — display font for short headings only; readable sans for all body text (the live site
  sets a caps-only display face on body copy).
- **One green** per palette, used for interactive elements only (the live site has ~5 undefined greens).
- **Conversion spine surfaced** — price (from US$60), 4 h duration, what's-included, and the 80% / 24 h +
  rain refund policy are visible without hunting; both a request-to-book form **and** WhatsApp.
- **Reviews fixed** — real quotes + `01 / 30 ★★★★★` + arrows (the live site renders 30 pagination dots).
- **Clean semantics** — one `<h1>`, logical heading order, real `<button>`/`<a>` nav and named map pins,
  `tel:` / `mailto:` footer links.
- **English-only** copy, hero scrim for legibility, and a sane mobile reading order (controls → map → card).

## Structure

```
index.html              switcher shell (iframe + tab bar; keeps the 5 files pristine)
mockups/
  v1-premium-dark.html
  v2-stadium-poster.html
  v3-clean-light.html
  v4-matchday-ticket.html
  v5-cinematic-immersive.html
  BRIEF.md              shared content + fixes spec the concepts were built against
```

Concepts are self-contained static HTML (Google Fonts + inline CSS/SVG, no build step, no external
images — graphic placeholders mark where production photography goes).
