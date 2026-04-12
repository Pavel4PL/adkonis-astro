# Brand Consistency Audit — Fermy Kur Adkonis

**Audited:** https://adkonis-astro.vercel.app
**Scope:** `src/` (4 pages, 8 components, global.css)
**Date:** 2026-04-12

## Overall Brand Score: **7.5 / 10**

A disciplined design token system and genuinely warm Polish copy deliver a credible "rodzinna firma" feel. The execution is clean but underplays the brand — Yolk Orange barely appears, heritage cues (1971) are stated not felt, and the visual language is safe rather than distinctive. More a well-behaved template than a memorable 54-year-old Pomorze institution.

---

## 1. Color Consistency — 8.5/10

**Tokens** are well-defined in `global.css:7-18` with proper primary/accent/neutral ramps. No hardcoded hex values appear outside `global.css`. No off-brand colors detected.

**Findings:**
- `Footer.astro:79,83,100,110,120,130,136` — uses `rgba(255,255,255, X)` for text-on-green instead of a semantic token (e.g. `--color-text-on-primary-*`). Functionally correct, but bypasses the system and makes future theme changes brittle.
- **Yolk Orange (`#F5A623`) is dramatically underused.** Searched all pages: it appears only in the header CTA, one button on `b2b.astro`, one on `produkty.astro:135`, and the B2B hero badge. The home page (`index.astro`) uses zero orange — not even an accent underline. For a brand whose accent color literally represents the yolk, this is a missed signature.
- `b2b.astro:144` uses an orange-to-cream hero gradient — good, but it's the only page that does. Hero gradients on `index.astro:104`, `o-fermie.astro:141`, `produkty.astro:145` are all identical green-to-cream, making 3 of 4 pages feel monochromatic.

## 2. Typography — 7/10

- Plus Jakarta Sans loaded consistently; hierarchy defined in `global.css:117-120`.
- Hero 3.25rem → H2 2.5rem → H3 1.5rem is a healthy ratio.
- `h3` at `font-size-xl` (1.5rem) weight 600 is fine, but `h4` at 1.125rem/600 sits too close to `font-size-lg` body — weak step.
- **Line-height 1.6 is solid** for body; `p { max-width: 70ch }` in `global.css:124` is good discipline.
- **No italic, no serif, no display cut.** For a "tradycja od 1971" brand, one editorial serif moment (e.g. the timeline year numbers, or the 1971 badge) would create heritage signal. Right now every letter is identical sans-serif — efficient, but forgettable.
- `produkty.astro:208` sets `transparency__step h3` to `font-size-base` (1rem) — demotes a heading into body size; inconsistent with h3 default.

## 3. Shape Language — 9/10

Radius tokens (`8/12/16/24px`) are used religiously across buttons, cards, images, and form fields. No sharp-corner escapes found. Minor exceptions:
- `Header.astro:106` `border-radius: 2px` on hamburger bars — acceptable (icon detail).
- `produkty.astro:198` and `TimelineItem.astro:41` use `border-radius: 50%` for circles — acceptable (geometric circles).
- `Header.astro:91` and `Footer.astro:78` logo uses `--radius-sm` (8px). Consider `--radius-md` (12px) for stronger consistency with card radii.

Overall: the organic/premium shape feel lands well.

## 4. Tone of Voice — 7.5/10

**The Polish copy is genuinely good** — natural, confident, not translated-sounding. No AI tells (no "w dzisiejszym dynamicznym świecie", no "rozwiązania na miarę XXI wieku", no hollow superlatives).

**Wins (actual family voice):**
- `o-fermie.astro:41` — *"Kilkaset kur, ręczne zbieranie jaj i dostawy do okolicznych sklepów — tak zaczęła się nasza historia."* Specific, humble, real.
- `o-fermie.astro:87` — *"To nie slogany — to zasady, według których prowadzimy firmę każdego dnia."* Self-aware, rejects marketing-speak.
- `o-fermie.astro:98` — *"Nie idziemy na kompromisy... to dla nas minimum, nie cel sam w sobie."* Confident without bragging.
- `b2b.astro:45` — *"możesz na nas polegać jak na zegarku"* — colloquial, distinctively Polish.

**Flat/generic moments:**
- `index.astro:21` — *"Zintegrowana produkcja od ziarna do jajka"* is good, but *"Gwarantujemy najwyższą jakość dzięki pełnej kontroli nad każdym etapem"* is corporate boilerplate. Any B2B supplier could write this.
- `index.astro:85` — *"Hurtowe dostawy jaj kurzych dla piekarni, sieci handlowych, gastronomii i przemysłu spożywczego"* — pure category description, zero personality.
- `produkty.astro:18` — *"Jaja kurze najwyższej jakości"* is the most generic food-industry phrase in Polish. Swap for something specific: *"Jaja z Węglewa koło Miastka — takie same od 1971"*.
- **No one is ever named.** There's no *"założona przez Jana Adkonisa"*, no *"dziś prowadzona przez..."*, no quote from anyone. For a rodzinna firma, the lack of a named human is the single biggest tone gap.

## 5. Visual Weight — 7/10

Feels more "well-executed startup template" than "premium heritage". Reasons:
- Cream background + shadows + rounded cards = contemporary SaaS pattern, not heritage.
- Stat cards, why-cards, and dual-CTA cards all use the same white-on-border-radius-xl treatment — **no visual hierarchy between sections**. Everything is a card.
- **Emoji icons** (`index.astro:83,89`, `o-fermie.astro:91,96,101,106`, `b2b.astro:38,43,48,53`) — the single biggest premium-killer. 🏢🛒⭐🌱🤝👨‍👩‍👧‍👦🚛 read as "MVP placeholder". A premium heritage brand would use custom line icons or (better) a signature yolk/egg/wheat illustration set. Score loses 1.5 points here alone.
- No textures, no grain, no editorial photo treatment, no vintage-rooted typographic moment. Cream + green + rounded = gentle, not "since 1971".

## 6. Brand Moments — Where personality shows vs. where it disappears

**Brand shows up:**
- The timeline on `o-fermie.astro:38-78` — specific years, specific events, specific places ("Węglewo koło Miastka"). This is the most on-brand section of the entire site.
- The "Od ziarna do jajka" numbered steps (`produkty.astro:85-107`) — clear, proprietary framing.
- `produkty.astro:69` — *"głęboki, złocisto-pomarańczowy kolor"* bolded in primary green. Tiny, but a real brand moment where copy and color align.
- The 1971 badge.

**Brand is flat:**
- Homepage hero: generic promise, no place name, no human, no year in the headline.
- Values section uses emojis instead of owned iconography.
- Footer is just green + text, no signature element.
- Products hero doesn't mention the farm, the family, or Pomorze.
- No photography direction is visible in code (all images are external `/images/*.jpg`) but if they're generic stock eggs, the brand dies there.

---

## Top 5 Brand Improvements (ranked by impact)

1. **Kill the emoji icons.** Replace with a custom SVG icon set in Forest Green + Yolk Orange (egg, wheat sheaf, truck, kurnik, handshake, family). Single biggest premium signal upgrade. Affects: `index.astro:83,89`, `o-fermie.astro:91-106`, `b2b.astro:38-53`.
2. **Put a human on the page.** Add founder/family name and a quote on `o-fermie.astro` hero and a short bio block on `index.astro` about-brief. "Rodzinna firma" without a named family is a claim, not proof.
3. **Deploy Yolk Orange as a signature accent.** Add a yolk-orange underline or brush-stroke under every H1 across all pages, orange-tinted numerals on StatCard, orange on the "1971" badge. Currently 90% green; the brand system says 60/30/10.
4. **Introduce one editorial typographic moment.** A serif display face (e.g. Fraunces or Recoleta) for timeline years and the 1971 number only — keeps Plus Jakarta Sans as the workhorse but creates a heritage signal. Or: weight-900 oversized numerals with tracking.
5. **Rewrite the homepage hero headline with place + time specificity.** Current: *"Największy producent jaj kurzych na Pomorzu"*. Better: *"Od 1971 roku pakujemy jaja w Węglewie koło Miastka"* — smaller claim, bigger truth. Makes the hero sound like this family and no one else.

## Wins (already on-brand)

- Design token discipline in `global.css` — zero hardcoded colors outside the system, zero rogue radii.
- Polish copywriting voice on `o-fermie.astro` is genuinely warm and specific.
- Consistent rounded shape language across all interactive surfaces.
- Confident use of cream (`#FAF8F5`) as the dominant surface — avoids the cheap pure-white SaaS look.
- The timeline component is the strongest brand asset on the site.
- No AI-generated copy tells detected in Polish content.
- "Wartości, które nas definiują" section explicitly rejects sloganeering — rare and on-voice.

---

**Audit file:** `c:/Users/Paweł/Desktop/Projekty/adkonis/www/docs/audits/03-brand-audit.md`
