# Data

| Series | Source | Notes |
|---|---|---|
| Bank prices (20 banks + hold-out banks) | Yahoo Finance via `yfinance` | **Raw prices are not redistributed** (terms of use). Notebooks download them. |
| Brent crude (`DCOILBRENTEU`), `DGS10`, `DTB3`, `DBAA`, `VIXCLS` | FRED | Public. |
| Euro-area yield curve (10Y, 3M spot) | ECB Data Portal | Public. |
| Geopolitical risk index (daily) | Caldara & Iacoviello | Public; cite the AER 2022 paper. |
| Placebo assets (`GC=F`, `HG=F`, `NG=F`, `^GSPC`) | Yahoo Finance | Downloaded by notebook 03. |

Optional input: `bank_size.csv` with columns `ticker,total_assets_eur_bn` (true bank size instead of the traded-value proxy).

Data vintage: downloads made between 2026-11-29 and 2026-12-03; Yahoo Finance may revise adjusted prices later.
