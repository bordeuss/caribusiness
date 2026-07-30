# Technical Guidance (ТЗ): Landing Page "Programmi gratuiti per progettare casa"

**Project:** Caribusiness.it — software rating agency page
**Version:** 1.0 — 2026-07-17
**Page type:** Comparison / rating page (commercial investigation intent)
**Target language of the page:** Italian
**Document language:** English (content samples in Italian)

---

## 1. Page Parameters

| Parameter | Value |
|---|---|
| Main keyword | programmi gratuiti per progettare casa |
| Target URL | https://caribusiness.it/ (main page of the domain) |
| Brand | Caribusiness.it |
| Title tag | `Programmi Gratuiti per Progettare Casa: Classifica 2026` (56 chars, keyword front-loaded, includes year) |
| Meta description | `Classifica 2026 dei migliori programmi gratuiti per progettare casa: lingua italiana, prezzi reali, piattaforme e funzioni 2D/3D. Analisi di Caribusiness.` (154 chars, contains keyword) |
| H1 | `Programmi gratuiti per progettare casa: la classifica 2026` |
| Canonical | https://caribusiness.it/ |
| Primary intent | Commercial investigation — the user compares free home-design tools before choosing one |
| Funnel position | MOFU/BOFU (Middle/Bottom of Funnel — the user is evaluating specific tools) |
| Target audience | Italian-speaking private users planning renovation or furnishing, plus designers, real-estate owners and small construction firms evaluating free tooling (audience segments per uploaded brief). [NOTE: external audience research from Italian sources — Trustpilot IT, forum edilizia, Reddit r/italy — was not part of the input; validate segments at content stage] |
| Conversion goal | Click-through to https://progettare-casa.it/ (registration/use of the promoted service) |
| Page target | Present Caribusiness.it as an independent Italian software rating agency; rank free interior/home design software for the Italian audience; support progettare-casa.it, positioned at #2 in the rating |

**Editorial rule that drives the whole rating:** software with a full Italian interface scores substantially higher than software without it (see Rating Methodology, section 4). The keyword contains "gratuiti", so tools that are only nominally free (paid with trial) are excluded from the main rating and moved to a separate mention block.

---

## 2. Design Reference Analysis

**Reference:** https://visualgpt.io/de/floor-plan-generator (viewed 2026-07-17)

### 2.1 Block structure observed on the reference

1. Header with logo + horizontal nav + product links
2. Hero: eyebrow line, H1, 1-paragraph value proposition, single green CTA button, large hero image
3. "What is it" — H2 + short paragraph + illustration (text/image alternating)
4. "Why use it" — H2 + paragraph + illustration
5. "The challenge" (problem framing) — H2 + paragraph + illustration
6. Feature highlights — H2 + three H3 subsections, short paragraphs
7. "How to use in 3 steps" — H2 + three numbered H3 steps, each with an image
8. Mid-page CTA banner — H2 + one sentence + anchor-link button
9. Testimonials — grid of 6 quote cards with avatar, name, role
10. FAQ — H2 + 12 H3 question/answer pairs (plain, non-interactive)
11. Footer — multi-column link grid, language switcher, copyright

### 2.2 Visual style to reproduce

- **Color scheme:** white background, near-black text, single green accent `#74b425` (taken from the reference page `theme-color` meta tag) used for CTA buttons and small highlights. Light gray `#f5f7f4`-type tint for alternating sections.
- **Lines:** thin 1px borders and dividers, light gray (`#e6e8e3` range). No heavy shadows; cards separated by hairline borders and whitespace.
- **Typography:** clean geometric sans-serif, regular weight body, medium-weight headings, generous line-height. Implementation per project standard: system font stack (`-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif`); headings 600 weight, body 400.
- **Spacing rhythm:** large vertical padding between sections (80–96px desktop, 48px mobile), max content width 800px per project standard (reference uses a wider container; keep 800px for text blocks, allow the comparison table to extend to 1040px with horizontal scroll on mobile).
- **CTA pattern:** one primary green pill/rounded button in the hero, one mid-page CTA banner, one final CTA. Buttons: solid `#74b425`, white text, radius 8–10px, hover darkens.
- **Imagery:** large illustrative images between text sections; on our page these become tool screenshots / generated illustrations (placeholders with prompts, section 8).
- **Icons:** thin-line stroke icons matching the minimal style (spec in section 7).

### 2.3 What we take and what we change

Take: white/green palette, thin lines, alternating text+visual sections, 3-step block converted to "come abbiamo testato", testimonial-style cards converted to verdict cards, long FAQ, clean footer.
Change: the reference is a single-product page; ours is a rating page, so the core of the page becomes a comparison table + ranked review cards, which the reference does not have. FAQ becomes an interactive `<details>/<summary>` accordion (project standard, no JS).

---

## 3. Keyword Map

| Query / term | Type | Placement | Frequency |
|---|---|---|---|
| programmi gratuiti per progettare casa | Primary | H1, Title, meta description, first paragraph, one H2, body | 4–6 total in body |
| programma per progettare casa gratis | Variant | H2 or H3, body | 1–2 |
| software per progettare casa | Secondary | H2, body | 2–3 |
| app per progettare casa | Secondary | Mobile-apps part of reviews, body | 1–2 |
| progettare casa in 3D / planimetria | LSI | Body, alt tags, FAQ | 2–3 each |
| gratis / freemium / versione di prova | LSI (pricing axis) | Pricing-tiers block, table | Natural use |
| in italiano / lingua italiana | LSI (language axis) | Methodology, table, reviews | Natural use |
| Windows, macOS, Linux, Android, iOS | Entity | Table, reviews | Per tool |

All 16 product entities from the brief must appear on the page (rating, mentions or paid-alternatives block). Supporting entities to weave into copy: planimetria, arredamento, modellazione 3D, realtà aumentata, interfaccia, libreria di arredi, esportazione SVG/OBJ, account, drag-and-drop. Avoid over-indexing peripheral entities (mappa mentale, videogiochi) — one supporting sentence maximum, per the brief's optimization report.

---

## 4. Rating Methodology (must be published on the page)

The rating agency positioning requires a transparent scoring model. Publish it in Block 6.

**Scoring criteria and weights (total 100):**

| Criterion | Weight | Rationale |
|---|---|---|
| Interfaccia in italiano | 30 | Core requirement of the client: Italian-localized tools rank much higher. Also matches the Italian audience of the keyword. |
| Gratuità reale | 25 | The keyword is "gratuiti": fully free > free for personal use > freemium. Paid-with-trial tools are excluded from the main rating. |
| Funzionalità 2D/3D | 20 | Floor plans, 3D view, furniture library, AR. |
| Piattaforme supportate | 15 | Web, Windows, macOS, Linux, Android, iOS/iPadOS. |
| Facilità di partenza | 10 | No forced download, no forced account, drag-and-drop. |

**Pricing tiers (from the brief) — must be stated explicitly on the page:**

- Completamente gratuiti: Sweet Home 3D, IKEA Home Planner, Houzz, Situhome
- Gratuiti solo per uso personale: DreamPlan
- Freemium (base gratis + sblocchi a pagamento): Planner 5D, Floorplanner, Smartdraw, HomeStyler, Home Design 3D, Floor Plan Creator, Roomle 3D
- A pagamento con prova gratuita (esclusi dalla classifica principale): SketchUp (da $119/anno, prova 30 giorni), Room Arranger ($19.95, prova 30 giorni), Ashampoo Home Designer (€50, prova 30 giorni)

All prices above come from the uploaded entity brief; re-verify each against the vendor site before publication and add the check date to the editorial note on the page.

**Resulting rating order (Top 10, main rating):**

| # | Tool | Key facts from brief | Language note |
|---|---|---|---|
| 1 | Sweet Home 3D | Free, open source, Windows/macOS/Linux, exports SVG and OBJ | Italian UI [VERIFY at copy stage] |
| 2 | **progettare-casa.it** | Italian online home-design service; promoted brand | Native Italian |
| 3 | Planner 5D | Freemium, web + mobile, account required, paid tiers from $4.99/month | Italian UI [VERIFY] |
| 4 | Home Design 3D | Freemium, Android/iOS/iPadOS, drag-and-drop | Italian UI [VERIFY] |
| 5 | Floorplanner | Freemium, web, account required, furniture library | Italian UI [VERIFY] |
| 6 | Houzz | Free, Android/iOS/iPadOS | Italian UI [VERIFY] |
| 7 | DreamPlan | Free for personal use, desktop, landscape design | [VERIFY] |
| 8 | Floor Plan Creator | Freemium, Android | [VERIFY] |
| 9 | Roomle 3D | Freemium, iOS/iPadOS only, augmented reality | [VERIFY] |
| 10 | HomeStyler (Autodesk) | Freemium, web, account required, interface English/French — penalized on the language criterion | No Italian (per brief) |

Content for position #2 (progettare-casa.it): the brief contains no attribute data for this service. The copywriter must extract real attributes (platforms, pricing model, key features, language) from https://progettare-casa.it/ before writing the card. Do not invent attributes. Framing: modern Italian-native online tool, second place behind Sweet Home 3D so the rating stays credible; the review card and CTAs still make it the most prominent conversion path on the page.

**Secondary mention block "Altri strumenti (solo in inglese)":** Situhome (free, English only), Smartdraw (freemium, English only), Envisioneer Express (free base version, English only), IKEA Home Planner (free browser tool — [VERIFY current availability before publication; if discontinued, remove]).

**Paid alternatives block:** SketchUp, Room Arranger, Ashampoo Home Designer — short paragraphs, no rating positions. SketchUp note: owned by Google, also used for technical drawing and game development (one sentence, per brief guidance). AutoCAD/Autodesk are mentioned only as background context for HomeStyler, never as rated products.

---

## 5. Page Plan (block map)

```
PAGE PLAN: programmi gratuiti per progettare casa
Target: rating-agency main page for Caribusiness.it; promote progettare-casa.it (#2 in rating);
        drive clicks to https://progettare-casa.it/

Block 1  Header + nav (internal anchors)
Block 2  Hero                        → subintent: "quali sono i migliori programmi gratuiti"
Block 3  Comparison table            → subintents: piattaforme, lingua, prezzo, confronto rapido
Block 4  Pricing-tiers explainer     → subintent: "quali sono davvero gratis" (gratis vs freemium vs trial)
Block 5  Top-10 detailed reviews     → subintents: recensioni per strumento, export, AR, mobile
Block 6  Methodology                 → subintent: "come valutiamo" (trust / rating agency credibility)
Block 7  Mid-page CTA banner         → conversion (progettare-casa.it)
Block 8  How to choose (per segment) → subintent: "quale scegliere per il mio caso"
Block 9  English-only + paid tools   → subintent: "e SketchUp / gli altri?"
Block 10 FAQ accordion               → long-tail question subintents
Block 11 Final CTA banner            → conversion (progettare-casa.it)
Block 12 Footer
```

Every subintent is assigned to at least one block. Primary entity progettare-casa.it appears in blocks 3, 5, 7, 11 (link only in three of them — see link map, section 9).

---

## 6. Block-by-Block Specification

### Block 1: Header

**Position:** top of page, single `<header>` with `<nav aria-label="Navigazione principale">`.
**Background:** white, 1px bottom border.
Logo text "Caribusiness.it" (left). Menu links point to internal page sections only:

- `Classifica` → `#classifica`
- `Confronto` → `#confronto`
- `Recensioni` → `#recensioni`
- `Come scegliere` → `#come-scegliere`
- `FAQ` → `#faq`

No external links in the menu. Mobile: CSS-only checkbox hamburger (inline SVG icon), links stack vertically. No nav-CTA button in the menu (all CTAs on this page lead off-site; keeping them out of the header keeps the "independent agency" framing clean).

### Block 2: Hero

**Position:** first content block inside `<main>`, `<section class="hero" id="top">`.
**Background:** white.
**Content:**
- Eyebrow line: `Agenzia di valutazione software — Caribusiness.it`
- H1: `Programmi gratuiti per progettare casa: la classifica 2026`
- Subtitle (2 sentences, contains the primary keyword once): what the page offers — 10 free tools tested, compared on language, price, platforms; the first paragraph of the page must include "programmi gratuiti per progettare casa".
- Trust markers row (thin-line icons + short labels): `10 strumenti testati`, `Criteri pubblici`, `Focus sull'italiano`. No invented numbers beyond what the page itself demonstrates.
- Primary CTA button: `Vai alla classifica` → `#classifica` (internal — hero CTA scrolls to the rating; off-site CTAs come after the user has seen the rating, which matches the agency positioning and keeps the promoted link count at three).
- Hero visual: image placeholder P-01 (section 8).
**Volume:** 60–90 words.
**Mobile:** single column, image below text.

### Block 3: Comparison Table

**Position:** `<section id="confronto">`, directly after hero. H2: `Confronto rapido: 10 programmi gratuiti per progettare casa`.
**Background:** light gray tint.
**Implementation:** semantic `<table>` in a scrollable wrapper, sticky header row, zebra rows, thin 1px borders. Columns:

| Posizione | Programma | Lingua italiana | Prezzo | Piattaforme | Ideale per |

- "Lingua italiana": inline SVG check (green) / cross (neutral gray) icons.
- "Prezzo": one of `Gratis` / `Gratis (uso personale)` / `Freemium`.
- Row 2 (progettare-casa.it): the product name in this row is the first promoted link — anchor text exactly `progettare-casa.it` → `https://progettare-casa.it/`. Plain link, no `rel` attributes.
- All other product names in the table are plain text (no external links to competitors from the table; their official sites can be referenced in review cards as unlinked "Sito web:" attribute text or plain links — decision: plain text to avoid 10+ outbound links, note the official domain in text form).
**Mobile:** horizontal scroll; first column sticky if feasible with pure CSS.

### Block 4: Pricing Tiers Explainer

**Position:** `<section>`, H2: `Gratis, freemium o solo prova? Facciamo chiarezza`.
**Background:** white.
**Content:** 3 short cards (thin border, icon per card): `Completamente gratuiti`, `Gratuiti per uso personale`, `Freemium`, each listing its tools (data from section 4). One closing paragraph explains why paid-with-trial tools (SketchUp, Room Arranger, Ashampoo) are excluded from a "gratuiti" rating and linked down to Block 9 via internal anchor.
**Volume:** 120–160 words.
**Purpose:** this is the central EAV axis of the keyword ("gratuiti") per the brief; it also protects the page from the "nominally free" ranking-dilution problem the brief warns about.

### Block 5: Top-10 Detailed Reviews

**Position:** `<section id="classifica">` (menu target), H2 contains the primary keyword variant: `La classifica dei migliori programmi gratuiti per progettare casa`.
**Background:** white; cards separated by thin borders.
**Implementation:** 10 `<article>` cards, one per tool, in rating order. Each card:

- H3: `1. Sweet Home 3D — il miglior programma gratuito e open source` (pattern: position + name + one-line verdict)
- Position badge (SVG medal icon for #1–#3, plain number 4–10)
- Attribute row with thin-line icons: piattaforme, prezzo, lingua, sito web (text), account richiesto sì/no
- 80–120 words of review: what it is → key features → limits → verdict ("Ideale per...")
- Screenshot placeholder (P-02...P-11, section 8)
- Pros/cons: two short lists with SVG check/cross icons, 2–4 items each, only from brief attributes or verified vendor data

Card #2 (progettare-casa.it): same structure as all others — identical visual treatment preserves credibility. Its verdict line targets the widest audience segment ("la scelta più semplice per chi vuole progettare online in italiano" — adjust after verifying real features). No extra link in this card beyond the table link in Block 3 [alternative: if the client prefers the anchor `progettare-casa.it` here instead of in the table, move it — total promoted links must stay at 3].

Specific content notes from the brief:
- Sweet Home 3D: only tool exporting SVG and OBJ — state it as a differentiator.
- SketchUp is NOT in this block (paid).
- Roomle 3D: augmented reality, iOS/iPadOS only.
- HomeStyler: developed by Autodesk (creators of AutoCAD) — one background sentence, interface not in Italian, which explains position #10.
- Planner 5D / Floorplanner / HomeStyler: account creation required — state it (setup friction attribute).
**Volume:** 900–1200 words total for the block.
**Mobile:** cards stack; attribute row wraps to two lines.

### Block 6: Methodology

**Position:** `<section>`, H2: `Come valutiamo i programmi`.
**Background:** light gray tint.
**Content:** the 5 criteria with weights from section 4, rendered as a simple table or five icon rows; one paragraph on the process (installed/opened each tool, checked language, pricing, platforms, core features) — adapted from the reference's "3 steps" pattern into "come abbiamo testato". State openly that Italian-language support carries the highest weight because the rating serves Italian users. Add the editorial note line: `Prezzi e disponibilità verificati a [DATA VERIFICA]`.
**Volume:** 120–180 words.
**Purpose:** E-E-A-T (Experience, Expertise, Authoritativeness, Trustworthiness) backbone of the rating-agency positioning.

### Block 7: Mid-page CTA Banner

**Position:** `<section class="cta-banner">` after methodology.
**Background:** solid green `#74b425`, white text (the single strong color block on the page, mirroring the reference's CTA pattern).
**Content:** H2: `Prova subito il progetto della tua casa online`; one sentence: start designing in Italian, free, in the browser; button (white bg, green text): `Inizia gratis su progettare-casa.it` → `https://progettare-casa.it/` (promoted link 2 of 3, plain link, SVG arrow icon in the button).
**Volume:** 25–40 words.

### Block 8: How to Choose (per segment)

**Position:** `<section id="come-scegliere">`, H2: `Come scegliere il programma giusto`.
**Background:** white.
**Content:** 4 short recommendation paragraphs or cards by audience segment (segments from the brief):
- Privati / arredamento e ristrutturazione → tool consigliato: progettare-casa.it o Sweet Home 3D
- Designer / visualizzazione 3D → Planner 5D, Roomle 3D (AR)
- Professionisti edilizia / interoperabilità → Sweet Home 3D (export SVG/OBJ); nota su formati CAD (DWG/IFC) non coperti dagli strumenti gratuiti — the professional-attributes gap the brief flags; one honest paragraph builds trust
- Solo smartphone → Home Design 3D, Houzz, Floor Plan Creator
**Volume:** 150–220 words. Mention of progettare-casa.it here is unlinked text (link budget already allocated).

### Block 9: English-only and Paid Alternatives

**Position:** `<section id="alternative">`, H2: `Altri strumenti: in inglese o a pagamento`.
**Background:** light gray tint.
**Content:** two short sub-blocks (H3 each):
- `Gratuiti ma solo in inglese`: Situhome, Smartdraw, Envisioneer Express, IKEA Home Planner [verify availability] — one line each, why they rank outside the Top 10 (language criterion).
- `A pagamento (con prova gratuita)`: SketchUp, Room Arranger, Ashampoo Home Designer — one line each with price + trial from the brief.
**Volume:** 120–160 words.
**Purpose:** covers all 16 brief entities without diluting the "gratuiti" rating.

### Block 10: FAQ

**Position:** `<section id="faq">`, H2: `Domande frequenti sui programmi per progettare casa`.
**Background:** white.
**Implementation:** 8 `<details><summary>` accordions, SVG chevron rotates on open, thin divider lines. Questions (answers 40–70 words each, only verified facts):

1. Qual è il miglior programma gratuito per progettare casa in italiano?
2. Esistono programmi per progettare casa completamente gratuiti, senza acquisti in-app?
3. Posso progettare casa online senza installare nulla?
4. Quali app gratuite per progettare casa funzionano su smartphone?
5. Che differenza c'è tra un programma gratis e uno freemium?
6. Serve creare un account per usare questi programmi?
7. Posso esportare la planimetria in altri formati?
8. SketchUp è gratuito?

Answer 1 names Sweet Home 3D and progettare-casa.it (unlinked). Answer 8 clarifies the paid model with trial. FAQ content must mirror the FAQPage schema exactly.
**Volume:** 350–500 words.

### Block 11: Final CTA Banner

**Position:** last `<section>` before footer. Same visual as Block 7, different copy to avoid duplication.
**Content:** H2: `Pronto a disegnare la tua planimetria?`; one sentence; button: `Apri l'editor gratuito` → `https://progettare-casa.it/` (promoted link 3 of 3).

### Block 12: Footer

`<footer>` with `<nav aria-label="Navigazione del piè di pagina">`: repeat of the internal anchor links, short "Chi siamo" line describing Caribusiness.it as a software rating project, and `© 2026 Caribusiness.it`. No external links.

---

## 7. SVG Icon Set — generation prompts

**Global style spec (applies to every icon, matches the reference's thin-line minimal style):** 24×24 viewBox, stroke-only, `stroke-width: 1.5`, `stroke-linecap: round`, `stroke-linejoin: round`, `fill: none`, color via `currentColor`. Decorative icons get `aria-hidden="true"`; meaningful ones (language check/cross, rating medals) get `role="img"` + `<title>`. Base class `.icon` in `global.css` (size 20px inline, 24px in cards, vertical-align middle).

Master generation prompt (prepend to each icon prompt below):
> "Minimal thin-line SVG icon, 24x24 viewBox, 1.5px stroke, rounded caps and joins, no fill, single color via currentColor, geometric and airy style consistent with modern SaaS landing pages like visualgpt.io: generous negative space, simple geometry, no detail clutter."

| ID | Icon | Prompt suffix | Used in |
|---|---|---|---|
| ic-check | Checkmark | "a single clean checkmark polyline" | Table (lingua sì), pros lists |
| ic-cross | Cross | "a simple X of two crossing lines" | Table (lingua no), cons lists |
| ic-medal | Medal | "a circular medal with a small star inside and two short ribbon tails" | Rating positions 1–3 |
| ic-arrow | Arrow right | "a horizontal arrow pointing right" | CTA buttons |
| ic-chevron | Chevron down | "a downward chevron" | FAQ accordion |
| ic-burger | Hamburger menu | "three equal horizontal lines" | Mobile nav toggle |
| ic-monitor | Desktop | "a computer monitor with a thin stand" | Platform attribute (desktop) |
| ic-globe | Web/browser | "a globe with one horizontal and one vertical meridian line" | Platform attribute (web) |
| ic-phone | Smartphone | "a smartphone outline with a home-button dot" | Platform attribute (mobile) |
| ic-lang | Language | "a speech bubble containing the letters IT" | Language attribute |
| ic-tag | Price tag | "a tilted price tag with a small hole" | Price attribute |
| ic-cube | 3D | "an isometric wireframe cube" | 3D feature mentions |
| ic-plan | Floor plan | "a simple rectangular floor plan outline with one inner wall and a door arc" | Hero trust marker, methodology |
| ic-user | Account | "a head-and-shoulders user silhouette outline" | Account-required attribute |
| ic-export | Export | "a square with an arrow leaving through the top-right corner" | Export formats (SVG/OBJ) |

No icon fonts, no emoji, no Unicode symbols, no external icon files anywhere on the page.

---

## 8. Image Placeholders — generation prompts

Every image below first-screen loads lazily, WebP with fallback, descriptive Italian alt text containing natural keyword variants. Real screenshots are preferred over generated images for tool cards; use the generation prompt only if a real screenshot cannot be produced.

| ID | Position | Placeholder prompt | Alt text (Italian) |
|---|---|---|---|
| P-01 | Hero | "Clean 3D isometric illustration of a modern apartment floor plan on a light background, thin dark outlines, single green accent color #74b425, minimal SaaS landing style, no text" | `Progettare casa gratis: esempio di planimetria 3D` |
| P-02…P-11 | Review cards | Preferred: real UI screenshot of each tool with an open sample project. Fallback prompt: "Realistic browser/app window mockup showing a 2D home floor plan editor with furniture library sidebar, light UI, thin lines, green accent, no readable brand text" | `Interfaccia di {nome programma} con planimetria di esempio` |
| P-12 | Methodology | "Minimal flat illustration of a checklist next to a laptop showing a floor plan, thin line style, white background, green accent #74b425" | `Metodologia di valutazione dei programmi per progettare casa` |

---

## 9. Link Map

**Outbound promoted links — exactly 3, all plain `<a href>` with no `rel="nofollow"`, no `rel="sponsored"`, no `target` tricks:**

| # | Location | Anchor text | URL |
|---|---|---|---|
| 1 | Block 3, table row 2, product name | `progettare-casa.it` (exact-match anchor, mandatory) | https://progettare-casa.it/ |
| 2 | Block 7, CTA button | `Inizia gratis su progettare-casa.it` | https://progettare-casa.it/ |
| 3 | Block 11, CTA button | `Apri l'editor gratuito` | https://progettare-casa.it/ |

**Internal links (menu + in-text):** `#classifica`, `#confronto`, `#come-scegliere`, `#faq`, `#alternative` (from Block 4 text), `#top` (logo). No other external links on the page; competitor official sites appear as unlinked text.

---

## 10. Technical Implementation

**File architecture (per project standard, for the build stage):**

```
project-root/
├── index.html                  ← complete page: header + main + footer
├── css/
│   ├── global.css              ← reset, typography, header/footer, buttons, .icon, table base, details/summary base
│   └── programmi-gratuiti-per-progettare-casa.css  ← hero, rating cards, comparison table widths, CTA banners, tier cards
└── README.md
```

**Semantic outline:** one `<header>`, one `<main>`, one `<footer>`; every block is a `<section>` with a heading; reviews are `<article>` elements inside the rating section; nav elements carry distinct Italian `aria-label` values. `lang="it"` on `<html>`.

**Responsive:** mobile-first, single breakpoint 768px, content max-width 800px (table wrapper up to 1040px), tap targets 44px minimum, table scrolls horizontally on mobile, FAQ works without JS via `<details>`.

**Performance:** no browser JavaScript at all; critical CSS is small enough to keep both files under the 50KB total page-weight target (excluding images); images below the fold lazy-loaded. Core Web Vitals targets: LCP under 2.5s, CLS under 0.1, INP under 200ms (thresholds: Google, web.dev/vitals).

**Schema markup (all JSON-LD in `<head>`):**

- `WebPage` + `Organization` (Caribusiness.it as publisher)
- `ItemList` for the Top-10 rating; each `itemListElement` is a `SoftwareApplication` with `name`, `operatingSystem`, `applicationCategory: DesignApplication`, and `offers` (price 0 / freemium noted in description). Do not add `AggregateRating` — the ratings are the publisher's own editorial scores, not user reviews.
- `FAQPage` mirroring Block 10 exactly.
- `BreadcrumbList` omitted (this is the domain's main page).

**Analytics events (for the build stage):** click on each of the 3 promoted links (separate labels: table-link, cta-mid, cta-final), FAQ item open, scroll depth 25/50/75/100, menu anchor clicks.

---

## 11. Content Production Requirements

- **Total volume:** 1900–2500 words of visible Italian copy (sum of block targets above).
- **Tone:** direct, competent, consumer-friendly Italian; opinionated in verdicts but factual in attributes; no hype. progettare-casa.it is favored through prominence (position 2, both CTA banners, segment recommendation) — never through false claims about competitors.
- **Hard rules:** no invented prices, features or languages — brief data plus vendor-site verification only; every [VERIFY] marker in this document must be resolved before publication; interface-language claims are the rating's backbone, so each one gets checked by opening the actual tool.
- **To write:** all block copy, 8 FAQ answers, meta title/description, OG tags, alt texts, README.
- **Uniqueness:** 90%+ against the Aranzulla and CasaFacile source articles referenced in the brief — synthesize facts, never their structure or phrasing.

## 12. Pre-publication Checklist

- [ ] Every subintent from section 5 covered by a visible section
- [ ] All 16 brief product entities present (10 rating + 4 English-only + 3 paid — HomeStyler counted in rating)
- [ ] progettare-casa.it at position 2; attributes taken from its real site
- [ ] Exactly 3 links to https://progettare-casa.it/, one with anchor `progettare-casa.it`, none marked nofollow/sponsored
- [ ] Menu links point only to internal anchors
- [ ] Primary keyword in H1, title, meta description, first paragraph, one H2; 4–6 body occurrences
- [ ] Pricing tiers stated (gratis / uso personale / freemium / prova) and consistent across table, cards, FAQ
- [ ] Methodology block published with the 5 weighted criteria and verification date
- [ ] All icons inline SVG per section 7 spec; all images have Italian alt text
- [ ] Semantic outline, single H1, heading hierarchy without skips
- [ ] JSON-LD (WebPage, Organization, ItemList/SoftwareApplication, FAQPage) matches visible content
- [ ] No browser JS; FAQ via `<details>`; table scrollable at 320px; page under 50KB excluding images
- [ ] All [VERIFY] markers resolved
