# Faza 1 — Synteza audytów

Podsumowanie ustaleń z 4 niezależnych audytorów (Reality Checker, Evidence Collector, Brand Guardian, Accessibility Auditor).

## Stan projektu

| Wymiar | Ocena | Komentarz |
|--------|-------|-----------|
| Architektura kodu | 8/10 | Czysta struktura, dobre tokeny, BEM-like naming |
| Brand system | 7.5/10 | Kolory spójne, shape language świetny, Yolk Orange underused |
| Funkcjonalność | 3/10 | Formularz martwy, CTA prowadzi donikąd |
| Performance | 2/10 | Obrazy 30+ MB, LCP gwarantowany fail |
| Dostępność (WCAG AA) | FAIL | Brak focus, brak skip link, kontrasty failują |
| SEO techniczny | 6/10 | JSON-LD jest, sitemap działa, ale brak OG image |
| Production readiness | **NIE** | 3 ship-blockery |

## P0 — Ship blockers (naprawić PRZED czymkolwiek innym)

### 1. Obrazy 30+ MB zabijają performance
**Źródło:** Evidence Collector
**Lokalizacja:** `public/images/hero-farm.jpg` (9.4 MB), `flota-b2b.jpg` (8.1 MB), 6 plików łącznie 30+ MB
**Fix:** Migracja na `astro:assets` `<Image>` z AVIF/WebP + responsive `srcset`. Jeden przełącznik w kodzie, konwersja podczas build.

### 2. Formularz kontaktowy nie działa
**Źródło:** Reality Checker + Evidence Collector
**Lokalizacja:** `src/components/ContactForm.astro:4` (`action="#"`), `:36` (`href="#"` w RODO)
**Problem:** każdy lead B2B jest tracony, brak polityki prywatności (potencjalnie niezgodne z RODO)
**Fix:** podpiąć Formspree lub endpoint Astro + Resend, stworzyć `/polityka-prywatnosci`

### 3. Brak focus indicators (WCAG fail)
**Źródło:** Accessibility Auditor (C1)
**Lokalizacja:** `src/styles/global.css` — brak `:focus-visible`
**Problem:** keyboard users nie widzą gdzie są. Blokuje całą stronę dla WCAG AA.
**Fix:** 10-liniowa reguła w global.css

### 4. Brak `/og-default.jpg`
**Źródło:** Reality Checker
**Lokalizacja:** `Layout.astro:17` referuje plik, którego nie ma
**Problem:** każdy share na Facebooku/LinkedIn pokazuje zepsuty obrazek
**Fix:** wygenerować statyczny OG image 1200x630

## P1 — Major issues (naprawić przed deployem na adkonis.pl)

### 5. Canonical URL hardcoded na adkonis.pl, deploy na vercel.app
**Źródło:** Reality Checker
**Lokalizacja:** `Layout.astro`
**Fix:** użyć `Astro.site` + `Astro.url.pathname`, skonfigurować `site` w `astro.config.mjs`

### 6. Footer text contrast FAIL (WCAG)
**Źródło:** Accessibility Auditor (M1)
**Lokalizacja:** `Footer.astro:83,100,110,120,135` — `rgba(255,255,255,0.6/0.8)`
**Fix:** zamienić na solid `#FFFFFF`

### 7. Primary green na cream marginalnie FAIL (WCAG)
**Źródło:** Accessibility Auditor (M2)
**Lokalizacja:** `global.css` — `--color-primary: #00873D`
**Fix:** ciemniejszy odcień `#00753A` lub używanie `--color-primary-dark` dla tekstu

### 8. Orange `#F5A623` FAIL jako tekst na białym
**Źródło:** Accessibility Auditor (C4)
**Problem:** 2.02:1 — wszędzie gdzie pomarańcz jest użyty jako tekst/ikona na białym
**Fix:** nowy token `--color-accent-text: #A86A00`

### 9. Mobile menu a11y broken
**Źródło:** Accessibility Auditor (C3)
**Lokalizacja:** `Header.astro:48-62`
**Fix:** aria-controls, Escape handler, swap aria-label, focus management

### 10. Heading hierarchy jumps h1→h3
**Źródło:** Accessibility Auditor (M3)
**Lokalizacja:** `index.astro:84,90`, `b2b.astro:39-54`, `produkty.astro:88-103`
**Fix:** demote h3 do h2 lub dodać wrapping h2

### 11. Skip-to-content link brakuje
**Źródło:** Accessibility Auditor (C2)
**Fix:** 5-liniowy fix w `Layout.astro`

### 12. Logo JPG z border hackiem w footerze
**Źródło:** Reality Checker
**Fix:** zrobić PNG/SVG z transparencją, usunąć border hack

### 13. CLS — brak width/height na 7 z 8 obrazów
**Źródło:** Evidence Collector (Issue 5)
**Fix:** migracja na Astro `<Image>` (rozwiązuje też P0 #1)

## P2 — Polish & refinements (dla "agency-grade finish")

### 14. Emoji jako ikony — unmożliwiają "premium heritage"
**Źródło:** Brand Guardian
**Lokalizacja:** `index.astro:83,89`, `o-fermie.astro:91-106`, `b2b.astro:38-53`
**Fix:** custom SVG icon set w stylu premium

### 15. Brak ludzkich imion na stronie
**Źródło:** Brand Guardian
**Problem:** "rodzinna firma od 1971" bez imion brzmi jak oszustwo
**Fix:** dodać właścicieli z imienia i nazwiska, cytaty, zdjęcia

### 16. Yolk Orange underused
**Źródło:** Brand Guardian
**Problem:** 90% strony jest zielone, pomarańcz prawie nie występuje
**Fix:** rozłożyć akcent strategicznie (highlighty, decorative elements)

### 17. Hero copy generyczny
**Źródło:** Brand Guardian
**Problem:** "Największy producent..." to category claim, nie storytelling
**Fix:** rewrite z miejscem + czasem + konkretem

### 18. Duplikowany inline style na 8 obrazach
**Źródło:** Evidence Collector (Issue 4)
**Fix:** jeden `.img-card` class w `global.css`, usunąć wszystkie inline styles

### 19. Dead imports ImagePlaceholder
**Źródło:** Evidence Collector (Issue 3) + Reality Checker
**Lokalizacja:** 4 podstrony
**Fix:** usunąć importy + plik komponentu

### 20. Mobile menu nie zamyka się po kliknięciu linku
**Źródło:** Reality Checker
**Fix:** event listener na link click

### 21. Brak 404 page
**Źródło:** Reality Checker
**Fix:** `src/pages/404.astro` z nawigacją powrotną

### 22. `scroll-behavior: smooth` nie respektuje `prefers-reduced-motion`
**Źródło:** Accessibility Auditor (N1)
**Fix:** media query w `global.css`

### 23. Brak serif/display dla heritage signal
**Źródło:** Brand Guardian
**Fix:** dodać jedną szeryfową typografię dla "1971" i key headings

## Rekomendowany plan naprawczy

### Sesja następna (~2h): P0 sprint
Naprawiamy wszystkie 4 ship-blockery w jednej sesji. Po niej strona jest FUNKCJONALNA:
1. Astro `<Image>` migration (30 MB → ~500 KB)
2. ContactForm → Formspree + `/polityka-prywatnosci`
3. Global `:focus-visible`
4. OG image 1200x630

### Sesja potem (~2h): P1 sprint
Naprawiamy WCAG, canonical, contrast, hierarchy. Po niej strona jest DOSTĘPNA i READY DO WDROŻENIA NA PRODUKCJĘ:
5-13. Wszystkie P1 fixy

### Sesja potem (~2-3h): P2 sprint (Faza 2 oryginalnego planu)
Brand polish, copywriting rewrite, strategic Yolk Orange, human names, custom icons. Po niej strona jest AGENCY-GRADE.

### Sesja potem: Faza 3 (SEO) + Faza 4 (analytics) + Faza 5 (domena)
Zgodnie z oryginalnym planem.

## Decyzja do podjęcia

Czy zaczynamy od P0 sprint w następnej sesji, czy chcesz inne priorytety? Np.:
- **Opcja A:** P0 → P1 → P2 → Faza 3+ (rekomendowane, ~5-6 sesji łącznie)
- **Opcja B:** P0 → Faza 3 (SEO) → Faza 4 (analytics) → P1/P2 → Faza 5 (domena)
- **Opcja C:** Tylko P0 i przechodzimy od razu do podpięcia domeny z drobnymi bugami

**Sugeruję Opcję A** — lepiej mieć solidny fundament niż szybko żywe, ale zepsute.
