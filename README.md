# Green Charter Safaris — Website

Single-file website (`index.html`) for an eco-conscious private air-safari charter operator based at Nairobi Wilson Airport (HKNW). Destination finder with live map + instant price estimate, wildlife gallery, fleet, eco pledge, enquiry form → email/WhatsApp.

- **Live demo path (GitHub Pages):** `https://YOUR-USERNAME.github.io/REPO-NAME/`
- **Stack:** plain HTML + CSS + vanilla JavaScript, Leaflet 1.9.4 (OpenStreetMap tiles), Google Fonts (Marcellus + Outfit). No build step, no frameworks, no API keys.
- **Photos:** Wikimedia Commons (free licences) — verify each file's licence page before commercial/print use. Credits retained in the footer.

---

## 1. DETAILS TO FILL IN BEFORE GOING LIVE

Search for each item in `index.html` and replace. Grouped so nothing is missed.

### Brand & domain (replace `greenchartersafaris.co.ke` if different)
| Where in code | Item | Currently |
|---|---|---|
| `<title>`, meta description | Business name & tagline | Green Charter Safaris |
| Any `og:url` / canonical if you re-add SEO block | Real domain | `https://www.greenchartersafaris.co.ke/` |
| `README.md`, repo description | Repo name / pages URL | your-username/repo-name |

### Contact (appears in several places — update ALL of them)
| Item | Location(s) | Currently |
|---|---|---|
| Email | footer "Contact us", info-card, `const EMAIL`, form mailto, WhatsApp/enquiry bodies | `fly@greenchartersafaris.co.ke` |
| Phone | footer, info-card, `const PHONE`, `tel:` links, `wa.me` links | `+254 727 492 489` |
| WhatsApp number | `PHONE` constant feeds the floating 💬 button and "Send via WhatsApp" | same as above |
| Address | footer + info-card | Hangar 5, Lang'ata Road, Nairobi (HKNW) |
| Opening hours | footer + info-card | 06:00–19:00 EAT · "24/7 dispatch" — make true or soften |

### Departure & destination data (JS `ORIGINS` / `DESTS` arrays)
- **Departure airstrips** the client can choose: Nairobi Wilson (HKNW), Nairobi JKIA (HKJK), Diani/Ukunda (HKUK), Malindi (HKML), Nanyuki (HKNY), Arusha (HTAR) — edit/add with real ICAO codes & coordinates.
- **Destinations** (24 East African strips): verify each airstrip name + lat/lng; add/remove freely — search, chips, "Popular routings", the form dropdown and the map all feed from this one array.
- **Default origin** used for the "Popular routings" cards: currently `ORIGINS[0]` (Wilson).

### Pricing (JS `RATES` constant — the ONLY place prices live)
| Aircraft | Current placeholder | Also set |
|---|---|---|
| Cessna 208B Grand Caravan EX | $600/hr, 12 seats | min billable hrs |
| Cessna 206 Stationair | $360/hr, 5 seats | min billable hrs |
| Beechcraft King Air 200 | $950/hr, 9 seats | min billable hrs |

Replace with your real tariff card. Estimates show in USD (`money()` helper — swap symbol for KES). Quote disclaimer states ±15% and exclusion of park/landing fees — edit wording to match your terms.

### Marketing & social
- Social handles implied by brand: **@greenchartersafaris** (register before others take it). Footer links are NOT hardcoded in this trimmed build — add yours when created.
- Hashtag kit for ads: #FlyGreenCharter · #WilsonToTheWild · #KilimanjaroViews · #EcoSafariKE
- **Testimonials:** the three guest quotes are SAMPLE COPY — replace with real, permission-cleared reviews before public launch.

### Images
- Hero: Commons "Family of elephants walking with Mount Kilimanjaro…" — if it ever 404s, swap the `src` for another Commons file (Special:FilePath URLs).
- Giraffe + elephant gallery tiles: same approach.
- Zebra tile is a styled emoji placeholder (no runtime API fetch in this build) — replace with a real Commons URL when ready.

### SEO (optional block — was present in the full build)
If re-adding the head block: canonical URL, og/twitter tags, `application/ld+json` TravelAgency schema (address, geo, hours, sameAs socials). Update every URL inside to the real domain. Validate at Google Rich Results Test after deploy.

### Legal reality check
Claims like "100% carbon offset", "KCAA-licensed pilots", charter operations imply an Air Operator Certificate, insurance, etc. Until real: soften copy or add a demo/concept notice. Do not collect genuine customer enquiries for flights you cannot legally operate.

---

## 2. BUILD LOG — CORRECTIONS APPLIED (this version)

Corrections made during the build, in order:

1. **Truncation recovery (critical).** The previously pasted `index.html` was cut off mid-document (contact section) — footer, floating buttons and ALL JavaScript (search, map, estimator, menu) were missing, which killed most interactivity. This file is complete through `</html>` and slimmed down to reduce re-truncation risk when pasting on mobile.
2. **Burger menu (3 lines) fixed** — previously not wired to open; now toggles the mobile nav via `#navLinks.open`.
3. **"Plan My Charter" / nav anchors fixed** — all nav links and CTAs resolve to existing section IDs (`#contact`, `#destinations`, …); duplicate/missing ID problems removed.
4. **Destination search fixed** — suggestions list renders from the `DESTS` array, click/keyboard-select fills the form and triggers routing.
5. **Editable departure airstrip added (feature).** Client picks departure (Wilson/JKIA/Diani/Malindi/Nanyuki/Arusha) from a dropdown; distance, flight time, price estimate, map line, and the booking form all recalculate from the chosen origin.
6. **Map popup fixed.** Placeholder note hides and the Leaflet map (OpenStreetMap, no API key) appears with departure pin, destination pin and dashed gold route line; bounds auto-fit; popup shows km + flight time.
7. **Contact details added to footer** — email, phone, physical address (Wilson Airport, Hangar 5, Lang'ata Road) + opening hours, per request.
8. **Standardised navigation** — sticky nav, consistent section order (Destinations → Wildlife → Fleet → Eco → Contact), responsive grid collapse, back-to-content flow.
9. **Price estimator integrated end-to-end** — aircraft selector (caps passengers to seat count), one-way/return toggle, per-seat + total + billable hours; estimate echoes into WhatsApp prefill and emailed enquiry.
10. **Earlier fixes carried over** — zebra caption typo ("horizon,Migration" → readable), redundant map-init IntersectionObserver removed, `estMinutes()` split out of `estTime()` for reuse by the estimator.

## 3. DEPLOY (GitHub Pages)
1. Repo → Add file → Create new file → name `index.html` → paste → Commit.
2. Verify raw file ends with `</html>`.
3. Settings → Pages → Deploy from branch: `main` /(root) → Save.
4. Link appears in ~1 min: `https://YOUR-USERNAME.github.io/REPO-NAME/`.
5. Custom domain (greenchartersafaris.co.ke): buy at a KeNIC-accredited registrar, point DNS per Pages custom-domain instructions, enable HTTPS.

## 4. KNOWN LIMITS
- Photos hot-load from Wikimedia Commons — self-host them later for speed/reliability (keep credits).
- Form opens the visitor's mail app (mailto:) — no backend; for silent submissions add Netlify Forms/Formspree/Web3Forms.
- Flight-time & price figures are estimates (crude cruise-speed math + editable rate card), not quotes.
- Map shows straight-line routing, not airways.
