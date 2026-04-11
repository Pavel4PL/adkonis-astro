# Fermy Kur Adkonis — Strona WWW

## O projekcie
Profesjonalna, premium strona internetowa dla **Fermy Kur Adkonis** — największego producenta jaj kurzych na Pomorzu (tradycja od 1971 r.). Siedziba: Węglewo 252, 77-200 Miastko.

- **Repo GitHub:** https://github.com/Pavel4PL/adkonis-astro
- **Live URL:** https://adkonis-astro.vercel.app
- **Vercel project:** `adkonis-astro` (auto-deploy z branch `master`)

## Stos technologiczny
- **Framework:** Astro (static output, minimal template)
- **Stylowanie:** Vanilla CSS — ZERO Tailwind, ZERO frameworków CSS
- **Hosting:** Vercel (static)
- **Sitemap:** `@astrojs/sitemap`
- **Język strony:** Polski (`lang="pl"`)

## Design System (`src/styles/global.css`)
| Token | Wartość | Rola |
|-------|---------|------|
| `--color-primary` | `#00873D` | Forest Green — kolor główny |
| `--color-primary-dark` | `#006B30` | Ciemniejszy zielony (hover) |
| `--color-primary-light` | `#E8F5ED` | Jasny zielony (tła sekcji) |
| `--color-accent` | `#F5A623` | Yolk Orange — CTA, akcenty |
| `--color-accent-dark` | `#D4900F` | Ciemniejszy pomarańczowy (hover) |
| `--color-bg` | `#FAF8F5` | Kremowe tło (zamiast białego) |
| `--font-family` | Plus Jakarta Sans | Google Fonts, wagi 400-700 |
| `--radius-md/lg/xl` | 12px / 16px / 24px | Zaokrąglone krawędzie (organic premium) |

## Struktura plików
```
src/
├── styles/global.css          — CSS variables, reset, buttony, utilities
├── layouts/Layout.astro       — Master layout: <head> z SEO, OG, JSON-LD, Google Fonts
├── components/
│   ├── Header.astro           — Sticky nav, logo (img), mobile hamburger, CTA "Kontakt"
│   ├── Footer.astro           — 3-kolumnowy footer, logo (img, biały filtr), dane firmy
│   ├── ImagePlaceholder.astro — Placeholder na zdjęcia (gradient + tekst [Zdjęcie: ...])
│   ├── StatCard.astro         — Karta statystyki (value + label)
│   ├── SectionHeading.astro   — Wycentrowany h2 + subtitle
│   ├── ContactForm.astro      — Formularz B2B (statyczny HTML, RODO checkbox)
│   ├── TimelineItem.astro     — Element osi czasu (rok + tytuł + opis)
│   └── ProductCard.astro      — Karta klasy wagowej jaj (S/M/L/XL)
└── pages/
    ├── index.astro            — Strona główna: hero, stats, about, dual CTA
    ├── b2b.astro              — Oferta hurtowa: fleet, certyfikaty, formularz
    ├── produkty.astro         — Produkty: klasy wagowe, transparentność procesu
    └── o-fermie.astro         — O fermie: timeline od 1971, wartości
```

## Obrazy (`public/images/`)
| Plik | Użycie | Status |
|------|--------|--------|
| `hero-farm.jpg` | Hero na stronie głównej (index.astro) | Wstawiony |
| `logo-adkonis.jpg` | Header + Footer (wszystkie strony) | Wstawiony |

Pozostałe obrazy to **placeholdery** (`<ImagePlaceholder alt="..." />`). Docelowo zastąpić je zdjęciami AI wg promptów w `Stack/02-prompts/P07-ai-image-prompts.md`.

## SEO — co jest wdrożone
- `<title>` + `<meta description>` unikalne per strona (props w Layout.astro)
- Open Graph tags (og:title, og:description, og:image, og:locale=pl_PL)
- Twitter Card (summary_large_image)
- Canonical URL
- JSON-LD `LocalBusiness` schema na każdej stronie
- `sitemap-index.xml` generowany automatycznie przez `@astrojs/sitemap`
- `robots.txt` z linkiem do sitemapy

## Formularz kontaktowy
- Statyczny HTML (`action="#"`) — **backend nie jest podłączony**
- Pola: Firma, Imię i Nazwisko, Email, Telefon, Wiadomość, Zgoda RODO
- HTML5 validation (required, type=email, type=tel)
- Docelowo podpiąć Formspree, Resend lub inny backend

## Co zostało zrobione (ukończone)
1. Inicjalizacja projektu Astro (minimal template)
2. Design System w global.css (CSS variables, reset, buttony)
3. Layout.astro z pełnym SEO head + JSON-LD
4. Header z logo (img), nawigacją, mobile menu, CTA
5. Footer z logo (img, inverted), 3 kolumny, dane kontaktowe
6. 6 komponentów reużywalnych
7. 4 podstrony z polską treścią branżową
8. robots.txt + favicon.svg
9. Wstawienie hero-farm.jpg i logo-adkonis.jpg
10. Deploy na Vercel jako `adkonis-astro`

## Co pozostało do zrobienia
- [ ] Wygenerować i wstawić pozostałe zdjęcia AI (prompty w `Stack/02-prompts/P07-ai-image-prompts.md`)
- [ ] Podłączyć formularz kontaktowy do backendu (Formspree / Resend)
- [ ] Content quality pass — przegląd treści pod kątem dokładności i SEO (`Stack/02-prompts/P08-content-quality-pass.md`)
- [ ] SEO audit — pełny audyt techniczny i on-page (`Stack/02-prompts/P09-seo-audit.md`)
- [ ] Blog / aktualności — ewentualna sekcja blogowa (`Stack/02-prompts/P10-blog-automation-cron.md`)
- [ ] Podpięcie domeny `adkonis.pl` w Vercel
- [ ] Poprawić rozmiary logo w Header/Footer jeśli potrzeba dalszych iteracji
- [ ] Zamienić favicon.svg na właściwe logo firmy

## Kontekst biznesowy
Dokumentacja projektowa znajduje się w katalogu **siostrzanym** `Stack/`:
- `Stack/01-business-info/` — info o firmie, styl obrazów, badania rynku
- `Stack/02-prompts/` — prompty P01-P10 (pipeline budowy strony AI)
- `Stack/04-site-architecture/` — architektura strony (template z innego projektu)
- `Stack/Analizy/` — analizy rynku i konkurencji

## Konwencje kodowania
- **Vanilla CSS** — style komponentów w `<style>` blokach Astro (scoped), globalne w `global.css`
- **BEM-like naming** — `.component__element--modifier` (np. `.header__nav-link--active`)
- **CSS variables** — zawsze używaj tokenów z `:root`, nie hardcoduj kolorów/spacingów
- **Komponenty** — Props z interfejsem TypeScript, slot dla children
- **Obrazy** — `<ImagePlaceholder alt="..." />` jako placeholder, `<img loading="lazy">` dla prawdziwych
- **Responsywność** — breakpointy: 768px (mobile), 1024px (tablet)
- **Commity** — conventional commits (feat:, fix:, refactor:, docs:)
