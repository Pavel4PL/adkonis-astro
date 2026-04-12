# Reality Check Audit — adkonis-astro.vercel.app

**Date**: 2026-04-12
**Auditor**: TestingRealityChecker
**Method**: Source-of-truth code audit. Live HTTP fetch was blocked in this environment (both `curl` and `WebFetch` denied by sandbox), so findings below are evidence-based from code at `c:/Users/Paweł/Desktop/Projekty/adkonis/www/src/`. Items explicitly flagged `[LIVE-VERIFY]` require browser confirmation before shipping.

## Executive Verdict: **NEEDS WORK**

The site is visually complete and content-rich, but ships with **one show-stopper** (the B2B contact form is a dead end), **broken legal linkage**, **wrong logo format**, and a **missing OG image**. First-impression polish is high; production readiness is not.

---

## Page-by-Page Status

### `/` (Homepage) — NEEDS WORK
- Hero, stats (3), about-brief, dual CTA. Content complete. `index.astro:29` loads `/images/hero-farm.jpg` (present).
- `ImagePlaceholder` imported (`index.astro:3`) but never used — dead import.
- `[LIVE-VERIFY]` Stats section uses negative top-margin (`index.astro:152`) over hero gradient — risk of overlap on odd viewports.

### `/b2b` — NEEDS WORK (blocker)
- Hero, 4 "why" cards, logistics, 3 certs, contact block + form. Content complete.
- **BLOCKER**: `ContactForm.astro:4` → `<form action="#" method="POST">`. No handler, no Formspree/Netlify/API. Submitting the form **reloads the page and loses data**. Every B2B lead entered will be destroyed.
- **BLOCKER**: RODO consent links to `href="#"` (`ContactForm.astro:36`) — no Privacy Policy page exists in `src/pages/`. Legally required in PL for personal data processing.
- `ImagePlaceholder` imported but unused (`b2b.astro:3`).

### `/produkty` — NEEDS WORK
- Hero, 4 ProductCards (S/M/L/XL), quality, 4-step timeline, ethics, CTA. Complete.
- All 4 `klasa-{s,m,l,xl}.jpg` assets exist in `public/images/`. Good.
- `ProductCard.astro:37-49` positions `.product-card__badge` `position: absolute` but parent `position: relative` lives inside a `@supports (position: relative)` gate (`ProductCard.astro:84`) — a no-op wrapper. The relative positioning works by accident in every browser; remove the gate or replace with an always-true rule.
- `ImagePlaceholder` imported but unused.

### `/o-fermie` — NEEDS WORK
- Hero, 8-step timeline (1971→Dziś), 4 values, panorama, CTA. Strong content.
- Timeline `max-width: 800px` centered (`o-fermie.astro:171`). `[LIVE-VERIFY]` that `TimelineItem` component renders correctly — I did not read it, but it's imported and used 8×.
- `ImagePlaceholder` imported but unused.

---

## CRITICAL ISSUES (ship-blockers)

1. **Contact form is non-functional** — `ContactForm.astro:4`. `action="#"` with no JS handler. The only B2B lead-capture channel on the site silently fails. Ship one of: Formspree/Getform, a Vercel serverless function, or `mailto:` fallback.
2. **Privacy Policy missing** — `ContactForm.astro:36` references `href="#"`. No `/polityka-prywatnosci` route exists. GDPR/RODO consent checkbox is legally unenforceable without a linked policy.
3. **Missing Open Graph image** — `Layout.astro:17` references `${siteUrl}/og-default.jpg`. No `og-default.jpg` in `public/`. Every social share will show a broken preview.

## MAJOR ISSUES (fix before launch)

4. **Logo is JPG, not SVG/PNG** — `public/images/logo-adkonis.jpg` used in `Header.astro:16` and `Footer.astro:10`. JPG compression artifacts on text+edges, no transparency. Footer works around this with `border: 2px solid rgba(255,255,255,0.3)` (`Footer.astro:79`) — a visual tell that the logo renders poorly on the green background.
5. **Logo aspect distortion** — declared `width="140" height="48"` (`Header.astro:18-19`) but CSS forces `height: 56px; width: auto` (`Header.astro:88-89`). CLS risk + upscaled JPG.
6. **No sitemap.xml / no `@astrojs/sitemap`** — `public/` contains only `robots.txt`, `favicon.*`, `images/`. Hurts SEO indexing for a site whose main KPI is organic B2B discovery.
7. **Canonical uses `https://adkonis.pl`** (`Layout.astro:15`) while site is deployed at `adkonis-astro.vercel.app`. Unless `adkonis.pl` is already pointed at this deploy, every canonical tag is wrong. `[LIVE-VERIFY]` DNS status.
8. **Mobile menu closing** — `Header.astro:48-62` toggles open/close but **does not close on nav-link click**. Mobile users clicking a link see route change with menu still open underneath. `[LIVE-VERIFY]` at 375px.
9. **Stats negative margin** (`index.astro:152` `margin-top: calc(-1 * var(--space-xl))`) collapses on mobile where stats become a single column — layout overlap risk. `[LIVE-VERIFY]`.
10. **Values grid breakpoint gap** — `o-fermie.astro:228-232`: 4-col → 2-col at 1024 → 1-col at 768. Between 768–1024 tablets show 2 columns fine, but 375–767 forces single column with large icons wasting vertical space.

## MINOR ISSUES (polish)

11. `ImagePlaceholder.astro` is imported by all 4 pages, used by **zero**. Dead code, remove imports.
12. `ProductCard.astro:84` `@supports (position: relative)` is meaningless — `position: relative` is baseline since CSS 2.1.
13. `Layout.astro:72-77` loads Google Fonts via `<link>` without `font-display: swap` hint (Astro can't add it to Google's URL, but `&display=swap` is already in the URL — OK, verified).
14. Header CTA label is "Kontakt" but target is `/b2b#kontakt` — confusing when already on `/b2b`; acceptable.
15. No 404 page (`src/pages/404.astro` missing). Vercel default will show.
16. No `prefers-reduced-motion` handling on hover transforms (`ProductCard.astro:64`, `.dual-cta__card:hover`).
17. Hero image `loading="eager"` is correct; other below-fold images use browser default — consider `loading="lazy"` on about-brief, logistics, quality, ethics, panorama images.
18. No alt-text issues found — all `<img>` have descriptive Polish alts. Good.
19. `tel:+48598572400` and `mailto:biuro@adkonis.pl` links present in both `b2b.astro:120,124` and `Footer.astro:39,42`. Format valid. `[LIVE-VERIFY]` they open dialer/mail client on mobile.

---

## Evidence Summary

| Claim | File:Line |
|---|---|
| Form is dead | `src/components/ContactForm.astro:4` |
| Privacy link is `#` | `src/components/ContactForm.astro:36` |
| OG image missing | `src/layouts/Layout.astro:17` + `public/` listing |
| Logo is JPG | `public/images/logo-adkonis.jpg`, `Header.astro:16` |
| Wrong canonical host | `src/layouts/Layout.astro:15` |
| Mobile menu no auto-close | `src/components/Header.astro:48-62` |
| Dead ImagePlaceholder import | `index.astro:3`, `b2b.astro:3`, `produkty.astro:3`, `o-fermie.astro:3` |

## Required Before SHIP

1. Wire the contact form to a real handler (Vercel function → email, or Formspree).
2. Create `/polityka-prywatnosci` and link it from the RODO checkbox.
3. Add `public/og-default.jpg` (1200×630).
4. Replace `logo-adkonis.jpg` with SVG or transparent PNG and remove footer border workaround.
5. Fix canonical host or confirm `adkonis.pl` DNS is live.
6. Auto-close mobile menu on link click.
7. Add `@astrojs/sitemap` and 404 page.

**Estimated effort**: 1–2 days. After fixes, re-audit with live browser verification of the `[LIVE-VERIFY]` items above.
