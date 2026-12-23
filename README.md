# Shopify Storefront Speed, Theme & App Stack Benchmark (2026/2027)

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-0f172a.svg)](LICENSE)
[![Dataset Version](https://img.shields.io/badge/Version-v1.1.0-0f172a.svg)](manifest.json)
[![Stores Analyzed](https://img.shields.io/badge/Shopify%20Stores-27%2C165-16a34a.svg)](https://cartmatch.io/guides/shopify-speed-optimization-data)
[![Interactive Report](https://img.shields.io/badge/Interactive-cartmatch.io-2563eb.svg)](https://cartmatch.io/guides/shopify-speed-optimization-data)

Open, confounder-controlled empirical dataset published by **[CartMatch](https://cartmatch.io)** covering:

- **27,165 Shopify storefronts** (`chrome-ux-report` mobile `p75`, `2026-10` × HTTP Archive crawl, `2026-11-01`, 12 EN/DACH markets)
- **1,564 live-themed storefronts** across **15 themes** (including all **15/15 official Theme Demo storefronts**)
- **100 curated, live-verified multi-SKU DTC brands** (`HTTP 200`, `2026-12-23`) across 8 verticals
- **167 strictly verified widget & recommendation audits** (`unverified_fallback_only == false`)
- **Live-verified vendor pricing** (`apps.shopify.com` / `themes.shopify.com`, `2026-12-23`)

> **Explore the interactive charts, filters & live store checker on [`cartmatch.io`](https://cartmatch.io/guides/shopify-speed-optimization-data):**
> - **100 Curated Shopify Store Examples:** [cartmatch.io/tools/shopify-store-examples](https://cartmatch.io/tools/shopify-store-examples)
> - **Shopify Theme Speed Benchmarks (Hub):** [cartmatch.io/tools/shopify-themes/](https://cartmatch.io/tools/shopify-themes/)
> - **Theme Dossiers (12 live pages):** [Dawn](https://cartmatch.io/tools/shopify-themes/dawn) · [Horizon](https://cartmatch.io/tools/shopify-themes/horizon) · [Impulse](https://cartmatch.io/tools/shopify-themes/impulse) · [Prestige](https://cartmatch.io/tools/shopify-themes/prestige) · [Impact](https://cartmatch.io/tools/shopify-themes/impact) · [Enterprise](https://cartmatch.io/tools/shopify-themes/enterprise) · [Symmetry](https://cartmatch.io/tools/shopify-themes/symmetry) · [Warehouse](https://cartmatch.io/tools/shopify-themes/warehouse) · [Concept](https://cartmatch.io/tools/shopify-themes/concept) · [Focal](https://cartmatch.io/tools/shopify-themes/focal) · [Broadcast](https://cartmatch.io/tools/shopify-themes/broadcast) · [Empire](https://cartmatch.io/tools/shopify-themes/empire)
> - **Shopify Speed Optimization Data (`n = 27,165`):** [cartmatch.io/guides/shopify-speed-optimization-data](https://cartmatch.io/guides/shopify-speed-optimization-data)
> - **Best Shopify Upsell Apps (Market Share + CrUX + TCO):** [cartmatch.io/compare/best-shopify-upsell-apps](https://cartmatch.io/compare/best-shopify-upsell-apps)
> - **Head-to-Head:** [Okendo vs. Yotpo](https://cartmatch.io/compare/okendo-vs-yotpo) · [Rebuy vs. AfterSell](https://cartmatch.io/compare/rebuy-vs-aftersell)
> - **Free Live Stack & Theme Detectors:** [App Detector](https://cartmatch.io/tools/shopify-app-detector) · [Theme Detector](https://cartmatch.io/tools/shopify-theme-detector) · [Stores List](https://cartmatch.io/tools/shopify-stores-list)

---

## Headline Findings (Confounder-Controlled)

Full distributions (`p10`/`p25`/`p50`/`p75`/`p90`, `IQR`), Bootstrap/Wilson 95% confidence intervals, and HC3 log-linear OLS specs live in **[EXECUTIVE_SUMMARY.md](EXECUTIVE_SUMMARY.md)** and **[methodology.md](methodology.md)**.

| # | Finding | Key Verified Metric |
|---|---|---|
| 1 | **Public `BOGOS` benchmarks double-count Secomapp's affiliate app** | `1,045 / 2,134` (`49.0%`) raw `BOGOS` matches load Secomapp Affiliate (`affliate-by-secomapp`), not BOGOS (`1,034` confirmed). **`Rebuy` (`1,789`, `6.59%`, `100%` confirmed)** is the true #1. Splitting reveals `BOGOS_url_confirmed` (`n=430` US) adds **`+64.7 ms` (`p=0.0050`)** vs. Secomapp affiliate (`-34.4 ms`, `p=0.104`, n.s.). |
| 2 | **`Horizon` is the only theme significantly slower than `Dawn` — `Impulse` is faster on INP** | `Horizon` (`n=59`): **`+203.6 ms` LCP (`p=0.0027`)**, **`+27.5 ms` INP (`p=0.0023`)**, `19.3% > 200 ms` INP (official demo ships `47` `type="module"` ES chunks). `Impulse` (`n=104`, `$500`): **`-15.9 ms` INP (`p=0.0059`)**, `1.98% > 200 ms`. All other 12 themes show `p > 0.06` vs. `Dawn`. |
| 3 | **Stacking 3 upsell apps nearly triples `> 2.5 s` LCP failures** | Global `0 → 3` apps: **`5.36% → 14.59%` (`2.7×`)**; mid-market (`100k–500k`): **`5.85% → 18.25%` (`3.1×`, `+326.6 ms` controlled)**. |
| 4 | **Confounder control flips 12 of 16 ranked US single-app positions** | `iCart` quarantined (`15/276` URL-confirmed). `Kaching` (`n=331`) stays #1 heaviest (`+395.8 ms`, `19.03% > 2.5 s`); `Rebuy` shrinks from `+200 ms` raw to `+42.6 ms` controlled (`p=0.0034`); `Nosto` drops to `+97.2 ms` (`p=0.0088`). |
| 5 | **Head-to-head: `Okendo vs. Yotpo` & `Rebuy vs. AfterSell`** | `Okendo vs. Yotpo` (`n=3,744`, excl. `98` overlap): **`+13.5 ms` (`p=0.456`, n.s.)** — no true speed gap. `Rebuy vs. AfterSell` (`n=2,512`, excl. `17` overlap): *not slower than AfterSell* — Model A `-37.5 ms` (`p=0.146`, n.s.), Model B `-59.0 ms` (`p=0.021`), stratified `-108.9 ms`. |
| 6 | **A/B testing & Web Pixel cliffs** | Any A/B tool (`n=314`): **`+173.6 ms` LCP (`p=9.76e-9`)**. `30+` Web Pixels (`n=71`): **`22.54% > 2.5 s` LCP (`7.1×` vs. `0–9` pixels)**. |
| 7 | **Geography beats any app as #1 LCP predictor** | `country` explains `4.51%` unique ΔR² (`NZ` `+489.6 ms` vs. `US`; `CA` `-132.7 ms`). Also catches `96` non-storefront portal subdomains (`account.*`, `help.*`) at median **`4,000 ms` LCP**. |

---

## Repository Contents

| Path | Format | Description |
|---|---|---|
| [`EXECUTIVE_SUMMARY.md`](EXECUTIVE_SUMMARY.md) | Markdown | Top 10 confounder-controlled findings with 95% CIs, hooks, and caveats |
| [`methodology.md`](methodology.md) | Markdown | HC3 log-linear OLS spec, mediation split (`Model A/B`), partial R², matched strata, 9 data-quality audits |
| [`manifest.json`](manifest.json) | JSON | Data windows, sample sizes, dropped-row counts, quality notes, SHA-256 checksums |
| [`datapackage.json`](datapackage.json) | JSON | Frictionless Data Package descriptor for all CSV/JSON tables |
| [`checksums.sha256`](checksums.sha256) | SHA-256 | Standard checksum list (`shasum -a 256 -c checksums.sha256`) |
| [`CITATION.cff`](CITATION.cff) | CFF | Machine-readable citation metadata for GitHub's "Cite this repository" widget |
| [`store-examples-100.csv`](store-examples-100.csv) / [`.json`](store-examples-100.json) | CSV / JSON | 100 live-verified (`HTTP 200`) multi-SKU brands across 8 categories + niche aggregates |
| [`theme-dossiers.csv`](theme-dossiers.csv) / [`.json`](theme-dossiers.json) | CSV / JSON | 15 themes, `15/15` official Demo-vs.-Live comparison, M1/M2 vs. `Dawn`, `128` live-verified same-theme examples |
| [`speed-benchmark.json`](speed-benchmark.json) | JSON | Full distributions, Wilson/Bootstrap CIs, 9 HC3 regressions, partial R², overlaps, A/B & pixel taxes |
| [`upsell-apps-benchmark.json`](upsell-apps-benchmark.json) | JSON | Raw vs. decontaminated shares, adoption by country/bucket, co-installs, Express Checkout, verified `n=167` audits, TCO matrix |
| [`head-to-head/okendo-vs-yotpo.json`](head-to-head/okendo-vs-yotpo.json) | JSON | Controlled H2H (`n=3,744`, excl. `98` overlap), stack affinity, verified pricing, 10 live brands |
| [`head-to-head/rebuy-vs-aftersell.json`](head-to-head/rebuy-vs-aftersell.json) | JSON | Controlled H2H (`n=2,512`, excl. `17` overlap), stack affinity, verified pricing, 10 live brands |
| [`tables/`](tables/) | 9 CSVs | Flat summary tables (`speed_country_baseline.csv`, `speed_upsell_stacking_all.csv`, `speed_upsell_stacking_us.csv`, `speed_single_app_us.csv`, `speed_ab_testing_tax.csv`, `speed_pixel_deciles.csv`, `speed_redundancy_overlaps.csv`, `speed_review_apps.csv`, `speed_regression_summary.csv`) |

### Small-Sample & Hygiene Guards
- **Low-sample (`small_sample: true`, `no_ranking_claim: true`):** `Be Yours` (`n=15`), `Turbo` (`n=15`), `Palo Alto` (`n=18`), `AB Tasty` (`n=9`), `Optimizely` (`n=6`).
- **Omitted unreliable columns:** `has_shopify_plus` is `false` for all `27,165` HTTP Archive rows and omitted from all claims; `Recharge`/`Triple Whale` BigQuery regex blind spots are documented in [methodology.md](methodology.md).
- **Privacy & PII:** Zero email addresses, zero personal names, zero CRM/pipeline data. `SALE_OF_DATA` Web Pixel metrics (`94.92%` of `n=1,535`) are strictly aggregated — zero single-store privacy shaming.

---

## Quick Start

### Python (`pandas`)
```python
import pandas as pd

base = "https://raw.githubusercontent.com/cartmatch-io/shopify-benchmark-2026/main"

themes = pd.read_csv(f"{base}/theme-dossiers.csv")
print(themes[["name", "price_usd", "n_field", "lcp_p50", "inp_gt_200_pct", "ctrl_m1_lcp_ms_vs_dawn"]])

apps = pd.read_csv(f"{base}/tables/speed_single_app_us.csv")
print(apps.head(10))
```

### Verify Checksums Locally
```bash
git clone https://github.com/cartmatch-io/shopify-benchmark-2026.git
cd shopify-benchmark-2026
shasum -a 256 -c checksums.sha256
```

Direct mirrors are also served on `cartmatch.io` (e.g. `https://cartmatch.io/data/benchmark-2026/manifest.json` and `https://cartmatch.io/data/benchmark-2026/store-examples-100.csv`).

---

## Caveats & Observational Notice

Core Web Vitals figures reflect real-world Chrome UX Report field measurements (`2026-10`, mobile `p75`) joined with the HTTP Archive crawl (`2026-11-01`) and live storefront/pricing checks (`2026-12-23`). Controlled regressions adjust for major observed confounders (country, CrUX traffic tier, co-installed apps, pixel load, A/B tools, and script count in mediation models), but observational data cannot prove randomized causation.

## License & Citation

Released under **[Creative Commons Attribution 4.0 International (CC BY 4.0)](LICENSE)**.  
When citing numbers, republishing tables, or building charts from this dataset, please credit **CartMatch** and link to the interactive report:

> CartMatch (2026). *Shopify Storefront Speed, Theme & App Stack Benchmark (2026/2027), v1.1.0.* https://cartmatch.io/guides/shopify-speed-optimization-data (Dataset mirror: https://github.com/cartmatch-io/shopify-benchmark-2026).

See [`CITATION.cff`](CITATION.cff) for BibTeX/APA citation metadata and [`CONTRIBUTING.md`](CONTRIBUTING.md) to report stale URLs or vendor pricing updates.
