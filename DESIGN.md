# Design and public-source record — Imperial Cafe

This file records the specific-website-design pass of 22 December 2026. Earlier build and verification history (15–16 November 2026) is in README.md.

## Specific-website-design pass — 22 December 2026

**Idea sentence.** This page feels like a booth at a Splott diner because the first screen is a cream menu card with a big yellow plate and a cup drawn on it, and the thing a visitor makes is an order note they copy or read out when they call.

**Real material used.** Shop name; 33 Splott Road, Splott, Cardiff CF24 2BU; 029 2046 3900; the Facebook page facebook.com/imperial1920; "local & independent"; the three enquiry types (breakfast, lunch, takeaway); the existing order-note builder and three FAQ answers; the original cup-and-plate SVG illustration. Opening hours, prices and the current menu stay marked "to confirm with the owner". No prices, reviews, staff, owner names or claims were added.

**References (idea copied, not layout or assets).**
1. A 1920s diner placemat: cream paper, a brown double rule and one bold italic serif headline. Reasons: (a) the existing diner palette and Georgia italic already carry the subject's age and character; (b) a placemat is a single flat surface, so the page needs no cards or shadows; (c) the double rule is the natural home for the address, "local & independent" and the phone number.
2. A café plate seen from above: one round yellow plate with a cup drawn on it. Reasons: (a) the illustration is the only real visual asset and a plate is the most characteristic object in a café; (b) a round shape on a square grid gives the first screen its one memorable form; (c) it needs no photograph of premises the shop has not supplied.
3. A counter order pad: the visitor writes down what they want and reads it out on the phone. Reasons: (a) the site's real mechanic is a prepared call note, not an order or a booking; (b) "Call to confirm. This has not been sent." keeps the handoff honest; (c) the note can be copied or read out, which matches how a small café takes orders.

**Builder's defaults, and what replaced each.**
- Six first-screen text sizes mobile (11.5, 13.6, 17, 17.6, 20, 49.6) / eight desktop (10.7, 11.5, 12.8, 13.6, 17, 17.6, 25.6, 95) → three: 13 small, 16 body and sub-headings, one Georgia display size for the h1 (49.6 mobile / 95 desktop).
- Body 17px → 16px; hero lead 17.6px → 16px; header nav, mobile section nav and bottom bar 13.6px → 16px; brand 25.6px desktop / 20px mobile → 16px; ribbon 12.8px → 13px; hero location line 11.5px → 13px; form labels 13.6px → 13px; hint and footer 12.8px → 13px; service headings and the result heading 24px → 16px Georgia; address 20.8px → 16px bold; map caption 13.3px → 13px.
- One decorative gradient (the map box's repeating diagonal lines) → replaced by an inline SVG street grid in the line colour; 0 gradients in CSS and 0 computed.
- Five `.label` eyebrows on the homepage ("SPLOTT ROAD · CARDIFF", "A stop on Splott Road", "Before you ring", "Come and find us", "A few useful details") plus one on the 404 page and a duplicate "SPLOTT ROAD · CARDIFF" caption inside the plate → one location line kept above the h1; the four section eyebrows removed; the FAQ label became a real `<h2>A few useful details</h2>`; the plate caption and the 404 label removed.
- 101-character meta description → 144 characters naming the cafe, address, phone and the three enquiry types.
- JSON-LD: one CafeOrCoffeeShop block → the same block plus `contactPoint` (telephone, customer service) and a second FAQPage block carrying the three visible questions and answers word for word.

**Three directions.**
1. Diner placemat with the yellow plate (picked, kept from the existing diner theme and tightened): cream paper, brown double rule, italic Georgia headline, round yellow plate, 13/16/display type, square buttons, no shadows or gradients.
2. Photographic shopfront hero: a real photo of the Splott Road frontage — rejected: no premises photograph exists in the repo or the research record, and a stock café photo would imply it is this shop.
3. Chalkboard menu hero: a dark board with the breakfast, lunch and takeaway lines as chalk text — rejected: the shop has not supplied a menu or prices, so the board would be invented, and it would hide the plate illustration.

**Signature move.** The order note that writes itself: pick an enquiry, name a day, add items, and the page builds "Imperial Cafe — visit note" with a call button and a copy button — nothing is sent until the visitor calls. Rejected candidates: (a) a live "open now" badge from opening hours — cut: hours are still to confirm with the owner, so the badge would assert unconfirmed times; (b) a menu with prices — cut: no prices have been supplied.

**Swap, squint and blind.**
- Swap: another café's name and address on the hero, ribbon and note breaks it (wrong address, wrong phone, wrong Facebook page); the Splott Road location line, the 1920s diner palette and the call-note mechanic are this shop's real material.
- Squint: at 110px the italic headline, the dark primary button, the yellow plate and the bottom bar survive; blurred, the yellow plate and the dark button remain.
- Blind: not run for this page in this pass; self-review only.

**Finish-rule counts (first screen, measured in Chrome at 390×844 and 1440×900).**

| Rule | Before | After |
| --- | --- | --- |
| Text sizes | 6 mobile (11.5, 13.6, 17, 17.6, 20, 49.6) / 8 desktop (10.7, 11.5, 12.8, 13.6, 17, 17.6, 25.6, 95) | 3 mobile (13, 16, 49.6) / 3 desktop (13, 16, 95) |
| Fonts | 2 (Georgia, system-ui) | 2 (Georgia, system-ui) |
| Text colours | 3 (ink, muted, paper) | 3 (ink, muted, paper) |
| Radii | 50% only (the round plate) | stated scale: 0 for surfaces and controls, 50% for the round plate only |
| Shadows | 0 | 0 |
| Gradients | 1 (map box repeating-linear-gradient) | 0 |
| Eyebrow labels | 5 `.label` on the homepage + 1 on 404 + duplicate plate caption | 1 location line above the h1; 0 on 404 |
| Meta description | 101 characters | 144 characters |

**Search and structured data (step 14).** Meta description and `og:description` now name the cafe, address, phone and the three enquiry types (144 characters). JSON-LD keeps `CafeOrCoffeeShop` with `telephone`, `address`, `areaServed`, `hasMap` and `sameAs`, adds `contactPoint` (telephone, customer service), and adds a second `FAQPage` block with the three visible questions and answers verbatim. Deliberately not added: `OpeningHoursSpecification` (hours are marked "to confirm with the owner" on the page; the research note's hours are unconfirmed and dated 2023), `GeoCoordinates` (no verified coordinates in the repo or research record), `priceRange` (no prices supplied), and a named owner author or bio (no owner-supplied facts). `verify.js` now asserts the contact point, both JSON-LD blocks, that each FAQ question and answer appears on the page, and the 404 noindex tag.

**Checks actually done (22 December 2026).**
- `node verify.js`: pass — 12 IDs, 118 CSS rules, all behaviour checks including copy.
- Chrome headless via CDP at 390×844 and 1440×900: screenshots looked at; no sideways scroll (390 / 1440); first screen 3 text sizes, 2 fonts, 3 text colours, 0 shadows, 0 gradients. Whole-page audit with the result shown: sizes only 13, 16, 49.6 and 35.2 (h1/h2 display); 2 font families; radii only 50% (the plate); 0 shadows; 0 gradients.
- States: mobile section nav and bottom bar visible on the first screen; "Add to your plan" sets the enquiry to "Lunch enquiry" and jumps to `#plan`; blank-name submit is rejected by native validation with the result hidden; valid submit builds "Your note is ready" with the full visit note, the call link and the copy button (16px only, no overflow); copy falls back to "Note selected — copy the highlighted text" when clipboard access is denied; no-JS first screen shows the h1, primary button and the noscript phone line; reduced motion leaves 0 moving elements and scroll-behavior auto; 404 renders "Page not found." with noindex and no overflow; first Tab shows the skip-link outline (solid 3px, offset 5px).
- Contrast: ink on paper 10.61:1, muted on paper 6.23:1, paper on ink 10.61:1, accent on paper 7.36:1.

**Unchecked / not done.** Cold review by a fresh reviewer; Safari/Firefox; formal WCAG audit; Lighthouse/performance measurement; real phone answer, owner approval or launch; GitHub Pages remains disabled and canonical/social URLs still point at the non-live Pages URL. Opening hours, prices and menu remain unconfirmed with the owner.

**Files changed.** index.html, style.css, 404.html, verify.js, DESIGN.md, README.md.

## Design pass — 29 December 2026 (design bar)

**Brief.** Henry's 29 Dec design bar: one strong visual anchor per screen, one accent colour per screen, real materials and soft shadows, big numerals, one idea per screen; plus unslop 1–5, the taste rules and the dark-mode rules.

**What changed.**
- **Paper grain** — new `paper-grain.svg` (176 px tile, 220 speckles at 7% ink) behind the cream paper (`body` background-image); the texture is the material, not a gradient.
- **Hero anchor** — the plate keeps its gold fill (`#f3d778`, the single accent) and gains a two-layer soft shadow and a 2° tilt; at 390 px the plate now fits the first screen (top 529 → 506, bottom 869 → 806, height 340 → 300) above the fixed action bar.
- **Big numerals** — the planning panel phone number is gold Georgia display at `clamp(2.25rem,11vw,3.75rem)` (8.05:1 on ink); the visit section opens with a "33" street-number numeral at `clamp(4.5rem,24vw,7.5rem)` above the address.
- **Full-row targets** — each enquiry row is one `a` (min height 64 px); the small action is a `<span>` inside it.
- **One accent** — gold is the only accent (plate, phone numeral, button hover); the focus ring is ink; `.button.secondary:hover` now has a hover state (previously overridden by the later `.button.secondary` rule).
- **Contrast fix** — the map-art link inherited `--line` (`#d8b59c`, 1.77:1 on paper); it is now ink (10.61:1).
- **Copy trimmed** (unslop 2/5) — hero intro → "A cafe stop on Splott Road."; services paragraph → "Call for the current menu and prices."; the planning second paragraph and the visit hint removed. FAQ copy untouched (schema-mirrored).
- **Screen readers** — decorative `↗` characters are wrapped in `<span aria-hidden="true">`.
- **Dark-mode rules audit** — the one dark surface (planning panel): tinted brown `#63271d` not black ✓; the light form is the closer thing ✓; soft gold accent ✓; cream paper text not pure white ✓; h2 weight 500 (thin) ✓. No `prefers-color-scheme: dark` theme this round (next candidate).

**Checks.** `node verify.js` → PASS (12 IDs, 138 CSS rules). 390 px: `scrollWidth` 390 = `innerWidth` (no sideways scroll), no element past the viewport. Contrast: ink on paper 10.61:1, muted on paper 6.23:1, gold on ink 8.05:1, map link 1.77:1 → 10.61:1. Before/after phone screenshots at 390×844: `D:\openbot-scratch\OPEN-91\shots\before2-hero.png` / `final-hero.png` (full-page: `before2-full.png` / `final-full.png`); desktop 1440×844: `desktop-hero.png`.

**Files changed.** index.html, style.css, paper-grain.svg, DESIGN.md, README.md.

## Dark theme — 29 December 2026 (dark-mode rules)

`@media (prefers-color-scheme: dark)` swaps the diner tokens for a tinted dark set and applies the nine dark-mode rules: tinted brown-black `#171210` (not `#000`); the planning panel is a lighter "closer" surface `#221613`; colours softened (gold `#f3d778` on `#221613` = 12.42:1, cream ink `#efe5d5` on `#171210` = 14.90:1, muted `#c8b7a5` = 9.53:1, input border `#7f6c5d` = 3.72:1); text is cream not pure white; headings stay weight 500; the plate keeps its gold fill with a dark-brown line (`#3a1a12`) so the illustration still reads. A `theme-color` meta for dark (`#171210`) is added. `verify.js` asserts the dark media query and meta. Light theme unchanged (same 390 px metrics: plate bottom 806, scrollWidth 390).
