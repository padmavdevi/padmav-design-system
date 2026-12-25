# PV Design System

The design system behind [padmav.com](https://padmav-website.vercel.app/), the portfolio of a product design leader working on AI in the enterprise.

**Browse it live:** open `index.html` (or the GitHub Pages link for this repo). Every component on that page is rendered from the files here. A switcher previews all seven festival themes.

## What's inside

| File | What it is |
|---|---|
| `index.html` | The browsable reference: foundations, components, patterns, festival themes, content rules |
| `tokens.css` | Colour tokens, festival palettes and the type, spacing, radius, elevation and motion scales |
| `tokens.json` | The same tokens for design tools (Figma Tokens, Style Dictionary) |
| `components.css` | Buttons, tags, cards, endorsement, timeline, metrics, process diagram, nav, footer, PV logo |
| `DESIGN.md` | Principles, foundations, components and patterns in writing |
| `assets/pv-mark.svg` | The PV mark |

## Use it

```html
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Raleway:wght@400;500;600;700&display=swap">
<link rel="stylesheet" href="tokens.css">
<link rel="stylesheet" href="components.css">

<a class="pv-btn pv-btn--primary" href="/contact">Say Hello</a>
```

Add `class="fest-diwali"` (or any festival id) to `<html>`, or to any container, to apply a festival theme.

## How it stays in sync

The live site is the source of truth for colour. Colour tokens, festival palettes and the PV-logo festival symbols in this repo are **generated** from the site's stylesheet by a sync script, so they cannot drift. The type, spacing and radius scales were normalised in v1.0 and are maintained here; the site is moving onto them (see *Adoption* in `index.html`).

## Principles in one breath

Tokens, not values. Form follows role. Content pages in the middle, actions on the right. Readable first. Motion is a guest. Words are verbatim.

## Licence

Code (`*.css`, `*.html`, `*.json`) is MIT licensed. The PV mark, the name "Padmavathi Verroju" and any portrait or personal content are **not** licensed for reuse. See `LICENSE`.
