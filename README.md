[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25236779.svg)](https://doi.org/10.5281/zenodo.25236779)

# Thesis Code Repository: Extreme Oil Shocks and Bank Dependence

This repository contains the Python notebooks, figures, results, and replication materials for the **MBA thesis**:

**The Effect of Extreme Oil Shocks on the Dependence of Large European Banks: The Role of Geopolitical Tensions, Persistence and a Comparison with Other Commodities**

## Repository Contents
The file `thesis-code-repository.zip` includes:
- `notebooks/`: Main analysis (H1–H4), placebo tests, persistence checks (H5), and robustness analyses.
- `figures/`: Generated figures for the thesis.
- `results/`: Output CSV tables.
- `requirements.txt`: Required Python packages.
- `README.md` and documentation.

## Data and Reproduction
All market data are downloaded automatically from public sources (FRED, Yahoo Finance) inside the notebooks, or loaded from the included sample/processed files. To reproduce the results:
1. Extract `thesis-code-repository.zip`.
2. Install dependencies: `pip install -r thesis-code-repository/requirements.txt`
3. Run the notebooks in order (`01_...`, `02_...`, etc.) in Jupyter or Google Colab.

## Repository Link
https://github.com/dornatavakolian/thesis-oil-shock-bank-dependence
