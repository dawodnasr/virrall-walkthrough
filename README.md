# Virrall — site walkthrough & proof

Live: **http://88.223.95.251:8013/**

Full screen recording (header → footer): [`virrall-walkthrough.webm`](virrall-walkthrough.webm)

## What was done
- **Rebrand** Indigo → **Virrall** everywhere: page title, all logos (header + hero + footer, sourced from `_payload.json` icon registry), schema.org, manifest, footer, email/Etsy/Instagram identifiers.
- **Colour system → "Colours of Autumn" with Meadowbrook dominant**
  - Page / content surfaces: **Meadowbrook** `#6fb0ad` (dominant turquoise)
  - Text & dark sections / hero / footer / loading: **Ocean Depth** `#143a3b`
  - Accent: **Curry** `#efb10a` · Secondary: **Bleached Aqua** `#c6e4df`
- **Loading screen** fixed (was a flat yellow flash → now dark Ocean Depth).
- **iubenda cookie popup** fully removed (widget never loads + CSS guard).
- WebGL jewelry layer left untouched — every section renders.

## Verified (headless Chromium, live site)
- Console errors: **0** (excluding benign media autoplay-aborts)
- iubenda requests: **0**
- "INDIGO" present anywhere: **false**
- `document.body` background: `rgb(111, 176, 173)` = Meadowbrook

## Screenshots
| | |
|---|---|
| ![footer](screenshots/01-footer-VIRRALL.png) | ![section](screenshots/02-meadowbrook-section.png) |
| ![loading](screenshots/03-loading-dark.png) | ![resonance](screenshots/04-resonance-model.png) |
