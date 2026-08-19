# WATERPATH — World Bank Water Demand × U.S. Market Access

An Unlit Path intelligence product. Built for the use case surfaced at the AAWA / World Bank
meeting: a Virginia water-treatment E&C firm's CEO who couldn't see **where** his company's
capacity could be exported or **how** to get to the buyers.

One globe answers both questions:

- **Where** — every country with active or pipeline World Bank water-sector financing,
  rendered as a 3D column (height = commitment USD).
- **How** — each column is colored by a U.S. legal-access tier (sanctions, export controls,
  EXIM/DFC posture, FCPA risk), and each country dossier ends with what pursuing that market
  actually looks like. The "How a U.S. firm pursues these contracts" panel covers the
  WB procurement route itself.

## Run it

Open `index.html` directly in a browser (works from file://), or serve the folder with any
static server. Requires internet access for CesiumJS CDN, Cesium Ion imagery (falls back to
OpenStreetMap tiles if the token fails), and project links.

## How the data was built (multi-agent pipeline)

Two Sonnet research agents were orchestrated by Fable 5 (2026-07-06):

1. **Demand agent** — paged the World Bank Projects & Operations API for all Active and
   Pipeline water-sector projects, aggregated by country →
   [`data/water_projects.json`](data/water_projects.json) (method notes in
   `data/water_projects_notes.md`).
2. **Legal agent** — assessed ~60 WB water-borrower countries from the perspective of a US
   water E&C exporter: OFAC exposure, EAR licensing, FTA/TIFA/AGOA posture, EXIM Country
   Limitation Schedule, DFC eligibility, CPI-informed FCPA risk →
   [`data/legal_frameworks.json`](data/legal_frameworks.json) (method notes in
   `data/legal_frameworks_notes.md`).

The orchestrator merged both on ISO3 into `data/projects.js` / `data/legal.js`
(script-tag wrappers so the map works from file:// without CORS issues) and built the
Cesium visualization.

## Refreshing the data

Re-run the two research prompts (they are reproducible from the session transcript), then
regenerate the wrappers:

```powershell
"window.WATERPATH_PROJECTS = " + (Get-Content -Raw data\water_projects.json) + ";" |
  Set-Content -Encoding utf8 data\projects.js
"window.WATERPATH_LEGAL = " + (Get-Content -Raw data\legal_frameworks.json) + ";" |
  Set-Content -Encoding utf8 data\legal.js
```

## Disclaimer

Business intelligence, not legal advice. Sanctions programs and the EXIM Country Limitation
Schedule change frequently — verify with export-controls counsel before transacting.
