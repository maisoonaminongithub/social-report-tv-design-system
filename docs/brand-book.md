# The Social Report TV

Independent reporting on modern business, local markets, and the real numbers behind the hustle. This is the channel's master visual system: every graphic, lower-third, chart, title card, thumbnail and web surface takes its colours, type and spacing from here.

The look is calm and editorial: a charcoal ground, a muted mauve-to-ice-blue neutral range, thin type with tight tracking, and one accent, **Signal Green** (`primary`), kept for the thing the viewer should look at. It should read like an analyst's notebook, not a newsroom alarm.

## Content fundamentals

The visuals follow the host's voice: smart but accessible, data-driven but human, curious rather than cynical.

- **One idea per graphic.** A graphic adds information the narration can't carry alone: a comparison, a trend, a document, a map. If it only repeats the sentence, cut it.
- **Sentence case, full sentences on screen.** "Revenue rose 20%, but costs rose faster." Not "REVENUE UP. COSTS UP." The only all-caps text is the small `micro-cap` eyebrow and the editorial labels.
- **Every number has a source.** Any figure on screen carries a SOURCE line in `video-source` / `ink-secondary`: publisher, document, year.
- **Show what kind of claim it is.** Use the editorial labels — WHAT WE KNOW, WHAT WE THINK, WHAT WE DON'T KNOW — so analysis never passes for fact.
- **No fake urgency.** No red flashes, siren colours, shaking type or "BREAKING" bars.

## Visual foundations

### Colour

- **Grounds:** `canvas` (white on web, charcoal for video), `canvas-soft` for soft panels, `brand-dark-900` for lower-thirds and chapter cards in either theme.
- **Text:** `ink` for primary text, `ink-secondary` for captions and sources, `on-dark` on charcoal. `ink-mute` (mauve) only on charcoal or at 24px and up on white.
- **Accent:** `primary` appears once per frame: the key number, the bar that matters, the lower-third tick. Text on a green fill is `on-primary` (charcoal), never white. Green text on white uses `primary-press` / `link`, because Signal Green fails contrast there.
- **Charts:** the focus series is `primary`, the comparison is `wash-mauve`, context bars are `wash-blue`, axes and gridlines are `hairline`. Never more than three series colours.
- **Tonal wash:** charcoal → `wash-mauve` → `wash-blue` → `canvas-soft`, as soft horizontal bands. Use it behind the channel ident, end cards and the website hero. Green is never a wash stop.

### Type

- Family: **Söhne** when licensed; **Inter** (free on Google Fonts) is the working face. Turn on `font-feature-settings: "ss01"` everywhere.
- **Thin is the brand.** Display and headline styles are weight 300 with negative tracking. Only names, buttons and labels go to 400.
- **Tabular figures for every number** (`font-feature-settings: "tnum"`), so figures line up in tables and counting-up animations don't jitter.
- Video styles are sized for 1920×1080: `video-headline` 96px for title cards, `video-chapter` 64px, `video-hero-number` 160px for the one big stat, `video-lower-name` 44px / `video-lower-title` 28px, `video-source` 22px.

### Layout and motion

- 8px base grid (`space-*`). On video keep a 96px title-safe margin at 1080p.
- Corners come from `radius-*`: 12px panels, 4px bars, pills only for buttons and tags.
- Depth comes from tone (charcoal over ice), not shadows. `shadow-2` is only for documents and screenshots composited into B-roll.
- Motion is calm: fades and short slides of 200–300ms with an ease-out. Numbers count up only when the count itself is the point.

### Editorial labels

| Label | Fill | Text |
|---|---|---|
| WHAT WE KNOW | `primary` | `on-primary` |
| WHAT WE THINK | `wash-mauve` | `ink` charcoal |
| WHAT WE DON'T KNOW | outline `hairline`, no fill | `ink-secondary` |

The three differ in lightness and fill, not hue alone, so they stay distinct in greyscale.

## Logo, iconography and imagery

### Logo

The logo is a stacked wordmark: a red **LIVE** badge, **THE SOCIAL** in a heavy geometric sans and **REPORT** in a thin weight of the same face, all in black on white. Use the files as they are; never retype the logo in Inter.

- `assets/logo/social-report-logo-square.png`: 1080×1080, for profile pictures and end cards.
- `assets/logo/social-report-logo-wordmark.png`: cropped wordmark for lower corners, thumbnails and documents.
- Clear space on every side at least the height of the LIVE badge. Minimum width 120px on screen.
- Place it on white or `canvas-soft`. On charcoal, put it on a white panel; there is no reversed version yet.
- The badge red (`logo-live-red`) belongs to the logo only. It is never a UI, chart or text colour.

### Icons

Icons, when needed, are thin single-stroke outlines (1.5px) in `ink` or `on-dark`. Photography and B-roll should be documentary: real storefronts, streets, documents and people at work; no stock handshakes or glowing city graphs.

## Components

On-screen and web pieces live under Components: Lower third, Chapter card, Data callout, Comparison bars, Editorial label, Source line and Button. Each one notes what you need to supply.

## Accessibility notes

- `primary` text passes only on charcoal (6.7:1). On white use `primary-press`.
- `ink-mute` on white is 2.7:1: large text or non-text only.
- Every text token is checked at 4.5:1 on the ground named in its usage note.

## Gaps

- The logo exists only as a black-on-white PNG. A vector (SVG) master and a reversed white version for charcoal grounds are still needed.
- The logo's face (a geometric sans, close to Poppins) differs from the system's Inter; keep it inside the logo only.
- Söhne is proprietary and not loaded here; previews render in Inter.
- Thumbnail layouts and the Instagram carousel template still need to move onto this system; the carousel skill currently uses an older cream and orange-red look.

## Contact

The Social Report TV · contactthesocialreport@gmail.com
