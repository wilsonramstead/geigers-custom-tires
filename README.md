# Geiger's Custom Tires & Wheels — Demo Site

Single-page demo for **Geiger's Custom Tires & Wheels**, Zephyrhills, FL. Built demo-first for outreach.

## Business
- **Services:** new & used tires, custom wheels, motorhome & RV tires, commercial & fleet, warranties
- **Address:** 37113 Kinsman Dr, Zephyrhills, FL 33541
- **Phone:** (813) 783-7793 → `tel:+18137837793` / `sms:+18137837793`
- **Rating:** 4.7★ / 297 Google reviews
- **Current web presence:** none (no website)

## Angle
"The shop other businesses trust." A mobile diesel-repair company calls Geiger's the best tire shop
in central FL — business owner to business owner. Four new tires in about an hour at the best price
in town, motorhome tires handled, warranties they actually stand behind. Company/team framing (Jeff
named once, no owner-shrine).

## Reviews used (real, 3 cards)
1. **Next Level Diesel Repair** (5★) — B2B trust: "best tire shop hands down in central FL... as another business owner to another"
2. **Darlene O.** (5★) — called in the morning, out by 10:30 with 4 new tires, best price in town, motorhome tires too
3. **Raymond Hormuth** (5★) — fair prices, warranties they stand behind, superior customer service

## Design
- **Palette — "Diesel Steel":** steel-navy-black (`#10151b` / `#1b2732`) + molten amber (`#ff9d17` / `#df7d00`) + chrome-gray (`#ccd6de`) on warm paper (`#f6f3ec`). Unique vs. all prior tire demos.
- **Fonts:** display **BenchNine** (300/400/700), body **Habibi** (400) — Google Fonts, pre-verified unused.
- Single self-contained `index.html`, inline CSS + minimal JS, works from `file://` and with JS disabled.
- IntersectionObserver fade-ins respecting `prefers-reduced-motion`; semantic HTML, alt text, AA contrast, focus states, lazy-loaded below-fold images.

## Images (Unsplash, all HTTP 200, viewed, globally unique)
- Hero — gold forged custom wheel on tire: `photo-1594500067480-fedcbb960b73`
- Custom Wheels — silver performance wheel w/ red caliper: `photo-1776932136773-5ef977187eda`
- Motorhome & RV — Class C motorhome, evening: `photo-1513311068348-19c8fbdc0bb6`

Placeholder stock — swap for the shop's real photos after sale.

## Domain
**geigerstires.com is AVAILABLE (~$11/yr, Porkbun/Cloudflare).** Recommended registration on sale.
No domain currently owned by the business, so no "point your domain" pitch — fresh registration.

## Verification (AUTOMATION.md checklist — all pass)
- [x] `<meta name="robots" content="noindex">` + `<!-- DEMO: remove noindex ... -->` comment
- [x] `tel:+18137837793` and `sms:+18137837793` (E.164) — no malformed tel/sms links
- [x] `og:url` = `https://wilsonramstead.github.io/geigers-custom-tires/`
- [x] `og:image` absolute Unsplash URL + `twitter:card` summary_large_image
- [x] Footer credit "Website by Wilson Innovations" → https://wilsoninnovations.net
- [x] LocalBusiness (`AutomotiveBusiness`) JSON-LD with `aggregateRating` 4.7 / 297
- [x] No fixed/sticky bottom call bar (sticky header only; call button visible at 390px)
- [x] No owner-personality section (company/team framing; Jeff named once)
- [x] No invented facts — no hours, emails, license numbers, founding year, "licensed & insured", or 24/7 claims
- [x] Mobile guardrails: `overflow-x:clip`, brand name wraps ≤560px, longhand vertical padding, `min-width:0` on grid/flex children
- [x] Photo IDs globally unique across `websites/*/index.html` (0 collisions)

## Deploy (do NOT run until the client agrees)
```bash
cd websites/geigers-custom-tires
git init && git add -A && git commit -m "Geiger's Custom Tires & Wheels demo site"
gh repo create wilsonramstead/geigers-custom-tires --public --source . --push
gh api -X POST repos/wilsonramstead/geigers-custom-tires/pages -f "source[branch]=master" -f "source[path]=/"
```
Live URL after Pages build: https://wilsonramstead.github.io/geigers-custom-tires/

Before going live: remove the `noindex` meta, swap in the shop's real photos, point the domain.
