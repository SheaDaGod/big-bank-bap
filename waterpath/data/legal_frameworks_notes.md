# Legal frameworks dataset — methods and caveats

Generated 2026-07-06. Business intelligence, not legal advice.

## How this was built

Hybrid multi-agent pipeline:

1. **Web-verified entries (10 countries):** IND, BGD, PAK, NPL, LKA, AFG, UZB, TJK, KGZ, KAZ
   were researched by Sonnet sub-agents with live web verification against ofac.treasury.gov,
   bis.gov, exim.gov (Feb 3, 2026 Country Limitation Schedule, partly via secondary reporting),
   transparency.org (CPI 2025), congress.gov CRS products, and worldbank.org. These entries were
   assembled into JSON by the legal research agent before it terminated at a spend limit.
2. **Knowledge-based entries (54 countries):** the remaining entries were written by the
   orchestrating model (Fable 5) from training knowledge current to early 2026, with uncertainty
   explicitly flagged in-text ("verify...") rather than silently assumed. CPI scores for these
   entries are CPI 2024 approximations unless noted.

## Key verified findings folded in

- **US GSP program lapsed for ALL countries since Dec 31, 2020** — not reinstated as of
  research date (H.R.7986 pending). Any GSP differences between countries are moot.
- **EXIM Feb 3, 2026 CLS update expanded cover for: Pakistan (headline — all tenors public
  sector), Argentina, DR Congo, El Salvador, Ghana** (per Washington Trade & Tariff Letter
  secondary reporting; the CLS PDF at img.exim.gov was not directly parseable by agents).
- Afghanistan: WB engagement runs entirely through ARTF with UN/NGO implementing partners —
  no direct-government path.
- Kyrgyz Republic: EU activated its anti-circumvention tool against it (first-ever use,
  Apr 23, 2026); Kyrgyz banks designated by OFAC for Russia-evasion.
- Sri Lanka reclassified to upper-middle income effective Jul 1, 2026.

## Standing unverified items (confirm before client use)

- Exact EXIM CLS line-item status for most countries — the firm should pull
  exim.gov/resources/country-limitation-schedule directly.
- DFC "Less Developed" vs "Advancing Income" tier for UMICs near the $7,855 GDI threshold
  (India, Kazakhstan, Sri Lanka, Brazil).
- Post-2025 status of AGOA (reauthorization cycle) for African beneficiaries.
- Colombia: status/scope of the Oct 2025 designations of the sitting president and family.
- CPI 2025 exact scores for the 54 knowledge-based entries (2024 values used).
- All 2025-2026 bilateral trade-framework details (rapidly moving).

## Tier definitions

- **green** — no meaningful sanctions exposure, financing generally available, no unusual
  licensing burden: a straightforward pursuit.
- **yellow** — doable with friction: targeted-sanctions screening, restricted financing,
  elevated FCPA risk, or security/implementation constraints.
- **red** — blocked or near-blocked: sanctioned de facto authorities, off-cover financing plus
  severe operating constraints; pursue only via multilateral-implemented structures, if at all.
