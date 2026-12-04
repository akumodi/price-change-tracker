# Price change tracker


Two browser-only views are available: the original synthetic metrics demo and a complete US/UK modeled pricing snapshot. Neither page needs a database connection.

## Pricing take rates — full snapshot

[Open the public pricing take rates dashboard](https://akumodi.github.io/price-change-tracker/pricing-take-rates.html). No sign-in is required.

Captured on 4 December 2026: US 130,512 reporting rows and UK 70,125 reporting rows, covering 1 January–29 November 2026 (48 weeks per marketplace). Includes all reporting groups returned by the weekly modeled FVF builds. These are modeled fees, not actual accounting revenue; candidate/unvalidated notices remain visible.

Choose US or UK, use Full period or the week selectors, filter Store status / Condition / FC status / Value bucket, expand pricing groups, inspect weekly charts, and export displayed rows. The snapshot is fixed and does not update automatically.

The standalone `pricing-take-rates.html` embeds the complete datasets and can also be opened offline.


## Explore the synthetic demo


- Choose **Marketplace → US or UK**. UK provides GMV, sold items, sales ASP, active listings, new listings and ended listings. UK fee views are unavailable. Both marketplaces use synthetic data and USD labels. Switching resets filters/control/event settings and preserves the date range.


- Opens with the last completed calendar month (Asia/Kolkata timezone), with synthetic charts already populated. Choose any date range or use **Last completed month** to return.
- Compact filters and metric choices are always visible.
- Choose daily or weekly aggregation.
- Open a dimension menu, search/select values, then click **Apply filters**. Active filters appear as badges.
- Enable comparison, add control rules, and click **Apply control**. Rules use AND across dimensions and OR across values; comparison is the remaining filtered population.
- Switch between activity metrics and take rates/fees, with Overall, Variable and Per Order FVF, PL, Insertion and Feature fees. The fee selector appears immediately above the four revenue charts.
- Set an optional price-change date, choose fitted/zero/indexed axes with rounded ticks and adaptive YoY scales, and hover to inspect CY, LY, YoY and control values.
- Export displayed metrics or expand exact-value tables.


Weekly rates use ratios of summed amounts. Net fee is gross fee minus credits. Fee and sales reporting dates differ, so take rates are period ratios, not matched-transaction rates. Overall FVF overlaps its components. Separate Subtitle/Reserve, overall revenue and tranche measures are not provided. LY uses the same calendar dates one year earlier. Missing values remain gaps. Control comparisons are descriptive, not causal.


## Hosting


The app is entirely contained in `index.html`; no build, backend or external libraries are required. GitHub Pages serves the root of `main`. Its Content Security Policy blocks outbound data connections. The original `index.html` contains synthetic data; `pricing-take-rates.html` contains the published modeled-data snapshot described above.


The **Impact analysis** tab adds configurable pre/post periods and independent control/impacted group rules. It defaults to SP versus non-SP and includes control-adjusted GMV, an expected/actual chart with hover values, and gross-fee elasticity for the US synthetic data. UK supports GMV only. Prior-year comparison uses a 364-day weekday alignment in this view. Sample outcomes are invented to illustrate the calculations; no source business records or sizing projections are included.

