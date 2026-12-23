# Methodology: Shopify Storefront Speed, Theme & App Stack Benchmark (2026/2027)

**Schema:** `seo_benchmark_v1.1`  
**Release:** `v1.1.0` (`CC BY 4.0`)  
**Pipeline:** Deterministic Python/Node.js build combining HTTP Archive BigQuery exports, live storefront HTML/pixel scans, and HC3 robust OLS regression.  
**Validation tests:** Synthetic DGP recovery under heteroskedasticity, partial $R^2$, CWV threshold logic, and Simpson's paradox checks.  
**Verification gate:** Automated 11-gate data-hygiene, privacy, sample-size, fallback-exclusion, and checksum audit (`0` failures, `0` warnings).

---

## 1. Frozen Input Datasets & Provenance

All SHA-256 checksums, byte counts, and exact dropped-row tallies are recorded in `manifest.json`.

| Dataset | Path | Rows | Role |
|---|---|---:|---|
| HTTP Archive + CrUX (`2026-11-01` / `202610`) | HTTP Archive + CrUX 12-country Shopify export (`2026-11-01` / `202610`) | `27,165` | Global 12-country Shopify root-page cohort (`rank <= 1M`), mobile `p75` CrUX LCP/INP/CLS, script requests, upsell/subscription/maturity scripts |
| Stage 2 Catalog Scan (`v32`) | Stage 2 multi-SKU catalog scan (`v32`) | `2,323` | Catalog size, `oos_variant_rate`, `discount_rate`, PDP Express Checkout (`n=314` measured), `vertical_tag`, `shipping_threshold` |
| Stage 2 Catalog Scan (merged) | Stage 2 merged catalog scan | `2,323` | Secondary fallback reference for catalog fields |
| Stage 3 Widget X-Ray (`v32`, strict filter) | Stage 3 verified widget audit (`v32`, `unverified_fallback_only == false`) | **`167`** used (`114` dropped) | Live recommendation & widget audit flags — **strictly filtered to `unverified_fallback_only == false`** |
| X-Ray v10 Live Signals | Live storefront signal crawl (`n = 1,540`) | `1,540` (`1,535` in BQ) | Theme (`Shopify.theme.schema_name`), `webPixelsConfigList` (`pixel_total`, `SALE_OF_DATA`, `optimized`), A/B tools, heatmaps, attribution, review vendor, native `complementary` empty ratio, sitemap URLs |
| Official Theme Store Demos (Live Fetch) | Live crawl snapshot *(omitted from public export)* | **`15`** HTTP 200 (incl. `Turbo`) | Apples-to-apples static HTML `<script>` breakdown (`module` / `defer` / `async` / render-blocking), HTML bytes, `shopify-complexity-score`, TTFB |
| Deep Live Storefront Scans (`stack analyzer`) | Live crawl snapshot *(omitted from public export)* | **`215`** HTTP 200 (`0` pwd, `0` non-Shopify) | Live `HTTP 200` check, current `theme_schema_name`, `126+` apps, `estStackSpend`, `meta.json`, `serverMetrics`, `uniqueTagCount`, `compProbe`, `pdpExpressCheckout` (`109/196 = 55.6%` strict dynamic-button regex vs. Stage 2 multi-SKU catalog cohort's broader `311/314 = 99.0%` wallet/express HTML check) |
| Stage 2 Extra Theme Expansion | Live crawl snapshot *(omitted from public export)* | `33` HTTP 200 | Extra themed storefronts outside live storefront signal cohort (increases themed pool from `1,535` → `1,564` unique domains) |

**Explicitly excluded:** Earlier unverified fallback runs (containing `rebuy_recommended_fallback` artifacts without Playwright verification), any CRM/email/contact data (zero PII), and raw storefront HTML caches.

---

## 2. Distribution & Uncertainty Standards

- Every metric reports **`n`, `mean`, `sd`, `p10`, `p25`, `p50` (median), `p75`, `p90`, and `IQR`**.
- **Bootstrap 95% confidence intervals** (`B = 2,000`, fixed seed `20261223`, percentile method) are computed for both median and mean whenever `n >= 20`.
- **Proportions & Core Web Vitals thresholds** report **Wilson score 95% confidence intervals**:
  - LCP: Good `<= 2,500 ms` · Needs Improvement `2,500–4,000 ms` · Poor `> 4,000 ms`
  - INP: Good `<= 200 ms` · Needs Improvement `200–500 ms` · Poor `> 500 ms`
  - CLS: Good `<= 0.10` · Needs Improvement `0.10–0.25` · Poor `> 0.25`
- **Small-sample guard:** Groups with `n < 20` are flagged `small_sample: true` (no bootstrap CI); themes/apps with `n < 20` (and A/B/audit slices with `n < 10`) are flagged `no_ranking_claim: true`.

---

## 3. Confounder-Controlled Econometric Specification

Observational web-performance data is heavily confounded: enterprise DTC brands run heavier stacks, get different device/network mixes (`global_crux_rank`), and ship disproportionately from different markets (`NZ`/`AU` latency). Every comparison therefore reports **both raw distributions and controlled estimates**.

### 3.1 Log-Linear OLS with MacKinnon-White HC3 Robust Standard Errors
For strictly positive latency outcomes (`mobile_p75_lcp_ms`, `mobile_p75_inp_ms`):

$$\ln(Y_i) = \beta_0 + \mathbf{X}_i^{\top}\boldsymbol{\beta} + \varepsilon_i$$

Covariance uses exact row-wise HC3 leverage weighting ($e_i^2 / (1 - h_{ii})^2$), preventing heteroskedasticity bias without forming an $n \times n$ matrix. Log coefficients are translated back to interpretable percentage effects $\left(e^{\hat{\beta}}-1\right)\times 100\%$ and **millisecond deltas at the reference group's median** $Y_{\text{ref}} \cdot \left(e^{\hat{\beta}}-1\right)$.

For `mobile_p75_cls` (contains exact zeros), linear OLS with HC3 SEs is used directly.

### 3.2 Crucial Mediation Rule (`home_script_count`)
Conditioning on `home_script_count` while estimating the effect of an **app** or a **theme** blocks part of the very causal pathway of interest (`App/Theme -> extra JS requests -> LCP/INP`). We therefore report **two models side-by-side**:
- **Model A / Model 1 (Total Controlled Footprint — *excludes* `home_script_count`):** Controls for `primary_country` + `global_crux_rank` bucket + baseline stack flags (`paid_ads`, `reviews`, `klaviyo`, `sub_app`) + `dtc_maturity_apps` + co-installed upsell apps (or `pixel_total` + `has_ab_testing` in theme/X-Ray models). Captures the total effect *including* the app/theme's own script weight.
- **Model B / Model 2 (Residual Beyond Script Count — *includes* `home_script_count`):** Isolates blocking/DOM/render-path/backend effects *beyond* raw script request count.

### 3.3 Variance Decomposition (`partial_r2_drop_one`)
For every primary regression, we report:
- `standalone_r2` (predictor block alone + intercept),
- `unique_delta_r2` (drop-one semipartial $R^2 = R^2_{\text{full}} - R^2_{-b}$), and
- `sequential_delta_r2` (ordered incremental $R^2$).

### 3.4 Non-Parametric Matched-Strata ATE (`stratified_ate`)
As a distributional robustness check against functional-form assumptions, single-app US benchmarks and Head-to-Head comparisons (`Okendo vs. Yotpo`, `Rebuy vs. AfterSell`) also compute overlap-weighted difference-in-means across exact `(country × CrUX_bucket)` or `(CrUX_bucket × paid_ads)` strata with stratified bootstrap 95% CIs (`w_s = n_t n_c / (n_t + n_c)`).

---

## 4. Forensic Data-Quality Discoveries (Red-Team Findings)

During pre-build dataset auditing, we discovered and explicitly corrected or documented **9 material measurement artifacts** that naive blog/benchmark analyses miss:

1. **Vendor-Domain Regex Conflation (`BOGOS`, `iCart`, `Selleasy`):**
   - The HTTP Archive BigQuery query matched `secomapp|bogos` → `2,134` raw rows (`7.86%`), **of which `1,045` (`49.0%`) loaded Secomapp's *Affiliate* app (`affliate-by-secomapp` / non-freegift URLs; `1,075` matching any non-freegift `secomapp` substring) rather than BOGOS (`1,034` URL-confirmed, `3.81%`, `55` uncaptured)**. In US HC3 OLS regressions, pooling masked a real latency difference: `BOGOS_url_confirmed` (`n = 430`) shows `+64.7 ms` controlled (`p = 0.0050`, `5.81% > 2.5s`) vs. `Secomapp_other_affiliate` (`n = 480`) `-34.4 ms` (`p = 0.104`, n.s., `3.55% > 2.5s`). **Result: `Rebuy` (`1,789`, `6.59%`, 100% URL-confirmed) is the real #1 detected upsell app — not BOGOS.**
   - `iCart` matched `identixweb|icart` → `276` raw rows, only `15` URL-confirmed `icart`, `71` other Identixweb apps (`order-delivery-date`, `tablepress`, `url-short-link-generator`, `advance-reorder`), `190` uncaptured by `LIMIT 12`. **`iCart` is quarantined out of the ranked US single-app speed table (`excluded_or_decontaminated_apps_us`).**
   - `Selleasy` matched `selleasy|logbase.io` → `1,222` raw rows, `1,119` URL-confirmed, `98` other `logbase.io` apps (`8.0%`).
   - Both raw BQ counts (for exact reconciliation with published `cartmatch.io` percentiles) and URL-decontaminated counts are reported.
2. **Non-Storefront Subdomain Contamination & Duplicate `reg_domain`s:**
   - the 12-country HTTP Archive + CrUX Shopify export contains `27,165` unique `root_page`s across `26,320` unique `reg_domain`s (`845` extra regional/portal rows).
   - **`96` non-storefront subdomains** (`account.*`, `accounts.*`, `help.*`, `support.*`, `loyalty.*`; `pro.*` intentionally kept as storefronts) carry a median mobile LCP of **`4,000 ms` (`87.4% > 2.5s`)** and `36` scripts! Sensitivity tables therefore report **both** full `n=27,165` and clean deduplicated primary storefronts (`n=26,300`, excluding `96` portals + `47` `*.myshopify.com` staging domains).
3. **`has_shopify_plus` Omission:** `has_shopify_plus` evaluates to `false` for all `27,165` rows in the BQ export (Wappalyzer does not detect Plus reliably on storefront HTML). No Shopify Plus share claims appear anywhere in this dataset.
4. **BQ Query Blind Spots (`Recharge`, `Triple Whale`):**
   - The HTTP Archive BigQuery query omitted `rechargecdn.com`, leaving only `1` Recharge row in BQ `sub_apps`.
   - The HTTP Archive BigQuery query found `0` Triple Whale rows in BQ (Triple Whale frequently loads via Web Pixels / `config-security`), whereas live storefront signal cohort detects **`Triple Whale` on `399/1,540` (`25.9%`)** stores via `webPixelsConfigList`! Neither `0% Recharge` nor `0% Triple Whale` is ever claimed.
5. **live storefront signal cohort `attribution_tools` Taxonomy Clarification:** The raw `attribution_tools` field inside the live storefront signal crawl also includes `Klaviyo` (`1,240`), `Gorgias` (`537`), and `Zendesk` (`53`). Redundancy stats strictly filter to true attribution/CAPI peers **`{Triple Whale, Northbeam, Elevar}`** (`n = 98 / 1,535 = 6.38%`), NOT email/helpdesk tools.
6. **Stage 3 verified widget audit Inspection-Mode Asymmetry:** All `114` `unverified_fallback_only == true` rows are excluded (`n = 167` retained; `0` rows from earlier unverified fallback runs). Within those `167` rows, `25/30` Rebuy stores received Playwright DOM inspection (`24` `rebuy_recommended_fallback+playwright`) vs. only `8/43` Selleasy and `8/44` CBB_FBT stores. Cross-app flag rates must always be shown with exact denominators and endpoint modes.
7. **Official Theme Demo vs. Field Comparison Discipline (`type="module"` Discovery):** HTTP Archive `home_script_count` measures **all runtime JS network requests** (including dynamically injected app scripts). It must never be compared directly to static HTML `<script>` counts on a demo page. Instead, we report static `<script>` breakdowns separately on both official demos (`15/15` HTTP 200, incl. `Turbo`) and live stores (`215/215` HTTP 200) — revealing that **`Horizon`'s `56` external demo scripts are `47` `type="module"` ES chunks (`0` render-blocking)**, whereas `Enterprise` (`48` `defer`), `Palo Alto` (`46` `defer`), and `Turbo` (`17` external, `1` render-blocking) differ structurally. Demo stores have no public CrUX field data; unauthenticated PageSpeed Insights v5 API returned HTTP `429` daily quota exceeded during the run, so no lab Lighthouse LCP numbers are fabricated.
8. **Live Storefront Pricing Changes vs. Legacy Blogs:** Direct `apps.shopify.com` fetches on `2026-12-23` caught major changes (e.g., `Selleasy` moved off order-tier pricing to unlimited orders with AI-rec caps; `UpCart` is listed under developer `Rokt`; `Okendo` gates email/SMS integrations like Klaviyo behind `$299/mo Power`; `Impulse` is `$500 USD`, not `$350–$400`; `Concept` is by `RoarTheme` at `99%` positive, `680` reviews).
9. **Observational / Correlation Caveat:** All CrUX associations are observational field data (`2026-10` CrUX window × `2026-11-01` HTTP Archive crawl). Even after controlling for `CrUX rank`, `country`, `paid_ads`, `maturity apps`, `pixels`, and co-installs, unobserved confounders (hero image weight, CDN setup, custom agency Liquid code, traffic campaign mix) remain. Controlled coefficients should never be framed as randomized causal RCT estimates.

---

## 5. Privacy, Reputation & Product-Alignment Rules

- **Zero PII:** `0` email addresses, `0` person names, `0` CRM/pipeline statuses anywhere in this dataset.
- **Aggregated Privacy Signals Only:** `SALE_OF_DATA` Web Pixel counts (`94.9%` of `n=1,535`, median `7` pixels) are strictly aggregated — zero individual stores are shamed or flagged for privacy attributes.
- **No Unverified Pricing Claims:** Every vendor price carries `source_url`, `verified_at: "2026-12-23"`, and `verification_status` (distinguishing direct `apps.shopify.com` HTTP 200 verification vs. secondary/custom-quoted tiers).
- **Store-examples v1.1 hygiene (`2026-12-23` audit pass):** `shipping_threshold_live` formatted cleanly (zero raw dicts); `below_shipping_pct` nulled + `currency_mismatch: true` on all `10` threshold-vs-catalog currency mismatches; `published_products_cap: true` (`"25,000+"`) on `5` Shopify `/meta.json`-capped catalogs; explicit `geo_currency_note` on `5` cross-border CrUX/currency pairs + `society6.com` marketplace note; theme-extension hashes/versions/timestamps & `raw_script` generic hosts stripped from `apps_by_job`; `detected_upsell_apps` unified with `apps_by_job.upsell` (historical BQ diff retained in `bq_upsell_apps_2026_11` + `upsell_source_note`); live `webPixelsSummary` preferred over live storefront signal cohort `0`-parse (`nakednutrition.com`: `0 → 31`); `58/58` `http://` `og_image_url`s upgraded to verified `https://` (`200`) and labeled via `og_image_quality` (`46` `photo_or_banner`, `27` `logo_or_svg`, `6` `screenshot_or_generic`, `21` `missing`).
- **Exact Live Product Alignment:** Every `CartMatch` reference matches the live Shopify App Store listing verbatim: `$29/mo flat · 30-day free trial · 0% revenue share · first 25 brands` (`https://apps.shopify.com/cartmatch-cart-upsells`).
