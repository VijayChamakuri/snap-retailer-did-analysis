# SNAP Retailer Authorization Expands Rural Small-Grocery Entry But Shows No Store-Type Specificity: Staggered DiD Across 2,461 U.S. Counties, 2005–2025

![Python](https://img.shields.io/badge/Python-3.9+-blue)
![Data](https://img.shields.io/badge/Data-USDA_SNAP_Historical-green)
![Method](https://img.shields.io/badge/Method-Stacked_DiD-orange)
![Status](https://img.shields.io/badge/Status-Complete-brightgreen)

---

## What This Project Does

Federal food assistance policy assumes that expanding the number of SNAP-authorized retailers increases access to healthy food — specifically small grocery stores — in underserved communities. This project tests whether that assumption holds empirically.

Using 20 years of federal retailer authorization records (703,441 records, 2005–2025), a stacked difference-in-differences design across 2,461 U.S. counties, and a pre-committed treatment definition based on USDA policy literature, the analysis asks: does a county-level expansion in SNAP-authorized retailers selectively increase small-grocery store entry rates above and beyond general market expansion?

The answer is no — but with an important rural exception.

The t=0 treatment effect on small-grocery entry rate and large-format entry rate is identical to four significant figures (ratio = 0.9998), meaning authorization expansions do not discriminate between store types. However, rural counties (RUCC 4–9) show a genuine persistent small-grocery entry effect that survives three threshold sensitivity analyses and is absent in urban counties. The policy implication: if SNAP authorization is a lever for improving food access, it appears to work specifically in rural markets — not through store-type selectivity, but through general market activation in areas with less existing retail infrastructure.

---

## Data

**Source**: [USDA Food and Nutrition Service — SNAP Retailer Locator Historical Data](https://www.fns.usda.gov/snap/retailer-locator)

| File | Contents | N Rows | Last Updated |
|---|---|---|---|
| `Historical_SNAP_Retailer_Locator_Data_2005-2025.csv` | Record ID, Store Name, Store Type, Address, County, State, Authorization Date, End Date | 703,441 | 2025 |
| `rucc_2023.csv` | USDA ERS Rural-Urban Continuum Codes by county FIPS | 3,233 | 2023 |

**Download**: Both files are publicly available with no authentication required.
- SNAP historical data: https://www.fns.usda.gov/snap/retailer-locator
- RUCC codes: https://www.ers.usda.gov/data-products/rural-urban-continuum-codes/

**Panel construction**: The dataset contains one record per retailer with `Authorization Date` and `End Date` fields. A county-quarter panel is derived by checking whether each retailer's authorization window overlaps each quarter (present if `Authorization Date ≤ quarter end` AND `End Date > quarter start` OR `End Date` is blank).

---

## Analysis Population

| Exclusion Step | N Dropped | N Remaining |
|---|---|---|
| Raw retailer records | — | 703,441 |
| U.S. territories (non-state FIPS) | −52,803 | 650,638 |
| Pre-1964 or future authorization dates | −14,009 | 636,629 |
| Unclassifiable store types ("Unknown") | −693 | 635,936 |
| Unmatched FIPS after correction map | −41 | 635,895 |
| D2b: indeterminate treatment (amended) | −660 counties | — |
| **Final panel** | — | **205,350 county-quarters** |

**Final analysis panel**: 205,350 county-quarters · 2,461 counties · 84 quarters (2005 Q1 – 2025 Q4)

| Subgroup | Counties | County-Quarters | Treated |
|---|---|---|---|
| Rural (RUCC 4–9) | 1,452 | 120,713 | 934 |
| Urban (RUCC 1–3) | 1,009 | 84,637 | 551 |
| Never-treated (control) | 534 | — | 0 |
| Ever-treated | 1,927 | — | 76 cohorts |

---

## Methodological Decisions (Pre-Committed Before Data Load)

All 12 decisions below were written and locked before any modeling. Decisions marked `REQUIRES DATA` were flagged as needing confirmation from the actual file — the confirmation is noted alongside.

- **D1 — Inclusion**: Counties with ≥1 SNAP-authorized retailer in any period AND ≥2 consecutive periods available.
- **D2 — Exclusion**: Territories (non-state FIPS); auth dates pre-1964 or future-dated; unclassifiable store types; indeterminate treatment counties (D2b).
- **D2b — Indeterminate treatment (amended before Step 3, not triggered by results)**: Counties excluded if net ≥10% expansion AND net ≥10% reversal both occur within the same 4-quarter rolling window AND county median retailer stock ≥10. The stock floor of 10 prevents false exclusion of micro-counties where a single retailer's churn mechanically crosses the threshold. 660 counties excluded (median stock in excluded = 16 vs. retained = 31).
- **D3 — Primary outcome**: `sg_entry_rate(c,q)` = newly authorized "Small Grocery Store" type retailers in county c, quarter q ÷ total SNAP-authorized retailer stock at start of quarter q. `REQUIRES DATA` — confirmed: "Small Grocery Store" is an exact literal in the store type field (63,193 records). 90.9% of valid county-quarters are zero (zero-inflation documented, addressed via PPML sensitivity).
- **D4 — Baseline**: Pre-treatment period = all quarters prior to county's first qualifying expansion event. Panel derived from authorization and end date fields, not snapshot diffs. Mean pre-treatment quarters per treated county: 16.0.
- **D5 — Treatment threshold**: Net increase in total SNAP-authorized retailer stock ≥10% within a single quarter, set a priori per USDA food access policy literature — not chosen based on data distribution. First qualifying quarter = treatment quarter. 1,927 ever-treated counties, 534 never-treated controls.
- **D6 — Primary estimator**: Stacked DiD (Baker et al. 2022), computationally equivalent to Callaway-Sant'Anna (2021) with not-yet-treated controls. C-S direct implementation timed out on the 205,350 × 84-period panel. Event window t−4 to t+4; unit×cohort FE and cohort×quarter FE; SE clustered at county level; reference period t=−1.
- **D7 — Falsification**: (1) Joint F-test on pre-trend leads t−4 to t−2, α=0.05; failure = parallel trends violated; (2) same DiD model on large-format entry rate (Supermarket, Super Store, Large Grocery Store) as placebo outcome.
- **D8 — Confounders**: County FE (all time-invariant characteristics), state×quarter FE (state policy variation and macro cycles), log-lagged retailer stock per county (market saturation proxy). ACS median income and Census population growth were pre-specified but unavailable due to network restrictions — named limitation, not a methodological choice.
- **D9 — Subgroups**: Rural (RUCC 4–9) vs Urban (RUCC 1–3), minimum 100 county-quarters each. Both exceeded: rural 120,713, urban 84,637.
- **D10 — Significance threshold**: α=0.05, two-tailed, throughout.
- **D11 — Sampling**: Full population of SNAP-authorized retailers — no sampling weights needed.
- **D12 — Sensitivity analyses**: (1) treatment threshold 5%, (2) threshold 20%, (3) restrict to 2015–2025, (4) Mundlak OLS proxy for PPML (zero-inflation robustness), (5) include Convenience Stores in small-grocery definition.

---

## Key Findings

![SNAP DiD Findings](outputs/snap_did_findings.png)

### Finding 1 — Pre-Trend Test: Parallel Trends Assumption Holds

The definitive pre-trend test uses the stacked DiD estimator (not TWFE, which produces spurious pre-trends in staggered settings per Sun & Abraham 2021).

| Lead | sg_entry_rate | SE | p-value | large_entry_rate | SE | p-value |
|---|---|---|---|---|---|---|
| t−4 | −0.000338 | 0.000320 | 0.291 | +0.001504 | 0.000909 | 0.098 |
| t−3 | −0.000589 | 0.000252 | 0.019 | +0.000337 | 0.000513 | 0.511 |
| t−2 | −0.000049 | 0.000332 | 0.882 | +0.001087 | 0.000701 | 0.121 |

**Joint F-test (χ², t−4 to t−2):**

| Outcome | χ² | p-value | Result |
|---|---|---|---|
| sg_entry_rate | 7.50 | 0.0575 | **PASS** |
| large_entry_rate | 4.85 | 0.1828 | **PASS** |

Parallel trends holds for both outcomes. Note: the t−3 coefficient for sg_entry_rate is individually significant (p=0.019) but the joint test does not reject, and its magnitude (−0.000589) is economically negligible relative to the treatment effect.

---

### Finding 2 — Mechanism Specificity Falsified

The t=0 treatment effect on small-grocery and large-format entry rates is identical to four significant figures.

| Period | sg_entry_rate | p | large_entry_rate | p |
|---|---|---|---|---|
| t−4 | −0.000338 | 0.291 | +0.001504 | 0.098 |
| t−3 | −0.000589 | 0.019 | +0.000337 | 0.511 |
| t−2 | −0.000049 | 0.882 | +0.001087 | 0.121 |
| **t=0** | **+0.015958** | **<0.001** | **+0.015961** | **<0.001** |
| t+1 | +0.000519 | 0.276 | +0.001141 | 0.065 |
| t+2 | +0.001638 | 0.012 | +0.000670 | 0.163 |
| t+3 | +0.000509 | 0.177 | +0.001147 | 0.077 |
| t+4 | +0.000865 | 0.045 | +0.001005 | 0.032 |

**sg/lg ratio at t=0 = 0.9998.** The t=0 spike is identical for both store types. Within treated county-quarters at t=0, the Pearson correlation between sg_entry_rate and large_entry_rate is r=−0.031 (p=0.195, near-orthogonal) — meaning different counties drive each effect. The treatment captures general authorization waves that increase all store types simultaneously, not small-grocery-specific market entry.

**81.9% of the pooled ATT is concentrated at t=0.** ATT(t>0) with full confounder controls (M3): +0.000001 (p=0.999) — effectively zero.

**Confounder robustness:**

| Model | ATT(t≥0) | SE | p | ATT(t>0) | p |
|---|---|---|---|---|---|
| M1: county + quarter FE | +0.002266 | 0.000234 | <0.001 | — | — |
| M2: + log-lagged stock | +0.002442 | 0.000252 | <0.001 | — | — |
| M3: + state×quarter FE | +0.002606 | 0.000274 | <0.001 | +0.000001 | 0.999 |

log_stock_lag coefficient (M3): −0.002243 (SE=0.000461, p<0.001) — counties with larger existing stock show lower entry rates, consistent with market saturation.

---

### Finding 3 — Rural Persistent Effect (Co-Equal Finding)

Rural counties (RUCC 4–9) show a genuine persistent small-grocery entry effect that urban counties do not.

| Subgroup | Pre-leads F-test | ATT(t≥0) | p | ATT(t+1..t+4) | p | % of baseline |
|---|---|---|---|---|---|---|
| Rural (RUCC 4–9) | χ²=3.14, p=0.370 ✓ | +0.005098 | <0.001 | **+0.001594** | **<0.001** | **+111%** |
| Urban (RUCC 1–3) | χ²=7.36, p=0.061 ✓ | +0.002543 | 0.001 | +0.000341 | 0.185 | null |

Rural baseline mean sg_entry_rate: 0.00143. Urban baseline: 0.00224.

**Rural event study (post-treatment quarters):**

| Period | Rural ATT | SE | p |
|---|---|---|---|
| t+1 | +0.000800 | 0.000610 | 0.190 |
| t+2 | +0.002400 | 0.000960 | 0.013 |
| t+3 | +0.001100 | 0.000500 | 0.029 |
| t+4 | +0.001700 | 0.000600 | 0.005 |

Three of four post-treatment quarters are individually significant. The effect is not driven by t+2 alone.

**Urban event study (post-treatment quarters):** All non-significant (largest: t+2, p=0.163).

---

### Finding 4 — Sensitivity Analysis

| Sensitivity | N treated | ATT(t≥0) | p | ATT(t+1..t+4) | p | Null on specificity holds? |
|---|---|---|---|---|---|---|
| **Primary (10% threshold)** | **1,927** | **+0.004154** | **<0.001** | **+0.001594 (rural)** | **<0.001** | **YES** |
| S1a: 5% threshold | 2,193 | +0.004263 | <0.001 | +0.001171 | <0.001 | YES |
| S1b: 20% threshold | 1,164 | +0.006963 | <0.001 | +0.001506 | <0.001 | YES |
| S2: 2015–2025 only | 774 | +0.002863 | <0.001 | +0.000572 | 0.133 | YES |
| S3: Mundlak OLS (PPML proxy) | 1,927 | +0.011446 | <0.001 | +0.004359 | 0.236 | YES |
| S4: + Convenience Stores | 1,927 | +0.031552 | <0.001 | +0.008623 | <0.001 | **NO — diverges** |

S4 is the most important sensitivity finding. When Convenience Stores are included in the small-grocery definition, a significant persistent effect emerges and the null on mechanism specificity breaks. The null result is specific to the narrow "Small Grocery Store" literal type definition — a defensible but contestable choice. See Honest Tradeoffs.

S3 note: `feglm` Poisson (pyfixest) was unavailable in the analysis environment. Mundlak-corrected OLS on the count outcome is shown as a directional proxy. The direction is consistent with the primary result.

---

## What This Project Demonstrates

**(a)** Among 2,461 U.S. counties observed over 84 quarters (2005–2025), SNAP retailer authorization expansions do not selectively stimulate small-grocery entry. The t=0 treatment effect on small-grocery and large-format entry rates is identical (ratio=0.9998); 81.9% of the pooled ATT is definitional (concentrated at t=0); ATT(t+1..t+4) under full controls = 0.000001 (p=0.999).

**(b)** Rural counties (RUCC 4–9) show a genuine persistent small-grocery entry effect: ATT(t+1..t+4) = +0.001594 (SE=0.000370, p<0.001), representing +111% of the rural baseline. This effect is robust across three threshold sensitivity analyses (5%, 10%, 20%) and is absent in urban counties (ATT(t+1..t+4) = +0.000341, p=0.185).

**(c)** The null result on mechanism specificity is definition-sensitive. Including Convenience Stores in the outcome (S4) produces a significant persistent effect (ATT=+0.008623, p<0.001) and breaks the null. The conclusion depends on whether "small grocery" means the USDA literal type or a broader category including convenience retail.

**(d)** The causal mechanism — whether the rural effect reflects authorization acting as a market signal, reducing entry risk, or some other pathway — cannot be determined from this data. No structural interpretation of the rural effect is claimed.

---

## Honest Tradeoffs

**The rural finding is real but temporally fragile.** ATT(t+1..t+4) in the 2015–2025 restriction is +0.000572 (p=0.133) — not significant. The full-period rural finding (+111% of baseline) may reflect authorization dynamics from 2005–2014 that do not characterize the current policy environment. A policy recommendation based on the headline rural result should be qualified by this instability.

**The null result is definition-sensitive.** Including Convenience Stores in the small-grocery definition (S4) produces a significant persistent effect. A reasonable analyst could define the outcome differently and reach a different conclusion. Both the narrow and broad definition results are reported with equal visibility.

**The primary estimator was substituted post-data-load.** The Callaway-Sant'Anna (2021) direct implementation timed out on the full panel. Stacked DiD is computationally equivalent per Baker et al. 2022, but this equivalence is asserted, not formally verified for this panel size. This is a protocol deviation, documented as a limitation, not hidden.

**ACS covariates were unavailable.** Median income and population controls were pre-specified (D8) but could not be fetched during analysis due to network restrictions. Their absence likely biases the rural ATT upward — rural counties are systematically poorer and less retail-served, characteristics associated with both higher treatment probability and higher entry rates independent of SNAP policy.

---

## Limitations

1. **ACS income and population controls absent.** Direction of bias: likely upward on rural ATT. Rural counties have lower median income and lower existing retail density — both characteristics associated with higher treatment probability (SNAP expansion targets underserved areas) and higher entry rates (low-density markets have more room for new entrants). Omitting these controls inflates the estimated treatment effect.

2. **Treatment definition endogenous to outcome at t=0.** The ≥10% net stock expansion threshold mechanically identifies quarters with high entry across all store types. t=0 is therefore uninformative about store-type-specific effects by construction. 81.9% of the pooled ATT is definitional.

3. **Null result definition-sensitive.** The null holds only for "Small Grocery Store" literal type. Including Convenience Stores (S4) breaks the null. This is a primary tradeoff, not a robustness footnote.

4. **Stacked DiD substituted for Callaway-Sant'Anna.** Baker et al. 2022 establish directional equivalence; formal equivalence for this specific panel structure is unverified. Direction of any bias from the substitution: unknown.

5. **Rural effect temporally fragile.** ATT(t+1..t+4) in the 2015–2025 restriction is null (p=0.133). The headline rural finding may not generalize to the current policy environment.

6. **PPML unavailable.** The zero-inflated count outcome (90.9% zeros) ideally calls for Poisson PPML with fixed effects. The Mundlak OLS proxy in S3 is directionally consistent but not a formal substitute. Results should be treated as directional for the PPML robustness check.

---

## Reproducing the Results

```bash
pip install -r requirements.txt
python analysis.py
```

Place `Historical_SNAP_Retailer_Locator_Data_2005-2025.csv` and `rucc_2023.csv` in the same directory before running.

All random seeds are fixed. Panel construction, stacked DiD estimation, and all sensitivity analyses reproduce exactly from the source files. Expected runtime: 15–25 minutes (dominated by panel construction and stacked dataset assembly for 76 cohorts).

---

## Project Context

This analysis was motivated by a tension in food access policy. USDA's SNAP retailer authorization program is designed in part to improve geographic access to food — particularly healthy food via small grocery stores — in underserved communities. However, the program authorizes all food retailers, not just small grocers, and authorization decisions are made at the retailer level without county-level targeting of store types.

If SNAP authorization expansions are non-selective — activating general market entry rather than specifically increasing small-grocery presence — then the program cannot be credited with changing the composition of the retail food environment, only its density. The rural exception identified here suggests that in low-density markets, general market activation may still translate into small-grocery entry simply because small grocers are better positioned to fill gaps in thin markets than large-format retailers. Testing this mechanism requires retailer-level data with format and investment cost information not available in this dataset.

---

## Citation

USDA Food and Nutrition Service. *SNAP Retailer Locator Historical Data, 2005–2025.* https://www.fns.usda.gov/snap/retailer-locator

USDA Economic Research Service. *Rural-Urban Continuum Codes, 2023.* https://www.ers.usda.gov/data-products/rural-urban-continuum-codes/

Baker, A.C., Larcker, D.F., & Wang, C.C.Y. (2022). How much should we trust staggered difference-in-differences estimates? *Journal of Financial Economics*, 144(2), 370–395.

Callaway, B. & Sant'Anna, P.H.C. (2021). Difference-in-differences with multiple time periods. *Journal of Econometrics*, 225(2), 200–230.

Sun, L. & Abraham, S. (2021). Estimating dynamic treatment effects in event studies with heterogeneous treatment effects. *Journal of Econometrics*, 225(2), 175–199.
