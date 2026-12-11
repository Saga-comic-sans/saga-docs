# SAGA visual identity

Version 1.0, December 2026. Source: the team's visual-identity page (Claude artifact). Logo files: [`logo/`](logo/).

SAGA is hospital management for a network of hospitals. Every hospital runs its own complete system. The network lets them support each other and share patient records.

## The mark

Four tiles and the space between them. Construction on a 100-unit square: two 44-unit tiles per side, 12-unit gap. Outer corner radius 22, hub corner radius 12, other corners 5.

| Element | Meaning |
|---|---|
| Four tiles | Four hospitals. Each tile is a node that runs on its own, with its own patients, staff and equipment |
| The gaps | The network. The space between the tiles draws the medical cross: care lives in the connections |
| The red tile (top right) | Your hospital. SAGA is local-first: the node you work in comes first and keeps working when the network is down |
| The hub | Where the gaps meet, the inner corners open up. This is where nodes exchange records |

## Logo versions

| Version | Use | File |
|---|---|---|
| Primary, full colour on Paper | Default for product and print | `logo/saga-logo-color.svg` |
| Full colour on White | Cards, documents, forms | `logo/saga-logo-color.svg` |
| All white on Ink | Dark mode, slides, signage | `logo/saga-logo-white.svg` |
| All white on Red | App icon, splash screen, merchandise | `logo/saga-logo-white.svg` / `logo/saga-mark-white.svg` |
| Stacked | Square spaces: login, badges, avatars | `logo/saga-logo-stacked-color.svg`, `-white`, `-ink` |
| One colour Ink | Stamps, printed forms, fax, wristbands, single-ink print | `logo/saga-logo-ink.svg` |
| App icon / avatar | White mark on Red, square (GitHub org avatar) | `logo/saga-avatar-red.svg`, `logo/saga-avatar-red.png` (500 px) |
| Mark only | Favicon, tabs, table rows, small sizes | `logo/saga-mark-color.svg`, `-white`, `-ink` |

## Space and size

- Clear space: one tile (x = 44% of the mark's height) on every side. No text, edges or other logos inside.
- Smallest mark: 16 px. Smallest full logo: 96 px wide; below that use the mark alone.

## Misuse

- Don't put the red tile on Ink (1.6:1, the local node disappears). Use all white.
- Don't close the gaps (no network, no cross, no hub).
- Don't recolour or move tiles. Only one tile is red, always top right.

## Colour

Mostly light neutrals. Red marks one thing per screen.

| Token | Hex | Use |
|---|---|---|
| Red | `#870C0C` | Local node, primary action, app icon. One red element per screen |
| Ink | `#221E1F` | Text, logo tiles, dark-mode background |
| Graphite | `#404041` | Secondary text, labels, icons |
| Mist | `#D4D4D4` | Dividers and borders on light; secondary text on Ink |
| Paper | `#EEEEEE` | App background |
| White | `#FFFFFF` | Cards, forms, records |
| Dark surface | `#2B2627` | Cards in dark mode |

Share of a typical screen: Paper 50%, White 25%, Ink 12%, Mist 6%, Graphite 4%, Red 3%.

| Text on ground | Contrast | WCAG | Use |
|---|---|---|---|
| Ink on Paper | 14.2:1 | AAA | Body text on app background |
| Ink on White | 16.5:1 | AAA | Body text on cards and forms |
| Graphite on White | 10.4:1 | AAA | Secondary text, labels, metadata |
| White on Red | 10.1:1 | AAA | Primary button, app icon |
| Paper on Ink | 14.2:1 | AAA | Dark-mode text |
| Mist on Ink | 11.1:1 | AAA | Dark-mode secondary text |
| Mist on White | 1.5:1 | Borders only | Dividers, input borders |
| Red on Ink | 1.6:1 | Never | Use white on Ink |

**Brand red is not the alert colour.** In a hospital red already means critical. Clinical alerts (allergies, critical lab values, code calls) get their own status colours, always with an icon and a label. Brand red stays for the local node and the primary action, so a clinician never mistakes branding for an alarm.

## Clinical status colours

Added after v1.0 (D-11). Hues kept away from brand red; every pair checked against WCAG 2.2 (contrast ratios computed). Always pair a status colour with an icon and a text label; never colour alone.

| Status | Use | Light: text/icon | Light: tint background | On White | On tint | Dark: text/icon | On Ink | On dark surface |
|---|---|---|---|---|---|---|---|---|
| Critical | Allergy, critical lab value, code call, refused transfer | `#C4320A` | `#FDEEE8` | 5.5:1 | 4.9:1 | `#FF8A65` | 7.1:1 | 6.4:1 |
| Warning | Overdue request, low stock, due-date near | `#8A5A00` | `#FDF4E0` | 5.9:1 | 5.4:1 | `#F2C14E` | 9.8:1 | 8.9:1 |
| OK | Accepted, released, agreed, synced | `#1F6B3A` | `#E8F4EC` | 6.5:1 | 5.8:1 | `#6FCF97` | 8.7:1 | 7.8:1 |
| Info | Received, in progress, informational | `#1E4E8C` | `#E8EFF8` | 8.3:1 | 7.2:1 | `#7FB2F0` | 7.5:1 | 6.8:1 |
| Pending | Waiting for peer agreement, queued offline | `#5B3E96` | `#F0ECF8` | 8.2:1 | 7.0:1 | `#B9A3EC` | 7.5:1 | 6.8:1 |
| Stale | Data from a peer not synced recently | `#404041` | `#EEEEEE` | 10.4:1 | 8.9:1 | `#D4D4D4` | 11.1:1 | 10.1:1 |

Critical (`#C4320A`, orange-red) vs brand red (`#870C0C`, maroon): different hue and lightness, and critical always carries an icon and label.

## Type

Geist for everything people read. Geist Mono for everything a system generates (record numbers, node IDs, timestamps, dosages, lab values: digits line up and are never misread). The wordmark is drawn from Geist SemiBold at −3% tracking.

| Style | Size / line height · weight | Example |
|---|---|---|
| Display | 48/52 · 600 | Patient record |
| Title | 32/40 · 600 | Network status |
| Heading | 20/28 · 600 | Equipment in use, Cardiology |
| Body | 16/24 · 400 | Transfer requested from node-07. The record syncs once both hospitals confirm. |
| Small | 13/20 · 400 | Last edited by the attending physician |
| Mono | 13/20 · 400 | MRN 0042-7781 · node-03 · 2026-12-10 14:02 |

Weights: Geist 400, 500, 600; Geist Mono 400, 500. **Self-hosted** in [`fonts/`](fonts/) (woff2 + `geist.css`, SIL OFL 1.1, npm `geist` 1.10.0): no internet needed in a hospital install (PRD NFR-REL-001). Do not load Google Fonts in the product.

## CSS tokens

Load `fonts/geist.css` first.

```css
:root {
  --red: #870C0C; --ink: #221E1F; --graphite: #404041;
  --mist: #D4D4D4; --paper: #EEEEEE; --white: #FFFFFF;
  --bg: var(--paper); --surface: var(--white); --fg: var(--ink);
  --muted: var(--graphite); --line: var(--mist); --accent: var(--red);
  --mark: var(--ink); --mark-acc: var(--red);
  --sans: "Geist", ui-sans-serif, system-ui, -apple-system, "Segoe UI", sans-serif;
  --mono: "Geist Mono", ui-monospace, "SFMono-Regular", Menlo, Consolas, monospace;
  --critical: #C4320A; --critical-bg: #FDEEE8;
  --warning: #8A5A00;  --warning-bg: #FDF4E0;
  --ok: #1F6B3A;       --ok-bg: #E8F4EC;
  --info: #1E4E8C;     --info-bg: #E8EFF8;
  --pending: #5B3E96;  --pending-bg: #F0ECF8;
  --stale: #404041;    --stale-bg: #EEEEEE;
}
[data-theme="dark"] {
  --bg: #221E1F; --surface: #2B2627; --fg: #EEEEEE; --muted: #D4D4D4;
  --line: #404041; --mark: #FFFFFF; --mark-acc: #FFFFFF;
  --critical: #FF8A65; --warning: #F2C14E; --ok: #6FCF97;
  --info: #7FB2F0; --pending: #B9A3EC; --stale: #D4D4D4;
}
```

## In use

- App icon: white mark on Red, at 112, 56 and 32 px.
- Product shell navigation: Patients · Records · Equipment · Network, with the current node shown as `node-03 · local`.
- Record card: name, sex · age · service, MRN in mono, key facts (blood type, allergies, last visit), and the sync line `Held at node-03 · shared with node-07 · synced 14:02`.
