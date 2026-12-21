# Results summary (all results, including unfavourable ones)

Numbers are copied from the executed Colab notebooks (see `results/`).

## Primary results (notebook 03, B = 500, quantile 5%, extreme 1% shocks)
| Test | Estimate | 95% interval | raw p | Holm p |
|---|---|---|---|---|
| H1 UP | +0.202 | [0.114, 0.305] | 0.004 | 0.020 |
| H1 DOWN | +0.216 | [0.117, 0.361] | 0.008 | 0.032 |
| H2 (DOWN − UP) | +0.014 | [−0.126, 0.174] | 0.667 | 1.000 |
| H3 (Geo × DOWN) | −0.030 | [−0.356, 0.293] | 0.866 | 1.000 |
| H4 (size, DOWN) | +0.004 | [−0.113, 0.051] | 0.615 | 1.000 |
Baseline β = 0.597 (SE 0.014); δ/β = 34% (UP), 36% (DOWN).

## Placebo (common calendar 4,938 days, B = 200)
Oil exceeds copper (p = 0.010) and natural gas (p = 0.005) but not gold (p = 0.239); S&P 500 benchmark: p = 0.289. Verdict: **partly oil-specific**.

## H5 persistence (B = 500)
S = +0.054 (SE 0.029; 95% interval [−0.003, +0.104]); one-sided p = 0.042; 4 of 5 lags positive → confirmed by the pre-registered rule, **weak evidence**.
**Replication on 19 independent banks (notebook 05, B = 500):** S = +0.141 (SE 0.059; 95% interval [+0.0003, +0.213]); one-sided p = 0.028; 4 of 5 lags positive → **replicated** by the pre-registered rule. Same shock dates and same system return, so not fully independent; the lag profile (dip at lag 2, peak at lag 3) is similar in both samples.

## Exploratory euro vs non-euro hypothesis (independent hold-out banks)
T = −0.049, bootstrap p = 0.147, permutation p = 0.343 → **not confirmed**.

## Additional sensitivity analyses (notebook 06, B = 100; minimum p = 0.02)
| Specification | delta UP (p) | delta DOWN (p) | DOWN − UP |
|---|---|---|---|
| primary | +0.202 (0.020) | +0.216 (0.020) | +0.014 |
| quantile 2.5% | +0.209 (0.020) | +0.273 (0.020) | +0.065 |
| quantile 10% | +0.187 (0.020) | +0.215 (0.020) | +0.028 |
| quantile 25% (non-tail) | +0.189 (0.020) | +0.229 (0.020) | +0.040 |
| shock threshold 2.5% | +0.149 (0.040) | +0.167 (0.020) | +0.019 |
| shock threshold 5% | +0.073 (**0.139**) | +0.192 (0.020) | +0.120 |
| no state variables | +0.124 (0.020) | +0.253 (0.020) | **+0.130** |
| sub-period 2007–2013 | +0.256 (0.079) | **+0.069 (0.990)** | −0.187 |
| sub-period 2014–2026 | +0.232 (0.040) | +0.283 (0.020) | +0.051 |

Key points: the effect also appears at the 25% quantile (not tail-specific); the UP effect is sensitive to the shock threshold; the DOWN effect is absent in 2007–2013; the symmetry result depends on the state-variable controls.
Leave-one-bank-out: mean delta between 0.188 and 0.221 (UP) and 0.195 and 0.247 (DOWN). Dropping the 10 largest shock days: UP +0.215, DOWN +0.150.

## Data-quality note
Several banks show extreme single-day returns (e.g. Bankinter −42.7%/+46.0%, Barclays +55.0%, NatWest −49.8%); these should be checked against a second data source.

## Data-quality check (notebook 07)
* 30 days with |daily log return| > 25%: adjusted and unadjusted returns are identical on all 30 days and no stock split is recorded, so the extreme values are not adjustment artefacts; most fall in 2008–2009 and on 2016-06-24 (Brexit referendum).
* Suspicious: Bankinter 2007-10-16/17 (+40.15% then −39.16%), 2007-12-18/19 (+43.58% then −42.73%) and 2011-08-12 (+45.99%): reversal on the next day suggests a source-data error; cannot be confirmed without a second data source. Leave-one-bank-out shows dropping Bankinter shifts mean delta by only 0.001–0.003. No observation was removed.
* ADF rejects a unit root for 20/20 banks (p < 0.001); Jarque–Bera rejects normality for 20/20.
