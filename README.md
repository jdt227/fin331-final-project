# Crowded Trades — FIN 331 Final Project

> **Two branches, one project.**
> - [`main`](https://github.com/jdt227/fin331-final-project/tree/main) — primary pipeline: SEC 13F breadth-of-ownership, GitHub Pages dashboard, Fama-MacBeth regressions (Jacob Thompson)
> - [`feat/estimate-crowding`](https://github.com/jdt227/fin331-final-project/tree/feat/estimate-crowding) — **this branch**: extends main with WRDS IBES analyst EPS estimates, sector-adjusted CAR benchmark, `eps_expected_growth` variable, Random Forest ML model, Streamlit dashboard, and **presentation file** (Brauston Estes)

**Question:** Do crowded institutional positions entering earnings produce worse stock returns?

**Short answer:** Yes — stocks in the top crowding quintile underperform their sector by **0.86% at earnings** vs. the least crowded quintile. But analyst EPS revisions and expected growth don't explain what causes the crowding.

---

## Dashboard

Run locally:
```bash
streamlit run app.py
```

---

## How to Reproduce

```bash
# 1. Install dependencies
pip install -r requirements.txt

# 2. Pull IBES data from WRDS (requires Python 3.11 + WRDS account)
conda activate wrds311
python code/get_ibes.py

# 3. Run the full pipeline
conda activate base
python run_all.py
```

`run_all.py` executes steps 1–7 in order and regenerates all outputs.

**Raw data not in repo** (too large for git):
- `inputs/ibes/` — pulled from WRDS
- `inputs/13f_holdings/` — scraped from SEC EDGAR
- `inputs/returns/daily_returns.parquet` — downloaded via yfinance

---

## Repo Structure

```
code/
  01_get_13f_filings.py    # SEC EDGAR quarterly filing index
  02_get_holdings.py       # Parse 13F XML → holdings rows
  03_build_crowding.py     # Aggregate to n_filers per CUSIP per quarter
  04_get_returns.py        # S&P 500 history
  05_build_dataset.py      # Merge IBES + crowding + returns → final_dataset.parquet
  06_analysis.py           # Quintile sorts, regression, figures
  07_ml_model.py           # Random Forest feature importance + OOS predictions
  car_utils.py             # CAR computation, fiscal→calendar alignment, feature engineering
  config.py                # Paths, sample scope, EDGAR headers
  download_returns.py      # Batch yfinance download for all tickers + sector ETFs
  get_ibes.py              # WRDS IBES pull (requires Python 3.11)

inputs/
  ibes/                    # IBES consensus snapshots (from WRDS)
  13f_index/               # Quarterly 13F filing indexes
  13f_holdings/            # Parsed holdings: 290,175 rows, 8 quarters
  returns/                 # Daily returns + 11 sector ETFs
  crowding.parquet         # n_filers per CUSIP per quarter
  final_dataset.parquet    # 2,536 stock-quarters, all features

outputs/
  figures/                 # 8 PNG charts
  quintile_returns.csv
  two_by_two.csv
  regression_results.csv
  channel_test.csv
  feature_importance.csv
  ml_summary.csv
  ml_predictions.csv

tests/                     # 37 automated tests (pytest)
audits/                    # Self-audit and hand checks
```

---

## Key Results

| Test | Result |
|------|--------|
| Q1 vs Q5 crowding quintile (sector-adjusted CAR) | +0.56% vs −0.30% |
| Regression: crowding_rank (sector ETF benchmark) | coef = −0.012, p = 0.125 |
| Regression: crowding_rank (SPY benchmark) | coef = −0.018, p = 0.043 |
| Channel test: does expected EPS growth → crowding? | p = 0.57 — no |
| ML directional accuracy (OOS, 5-fold walk-forward) | 58.8% |

---

## Threats to Validity

| Threat | Mitigation |
|--------|-----------|
| Look-ahead bias in 13F crowding | 1-quarter lag; use `date_filed` not `period_end` |
| Sector concentration (tech heavy 2022) | Sector ETF benchmark; SPY run kept as `car_event_spy` column |
| Survivorship bias | Historical S&P 500 constituent dates used for filter |
| Small crowding match rate | 100 filers/quarter cap → 611/2,536 rows matched; direction consistent |
| Multiple testing | All specs in `specs_tried.md`; null results reported alongside significant ones |

---

## Files Required by Auditors

| File | Status |
|------|--------|
| `README.md` | ✅ This file |
| `PROPOSAL.md` | ✅ Updated with final methodology and results |
| `STATUS.md` | ✅ Checkpoint 1 memo |
| `run_all.py` | ✅ Reproduces all outputs |
| `specs_tried.md` | ✅ All specifications attempted |
| `audits/hand_check.md` | ✅ Manual data verification (real data) |
| `audits/01_self_audit.md` | ✅ Research design self-audit |
