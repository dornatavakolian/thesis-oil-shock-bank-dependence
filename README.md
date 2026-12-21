[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25236779.svg)](https://doi.org/10.5281/zenodo.25236779)

# The Effect of Extreme Oil Shocks on the Dependence of Large European Banks

Code, results and pre-registration log for the **MBA thesis**
*The Effect of Extreme Oil Shocks on the Dependence of Large European Banks: The Role of Geopolitical Tensions, Persistence and a Comparison with Other Commodities* (extreme Brent shocks and the co-crash of 20 large European banks, 2007–2026).

> **فارسی (خلاصه):** این مخزن همه‌ی نوتبوک‌های Colab، خروجی‌های عددی، نمودارها و پروتکل پیش‌ثبت پایان‌نامه را نگه می‌دارد.
> نتیجه‌ی اصلی: در روزهای جهش شدید نفت (۱٪ شدیدترین روزها در هر جهت) همراهی سقوط بانک‌ها حدود یک‌سوم بیشتر می‌شود (δ ≈ 0.20 در برابر β ≈ 0.60)؛
> اثر صعودی و نزولی تقریباً یکسان است؛ شواهدی از نامتقارنی، تقویت با تنش ژئوپلیتیکی یا تعدیل با اندازه‌ی بانک یافت نشد.

## What is in this repository

| Path | Content |
|---|---|
| `notebooks/01_main_analysis_H1-H4.ipynb` | Main analysis (H1–H4), date-block bootstrap, robustness |
| `notebooks/02_exploratory_holdout_test.ipynb` | Post-hoc hypothesis (euro vs non-euro) tested on independent banks — **not confirmed** |
| `notebooks/03_holm_baseline_placebo.ipynb` | Holm adjustment, baseline coefficient, placebo test (gold, copper, natural gas, S&P 500) |
| `notebooks/04_H5_persistence.ipynb` | H5: persistence of the effect over the following 5 trading days |
| `notebooks/05_H5_replication_holdout.ipynb` | Replication of H5 on independent banks (**replicated; see docs/RESULTS_SUMMARY.md**) |
| `notebooks/06_extended_descriptives_robustness.ipynb` | Descriptive statistics and additional sensitivity analyses (run after the main results were finalised) |
| `notebooks/07_data_quality_and_unit_root.ipynb` | Data-quality check of extreme daily returns (adjusted vs unadjusted prices) and ADF/Jarque–Bera tests |
| `notebooks/archive/` | First specification (Lee–Mykland jumps); superseded, kept for transparency |
| `docs/PREREGISTRATION.md` | Hypotheses, decision rules and the time-ordered decision log |
| `docs/RESULTS_SUMMARY.md` | All results in one place, including unfavourable ones |
| `results/` | Result tables (CSV) copied from the executed notebooks |
| `figures/` | Figures used in the thesis |
| `data/README.md` | Data sources and redistribution policy |

The notebooks in `notebooks/` are the **executed versions** (outputs saved), exactly as run for the thesis (data downloaded between 2026-11-29 and 2026-12-07). Re-running later may change numbers slightly because Yahoo Finance/FRED data are updated; the thesis numbers refer to the saved outputs.

## How to run

1. Open a notebook in Google Colab (File → Open notebook → GitHub, or upload the `.ipynb`).
2. `Runtime → Run all`. Each notebook downloads its own data (Yahoo Finance, FRED, ECB, GPR).
3. Parameters (quantile, shock threshold, bootstrap replications, seeds) are fixed in the first code cell. **Do not change them after seeing results.**
4. Approximate runtimes on a standard Colab CPU: notebook 01 ≈ 30 min; 02 ≈ 40 min; 03 ≈ 45 + 30 min; 04 ≈ 45 min; 05 ≈ 45 min; 06 ≈ 45 min.

## Method in one paragraph

An *extreme oil shock* is a day on which the Brent log return, standardised by its lagged EWMA volatility (λ = 0.94), lies in the lowest or highest 1% of the sample (51 days each). For every bank, a 5% quantile regression of the equal-weighted return of the other banks on the bank's return is estimated, with an interaction between the bank return and the shock indicator (state variables lagged one day). Inference uses a date-block bootstrap (block = 10 days) that resamples the same dates for all banks; Holm adjustment is applied to the five primary tests. See the thesis (Chapter 3) for details.

## Data policy

Raw Yahoo Finance prices are not redistributed (terms of use); notebooks download them. FRED, ECB and GPR data are public. See `data/README.md`.

## Honest-reporting notes

* The shock definition was changed once, after a first specification (Lee–Mykland jumps) yielded only one upward jump; the change and its reason are logged in `docs/PREREGISTRATION.md`.
* The additional sensitivity analyses in notebook 06 show that the upward-shock effect is sensitive to the shock threshold and that the downward-shock effect is absent in 2007–2013; see `docs/RESULTS_SUMMARY.md`.
* The size variable is a traded-value (liquidity) proxy, not total assets; VIX replaces VSTOXX.

## License and citation

Code: MIT (see `LICENSE`). Please cite the thesis (see `CITATION.cff`). A tagged release can be archived on Zenodo to obtain a DOI.


## Repository link and citation
https://github.com/dornatavakolian/thesis-oil-shock-bank-dependence  
DOI: https://doi.org/10.5281/zenodo.25236779  
Author: Dorna Tavakolian (MIT license). See `CITATION.cff`.
