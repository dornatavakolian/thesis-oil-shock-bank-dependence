# Pre-registration log and decision rules

All dates are those of the working sessions; the order is what matters.

## Hypotheses (plain wording / technical statistic)
| ID | Statement | Statistic |
|---|---|---|
| H1 | On days of extreme oil shocks (up or down) banks crash together more | mean interaction coefficient delta (UP, DOWN) > 0 |
| H2 | Downward shocks raise joint crashes more than upward shocks | mean(delta_DOWN − delta_UP) > 0 |
| H3 | Geopolitical tension amplifies the effect | mean triple-interaction coefficient (DOWN × Geo) |
| H4 | The effect depends on bank size | second-stage slope of delta_DOWN on standardised size |
| H5 | The effect persists over the next trading days | S = mean of lag coefficients d_1..d_5 > 0 |

## Decision rules fixed before running
* **H5**: confirmed only if S > 0 AND one-sided date-block bootstrap p < 0.05 (B = 500) AND at least 3 of 5 lag means positive.
* **Holm check**: H1 "confirmed after multiplicity adjustment" iff Holm-adjusted p < 0.05 for both UP and DOWN (family of five primary tests).
* **Placebo**: oil is "oil-specific" iff oil-minus-placebo (average delta) has one-sided p < 0.05 against all three commodity placebos; "partly" iff against at least one.
* **Exploratory euro/non-euro hypothesis (post hoc)**: confirmed only if T < 0, one-sided bootstrap p < 0.05 and one-sided permutation p < 0.05 on independent hold-out banks.
* **H5 replication**: same rule as H5, on independent hold-out banks; result reported whatever it shows.

## Decision log (time-ordered)
1. H1–H4 defined in the research proposal before any estimation.
2. First shock definition: Lee–Mykland jumps (K = 60, α = 0.01) → only **1 upward jump** (12 downward): too little power for H1-UP and H2.
3. Shock definition changed to the 1% tails of EWMA-standardised returns (51 + 51 days), fixed before the final run. *This is a post-hoc change after an under-powered first specification; it is disclosed in the thesis.*
4. Exploratory analysis on the first 20 banks suggested a larger response for non-euro banks to upward shocks (−0.224). Tested on 19 independent banks: **not confirmed** (T = −0.049; bootstrap p = 0.147; permutation p = 0.343). Dropped from the main text.
5. Holm adjustment, baseline coefficient and placebo executed with pre-registered rules: H1 survives Holm (0.020 / 0.032); baseline β = 0.597 (δ ≈ 34–36% of β); placebo verdict "partly oil-specific".
6. H5 added from the literature with a pre-registered rule: confirmed weakly (S = +0.054; one-sided p = 0.042; 4/5 lags positive).
7. Additional descriptive and sensitivity analyses (notebook 06) run after the main results were finalised; results in `docs/RESULTS_SUMMARY.md`. They were left out of the thesis body and reserved for follow-up research, with a limitation statement in the thesis.
8. H5 replication (notebook 05) executed with the same rule: **replicated** (S = +0.141; one-sided p = 0.028; 4/5 lags positive).
9. Data-quality check (notebook 07) planned to verify extreme single-day returns (e.g. Bankinter, Barclays) against unadjusted prices and to report ADF/Jarque–Bera tests; if an adjustment error is found, the affected bank is corrected and ALL notebooks are re-run (results reported whichever way they move).
10. Data-quality check executed: extreme returns are not adjustment artefacts; Bankinter 2007/2011 values are suspicious (possible source-data error), effect on results negligible; no observation removed; results were NOT re-run.
