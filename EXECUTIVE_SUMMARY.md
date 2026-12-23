# Executive Summary: `cartmatch.io` Deep SEO Benchmark (2026-12-23)

**Version:** `v1.1.0` (`seo_benchmark_v1.1`, `CC BY 4.0`) — *All 5 clusters, 15/15 official theme demos, 215/215 live HTTP 200 Shopify scans, live pricing verification, and automated 11-gate audit passed (`0` failures, `0` warnings).*  
**Output root:** `./`  
**Full methodology:** [methodology.md](methodology.md) · **Provenance & SHA-256:** [manifest.json](manifest.json)

---

## The 10 Hardest, Confounder-Controlled Findings

Every finding below reports **full distributional context**, **95% confidence intervals**, and **confounder-controlled effects** (never naked "3 medians").

### 1. Public App-Detection Benchmarks Double-Count `BOGOS` — `Rebuy` Is the Real #1
- **Raw HTTP Archive (`n = 27,165`):** `BOGOS` appears #1 at `2,134` stores (`7.86%`), ahead of `Rebuy` (`1,789`, `6.59%`).
- **URL-decontaminated truth (`upsell_request_urls` audit):** **`1,045` (`49.0%`) of those raw `BOGOS` hits actually loaded Secomapp's *Affiliate* app (`affliate-by-secomapp`) — NOT BOGOS Free Gift/Upsell (`1,034` confirmed, `3.81%`; `1,075` any non-freegift `secomapp` substring; `55` uncaptured).**
- **Consequence for speed (controlled US HC3 OLS):** Pooling them **masked** a real BOGOS latency signal! Raw pooled `BOGOS` (`n = 910` US) looked flat at `+11.7 ms` (`p = 0.465`, n.s.) — **when split cleanly, `BOGOS_url_confirmed` (`n = 430` US) costs `+64.7 ms` (`+4.62%`, `95% CI [+19.2, +111.6]`, `p = 0.0050`; `5.81% > 2.5s`), whereas `Secomapp_other_affiliate` (`n = 480` US) is `-34.4 ms` (`p = 0.104`, n.s.; `3.55% > 2.5s`)!**
- **Same bug class found on:** `iCart` (`276` raw → `15` URL-confirmed, `71` other Identixweb apps → **quarantined out of the ranked US speed table!**) and `Selleasy` (`1,222` raw → `1,119` URL-confirmed, `98` other `logbase.io` apps).
- **Clean winner:** **`Rebuy` (`1,789`, `6.59%`, `100%` URL-confirmed)** is the #1 detected upsell/merchandising app in Top-1M EN/DACH Shopify stores (`US: 10.7%` vs. `DE: 2.1%`).
- **Video/chart hook:** *"Why almost every Shopify app market-share chart gets #1 wrong (49% regex bug)."*

### 2. `Horizon` Is the *Only* Theme Significantly Slower Than `Dawn` — While `Impulse` Is Significantly *Faster* on INP
- **Confounder-controlled regression vs. `Dawn` (`n = 200`; total themed pool `n = 1,564`, controlling for `CrUX rank + country + upsell_app_count + pixel_total + has_ab_testing`):**
  - **`Horizon` (`n = 59`, Free):** **`+203.6 ms` LCP (`95% CI [+67.8, +351.1] ms`, `p = 0.0027`)** and **`+27.5 ms` INP (`p = 0.0023`)**; even *after* controlling for `home_script_count` (Model 2), `Horizon` keeps **`+22.9 ms` INP (`p = 0.0103`)**. **`19.3%`** of Horizon stores fail Google's INP threshold (`> 200 ms`) and **`8.47%`** fail LCP (`> 2.5 s`).
  - **`Impulse` (`n = 104`, `$500 USD`):** **`-15.9 ms` INP (`p = 0.0059`)** vs. `Dawn` (stays `-14.6 ms`, `p = 0.0126` in Model 2). Only **`1.98%`** fail INP `> 200 ms` (**`9.7×` lower failure rate than `Horizon`**) and **`1.94%`** fail LCP `> 2.5 s`.
  - **Myth-buster:** All other 12 themes (`Prestige`, `Impact`, `Enterprise`, `Symmetry`, `Warehouse`, `Concept`, `Focal`, `Broadcast`, `Empire`, `Be Yours`, `Turbo`, `Palo Alto`) show **`p > 0.06`** vs. `Dawn` after confounder control! Even `Concept`'s famous raw lead (`1,300 ms` vs. `1,500 ms` `Dawn`) collapses to `-75.7 ms` (`95% CI [-215.7, +79.5] ms`, `p = 0.326`).
- **Official Demo architecture discovery (`15/15` HTTP 200, incl. `Turbo`!):** `Horizon`'s empty official demo ships **`56` external `<script>` tags** — **not render-blocking classic JS, but `47` `type="module"` ES chunks (`0` render-blocking)!** Compare with `Enterprise` (`48` `defer`), `Palo Alto` (`46` `defer`, highest `shopify-complexity-score: 4,540`), `Symmetry` (`1.94 MB` HTML, `cscore: 4,120`), `Focal` (`9` external scripts), and `Turbo` (`46` total, `17` external, `1` render-blocking, `cscore: 1,560`).
- **Demo vs. Live Production jump (`static HTML <script>` apples-to-apples, `215` live scans):** `Dawn` demo `43` scripts / `cscore 700` → live `96.0` (`2.23×`) / `cscore 3,090` (`4.4×`); `Impulse` `37` → `89.0` (`2.41×`); `Prestige` `37` → `97.0` (`2.62×`); `Warehouse` `40` → `113.0` (`2.83×`); `Horizon` `89` → **`119.0` (`1.34×`, highest live static script count of all 15 themes!)**; `Turbo` `46` → `101.0` (`2.20×`).
- **`small_sample: true` / no ranking claim:** `Be Yours` (`n = 15`), `Turbo` (`n = 15`), `Palo Alto` (`n = 18`).
- **Video/chart hook:** *"Shopify Horizon vs. Dawn vs. Impulse — real CrUX data from 1,564 live stores (not empty demos)."*

### 3. Stacking Upsell Apps Nearly *Triples* Your Google Core Web Vitals Failure Rate (`0 → 3` Apps)
- **Global (`n = 27,165`):**
  - `0` upsell apps (`n = 17,209`): LCP `p50 = 1,300 ms` · **`5.36% > 2.5 s`** · INP `p50 = 125 ms` · **`7.54% > 200 ms`** · `268` scripts
  - `1` app (`n = 7,565`): LCP `p50 = 1,500 ms` (`+75.2 ms` ctrl, CI `[+61.9, +88.7]`) · `6.13% > 2.5 s` · `300` scripts
  - `2` apps (`n = 1,991`): LCP `p50 = 1,600 ms` (`+164.7 ms` ctrl, CI `[+141.1, +188.6]`) · `8.94% > 2.5 s` · `315` scripts
  - `3` apps (`n = 332`): LCP `p50 = 1,700 ms` (**`+276.9 ms` ctrl, CI `[+218.9, +337.1]`**) · **`14.59% > 2.5 s` (`2.7×`!)** · **`12.27% > 200 ms` INP** · `326.5` scripts
  - `4+` apps (`n = 68`): LCP `p50 = 1,700 ms` (`+271.0 ms` ctrl, CI `[+143.0, +410.3]`) · `13.24% > 2.5 s` · **`15.15% > 200 ms` INP (`2.0×`)** · `359.5` scripts
- **Mid-market (`100k–500k`) is even sharper:** `0 → 3` apps jumps CWV LCP failure from **`5.85%` → `18.25%` (`3.1×`!)**, controlled **`+326.6 ms` (`95% CI [+226.0, +433.4] ms`)**.
- **Video/chart hook:** *"Forget medians: stacking 3 Shopify upsell apps triples your >2.5s LCP failure rate."*

### 4. Confounder Control Flips 12 of 16 Ranked US Single-App Positions — `Kaching` Stays #1 Heaviest by Far
- In `US-only` (`n = 10,208`, **`16` ranked apps** after quarantining `iCart` due to unconfirmed URLs/conflation), controlling for `CrUX rank + co-installed apps + maturity apps + paid_ads + reviews + klaviyo + sub_app` shifted **`12` of `16` rankings**:
  - **`Nosto` (`n = 135`):** dropped from `+400 ms` raw down to **`+97.2 ms` controlled (`95% CI [+23.9, +174.3]`)** *(though `20.9%` still fail INP `> 200 ms`!)*.
  - **`BOGOS` (raw `n = 910`):** pooled raw looked flat (`+11.7 ms`, `p = 0.465`, n.s.), **but decontaminated `BOGOS_url_confirmed` (`n = 430`) is `+64.7 ms` (`p = 0.0050`) vs. `Secomapp_other_affiliate` (`n = 480`) `-34.4 ms` (`p = 0.104`, n.s.)!**
  - **`Rebuy` (`n = 1,090`):** raw `+200 ms` shrinks nearly `5×` to **`+42.6 ms` controlled (`95% CI [+13.9, +71.9]`, `p = 0.0034`)**.
  - **`UpCart` (`n = 393`):** **`-46.4 ms` controlled (`p = 0.063`, n.s.)**. **`Selleasy` (`n = 486`):** **`+36.8 ms` (`p = 0.083`, n.s.)**.
  - **`Kaching` (`n = 331`):** stays **#1 raw *and* #1 controlled** at **`+395.8 ms` LCP (`+28.3%`, `95% CI [+319.8, +475.1]`, `p = 1.55e-29`)**, **`19.03% > 2.5 s` LCP (`3.7×` baseline)**, and **`+24.8 ms` INP** — and stays `+393.1 ms` even *after* controlling for `home_script_count`! *(Caveat: observational — may reflect heavy PDP bundle UI and/or Kaching's merchant/paid-social landing-page cohort.)*
  - **`Searchspring` (`n = 141`):** #2 controlled (`+277.6 ms`, `p = 2.2e-12`).
- **Worst overlapping combos:** `Rebuy + Kaching` (`n = 37`): **`27.0% > 2.5 s` LCP, `25.0% > 200 ms` INP** · `BOGOS + Kaching` (`n = 113`): **`24.1% > 2.5 s`** · `AfterSell + Kaching` (`n = 183`): **`22.4% > 2.5 s`**.

### 5. `Okendo vs. Yotpo`: Zero True Speed Difference Once You Control for Stack (`n = 3,744`)
- **Adoption (`BQ n = 27,165`):** `Yotpo`-only `2,480` · `Okendo`-only `1,264` · **`98` run BOTH simultaneously (migration residue / double billing!)**.
- **Raw myth:** In live storefront signal cohort (`n = 1,540`), `Okendo` looked slower (`1,700 ms` vs. `1,600 ms`).
- **Head-to-Head controlled test (`Okendo` vs. `Yotpo`, excluding overlap):** **`+13.5 ms` LCP (`95% CI [-21.7, +49.5] ms`, `p = 0.456`)** · **`-0.4 ms` INP (`p = 0.846`)** · stratified ATE `+21.7 ms` (`CI [-17.7, +60.3]`). **Statistically indistinguishable from zero!**
- **Why Okendo looked heavier:** Okendo merchants run heavier DTC stacks — `Klaviyo` (`86.7%` vs `77.5%`), `Gorgias` (`39.0%` vs `33.3%`), `Elevar` (`21.0%` vs `15.0%`), **`Northbeam` (`10.3%` vs `4.1%` = `2.5×`)**, and **A/B testing (`30.5%` vs `22.2%`)**.
- **Pricing catch (live `2026-12-23`):** On Okendo's live App Store card, Klaviyo/email-SMS integrations require **`Power` (`$299/mo`, `<= 3,500` orders)**, not `Growth` (`$119/mo`).

### 6. `Rebuy vs. AfterSell`: Contrary to Folklore, `Rebuy` Is *Not Slower* Than `AfterSell` (`n = 2,512`)
- **Adoption:** `Rebuy`-only `1,772` · `AfterSell`-only `740` · only `17` run both (`0.95%` of Rebuy users).
- **Speed comparison (all 3 estimators reported side-by-side):**
  - Raw median diff: `1,500 ms` vs. `1,600 ms` (**`-100 ms`**, `p = 0.046`).
  - **Model A (total controlled footprint, excl. `home_script_count`):** **`-37.5 ms` (`95% CI [-86.8, +13.3] ms`, `p = 0.146`, not statistically significant!)**.
  - **Model B (residual incl. `home_script_count`):** **`-59.0 ms` (`95% CI [-107.3, -9.1] ms`, `p = 0.021`)**.
  - **Stratified matched-strata ATE (`country × CrUX bucket`):** **`-108.9 ms` (`95% CI [-164.8, -56.5] ms`)**.
- **Interpretation:** Do **not** headline a blanket "Rebuy is faster" claim without the estimator — the defensible claim is that `Rebuy` is **not slower** than `AfterSell` (indistinguishable in Model A, modestly faster in Model B and matched strata) even though Rebuy sits in heavier enterprise stacks (`Gorgias 33.2% vs 15.5%`, `Attentive 14.0% vs 5.7%`, `Elevar 13.4% vs 8.0%`).
- **Real trade-off:** It's not raw speed — it's **OPM/per-order pricing scaling** (`Rebuy` scales with total store orders incl. POS & subscription renewals; `AfterSell` adds `$0.05–$0.07`/order above 500 monthly orders).

### 7. The A/B-Testing Speed Tax: `+173.6 ms` Controlled — Enough to Distort Your Own Lift Test
- **live storefront signal cohort (`n = 1,540`) (`n = 1,535`, controlling for `CrUX rank + country + upsell_app_count + pixel_total`):**
  - Running **any A/B-testing tool** (`n = 314`, `20.5%` of X-Ray cohort) adds **`+173.6 ms` LCP (`+11.6%`, `95% CI [+112.1, +237.4] ms`, `p = 9.76e-9`)**. LCP `> 2.5 s` failure jumps **`3.69% → 8.31%` (`2.3×`)**, INP `> 200 ms` jumps **`9.34% → 14.84%`**.
  - By tool: **`Intelligems` (`n = 217`) `+161.3 ms` (`p = 3e-6`)** · **`Convert` (`n = 64`) `+145.0 ms` (`p = 0.010`, `22.6%` fail INP `> 200 ms`!)** · **`VWO` (`n = 37`) `+59.5 ms` (`p = 0.469`, n.s.)**.
  - `small_sample: true` (no ranking claim): `AB Tasty` (`n = 9`), `Optimizely` (`n = 6`).

### 8. The `30+` Web Pixel Cliff (`7.1×` LCP Failure) + Aggregated `SALE_OF_DATA` Reality
- **live storefront signal cohort (`n = 1,540`) (`n = 1,535`):**
  - `0–9` pixels (`n = 285`): LCP `p50 = 1,300 ms` · **`3.17% > 2.5 s`** · INP **`6.99% > 200 ms`** · `296` scripts
  - `10–19` pixels (`n = 830`): LCP `p50 = 1,500 ms` · `2.65% > 2.5 s` · INP `7.20% > 200 ms` · `328` scripts
  - `20–29` pixels (`n = 349`): LCP `p50 = 1,700 ms` · `6.92% > 2.5 s` · INP `17.92% > 200 ms` · `365` scripts
  - **`30+` pixels (`n = 71`):** LCP `p50 = 2,100 ms` · **`22.54% > 2.5 s` (`7.1×`!)** · **`25.35% > 200 ms` INP (`3.6×`!)** · `398` scripts
- **Redundancy (live storefront signal cohort (`n = 1,540`)):** **`85` (`5.54%`)** run `2+` session recorders/heatmaps · **`98` (`6.38%`)** run `2+` attribution/CAPI tools (strictly among `Triple Whale`, `Northbeam`, `Elevar` — excluding `Klaviyo`/`Gorgias`) · **`18` (`1.17%`, `small_sample`)** run `2+` A/B tools.
- **Aggregated privacy signal (ZERO single-store shaming):** **`94.92%` (`1,457/1,535`, CI `[93.7, 95.9]%`)** load at least one `SALE_OF_DATA`-scoped Web Pixel (median `7`, `IQR 4–10`).

### 9. Geography Beats Any App as #1 LCP Predictor — Plus `96` Hidden Portal Subdomains at `4,000 ms`
- **Variance decomposition (`full_27k_lcp_with_scripts`, `n = 26,820`, `R² = 0.136`):** **`country` is the #1 single block** (`standalone R² = 5.50%`, `unique ΔR² = 4.51%`) — larger than `upsell_apps` (`unique ΔR² = 1.84%`), `baseline_stack_flags` (`1.29%`), `dtc_maturity_apps` (`1.24%`), or `crux_rank_bucket` (`1.16%`).
- **Controlled country latency vs. `US` (`1,400 ms`, `5.41% > 2.5 s`):**
  - **`NZ` (`n = 862`):** `1,900 ms` · **`20.71% > 2.5 s` LCP, `20.18% > 200 ms` INP** · **`+489.6 ms` (`+35.0%`) controlled!**
  - **`AU` (`n = 1,953`):** `1,700 ms` · `9.58% > 2.5 s` · **`+283.8 ms` (`+20.3%`) controlled!**
  - **`CA` (`n = 2,188`):** `1,200 ms` · `3.09% > 2.5 s` · **`-132.7 ms` (`-9.5%`) faster than `US`!**
- **Subdomain hygiene catch:** `bigquery-global-en-dach-20261101.csv` contains **`96` non-storefront portals** (`account.*`, `help.*`, `support.*`, `loyalty.*`) with median LCP **`4,000 ms` (`87.37% > 2.5 s`!)**. Deduplicating to `26,300` primary storefronts drops global `> 2.5 s` from `5.97%` → `5.61%` and lifts `R²` from `0.136 → 0.152`.

### 10. Express Checkout Is Nearly Universal — Leaving PDP/Post-Purchase-Only Upsells Vulnerable
- **`BQ 27,165`:** **`81.05%` (`22,016/27,165`, CI `[80.6, 81.5]%`)** enable Shop Pay or Apple Pay (`67.94%` enable **both**).
- **PDP measurement (two definitions reported honestly):** Broad HTML Express/Wallet check (Stage 2 multi-SKU catalog cohort, `n = 314` multi-SKU DTC PDPs): **`99.04%` (`311/314`)**. Strict dynamic-checkout payment-button regex on live PDPs (`2026-12-23`, `n = 196`): **`55.6%` (`109/196`)** actively render the direct PDP buy-it-now / Shop Pay button itself.
- **Stage 3 verified widget audit strictly verified audits (`unverified_fallback_only == false`, `n = 167`; `114` fallback-only dropped; `0` rows from earlier unverified fallback runs):**
  - `MANUAL_RULES_COLLAPSE`: **`52.0%` (`26/50`)** of `shopify_native` adapter stores · **`34.9%` (`15/43`)** of `Selleasy` stores.
  - `EXPRESS_CHECKOUT_BYPASS`: **`29.5%` (`13/44`)** of `CBB_FBT` · **`18.6%` (`8/43`)** of `Selleasy`.
  - *(Inspection-mode asymmetry noted: `25/30` verified Rebuy rows had Playwright DOM inspection vs. `8/43` Selleasy and `8/44` CBB_FBT — see [methodology.md](methodology.md).)*
- **Product bridge (exact live listing):** `Cartmatch: Cart Upsells` — **`$29/mo flat · 30-day free trial · 0% revenue share · first 25 brands`** ([apps.shopify.com/cartmatch-cart-upsells](https://apps.shopify.com/cartmatch-cart-upsells)).

---

## Deliverable Artifact Inventory

| File | Purpose | Downstream Page |
|---|---|---|
| `manifest.json` | Input SHA-256 hashes, sample sizes, dropped rows, data-quality notes | Build provenance |
| `methodology.md` | Full econometric spec, mediation rule, 9 forensic catches, caveats | Site-wide `/guides/` footnotes |
| `store-examples-100.json` + `.csv` | `100` unique live-verified (`100/100` HTTP 200) multi-SKU brands across 8 categories (`100/100` comp-probed, clean formatted shipping thresholds, currency-mismatch guard, `25,000+` caps, unified upsell source, HTTPS-verified `og_image_url` + `og_image_quality`) | `/tools/shopify-store-examples` |
| `theme-dossiers.json` + `.csv` | `15` themes, **`15/15`** official demo `module`/`defer`/`async`/`cscore` scans, controlled M1/M2 vs. `Dawn`, ecosystem fingerprints, **`128/128`** live-verified same-theme examples | `/tools/shopify-themes/<slug>` |
| `speed-benchmark.json` + `tables/*.csv` | Full distributions, CIs, CWV thresholds, 9 HC3 regressions, partial $R^2$, overlaps, A/B & pixel taxes, country latency, playbook | `/guides/shopify-speed-optimization-data` |
| `upsell-apps-benchmark.json` | Raw vs. decontaminated shares, country/bucket adoption, co-installs, Stage 3 verified widget audit (`n=167`), Express Checkout, live-verified TCO matrix (`250–10k` orders), Pick/Skip matrix | `/compare/best-shopify-upsell-apps` |
| `head-to-head/okendo-vs-yotpo.json` | Direct controlled H2H (`n=3,744` excl. `98` overlap), stack affinity, verified pricing, **`10/10`** live-verified brands (`5` each) | `/compare/okendo-vs-yotpo` |
| `head-to-head/rebuy-vs-aftersell.json` | Direct controlled H2H (`n=2,512` excl. `17` overlap), stack affinity, verified pricing, **`10/10`** live-verified brands (`5` each) | `/compare/rebuy-vs-aftersell` |

---

## Methodological Caveats & Transparency Notes

1. **Red-Team Check #3 PASSED (`FAILS: 0, WARNS: 0`):** `100/100` `store-examples-100`, `128/128` `theme-dossiers` examples (confirmed same `theme_schema_name`!), `20/20` `head-to-head` examples, and `15/15` official theme demos all returned `HTTP 200`, active Shopify, non-password-protected on `2026-12-23`.
2. **Low-sample themes (`small_sample: true`):** `Be Yours` (`n = 15`), `Turbo` (`n = 15`), `Palo Alto` (`n = 18`). Do **not** publish ranking claims on these 3 themes without expanding sample size above `n >= 20`.
3. **Secondary pricing tags:** Vendor tiers marked with `*` in `upsell-apps-benchmark.json` / `head-to-head/*.json` (e.g., `Kaching`, `Searchspring`, `Yotpo` 5k+, `Stamped.io`, `Reviews.io`, `AfterSell` per-order overage) should display `"approx. / check vendor approval screen"` until confirmed in-app.
4. **Rank-tier composition of `store-examples-100`:** `77` Growing Specialist (`250k–1M`), `16` Mid-Market DTC (`50k–250k`), `7` Category Leader (`<= 50k`) — reflecting the underlying live storefront signal cohort (`n = 1,540`) universe, which aligns closely with CartMatch's `500–5,000 orders/mo` peer cohort (zero manual cherry-picking bias).
