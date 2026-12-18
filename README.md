<p align="center">
  <img src="assets/logo/social-report-logo-wordmark.png" alt="The Social Report" width="360">
</p>

<p align="center"><b>Independent reporting on modern business, local markets, and the real numbers behind the hustle.</b><br>
Stories. Data. Strategic teardowns.</p>

---

# The Social Report TV — Design System

This repo is the single source of truth for how The Social Report TV looks: on YouTube, in on-screen graphics, on Instagram, on the website and in any document that carries the name. If something is built for the channel, it takes its colours, type, spacing and components from here.

**The look in one line:** a calm charcoal ground, a muted mauve-to-ice-blue neutral range, thin type with tight tracking, and one accent, **Signal Green**, kept for the thing the viewer should look at.

## What's inside

```
├── README.md              ← you are here
├── docs/
│   └── brand-book.md      ← full guidelines: voice, colour, type, layout, motion, logo, accessibility
├── tokens.json            ← every token, with a usage note (source of truth)
├── tokens.css             ← the same tokens as CSS variables + type classes, ready to import
├── assets/
│   └── logo/              ← official logo files (square + cropped wordmark)
└── components/
    ├── LowerThird/        ← name + role bar for people on screen
    ├── ChapterCard/       ← full-frame card that opens each act
    ├── DataCallout/       ← the one big number, with context and source
    ├── ComparisonBars/    ← 2–3 bar comparison chart
    ├── EditorialLabel/    ← WHAT WE KNOW / THINK / DON'T KNOW
    ├── SourceLine/        ← attribution under every figure
    ├── Button/            ← web pill buttons
    └── Cover/             ← the system's cover graphic
```

Each component folder has a `README.md` (what it's for, what to supply, the rules) and a `preview.html` you can open in a browser.

## Quick start

### On a website or web app

Copy `tokens.css` into your project and load Inter:

```html
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500&display=swap">
<link rel="stylesheet" href="tokens.css">
```

```css
body {
  font-family: var(--font-sans);
  font-feature-settings: "ss01";
  background: var(--canvas);
  color: var(--ink);
}
```

For on-screen graphics or dark pages, switch the theme on any container:

```html
<section data-theme="dark"> … </section>
```

Type styles are ready-made classes: `video-headline`, `video-chapter`, `video-hero-number`, `video-lower-name`, `video-lower-title`, `video-source`, `display-xxl` … `body-md`, `body-tabular`, `caption`.

### In video editing (Premiere, DaVinci, CapCut, After Effects)

Use the hex values below and the **Video (1920×1080)** type sizes. Keep text inside a 96px title-safe margin.

### In Canva, Figma or with AI tools

Point the tool at `tokens.json` or paste the palette below. Tell Claude or any AI tool to "use the Social Report TV design system in this repo" and have it read `docs/brand-book.md` first.

## Colour

| Token | Hex | Use |
|---|---|---|
| `primary` (Signal Green) | `#23CE6B` | The one accent: key number, highlight bar, lower-third tick, one button |
| `brand-dark-900` (Charcoal) | `#272D2D` | Lower thirds, chapter cards, video ground, body text on white |
| `wash-mauve` | `#A39BA8` | Comparison series in charts, muted labels on charcoal |
| `wash-blue` | `#B8C5D6` | Context bars, hairlines, DON'T KNOW label |
| `canvas-soft` (Ice) | `#EDF5FC` | Soft panels, text on charcoal |
| `ink-secondary` | `#65646A` | Captions and source lines on white |
| `primary-press` | `#0E542C` | Green text and links on white |
| `on-primary` | `#272D2D` | Text on a green fill (never white) |
| `logo-live-red` | `#F02D2E` | Inside the logo only |

Every token, with light and dark values and a usage note, is in `tokens.json`.

## Type

- **Inter** (free, Google Fonts) is the working face; **Söhne** where licensed.
- Weight **300** for headlines and display, **400** for names, buttons and labels.
- Negative tracking on large sizes, `ss01` on everywhere, **tabular figures (`tnum`) on every number**.

| Style | Size | Where |
|---|---|---|
| `video-hero-number` | 160px | The single big stat on screen |
| `video-headline` | 96px | Title cards |
| `video-chapter` | 64px | Chapter cards |
| `video-lower-name` / `-title` | 44 / 28px | Lower thirds |
| `video-source` | 22px | Source lines (never smaller) |

## The five rules

1. **Green once per frame.** If everything is highlighted, nothing is.
2. **Every number has a SOURCE line.**
3. **Label the claim:** WHAT WE KNOW, WHAT WE THINK, WHAT WE DON'T KNOW.
4. **Sentence case, full sentences.** No fragments, no fake urgency, no red "breaking" bars.
5. **Never retype the logo.** Use the files in `assets/logo/`.

## Logo

| File | Use |
|---|---|
| `assets/logo/social-report-logo-square.png` | Profile pictures, end cards (1080×1080) |
| `assets/logo/social-report-logo-wordmark.png` | Thumbnails, corners, documents |

Keep clear space at least the height of the LIVE badge on every side and a minimum width of 120px. Place it on white or ice; on charcoal, set it on a white panel. A vector master and a reversed version are on the to-do list.

## Also available

A browsable version of this system, with live previews, lives in Claude as the **The Social Report TV** design system, so Claude-made slides, designs and pages pick it up automatically.

## Contributing

Change `tokens.json` first, then regenerate or edit `tokens.css` to match, and update `docs/brand-book.md` if a rule changes. Keep commit messages plain: "Add reversed logo", "Darken ink-secondary for contrast".

## Contact

**The Social Report TV**
contactthesocialreport@gmail.com

© The Social Report TV. All rights reserved. The logo and brand assets may not be used to represent other channels or products.
