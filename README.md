# Caribusiness.it — programmi gratuiti per progettare casa

Static website for the software rating agency Caribusiness.it (Forlì, Italy). Main page targets the keyword "programmi gratuiti per progettare casa" and promotes https://progettare-casa.it/ (position #2 in the rating, 3 outbound links total).

## Structure

```
caribusiness/
├── index.html            Main rating page (Top-10, comparison table, methodology, FAQ)
├── chi-siamo.html        About us
├── contatti.html         Contacts (Forlì address, form, map)
├── privacy-policy.html   GDPR privacy policy (noindex)
├── css/
│   ├── global.css        Reset, tokens, header/footer, buttons, table, accordion
│   ├── programmi-gratuiti-per-progettare-casa.css
│   ├── contatti.css
│   └── chi-siamo.css
└── images/               (to be added — see prompts below)
```

No browser JavaScript anywhere: mobile nav is a CSS checkbox, FAQ uses `<details>/<summary>`.

## Image placeholders to generate

| File | Prompt | Alt (already in HTML) |
|---|---|---|
| images/hero-planimetria-3d.webp (800×450) | Clean 3D isometric illustration of a modern apartment floor plan on a light background, thin dark outlines, single green accent #74b425, minimal SaaS landing style, no text | Progettare casa gratis: esempio di planimetria 3D |
| images/screenshot-sweet-home-3d.webp (760×428) | Real UI screenshot of Sweet Home 3D with an open sample project (preferred) | Interfaccia di Sweet Home 3D con planimetria di esempio |
| images/screenshot-progettare-casa.webp (760×428) | Real UI screenshot of progettare-casa.it editor | Interfaccia di Progettare-Casa con planimetria di esempio |
| images/screenshot-planner-5d.webp (760×428) | Real UI screenshot of Planner 5D | Interfaccia di Planner 5D con planimetria di esempio |
| images/metodologia-valutazione.webp (760×380) | Minimal flat illustration of a checklist next to a laptop showing a floor plan, thin line style, white background, green accent #74b425 | Metodologia di valutazione dei programmi per progettare casa |

## Promoted links (exactly 3, no nofollow/sponsored)

1. Comparison table row 2 — anchor `progettare-casa.it`
2. Mid-page CTA — `Inizia gratis su progettare-casa.it`
3. Final CTA — `Apri l'editor gratuito`

## Editorial notes

- Prices/availability verified July 2026 (stated in methodology block); IKEA Home Planner availability flagged for re-check.
- DreamPlan and HomeStyler marked without Italian UI; all other rated tools have Italian UI.
- Contact details (address, phone, VAT, team names) are invented placeholders for the Forlì-based brand.
