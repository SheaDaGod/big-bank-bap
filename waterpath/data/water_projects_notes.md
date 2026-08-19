# World Bank Water-Sector Lending Dataset — Method & Caveats

**Generated:** 2026-07-06
**Source:** World Bank Projects & Operations API — `https://search.worldbank.org/api/v2/projects`

## Method

1. **Field discovery.** Fetched an unfiltered `rows=5` page first to inspect the live response schema. Confirmed field names (`totalcommamt`, `sectorcode`, `mjsector_namecode`, `countrycode`, `countryname`, `regionname`, `boardapprovaldate`, `url`, etc.) before building queries. `totalcommamt` returns already in raw USD (e.g. `"200,000,000"`), so no unit conversion was needed for most records.

2. **Sector filter selection.** Tested several candidate filters:
   - `mjsectorcode_exact=WZ` → 0 results. "WZ" is NOT a valid major-sector code; it is a minor/detailed `sectorcode` value ("Other Water Supply, Sanitation and Waste Management") that appears inside the `sectorcode[]` array of many projects, not the major-sector facet.
   - `qterm=water&status_exact=Active` → 898 results, but noisy (pulled in projects like a Peru "Saving Glaciers" technical assistance project and Turkey solar-desalination pilots where water is tangential to an energy/agriculture project).
   - `mjsectorcode_exact=WX&status_exact=Active` → 320 results. Cross-checked against the equivalent name-based filter `mjsector_exact=Water, Sanitation and Waste Management&status_exact=Active`, which returned an identical total (320), confirming `WX` is the correct major-sector code for "Water, Sanitation and Waste Management."
   - **Filter used:** `mjsectorcode_exact=WX` combined with `status_exact=Active` (320 projects) and separately with `status_exact=Pipeline` (8 projects). Total 328 projects pulled, in a single page each (rows=500, one page sufficed for both).

3. **Aggregation.** Projects were bucketed by the first entry in each project's `countrycode[]` array. World Bank multi-country/regional aggregate codes (e.g. `3W` Western and Central Africa, `3E` Eastern and Southern Africa, `3A` Africa, `7B` Western Balkans, `7C` Central Asia, `7E` Europe and Central Asia, `8S` South Asia, `4S` South East Asia, `1W` World) were routed to `regionalPrograms` instead of being force-fit into a single country. All other codes (90 distinct real countries) matched cleanly to ISO3 codes from a manually built lookup table — zero unmatched codes.

## Results Summary

- **90 countries** with at least one Active or Pipeline water-sector project.
- **26 regional/multi-country programs** (river basins, coastal resilience programs, groundwater programs, etc.) kept separate from country totals.
- **295 country-attributed Active projects**, **7 country-attributed Pipeline projects** (the remaining 25 Active + 1 Pipeline of the 328 total are the regional programs).
- **Active USD (country-attributed): ~$49.96B.** **Pipeline USD (country-attributed): ~$70M** (most Pipeline-stage projects report `$0` committed since financing hasn't been finalized).

## Caveats / things worth knowing

- **Major-sector inclusion is broad.** A project qualifies if `WX` (Water, Sanitation and Waste Management) is *any* of its listed major sectors — not necessarily its primary/largest one. Example: India's single largest matched project by commitment, "Vishnugad Pipalkoti Hydro Electric Project" ($648M, P096124), is primarily a hydropower project with a minor water/sanitation sector tag. It's included because the World Bank's own taxonomy classifies it under WX. A handful of large multi-sector projects (hydro dams, irrigation, integrated urban development) may inflate country totals beyond what a water-treatment engineering firm would consider "pure" water infrastructure demand. Worth spot-checking the top 1-2 projects per country of interest before using the numbers in a sales pitch.
- **Pipeline data is thin.** Only 8 Pipeline-status WX projects exist globally right now (vs. 320 Active) — the World Bank's public pipeline visibility for water projects specifically is limited at this snapshot in time. Most Pipeline entries report `$0` commitment because financing amounts aren't finalized until board approval.
- **Country attribution simplification.** A few projects nominally serve more than one country (e.g. cross-border river basin work) but were credited to whichever country appears first in the API's `countrycode[]` array, unless the World Bank itself tagged the project with a regional aggregate code (in which case it landed in `regionalPrograms`).
- **No fabrication.** All figures are pulled directly from live API responses fetched today (2026-07-06); nothing was estimated or backfilled. Where the API reported `$0`, the output preserves `$0` rather than substituting an estimate.
- **Currency.** All dollar figures are USD as reported by the World Bank (`totalcommamt`), not adjusted for inflation or converted from any other currency (the API already normalizes to USD).
