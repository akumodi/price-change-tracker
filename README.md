# Price change tracker — US 2026 static snapshot

[Open the dashboard](https://akumodi.github.io/price-change-tracker/).

Metrics trends, Impact analysis and TR Monitor are retained, alongside an illustrative Launch validation sample. Launch validation uses labeled example rates; its upload control is disabled and it does not read snapshot data. The marketplace selector retains US and UK. This edition contains US data only; UK displays an explicit unavailable state and a prompt to update the UK deck.

Metrics trends contains 2026 daily sales, listings and variable FVF data, plus comparison history only from 2025-11-01 through 2025-11-30 for calendar-year LY/YoY comparisons. Other prior-year dates remain unavailable. All 15 dimensions, date ranges, daily/weekly aggregation, control comparisons, chart axes, hover details and CSV exports run in the browser. The page opens on the latest completed month within the snapshot. Missing values remain gaps.

TR Monitor contains the complete captured US weekly modeled FVF reporting groups. It uses stored old/proposed variable fees divided by common priced GMV. The model's own date coverage and build provenance appear in that view. Fixed per-order fees are excluded.

Impact analysis contains the 29-slide US deck with left navigation and Previous/Next controls. Slides are a fixed source snapshot; dashboard filters do not alter them.

This is a frozen snapshot. The application contains no database credentials and makes no live HDM requests. Public data bundles are fetched from a versioned GitHub data branch and checked against SHA-256 hashes before use. Anyone with the link can download the underlying reporting aggregates. Updating requires a new export and publication. Date coverage and capture time are displayed in the dashboard.

Captured daily coverage:

- Sales: 2026-02-15 through 2026-12-05 (294 dates).
- Listings: 2026-03-08 through 2026-12-05 (273 dates).
- Revenue: 2026-02-22 through 2026-12-05 (287 dates).
