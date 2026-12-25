# PV Design System · v1.0 (Dec 2026)

Quiet, warm, precise. A sage and cream palette, one typeface, generous space and very few colours doing a lot of work. Content leads; chrome stays out of the way.

---

## 1. Principles

1. **Tokens, not values.** Every colour comes from a token. Festival themes only remap tokens, so components never change when a theme does.
2. **Form follows role.** Tags are pills with no border (not clickable). Outlined buttons are secondary actions. Filled is reserved for the one main action. Cards only hold grouped content.
3. **Content pages in the middle, actions on the right.** The nav keeps pages in a centred pill and actions (Résumé, Say Hello) on the right. The logo is the way home.
4. **Readable first.** Body text is near-black on cream. Labels never go below 12.5px. Phones get 16–17px copy. Contrast is checked, including greyscale print.
5. **Motion is a guest.** Short fades and a 1px hover lift. Festival effects sit behind content, can be paused and switch off under reduced motion.
6. **Words are verbatim.** Quotes are never reworded. Claims must be true and defensible. No serial comma.

## 2. Foundations

### Colour
| Token | Role |
|---|---|
| `--ink` `#1f1f1c` | Headings, names, strong text |
| `--ink-2` `#2b2e27` | Body copy |
| `--muted` `#4e5645` | Secondary text (dates, context) |
| `--sage` `#6b8e5a` / `--accent` | Logo, active nav pill, dots, arrows (not small text) |
| `--sage-deep` `#5a7a49` / `--sage-dark` `#3a4d2e` | Small labels, icons, greeting (≥4.5:1 on cream) |
| `--sage-light` `#c4d4b0` / `--line` | Borders, dividers |
| `--bg` `#fbfbf7` · `--white` `#fdfefb` · `--bg-2` `#dde8ce` | Page, cards, tinted surfaces and tags |
| `--btn` (= `--ink`) | Primary button fill; festivals recolour it |
| `--footer-bg` `#4a3728` · `--footer-text` | Walnut footer |
| `--accent-3` `#d4a017` | Rare highlight |
| `--error` `#e24b4a` | Errors only |

Greens are accents. Never use `--sage` or `--sage-muted` for readable text.

### Typography
One family: **Raleway** (`--font-sans`). Hierarchy from size and weight only.

| Token | Size | Use |
|---|---|---|
| `--text-display` | clamp(32px, 5vw, 72px) | Page and section headlines |
| `--text-2xl` | 48px | Metric numbers |
| `--text-xl` | 32px | Credential figures |
| `--text-lg` | 20px | Sub-heads, roles |
| `--text-base` | 16px | Body |
| `--text-md` | 15px | Card titles, nav name |
| `--text-sm` | 14px | Labels, buttons |
| `--text-xs` | 13px | Captions, meta, pills |
| `--text-2xs` | 12.5px | Smallest allowed |

Weights 400 / 500 / 600 / 700. No light weights on body copy. Labels are sentence case, untracked. Running text near 65 characters.

### Spacing
4px base: `--space-1` 4 · `-2` 8 · `-3` 12 · `-4` 16 · `-6` 24 · `-8` 32 · `-12` 48 · `-16` 64 · `-20` 80. Use `gap` on parents, not margins on children.

### Radius
`--radius-xs` 4px · `--radius-md` 12px · `--radius-lg` 16px (cards) · `--radius-pill` (buttons, tags, nav) · `--radius-round` (logo, avatars, dots).

### Elevation
Rare and tinted: `--shadow-card`, `--shadow-float` (nav pill only). Cards use a border, not a shadow.

### Motion
`--dur-fast` 0.2s (hover, `--lift`) · `--dur-base` 0.25s (fades) · `--dur-page` 0.24s (page enter) · `--ease-out`. Reveals only hide under `@media (scripting: enabled)`. Everything honours `prefers-reduced-motion`.

## 3. Festival themes

`festivals.js` adds `.fest-<id>` to `<html>` during each window. The class remaps ~10 core tokens, adds a PV-logo symbol, shows a greeting under the name and runs a pausable canvas effect behind the content.

| Theme | When | Effect | Logo symbol | Greeting |
|---|---|---|---|---|
| Christmas | 15–30 Dec | Snow + lights | Santa hat | Merry Christmas |
| New Year | 31 Dec–2 Jan | Gold sparkles | Two sparkle stars | Welcome, {year} |
| Pongal | 13–16 Jan | Confetti | Corn cob | Happy Pongal |
| Eid al-Fitr | Lunar, −1/+2 days | Sparkles | Crescent moon | Eid Mubarak |
| Holi | Lunar, ±1 day | Colour confetti | Colour dots | Happy Holi |
| Fall | 22 Sep–30 Nov | Drifting leaves | Maple leaf | Happy fall |
| Diwali | Lunar, ±2 days (overrides Fall) | Sparkles | Diya with flame | Happy Diwali |

Rules: remap tokens only; effects never cross text; a pause control is always present and remembered (WCAG 2.2.2); reduced motion gets colour and symbols only.

## 4. Components

| Component | Class | Site equivalent |
|---|---|---|
| Primary button | `.pv-btn--primary` | `.nav-cta`, `.nav-say-hello` |
| Secondary button | `.pv-btn--secondary` | `.nav-resume`, `.home-nav-resume`, `.connect-links a` |
| Text link | `.pv-link` | `.endorse-all` |
| Tag | `.pv-tag` in `.pv-tags` | `.about-focus-pills li` |
| Process pill | `.pv-process` | `.ap-loop` |
| Label | `.pv-label` | `.about-focus-lbl`, `.approach-label` |
| Card | `.pv-card`, `.pv-card--tint` | `.endorse`, `.about-focus`, `.ap-step`, `.ap-foundation` |
| Endorsement | `.pv-endorse(--featured)` | `.endorse(-featured)` |
| Timeline | `.pv-timeline` | `.journey-list` |
| Metrics | `.pv-stats` | `.about-stats` |
| Credentials | `.pv-creds` | `.worked-with` |
| Process diagram | `.pv-diagram` | `.ap-diagram` |
| Nav | `.pv-nav` | `.nav`, `.home-nav` |
| PV logo | `.pv-mark` | `.nav-logo-circle`, `.home-nav-logo-circle` |
| Footer | `.pv-footer` | `.footer`, `.site-footer` |

Usage notes: one primary button per view; external links open in a new tab and end in ↗; icon-only buttons carry an `aria-label`; endorsements use initials, never other people's photos.

## 5. Patterns

- **Page header:** label left, display headline centre, quiet note right; stacks on phones.
- **Bio with side column:** text column + 300px column of cards; tags under the text without a box; cards follow the text on phones.
- **Section head:** label, headline, optional text link on the right.
- **Hero:** name and role label, two-line positioning headline, one rotating line, portrait with three metric badges.
- **Mobile readability:** ≤600px → body 16–17px, labels ≥12.5px, footer 14px; these rules load last.
- **Résumé:** same palette and type; two layouts from one source: designed and ATS (single column, standard headings, native list bullets so text extracts in order).

## 6. Voice and content

Do: lead with outcomes; "A, B and C" (no serial comma); sentence case; quote word for word with "…" for cuts; name things as people recognise them.
Don't: name client work or confidential projects; claim titles you don't hold; use others' photos without consent; show team sizes that change; uppercase or letter-space labels.

## 7. Adoption

| Area | Status |
|---|---|
| Colour, festival themes, logo symbols | In sync with the site (generated) |
| Type scale (9 steps vs 18 one-off sizes on the site) | To adopt |
| Spacing scale | To adopt |
| Radius tokens | To adopt |
| Single font token (`--font-sans` vs three Raleway aliases) | To adopt |
