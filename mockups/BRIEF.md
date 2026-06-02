# Gira Futbolera — Homepage Mockup Brief (shared across all 5 variations)

You are building ONE polished, self-contained homepage mockup for **Gira Futbolera**, a stadium-tour
operator in Buenos Aires & Montevideo. Audience: international (mostly English-speaking) football
tourists making a discretionary, one-off booking. They are excited but anxious about trust + price.

This brief is SHARED. Your specific visual direction is given separately. Use the SAME content below
in every variation so the 5 are comparable; only the *design language* changes.

---

## OUTPUT REQUIREMENTS (non-negotiable)

- **One self-contained `.html` file** at the path given to you. Inline `<style>`. Minimal inline `<script>`
  only for: mobile nav toggle, reviews prev/next, stadium-card switch. The DEFAULT rendered state (no JS)
  must already look complete and polished — screenshots capture initial paint.
- **Google Fonts allowed** via `<link>` (reliable CDN). Pick the pairing named in your direction.
- **No external images.** Use CSS gradients, inline SVG (stadium silhouettes, pitch lines, floodlight
  glows, icons, barcodes), solid color blocks, and CSS patterns. Where a real photo would go, build a
  tasteful graphic placeholder and add a tiny caption comment `<!-- prod: real stadium photo here -->`.
  This guarantees a clean, fast, consistent render. Imageless-but-intentional > broken images.
- **Responsive.** Must look right at 1440px AND 390px (mobile). Use a real breakpoint, not just flex-wrap.
- **Accessible + semantic** (see Fixes below).
- Target ~1 polished screen of each section. Don't pad. Quality over length.

## QUALITY BAR (interface-craft)

- **One type scale.** Define CSS custom properties for sizes/weights. Display font for SHORT headings
  only; clean text font for ALL body, subheads, labels, captions. No paragraph-length text in a display face.
- **One spacing scale** (4/8px based). Consistent rhythm.
- **Depth done well or not at all.** If you use shadows, make them crisp/directional and consistent.
- **Real hover/focus states** on every interactive element. Visible keyboard focus ring.
- **Micro-craft:** consistent border-radius scale, aligned to a grid, optical balance. Sweat the corners,
  the empty states, the button padding. Uncommon care.
- **Motion (CSS only):** subtle, spring-ish where possible (`cubic-bezier`), never gratuitous.

---

## NON-NEGOTIABLE FIXES (every variation must solve all of these — these came from a UX audit)

1. **Type system, not Bebas-everywhere.** Original site set a caps-only display font (Bebas Neue) on body
   text. Use display for headings, a readable sans (per your direction) for everything else.
2. **ONE green system.** Original had 5 undefined greens. Define a token palette; use your accent green
   for INTERACTIVE elements + at most one display accent. Do NOT tint body text, section labels, every
   heading green.
3. **Conversion spine present and obvious.** Price, duration, what's-included, and cancellation policy
   must be visible WITHOUT hunting. Provide BOTH a primary booking path (a short request-to-book form:
   tour, date, group size, email) AND a secondary "Message on WhatsApp" option. Don't make WhatsApp the
   only path.
4. **Reviews fixed.** NO row of 30 dots. Use arrows + a counter like `04 / 30  ★★★★★`. Surface 2–3 real
   quotes prominently (one can sit near the hero as social proof). No circular photo crops.
5. **Clean semantics.** Exactly ONE `<h1>`. Logical heading order (no h2→h6 jumps). Nav items and map
   pins are real `<button>`/`<a>` with descriptive labels (e.g. `aria-label="Huracán stadium"`), never
   clickable headings. Footer phone/email are `<a href="tel:" / "mailto:">`, not headings.
6. **English only** (this is the EN site). No stray Spanish like "Destino destacado" / "Leer más".
7. **Hero legibility.** If hero has a busy/"video" background, lay a consistent dark gradient scrim so
   overlaid text always has contrast. (Don't ship an 88MB autoplay video — simulate with CSS; note it.)
8. **Mobile reading order sane.** In the stadium explorer: controls (region select) → map → result card.
   Not card-before-controls.

---

## CONTENT (use verbatim; this is the real business)

**Brand:** Gira Futbolera — "Stadium Tour Bs As". Logo: render as wordmark "GIRA FUTBOLERA" + small
green stadium SVG glyph.

**Hero headline:** "A tour dedicated to the best football." (sentence case; you may emphasize one word)
**Hero sub:** "Visit legendary stadiums in Buenos Aires & Montevideo, learn their history, and live an
unforgettable matchday — with bilingual guides who know every corner."
**Hero proof chip:** "★ 4.9 · 30+ reviews" and "From US$60 · 4 hours"
**Primary CTA:** "Book a tour"  ·  **Secondary CTA:** "Message us on WhatsApp"

**Nav:** Stadiums · Tours · About · FAQ  + language switcher (EN / ES) + a "Book" button.

**Stadium explorer** — heading "Explore the stadiums", sub "Pick a zone to discover the clubs and their
stories." Region control: Argentina (CABA, Greater Buenos Aires) / Uruguay (Montevideo). Featured card =
**Huracán**, stadium "Estadio Tomás Adolfo Ducó", nickname "The Palace", blurb: "An imposing stadium and
the home of Club Atlético Huracán — one of Buenos Aires' most atmospheric grounds." Available tour on card:
**Match Day Experience** — "Watch a live match from the stands." · Estimated time: 4 hours · Price: from
US$60 · "Check available dates". Other CABA clubs (as map pins/list, with names): San Lorenzo, Ferro
Carril Oeste, Argentinos Juniors, Platense, Atlanta, Excursionistas.

**Tours offered** (for a "Tours" grid/list): Match Day Experience; Stadium Tour Buenos Aires; Museum Tour;
San Lorenzo Immersive Tour; San Telmo & Isla Maciel Tour; Stadium Tour Sur; Montevideo Stadium Tour
(Uruguay); Peñarol Immersive Tour (Uruguay).

**What's included (the "service"):** Private vehicle transfer · Entry to hand-picked stadiums · Expert
bilingual guide (English, Spanish, Portuguese) · Snacks.

**Trust / policy strip (surface these — they're currently buried in FAQ):**
- Duration: ~4 hours (live-match experience min. 3h)
- Free-ish cancellation: 80% refund up to 24h before; rain = full refund
- Languages: English · Spanish · Portuguese

**Why Argentina (compact editorial, optional small band — tie to product, don't just dump facts):**
3-time World Champions (1978 · 1986 · 2022), home of Messi & Maradona; Buenos Aires is the only city with
three world-champion clubs. Frame as "what you'll walk through," not trivia.

**Reviews (real, use these two):**
1. "Gira Futbolera and their guides are simply the best. The San Lorenzo stadium was the perfect place to
   enjoy the atmosphere of Argentinian football. A must if you're in Buenos Aires." — visitor, ★★★★★
2. "This was my first experience of Argentine football. Picked up by Debra, taken to the ground with a
   fantastic explanation of the history of Buenos Aires — the ground of the current champions. Raw, but
   the fans were so friendly. A great start." — visitor, ★★★★★
Counter format: `01 / 30  ★★★★★`.

**Contact / footer:** WhatsApp +54 9 11 5600-9576 (`https://wa.me/5491156009576`) ·
girafutbolera@gmail.com · Instagram @girafutbolera · © 2025 Gira Futbolera. Footer columns: Tours (by
region) · Company (About, Contact, FAQ) · Get in touch.

**Closing CTA:** "Ready to live Argentine football? Let's plan your matchday." + Book button.
