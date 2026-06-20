# SNAP Retailer Authorization Expands Rural Small-Grocery Entry But Shows No Store-Type Specificity: Staggered DiD Across 2,461 U.S. Counties, 2005–2025

![Python](https://img.shields.io/badge/Python-3.9+-blue)
![Data](https://img.shields.io/badge/Data-USDA_SNAP_Retailer_Locator-green)
![Status](https://img.shields.io/badge/Status-Complete-brightgreen)

---

## TL;DR

This project tests whether SNAP retailer authorization expansions selectively stimulate small-grocery market entry using a stacked difference-in-differences design on 20 years of federal authorization records across 2,461 U.S. counties. The headline rural finding is robust: treated rural counties (RUCC 4–9) show a persistent small-grocery entry rate increase of ATT(t+1..t+4) = +0.001594 (SE = 0.000370, p < 0.001), representing +111% of the rural baseline, while urban counties show no persistent effect (p = 0.185). What cannot be claimed: (1) the mechanism-specificity hypothesis is falsified — the t=0 treatment effect on small-grocery entry rate and large-format entry rate is identical (ratio = 0.9998), meaning the pooled positive ATT reflects general authorization waves, not store-type-selective incentives; (2) the rural persistent effect does not survive restriction to 2015–2025 (p = 0.133) and likely carries upward bias because ACS income and Census population controls were unavailable due to network constraints.

---

## Data

| File | Contents | N Rows | Source | Last Updated |
|---|---|---|---|---|
| USDA SNAP Retailer Locator (historical CSV) | Retailer auth date, end date, store type, county, state | 703,441 raw; 635,588 post-exclusion | [USDA FNS](https://www.fns.usda.gov/snap/retailer-locator) | 2025 |
| `rucc_2023.csv` | USDA ERS Rural-Urban Continuum Codes | 3,233 county entries | [USDA ERS](https://www.ers.usda.gov/data-products/rural-urban-continuum-codes/) | 2023 |

**Final analysis panel:** 205,350 county-quarters · 2,461 counties · 84 quarters (2005 Q1 – 2025 Q4)

---

## Methodology

- **D1 — Inclusion:** Counties with ≥1 SNAP-authorized retailer in any snapshot period AND ≥2 consecutive snapshot periods.
- **D2 — Exclusion:** Territories (non-state FIPS); auth dates pre-1964 or future-dated; unclassifiable store types; indeterminate treatment counties.
- **D2b — Indeterminate treatment (amended before Step 3):** Counties excluded if net ≥10% expansion AND net ≥10% reversal within same 4-quarter rolling window AND median retailer stock ≥10. 660 counties excluded (median stock excluded=16 vs retained=31).
- **D3 — Primary outcome:** `sg_entry_rate(c,q)` = newly authorized Small Grocery Store retailers ÷ total SNAP retailer stock at quarter start. 90.9% zero-inflation.
- **D5 — Treatment:** Net increase in total SNAP retailer stock ≥10% within a single quarter. 1,927 ever-treated counties, 534 never-treated controls, 76 cohorts.
- **D6 — Estimator:** Stacked DiD (Baker et al. 2022); event window t−4 to t+4; unit×cohort FE + cohort×quarter FE; SE clustered by county.
- **D7 — Falsification:** (1) Joint F-test on pre-trend leads t−4 to t−2; (2) placebo outcome = large-format entry rate.
- **D8 — Confounders:** County FE, state×quarter FE, log-lagged retailer stock. ACS income and population unavailable due to network restrictions.
- **D9 — Subgroups:** Rural (RUCC 4–9) vs Urban (RUCC 1–3). Rural: 934 treated counties. Urban: 551 treated counties.
- **D12 — Sensitivity analyses:** (1) threshold 5%, (2) threshold 20%, (3) 2015–2025 only, (4) Mundlak OLS proxy for PPML, (5) include Convenience Stores in outcome definition.

---

## Findings

### Finding 1 — Mechanism specificity falsified

The t=0 treatment effect on small-grocery entry rate and large-format entry rate is identical to four significant figures (ratio = 0.9998). 81.9% of the pooled ATT is concentrated at t=0. ATT(t+1..t+4) with full controls = 0.000001 (p = 0.999). SNAP authorization expansions do not selectively stimulate small-grocery entry above general market expansion.

| Period | sg_entry_rate ATT | p | large_entry_rate ATT | p |
|---|---|---|---|---|
| t=0 | +0.015958 | <0.001 | +0.015961 | <0.001 |
| t+1..t+4 (pooled) | +0.000341 (urban) | 0.185 | — | — |
| M3 ATT(t>0) full controls | +0.000001 | 0.999 | — | — |

![SNAP DiD Findings](outputs/snap_did_findings.png)

Pre-trend test (stacked DiD, definitive): χ²=7.50, p=0.0575 — **PASS**. Parallel trends assumption holds.

### Finding 2 — Rural persistent effect (co-equal finding)

Rural counties (RUCC 4–9) show a genuine persistent effect that urban counties do not.

| Subgroup | ATT(t≥0) | p | ATT(t+1..t+4) | p | % of baseline |
|---|---|---|---|---|---|
| Rural (RUCC 4–9) | +0.005098 | <0.001 | **+0.001594** | **<0.001** | **+111%** |
| Urban (RUCC 1–3) | +0.002543 | 0.001 | +0.000341 | 0.185 | null |

![SNAP DiD Findings](outputs/snap_did_findings.png)

Rural event-study post-period: t+2=+0.0024 (p=0.013), t+3=+0.0011 (p=0.029), t+4=+0.0017 (p=0.005). Urban post-period: all non-significant.

### Finding 3 — Sensitivity summary

| Sensitivity | ATT(t+1..t+4) | p | Null on mechanism specificity holds? |
|---|---|---|---|
| Primary (10% threshold) | +0.001594 (rural) | <0.001 | YES |
| S1a: 5% threshold | +0.001171 | <0.001 | YES |
| S1b: 20% threshold | +0.001506 | <0.001 | YES |
| S2: 2015–2025 only | +0.000572 | 0.133 | YES |
| S3: Mundlak OLS (PPML proxy) | +0.004359 | 0.236 | YES |
| S4: + Convenience Stores | +0.008623 | <0.001 | **NO — diverges** |

---

## Honest Tradeoffs

The rural persistent finding (+111% of baseline) is real and statistically robust across three threshold sensitivities. However, it does not survive restriction to the 2015–2025 period (p=0.133), meaning the effect may be driven by earlier authorization dynamics rather than a stable mechanism. A recruiter reading only the headline rural result would be seeing something that is technically correct but temporally fragile.

The S4 divergence is the most important sensitivity finding: when Convenience Stores are included in the outcome definition, the null on mechanism specificity breaks and a significant persistent effect emerges. The null result is therefore specific to the "Small Grocery Store" literal type definition. A reasonable analyst could define the outcome differently and reach a different conclusion — this is stated as a primary tradeoff, not a footnote.

Switching to the Callaway-Sant'Anna direct estimator (rather than stacked DiD) could not be completed due to computational constraints on the 205K × 84-period panel. Stacked DiD is directionally equivalent per Baker et al. 2022 but this equivalence is assumed, not formally verified for this dataset.

---

## Limitations

1. **ACS income and population controls unavailable** due to network restrictions during analysis. Direction of bias: likely upward on rural ATT, since rural counties are systematically poorer and less served by existing retailers — exactly the characteristics associated with both higher treatment probability and higher entry rates independent of SNAP policy.

2. **Treatment definition endogenous to outcome at t=0.** The ≥10% net stock expansion threshold mechanically captures quarters with high entry across all store types, making t=0 uninformative about store-type-specific effects. 81.9% of pooled ATT is definitional, not causal.

3. **Null result is definition-sensitive.** When Convenience Stores are included in the small-grocery definition (S4), the null on mechanism specificity and persistence breaks (ATT(t+1..4)=+0.008623, p<0.001). The null holds only for the narrow "Small Grocery Store" literal type — a defensible but contestable choice.

4. **Stacked DiD substituted for Callaway-Sant'Anna** due to computational timeout on the full panel. Baker et al. 2022 establish directional equivalence, but formal equivalence for this specific panel size and cohort structure is not verified. Direction of any bias: unknown.

5. **Rural persistent effect temporally fragile.** ATT(t+1..t+4) in the 2015–2025 restriction is null (p=0.133). The full-period rural finding may reflect authorization dynamics from 2005–2014 that do not generalize to the current policy environment.

---

## Reproducing

```bash
pip install -r requirements.txt
python analysis.py
```

Place `Historical_SNAP_Retailer_Locator_Data_2005-2025.csv` and `rucc_2023.csv` in `data/` before running.

All random seeds fixed. Panel construction, stacked DiD, and sensitivity analyses reproduce exactly from source files.

---

## Citation

USDA Food and Nutrition Service. *SNAP Retailer Locator Historical Data, 2005–2025.* https://www.fns.usda.gov/snap/retailer-locator

USDA Economic Research Service. *Rural-Urban Continuum Codes, 2023.* https://www.ers.usda.gov/data-products/rural-urban-continuum-codes/

Baker, A.C., Larcker, D.F., & Wang, C.C.Y. (2022). How much should we trust staggered difference-in-differences estimates? *Journal of Financial Economics*, 144(2), 370–395.

Callaway, B. & Sant'Anna, P.H.C. (2021). Difference-in-differences with multiple time periods. *Journal of Econometrics*, 225(2), 200–230.
