# SAGA visual identity

Version **1.1**, December 2026, "matches the app screens". Source: Figma file `saga-devfest`, page *visual identity*. Logo files: [`logo/`](logo/). Fonts: [`fonts/`](fonts/).

> **v1.1 changes from v1.0:** the accent is now **Green `#00D084`** (was Red `#870C0C`). The palette is now Ink, Graphite, Slate, Mist, Snow, White, Green, plus Alert red for clinical risk only. Glass surfaces and a UI type scale are added.

SAGA is hospital management for a network of hospitals. Every hospital runs its own complete system. The network lets them support each other and share patient records.

## The mark

Four tiles and the space between them. Construction on a 100-unit square: two 44-unit tiles per side, 12-unit gap. Outer corner radius 22 (R22), hub corner radius 12 (r12), other corners 5.

| Element | Meaning |
|---|---|
| Four tiles | Four hospitals. Each tile is a node that runs on its own, with its own patients, staff and equipment |
| The gaps | The network. The space between the tiles draws the medical cross: care lives in the connections |
| The green tile (top right) | Your hospital. SAGA is local-first: the node you work in comes first and keeps working when the network is down |
| The hub | Where the gaps meet, the inner corners open up. This is where nodes exchange records |

## Logo versions

| Version | Use | File |
|---|---|---|
| Primary, full colour (Ink tiles + green tile) | Product and print on White or Snow | `logo/saga-logo-color.svg`, `saga-mark-color.svg`, `saga-logo-stacked-color.svg` |
| On Ink (white tiles + green tile, white wordmark) | Dark mode, slides | `logo/saga-logo-on-ink.svg`, `saga-mark-on-ink.svg`, `saga-logo-stacked-on-ink.svg` |
| On Green (Ink logo) | Splash screen, merchandise, event signage | `logo/saga-logo-ink.svg` |
| One colour Ink | Stamps, printed forms, fax, wristbands, single-ink print | `logo/saga-logo-ink.svg`, `saga-mark-ink.svg`, `saga-logo-stacked-ink.svg` |
| All white | Photos and dark grounds where green is not allowed | `logo/saga-logo-white.svg`, `saga-mark-white.svg`, `saga-logo-stacked-white.svg` |
| App icon | White tiles and a green local tile on Ink, rounded square. 112, 56 and 32 px | `logo/saga-app-icon.svg`, `saga-app-icon.png` |
| Avatar | Same as app icon, square (GitHub org) | `logo/saga-avatar.svg`, `saga-avatar.png` |

## Space and size

- Clear space: one tile (x = 44% of the mark's height) on every side. No text, edges or other logos inside.
- Smallest mark: 16 px (favicons, tabs, table rows). Smallest full logo: 96 px wide; below that use the mark alone.

## Misuse

- Don't put the full-colour logo on Green: the local tile disappears. Use the Ink logo.
- Don't close the gaps: no network, no cross, no hub.
- Don't recolour or move tiles. Only one tile is green, always top right.

## Colour

Mostly light neutrals. **Green marks one thing per screen.** One green: no shades, no tints.

| Token | Hex | Use |
|---|---|---|
| Green | `#00D084` | The only accent. Logo tile, primary action, active and healthy states. Ink text on it; never green text |
| Ink | `#16181F` | Text, icons and logo tiles. Dark-mode background |
| Graphite | `#2F3032` | Secondary text and labels |
| Slate | `#707072` | Meta text, neutral states |
| Mist | `#E4E4E4` | Borders and dividers. Inputs use `#D8D8D8` |
| Snow | `#F8F8F8` | Muted surfaces: table headers, canvases, the record paper area |
| White | `#FFFFFF` | Page, cards, tables |
| Alert red | `#C10007` | Clinical alerts only: allergies, critical patients, blood shortage. Always with an icon or label |

Share of a typical screen: White 64 · Snow 14 · Ink 10 · Mist 6 · Green 4 · Slate 2.

| Text on ground | Contrast | WCAG | Use |
|---|---|---|---|
| Ink on White | 17.7:1 | AAA | Body text, titles, values |
| Ink on Snow | 16.7:1 | AAA | Text in table headers and canvases |
| Graphite on White | 13.2:1 | AAA | Secondary text and labels |
| Ink on Green | 8.7:1 | AAA | Primary buttons, green chips, selected counts |
| Snow on Ink | 16.7:1 | AAA | Text in dark mode |
| Slate on White | 4.9:1 | AA | Meta text |
| Mist on White | 1.3:1 | — | Dividers and card borders, never text |
| White on Green | 2.0:1 | Never | Too low for text. Put Ink on Green |

**Brand green is not a status colour and brand colours are not alert colours.** Red means a patient is at risk and nothing else.

## Status

One green, neutrals for the rest. Status is a dot plus a label, never colour alone.

| Status | Dot | Used for |
|---|---|---|
| Healthy or active | Green | Online hospitals, available beds, admitted patients, accepted requests |
| Needs attention | Ink | Observation, maintenance, syncing, high danger level |
| Neutral or finished | Slate | Outpatient, discharged, reserved, low danger level |
| Clinical risk | Alert red + icon | Critical patients, allergies, blood shortage |

> This replaces the six-colour status palette proposed earlier (D-11 revised).

## Surfaces

- Every surface has a 1 px Mist border. *Shadow/Island* sits under cards, *Shadow/Field* under controls.
- **Liquid glass** only on surfaces that float above content: nav rail, ⌘K palette, popovers, map and canvas overlays.
  - *Glass/Control*: White 60% (rail, map controls). *Glass/Panel*: White 82% (palette, popovers, map and canvas panels). Rim: Ink 8%.
  - Never on cards, tables or text blocks that sit on the page: glass needs content behind it.

## Type

Geist for everything people read. Geist Mono for everything a system generates: record numbers, node IDs, timestamps, dosages, lab values. The wordmark is drawn from Geist SemiBold at −3% tracking.

| Style | Size / line height · weight | Example |
|---|---|---|
| Metric | 30/36 · 600 | `12 / 64` |
| Page title | 20/28 · 600 | Patients |
| Section | 16/24 · 600 | Bed occupancy by ward |
| Body | 14/20 · 400 | Retrosternal chest pain at rest for 3 hours, radiating to the left arm. |
| Meta | 12/16 · 400 | Edited 12 min ago by Dr. Haddad |
| Label | 12/16 · 500 | MEDICAL RECORD · CARDIOLOGY (uppercase, mono in record headers) |
| Mono | 13/20 · 400 | MRN 0042-7781 · node-03 · BED-CB-12B |

Weights: Geist 400, 500, 600; Geist Mono 400, 500. **Self-hosted** in [`fonts/`](fonts/) (woff2 + `geist.css`, SIL OFL 1.1, npm `geist` 1.10.0): no internet needed in a hospital install. Do not load Google Fonts in the product.

## Icons

Phosphor icons (regular; fill for the active rail item), e.g. `Users`, `FirstAidKit`, `ChartLineUp`, `MapTrifold`, `Plus`, `Minus`, `Crosshair`, `Stack`.

## CSS tokens

Load `fonts/geist.css` first.

```css
:root {
  --green: #00D084; --ink: #16181F; --graphite: #2F3032; --slate: #707072;
  --mist: #E4E4E4; --input-border: #D8D8D8; --snow: #F8F8F8; --white: #FFFFFF;
  --alert: #C10007;
  --bg: var(--white); --surface: var(--white); --muted-surface: var(--snow);
  --fg: var(--ink); --fg-secondary: var(--graphite); --fg-meta: var(--slate);
  --line: var(--mist); --accent: var(--green); --on-accent: var(--ink);
  --glass-control: rgb(255 255 255 / .60); --glass-panel: rgb(255 255 255 / .82);
  --glass-rim: rgb(22 24 31 / .08);
  --mark-tile: var(--ink); --mark-local: var(--green);
  --sans: "Geist", ui-sans-serif, system-ui, -apple-system, "Segoe UI", sans-serif;
  --mono: "Geist Mono", ui-monospace, "SFMono-Regular", Menlo, Consolas, monospace;
}
[data-theme="dark"] {
  --bg: #16181F; --fg: #F8F8F8; --line: #2F3032; --mark-tile: #FFFFFF;
}
```

Dark-mode surface values beyond background and text are not defined in v1.1.

## In use: product shell

- **Nav rail** (glass, left): logo, Patients, Resources, Analytics, Network, Workflows, Settings, green **+** (new); bottom: profile, dark mode, log out.
- **Top bar**: page title, command trigger "Search patients, records, hospitals… ⌘K", **department switcher** "Cardiology · CHU Alger", notifications bell.
- **Primary button**: Green with Ink label (e.g. "New patient", "Sign entry", "Publish to network"). Secondary: White with Mist border.
- **Sync line**: cloud icon + "Synced with 6 hospitals · 2 min ago", "Saved on this node · synced 3 s ago".
