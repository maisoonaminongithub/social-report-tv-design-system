# The Social Report TV — Design System

The full spec for **The Social Report TV**, an independent business and
local-markets journalism channel. It covers the logo, palette, contrast
rules, typography, layout, motion, on-screen components and editorial
labels. The [README](README.md) is the quick reference; this file is the
authority when the two disagree.

The look is calm and editorial: a charcoal ground, a muted
mauve-to-ice-blue neutral range, thin type with tight tracking, and one
accent, **Signal Green**, kept for the thing the viewer should look at.
It should read like an analyst's notebook, not a newsroom alarm.

---

## 1. Logo

The logo is a stacked wordmark with three parts:

- a red **● LIVE** badge,
- **THE SOCIAL** in a heavy geometric sans,
- **REPORT** in a thin weight of the same face.

On white it is black type with the red badge. The face is close to
Poppins (Bold and Light). It is part of the mark only: never retype the
logo, and never use that face elsewhere in the system.

### Files

All files are in [`assets/logo/`](assets/logo/).

| File | Size | Background | Use for |
|---|---|---|---|
| `social-report-logo-square.png` | 1079×1079 | White | The original master. Profile pictures, end cards, square posts |
| `social-report-logo-wordmark.png` | 613×287 | White | Cropped wordmark for documents, emails, slides |
| `social-report-logo-black.png` | 563×236 | Transparent | Black type over white, ice or light photography |
| `social-report-logo-white.png` | 563×236 | Transparent | Reversed type (`#EDF5FC`) over charcoal, video and dark thumbnails |
| `social-report-avatar.png` | 1024×1024 | White | YouTube, Instagram and Gmail avatars; the wordmark is sized to survive a circle crop |

The transparent and reversed versions were cut from the original PNG. The
LIVE badge keeps its red and its white lettering in every version.

### Usage rules

- **Never recolour** the wordmark or the badge. Black or `#EDF5FC` type
  only, and the badge always red.
- **Never retype, stretch or rearrange** it. Don't separate the badge
  from the wordmark or swap the weights of THE SOCIAL and REPORT.
- **Clear space:** at least the height of the LIVE badge on every side.
- **Minimum size:** 120px wide on screen. Below that, use the badge-free
  avatar crop rather than shrinking the wordmark further.
- **Backgrounds:** black logo on white or `canvas-soft`; white logo on
  `brand-dark-900` charcoal. Over busy footage, put it on a charcoal or
  white panel.
- **The red stays in the logo.** `logo-live-red` (`#F7292E`) is never a
  UI, chart, button or text colour. The channel's accent is Signal Green.
- **Video placement:** end cards and the channel ident. During an episode
  the lower third carries the name; the logo doesn't sit in a corner.

---

## 2. Colour palette

| Role | Token | Hex | Use for |
|---|---|---|---|
| Accent | `primary` (Signal Green) | `#23CE6B` | The one thing to look at: the key number, the highlight bar, the lower-third tick, one button per screen |
| Dark ground | `brand-dark-900` (Charcoal) | `#272D2D` | Video grounds, lower thirds, chapter cards, body text on white |
| Light ground | `canvas` | `#FFFFFF` | Web pages, documents |
| Soft ground | `canvas-soft` (Ice) | `#EDF5FC` | Soft panels and chart backgrounds; text on charcoal |
| Neutral | `wash-mauve` | `#A39BA8` | Comparison series in charts; muted labels on charcoal |
| Neutral | `wash-blue` | `#B8C5D6` | Context bars, hairlines, the DON'T KNOW label |
| Text | `ink-secondary` | `#65646A` | Captions and source lines on white |
| Green text | `primary-press` | `#0E542C` | Links and green emphasis on white |
| Green variants | `primary-deep` / `primary-soft` / `primary-subdued` | `#188D49` / `#5AE394` / `#D0F7E1` | Hover; chart highlight on dark; pale tag fill |
| Logo only | `logo-live-red` | `#F7292E` | The LIVE badge. Nowhere else |

**Proportions:** charcoal and white or ice carry the frame, the mauve and
blue neutrals do the quiet work, and green appears **once per frame**.

**Two themes**, both in `tokens.json`:

- **Light** for the web, documents and carousels: white ground, charcoal text.
- **Dark** for on-screen video graphics: charcoal ground, ice text.

### Tonal wash

Charcoal → mauve → blue-grey → ice, as soft horizontal bands. Use it
behind the channel ident, end cards and the website hero. Green is never
a wash stop.

### Charts

- Focus series: `primary`. Comparison: `wash-mauve`. Context: `wash-blue`.
- Axes and gridlines: `hairline` (`#B8C5D6` on light, `#65646A` on dark).
- Never more than three series colours. Label values directly; no legends.

---

## 3. Contrast rules (WCAG AA)

Signal Green is bright. It works as a fill and as text on charcoal, but
it fails as text on white and can't carry white text.

| Pairing | Ratio | Status | Use |
|---|---|---|---|
| Charcoal `#272D2D` on White | 14.0:1 | Pass | Headlines, body copy |
| Ice `#EDF5FC` on Charcoal | 12.7:1 | Pass | Text on video graphics |
| **Charcoal on Green `#23CE6B`** | **6.7:1** | **Pass** | **Buttons, KNOW label, anything on a green fill** |
| Green `#23CE6B` on Charcoal | 6.7:1 | Pass | The hero number, green text on dark |
| Green Soft `#5AE394` on Charcoal | 8.6:1 | Pass | Lighter green text on dark |
| Green Press `#0E542C` on White | 9.0:1 | Pass | Green text and links on white |
| Green Press on Green Subdued `#D0F7E1` | 7.8:1 | Pass | Tags on white pages |
| Ink Secondary `#65646A` on White | 5.9:1 | Pass | Captions, source lines |
| Mauve `#A39BA8` on Charcoal | 5.2:1 | Pass | Roles in lower thirds, source lines on dark |
| Charcoal on Mauve | 5.2:1 | Pass | THINK label |
| White on Green | 2.1:1 | **Fail** | Never. Use charcoal text on green |
| Green on White (as text) | 2.1:1 | **Fail** | Graphics and fills only |
| Green Deep `#188D49` on White | 4.2:1 | **Fail** for body | 24px+ text and graphics only |
| Mauve on White | 2.7:1 | **Fail** | Rules, gridlines, 24px+ display text only |

AA needs 4.5:1 for normal text and 3:1 for large text (24px+) and
graphics.

---

## 4. Typography

**Inter** (free, Google Fonts) is the working face. **Söhne** replaces it
where licensed. Turn on `font-feature-settings: "ss01"` everywhere.

- **Thin is the brand.** Headlines and display sizes are weight **300**
  with negative tracking. Names, buttons and labels use **400**; small
  all-caps labels may use **500**.
- **Tabular figures on every number** (`"tnum"`), so figures line up and
  count-ups don't jitter.
- **Sentence case.** All caps only for the small eyebrow and the
  editorial labels.

### Video (1920×1080)

| Style | Size / weight | Tracking | Where |
|---|---|---|---|
| `video-hero-number` | 160px / 300 | -4px | The single big stat |
| `video-headline` | 96px / 300 | -2.4px | Title cards |
| `video-chapter` | 64px / 300 | -1.4px | Chapter cards |
| `video-lower-name` | 44px / 400 | -0.6px | Lower-third name |
| `video-lower-title` | 28px / 300 | 0 | Lower-third role |
| `video-source` | 22px / 400 | 0 | Source lines. Never smaller |

### Web and documents

| Style | Size / weight | Tracking |
|---|---|---|
| `display-xxl` | 56px / 300 | -1.4px |
| `display-xl` | 48px / 300 | -0.96px |
| `display-lg` | 32px / 300 | -0.64px |
| `display-md` | 26px / 300 | -0.26px |
| `heading-lg` / `-md` / `-sm` | 22 / 20 / 18px, 300 | -0.22px to 0 |
| `body-lg` / `body-md` | 16 / 15px, 300 | 0 |
| `body-tabular` | 14px / 300, `tnum` | -0.42px |
| `caption` | 13px / 400, `tnum` | -0.39px |
| `micro-cap` | 10px / 400, all caps | 0.1px |

---

## 5. Layout, shape and motion

- **8px grid** (`space-xxs` 2 … `space-huge` 64).
- **Video title-safe margin:** 96px at 1080p. Nothing important outside it.
- **Corners:** 12px panels and cards, 4px bars and lower thirds, pills
  only for buttons and tags.
- **Depth comes from tone**, charcoal over ice, not shadows. `shadow-2`
  is only for documents and screenshots composited into B-roll.
- **Motion is calm:** fades and short slides of 200–300ms, ease-out.
  Numbers count up only when the count itself is the point. No shakes,
  flashes or zoom punches.

---

## 6. Editorial voice on screen

Graphics follow the host's voice: smart but accessible, data-driven but
human, curious rather than cynical.

1. **One idea per graphic.** If it only repeats the narration, cut it.
2. **Green once per frame.**
3. **Every number has a SOURCE line:** publisher, document, year.
4. **Label the claim** so analysis never passes for fact.
5. **Full sentences, sentence case.** "Revenue rose 20%, but costs rose
   faster." Not "REVENUE UP. COSTS UP."
6. **No fake urgency.** No red flashes, sirens or "BREAKING" bars.

### Editorial labels

| Label | Fill | Text |
|---|---|---|
| WHAT WE KNOW | `primary` | charcoal |
| WHAT WE THINK | `wash-mauve` | charcoal |
| WHAT WE DON'T KNOW | none, 1px `hairline` outline | `ink-secondary` |

They differ in fill and lightness, not hue alone, so they still read in
greyscale.

---

## 7. Components

Each folder in [`components/`](components/) has a `README.md` with the
rules and a `preview.html` you can open in a browser.

| Component | What it is |
|---|---|
| Lower third | Charcoal bar, green tick, name and role |
| Chapter card | Full-frame card that opens each act |
| Data callout | The one big number, a sentence of context, the source |
| Comparison bars | 2–3 bar chart: focus green, comparison mauve, context blue |
| Editorial label | KNOW / THINK / DON'T KNOW |
| Source line | Attribution under every figure |
| Button | Web pill buttons |

---

## 8. Imagery and icons

- **B-roll and photography:** documentary. Real storefronts, streets,
  documents and people at work. No stock handshakes or glowing city
  graphs.
- **Icons:** thin single-stroke outlines (1.5px) in charcoal or ice.

---

## 9. Known gaps

- The logo exists only as PNG. A vector (SVG) master would let it scale
  for print and large screens.
- Söhne is proprietary and not included; everything renders in Inter.
- Thumbnail templates still need to be built on this system.
- The Instagram carousel skill still uses an older cream and orange-red
  look and should move onto these tokens.

---

## Contact

**The Social Report TV**
[contactthesocialreport@gmail.com](mailto:contactthesocialreport@gmail.com)
