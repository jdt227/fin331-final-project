# Project Proposal — Estimate-Driven Crowding

**Course:** FIN 331 — Financial Data Analytics  
**Date:** 2026-11-14 (updated 2026-11-30)  
**Seed idea:** #9 — Crowded Trades  

---

## Research Question

Do crowded institutional positions entering earnings produce worse stock returns,
and can analyst EPS estimates explain what drives the crowding?

---

## Motivation

Crowded trades — positions held by many hedge funds simultaneously — are a
well-known source of fragility. When a crowded stock misses earnings, the rush
to exit amplifies losses. The standard framing treats crowding as an independent
risk factor. We ask two questions:

1. **Fragility:** Do stocks with high institutional crowding earn lower returns
   at earnings announcements, even after controlling for sector-wide movements?
2. **Channel:** Does analyst EPS consensus *cause* the crowding? If institutions
   react to the same EPS upgrades by buying the same stocks, then revision
   momentum should be a leading indicator of crowding.

---

## Data

| Dataset | Source | Variables |
|---------|--------|-----------|
| IBES statsum_epsus | WRDS | eps_consensus, std_dev, n_analysts, actual EPS, announcement date |
| SEC Form 13F | EDGAR (scraped) | n_filers per CUSIP per quarter — 290,175 holdings rows |
| Daily returns | yfinance (adjusted close) | Stock + sector ETF benchmark returns |
| S&P 500 constituents | Wikipedia | Ticker constituent filter |
| Sector ETF map | yfinance info() | Ticker → SPDR ETF (XLK, XLF, XLV, etc.) |

**Sample:** 257 S&P 500 stocks, 2021–2024, producing **2,536 stock-quarter observations**.

**One observation** = one stock × one fiscal quarter, with EPS estimates,
crowding metrics (lagged one quarter), and sector-adjusted CAR at earnings.

---

## Variables

| Variable | Definition |
|----------|------------|
| `eps_revision` | (consensus_t − consensus_tm1) / \|consensus_tm1\| — winsorized 1/99th pct |
| `eps_expected_growth` | (consensus_t − prior_quarter_actual) / \|prior_quarter_actual\| — how large an EPS jump analysts forecast vs. last reported |
| `eps_yoy_growth` | Same as above but vs. same quarter one year ago (removes seasonality) |
| `revision_streak` | Consecutive quarters with eps_revision > 1% |
| `dispersion` | analyst std dev / \|eps_consensus\| (coefficient of variation) |
| `crowding_rank` | Percentile of n_filers within S&P 500 that calendar quarter |
| `car_event` | **Sector-adjusted** CAR[0,+1] around earnings announcement |
| `car_event_spy` | SPY-adjusted CAR[0,+1] — robustness check |
| `car_drift` | Sector-adjusted CAR[+2,+60] after earnings announcement |
| `eps_surprise` | (actual − consensus) / \|consensus\| |

**CAR benchmark:** Each stock's return is benchmarked against its own SPDR sector
ETF (e.g., XLK for tech, XLF for financials) rather than SPY. This removes
sector-wide movements and isolates stock-specific earnings reactions.

**Look-ahead rule:** Crowding rank from calendar quarter Q predicts CAR at
earnings in Q+1. 13F filings are public ≈45 days after Q end; Q+1 earnings follow.
We use `date_filed` (not `period_end`) as the information date.

---

## Pipeline

| Step | Script | Output |
|------|--------|--------|
| 1 | `01_get_13f_filings.py` | Quarterly 13F filing index |
| 2 | `02_get_holdings.py` | 290,175 holdings rows from EDGAR XML |
| 3 | `03_build_crowding.py` | `crowding.parquet` — n_filers per CUSIP per quarter |
| 4 | `download_returns.py` | Daily returns for 257 tickers + 11 sector ETFs |
| 5 | `05_build_dataset.py` | `final_dataset.parquet` — 2,536 stock-quarters |
| 6 | `06_analysis.py` | Figures, CSVs, regression tables |
| 7 | `07_ml_model.py` | Random Forest feature importances + OOS predictions |

Run everything with: `python run_all.py`

---

## Analyses

1. **Channel test** — OLS: crowding_rank ~ eps_expected_growth + eps_yoy_growth + dispersion  
   Tests whether expected EPS growth predicts crowding after controlling for uncertainty.

2. **Fragility sort** — Stocks sorted into quintiles by crowding_rank; compare
   mean car_event and car_drift across quintiles.

3. **2×2 table** — High/Low crowding × High/Low eps_expected_growth → mean car_event.
   Identifies the worst quadrant.

4. **Regression** — car_event ~ crowding_rank × eps_expected_growth + eps_surprise +
   revision_streak + dispersion + quarter FE (HC3 robust SEs).

5. **Growth sort** — Stocks sorted into quintiles by eps_expected_growth; compare
   mean car_event to test whether big EPS jump expectations alone hurt returns.

6. **ML model** — Random Forest Regressor (7 features, 5-fold walk-forward CV)
   predicting car_event. Reports OOS R², MAE, directional accuracy, feature importances.

---

## Key Findings

| Test | Result |
|------|--------|
| Quintile sort (crowding → CAR) | Q1: +0.56%, Q5: −0.30% — 0.86% spread |
| Regression (crowding_rank, sector benchmark) | coef = −0.012, p = 0.125 |
| Regression (crowding_rank, SPY benchmark) | coef = −0.018, p = 0.043 ✅ |
| Channel test (eps_expected_growth → crowding) | p = 0.57 — not significant |
| ML directional accuracy (OOS) | 58.8% |
| Worst 2×2 quadrant | High crowding + low expected growth = −0.75% |

**Robustness note:** Sector adjustment reduces the crowding coefficient by ~1/3.
Part of the original SPY-benchmarked finding was sector-driven (tech crowded + tech selloff in 2022).

---

## Dashboard

A 4-tab Streamlit app (`app.py`):
- **Introduction** — hypothesis, dataset stats, real-data confirmation
- **Methodology** — data flow, variable definitions, look-ahead rule
- **Results** — quintile charts, heatmap, channel scatter, ML feature importance
- **Explore** — per-ticker time series of crowding rank, EPS revision, and CAR

---

## Threats to Validity

| Threat | How We Handle It |
|--------|-----------------|
| Look-ahead bias in crowding | 1-quarter lag; use `date_filed` not `period_end` |
| Sector concentration (tech 2022) | Sector ETF benchmark; SPY run kept as robustness |
| Survivorship bias | Use historical S&P 500 constituent dates |
| Small crowding sample | 100 filers/quarter cap → 611 matched rows with crowding; direction consistent |
| CUSIP → ticker matching | 392/408 CUSIPs mapped via OpenFIGI; 4% unmapped |
| p-hacking | All specifications in `specs_tried.md`; both significant and null results reported |
