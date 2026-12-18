<p align="center">
  <img src="assets/logo/social-report-logo-wordmark.png" alt="The Social Report" width="360">
</p>

<p align="center"><b>Independent reporting on modern business, local markets, and the real numbers behind the hustle.</b><br>
Stories. Data. Strategic teardowns.</p>

# The Social Report TV — Design System

The brand rules for **The Social Report TV**, an independent business and
local-markets journalism channel. Use this repo as the single source of
truth for anything carrying the name: YouTube graphics and thumbnails,
Instagram posts, the website, documents and pitch decks.

The full spec lives in **[`design-system.md`](design-system.md)**. This
page is the quick reference.

## What's in this repo

| File | What it is |
|---|---|
| [`design-system.md`](design-system.md) | The full spec: logo rules, palette, contrast rules, typography, layout, motion, editorial labels and components |
| [`tokens.json`](tokens.json) | Every token (colour, type, spacing, radius, shadow) with light and dark values and a usage note. The source of truth |
| [`tokens.css`](tokens.css) | The same tokens as CSS variables, plus ready-made type classes |
| [`assets/logo/`](assets/logo/) | Logo files: original square, cropped wordmark, transparent black, reversed white and an avatar |
| [`components/`](components/) | On-screen and web components, each with rules (`README.md`) and a browser preview (`preview.html`) |

## Logo

<p>
  <img src="assets/logo/social-report-logo-black.png" alt="Logo on light" width="240">
</p>

A red **● LIVE** badge over **THE SOCIAL** (heavy) and **REPORT** (thin).

| File | Use it for |
|---|---|
| `social-report-logo-square.png` | The original master (1079×1079). Profile pictures, end cards, square posts |
| `social-report-logo-wordmark.png` | Documents, emails, slides on white |
| `social-report-logo-black.png` | Transparent. Over white, ice or light photos |
| `social-report-logo-white.png` | Transparent, reversed. Over charcoal and video |
| `social-report-avatar.png` | YouTube, Instagram and Gmail avatars (circle-safe) |

- Never recolour, retype, stretch or rearrange it.
- Leave clear space at least the height of the LIVE badge on every side.
- Minimum width is 120px on screen.
- **The red belongs to the logo only.** It's never a UI, chart or text colour.

## Colours

| Role | Name | Hex |
|---|---|---|
| The one accent | Signal Green `primary` | `#23CE6B` |
| Dark ground, text on white | Charcoal `brand-dark-900` | `#272D2D` |
| Light ground | White `canvas` | `#FFFFFF` |
| Soft panels, text on charcoal | Ice `canvas-soft` | `#EDF5FC` |
| Chart comparison, muted labels on dark | Mauve `wash-mauve` | `#A39BA8` |
| Chart context, hairlines | Blue-grey `wash-blue` | `#B8C5D6` |
| Captions, sources on white | `ink-secondary` | `#65646A` |
| Green text and links on white | `primary-press` | `#0E542C` |
| Logo badge only | `logo-live-red` | `#F7292E` |

Charcoal and white carry the frame. Green appears **once per frame**:
the key number, the bar that matters, the lower-third tick.

Two themes: **light** for web, documents and carousels, and **dark**
(charcoal ground) for on-screen video graphics.

## Contrast: the rules that matter

- **On a green fill, text is charcoal** (6.7:1). Never white (2.1:1, fails).
- **Green text only on charcoal.** On white, use `primary-press` `#0E542C` (9.0:1).
- **Mauve is for dark grounds.** On white it's 2.7:1: rules and large text only.

The full table is in [`design-system.md`](design-system.md#3-contrast-rules-wcag-aa).

## Typography

**Inter** (Google Fonts) for everything; **Söhne** where licensed.

| Style | Weight | Notes |
|---|---|---|
| Headlines, display | 300 | Thin, negative tracking (-0.6 to -4px) |
| Names, buttons, labels | 400 | |
| Every number | 300–400 | Tabular figures (`tnum`) always |

Video sizes for 1920×1080: headline 96px, chapter 64px, big stat 160px,
lower third 44 / 28px, source line 22px (never smaller). Keep a 96px
title-safe margin.

## CSS tokens

Load Inter and `tokens.css`:

```html
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500&display=swap">
<link rel="stylesheet" href="tokens.css">
```

Or paste the core palette into any project:

```css
:root {
  --tsr-green: #23CE6B;
  --tsr-green-press: #0E542C; /* green text on white */
  --tsr-charcoal: #272D2D;
  --tsr-ice: #EDF5FC;
  --tsr-mauve: #A39BA8;
  --tsr-blue-grey: #B8C5D6;
  --tsr-ink-secondary: #65646A;
  --tsr-white: #FFFFFF;
  --tsr-font: "Inter", system-ui, sans-serif;
}

body {
  font-family: var(--tsr-font);
  font-weight: 300;
  font-feature-settings: "ss01";
  color: var(--tsr-charcoal);
}

.tsr-button {
  background: var(--tsr-green);
  color: var(--tsr-charcoal); /* not white: white on green fails contrast */
  font: 400 16px/1 var(--tsr-font);
  padding: 8px 16px;
  border-radius: 9999px;
}
```

In `tokens.css`, add `data-theme="dark"` to any container to switch it to
the on-screen video theme.

## The five rules

1. **Green once per frame.**
2. **Every number has a SOURCE line.**
3. **Label the claim:** WHAT WE KNOW, WHAT WE THINK, WHAT WE DON'T KNOW.
4. **Full sentences, sentence case.** No fake urgency, no red "breaking" bars.
5. **Never retype the logo.** Use the files in `assets/logo/`.

## Using it elsewhere

- **Video editors** (Premiere, DaVinci, CapCut, After Effects): use the hex
  values and video type sizes above.
- **Canva and Figma:** add the colours and Inter as a brand kit; drop in
  the logo files.
- **Claude or other AI tools:** point them at this repo, or paste
  `design-system.md`, and ask them to follow The Social Report TV design
  system. That works for episode graphics, thumbnails, carousels, decks
  and Remotion videos.

## Contributing

Change `tokens.json` first, then update `tokens.css` to match, and
`design-system.md` if a rule changes. Keep commit messages plain: "Add SVG
logo", "Darken ink-secondary for contrast".

## Contact

**The Social Report TV**
[contactthesocialreport@gmail.com](mailto:contactthesocialreport@gmail.com)

© The Social Report TV. All rights reserved. The logo and brand assets may
not be used to represent other channels or products.
