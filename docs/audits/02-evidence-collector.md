# Adkonis — Evidence Collector QA Report

**Auditor:** EvidenceQA
**Date:** 2026-04-12
**Scope:** `/`, `/b2b`, `/produkty`, `/o-fermie`
**Method:** Source inspection + filesystem evidence (live site proxies to `src/`)

---

## Issue 1 — Catastrophic image payload (9.4 MB hero, 8.1 MB truck photo)

- **Severity:** P0 (blocker — LCP, Core Web Vitals, mobile data usage)
- **Location:** `www/public/images/` (consumed by all 4 pages)
- **Observed:**
  - `hero-farm.jpg` — **9,427,021 bytes (~9.4 MB)**, loaded `eager` in `src/pages/index.astro:30-36`
  - `flota-b2b.jpg` — **8,132,325 bytes (~8.1 MB)** in `src/pages/b2b.astro:65`
  - `rodzina.jpg` 3.5 MB, `panorama-fermy.jpg` 3.4 MB, `asortyment.jpg` 2.9 MB, `magazyn.jpg` 3.2 MB
  - All images are raw `.jpg`, served via plain `<img src="/images/…">`. No usage of `astro:assets` `<Image>`, no `.webp`/`.avif`, no `srcset`, no responsive sizes.
- **Expected:** Hero under ~200 KB, other images under ~150 KB, served as AVIF/WebP with `srcset` for responsive viewports. LCP image preloaded, below-fold images `loading="lazy"`.
- **Evidence:** `ls -la` output above; `grep loading=` returns only one hit (`index.astro:34`) in the entire `src/`.
- **Fix:** Migrate all images to `import` + Astro `<Image>` with `formats={['avif','webp']}` and explicit `widths`; re-encode originals to ≤1600px wide.

---

## Issue 2 — Contact form is non-functional (`action="#"`) and collects PII with no real consent link

- **Severity:** P0 (blocker — primary B2B conversion path is dead; GDPR/RODO risk)
- **Location:** `src/components/ContactForm.astro:4` and `:36`
- **Observed:**
  - `<form class="contact-form" action="#" method="POST" id="kontakt">` — submitting reloads the page to `#kontakt`; no handler, no endpoint, no success/error state, no JS interception.
  - RODO checkbox links to `href="#"` (line 36) — "Polityka Prywatności" is a dead anchor that opens in a new tab to the same page.
  - Duplicate DOM id: form has `id="kontakt"` while `b2b.astro:110` puts `id="kontakt"` on the wrapping `<section>`. Two elements with the same id on one page.
- **Expected:** Form posts to a real endpoint (Astro API route, Formspree, Resend, etc.), shows validation errors and a success confirmation, and links to an actual `/polityka-prywatnosci` page. Unique ids.
- **Evidence:** File contents shown above.
- **Fix:** Wire form to an Astro endpoint or form service, add client-side submit handler with status UI, create a real privacy policy page, and rename the form id (e.g. `contact-form`) to resolve the id collision.

---

## Issue 3 — Four unused component imports (dead code) across every page

- **Severity:** P2 (minor — code smell, but bloats every page file)
- **Location:**
  - `src/pages/index.astro:3`
  - `src/pages/b2b.astro:3`
  - `src/pages/produkty.astro:3`
  - `src/pages/o-fermie.astro:3`
- **Observed:** Every page imports `ImagePlaceholder` but none reference it in markup (`grep` shows only the import lines, zero usages). Every page was migrated to real `<img>` tags but the placeholder import was left behind.
- **Expected:** Unused imports removed; either delete `ImagePlaceholder.astro` entirely or keep it only where used.
- **Evidence:** `Grep ImagePlaceholder` returns exactly 4 hits — all `import` lines, no JSX usage.
- **Fix:** Delete the four import lines; if nothing else uses the component, delete `src/components/ImagePlaceholder.astro` as well.

---

## Issue 4 — Duplicated inline image styling bypasses the design system (8 copies)

- **Severity:** P2 (minor — maintainability / design-system violation)
- **Location:** 8 `<img>` tags across `index.astro`, `b2b.astro`, `produkty.astro`, `o-fermie.astro`
- **Observed:** The identical string
  `style="width: 100%; height: auto; border-radius: var(--radius-xl); object-fit: cover; box-shadow: var(--shadow-md);"`
  is copy-pasted on every non-hero image. Meanwhile the hero uses a scoped class `.hero__img` with the same rules (`index.astro:142-148`) — proving a reusable class already exists but was abandoned.
- **Expected:** A single shared class (e.g. `.media` or `.img-card`) in `src/styles/` applied to every content image. Zero inline `style` attributes.
- **Evidence:** `grep` counts — index:1, b2b:2, produkty:3, o-fermie:2 → 8 total.
- **Fix:** Add `.img-card { width:100%; height:auto; border-radius: var(--radius-xl); object-fit: cover; box-shadow: var(--shadow-md); }` to global CSS and replace all 8 inline styles.

---

## Issue 5 — Images lack intrinsic dimensions → guaranteed layout shift (CLS)

- **Severity:** P1 (major — Core Web Vitals + mobile UX)
- **Location:** All `<img>` tags in `b2b.astro`, `produkty.astro`, `o-fermie.astro`, and `index.astro:69` (`rodzina.jpg`)
- **Observed:** Only `hero-farm.jpg` (`index.astro:30-36`) declares `width="800" height="600"`. Every other image omits both attributes, so the browser cannot reserve space until the (multi-MB) JPEG decodes — triggering large CLS as users scroll the hero sections on `/b2b`, `/produkty`, and `/o-fermie`.
- **Expected:** Every `<img>` declares `width` and `height` (or uses Astro `<Image>` which sets them automatically from the imported asset).
- **Evidence:** Source of the four page files above — no `width=` / `height=` attributes on any non-hero image.
- **Fix:** Add explicit `width`/`height` to every `<img>`, or (preferred) migrate to `import heroFarm from '../assets/hero-farm.jpg'` + `<Image src={heroFarm} …/>`.

---

## Honest Quality Assessment

- **Realistic rating:** C+ — clean Astro structure and decent Polish copy, but crippled by unoptimized assets and a dead contact form.
- **Design level:** Good (visually consistent, solid design tokens in use).
- **Production readiness:** **FAILED** — Issues 1 and 2 alone block launch.

## Required Next Steps

1. Re-encode + Astro `<Image>` migration (Issue 1, 5)
2. Wire the contact form + write a real privacy page (Issue 2)
3. Remove dead imports and dedupe inline styles (Issues 3, 4)
4. Re-test with Lighthouse + Playwright before re-approval
