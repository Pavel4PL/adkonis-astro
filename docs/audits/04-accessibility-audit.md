# Accessibility Audit — Fermy Kur Adkonis
**Standard:** WCAG 2.1 AA | **Scope:** /, /b2b, /produkty, /o-fermie

## Verdict: PARTIAL — FAILS WCAG 2.1 AA

Solid foundation (semantic sections, real `<button>`, `lang="pl"`, labeled form, descriptive alts) but several blocking failures: no visible focus indicators, no skip link, broken mobile menu keyboard UX, and multiple contrast failures on brand-critical surfaces.

## Measured Contrast Ratios

| Combination | Ratio | Use | AA Normal (4.5) | AA Large/UI (3.0) |
|---|---|---|---|---|
| #00873D on #FFFFFF | **4.63:1** | Nav links, headings on white | PASS | PASS |
| #00873D on #FAF8F5 (body bg) | **4.46:1** | Headings, text on cream bg | **FAIL** (−0.04) | PASS |
| #F5A623 on #FFFFFF | **2.02:1** | Orange text/icons on white | **FAIL** | **FAIL** |
| #F5A623 + #1A1A1A text | **8.61:1** | Accent buttons | PASS | PASS |
| #FFFFFF on #00873D | **4.63:1** | Footer body text, btn-primary | PASS | PASS |
| #555 on #FFF | **7.07:1** | Body paragraphs | PASS | PASS |
| #555 on #FAF8F5 | **6.82:1** | Body paragraphs on cream | PASS | PASS |
| rgba(255,255,255,0.8) on #00873D | **3.52:1** | Footer nav/contact/tagline | **FAIL** | PASS |
| rgba(255,255,255,0.6) on #00873D | **2.63:1** | Footer copyright | **FAIL** | **FAIL** |
| rgba(255,255,255,0.3) border on #00873D | **1.43:1** | Footer logo border | n/a | **FAIL** |

## Critical Issues

### C1. No visible keyboard focus indicator (WCAG 2.4.7)
`src/styles/global.css:87-92` resets buttons and never defines `:focus-visible`. Keyboard users cannot see focus on nav links, cards, footer links, or CTAs.
**Fix:** Add global `:focus-visible { outline: 2px solid var(--color-primary); outline-offset: 2px; }` + dark-bg variant for footer.

### C2. No skip-to-content link (WCAG 2.4.1)
`src/layouts/Layout.astro:82-88` has no skip link. Every keyboard/SR user tabs through header on every page.
**Fix:** Add `<a href="#main" class="skip-link">Przejdź do treści</a>` as first child of `<body>`; add `id="main"` on `<main>`.

### C3. Mobile menu a11y broken (WCAG 2.1.1, 2.4.3)
`src/components/Header.astro:48-62`: no Escape handler, no focus trap, `aria-controls` missing, `aria-label` stuck as "Otwórz menu" even when expanded.
**Fix:** Add `aria-controls="primary-nav"`, swap label by state, Escape handler, move focus on open.

### C4. Orange #F5A623 fails contrast as text/icon on white (WCAG 1.4.3, 1.4.11)
At 2.02:1, any orange text or icon on white fails AA.
**Fix:** Add `--color-accent-text: #A86A00` (≈4.7:1) for text; keep #F5A623 only as fill behind dark text.

## Major Issues

### M1. Footer text contrast fails (WCAG 1.4.3)
`Footer.astro:83,100,110,120,135` — tagline/nav/contact at 3.52:1, copyright at 2.63:1.
**Fix:** Use solid `#FFFFFF`.

### M2. Primary green on cream marginally fails (WCAG 1.4.3)
`#00873D` on `#FAF8F5` = 4.46:1 (−0.04 below AA).
**Fix:** Darken `--color-primary` to #00753A (≈5.8:1) or use `--color-primary-dark` for text on cream.

### M3. Heading hierarchy jumps h1→h3 (WCAG 1.3.1)
`index.astro:84,90`, `b2b.astro:39-54`, `produkty.astro:88-103` — h3 cards without intervening h2.
**Fix:** Add h2 section titles or demote h3→h2.

### M4. Form a11y issues (WCAG 3.3.1, 3.3.3, 4.1.2)
`ContactForm.astro:4,36` — `action="#"`, dead privacy link, no required indicators, no error handling.
**Fix:** Visual `*` on required labels, real action URL, aria-live error region, real privacy policy page.

### M5. Mobile nav has no dialog role/focus trap
`Header.astro` — when opened, no `role="dialog"`, no focus trap, nav only announced when JS runs.

## Minor Issues

- **N1.** `scroll-behavior: smooth` in `global.css:99` doesn't respect `prefers-reduced-motion`.
- **N2.** Double announcement: `alt="Fermy Kur Adkonis"` inside `<a>` with implicit text. Use `alt=""` on footer logo.
- **N3.** `ul { list-style: none }` drops Safari/VO list semantics. Add `role="list"`.
- **N6.** Touch targets: `.header__nav-link` padding is 24px tall (passes AA 2.5.8 barely).

## What's Already Good

- `<html lang="pl">` set correctly
- Semantic landmarks (header, main, footer, nav, section)
- Real `<button>` with `aria-expanded`
- Form labels associated via for/id
- Required attribute on required fields
- Meaningful alt texts
- Focus visible on form inputs
- Single `<h1>` per page
- Body text (#1A1A1A on #FAF8F5) passes strongly

## Top 5 Fixes by Impact

1. **Global `:focus-visible`** (`global.css`) — unblocks all keyboard users
2. **Skip-to-content link** (`Layout.astro`) — critical for SR users
3. **Footer text contrast** — replace rgba with solid white (`Footer.astro`)
4. **Darken orange for text** — new `--color-accent-text: #A86A00` token
5. **Mobile menu a11y** — Escape, aria-controls, label swap (`Header.astro`)
