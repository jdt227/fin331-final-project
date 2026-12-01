# Self-Audit — Crowded Trades Project

**Course:** FIN 331 — Financial Data Analytics  
**Date:** 2026-11-30  
**Branch:** feat/estimate-crowding  

---

## 1. Research Design

| Item | Status | Notes |
|------|--------|-------|
| Research question stated clearly | ✅ | "Do crowded institutional positions entering earnings produce worse stock returns?" |
| Hypothesis directional (not just "is there an effect?") | ✅ | Hypothesis: crowded stocks earn lower CAR at earnings (crowding_rank coefficient < 0) |
| Look-ahead bias addressed | ✅ | 1-quarter lag on 13F crowding; uses `date_filed` not `period_end` |
| Survivorship bias addressed | ✅ | Historical S&P 500 constituent list; not just current members |
| Multiple testing disclosed | ✅ | All specifications in `specs_tried.md`; both significant and null results reported |

---

## 2. Data

| Item | Status | Notes |
|------|--------|-------|
| Primary data source documented | ✅ | WRDS IBES statsum_epsus; SEC EDGAR 13F XML |
| Data cleaning steps reproducible | ✅ | All in `code/05_build_dataset.py` |
| Sample described (N, time period, filters) | ✅ | 257 stocks, 2021–2024, 2,536 stock-quarters |
| Missing data handled | ✅ | Rows with missing eps_actual or car_event dropped; documented |
| Outlier treatment documented | ✅ | Winsorize at 1/99th pct for all ratio variables |
| CUSIP mapping coverage reported | ✅ | 392/408 CUSIPs (96%) via OpenFIGI; 16 excluded |

---

## 3. Variables

| Item | Status | Notes |
|------|--------|-------|
| All variables defined precisely | ✅ | See `PROPOSAL.md` Variables section |
| Dependent variable: `car_event` | ✅ | Sector ETF-adjusted CAR[0,+1] around announcement date |
| Primary independent variable: `crowding_rank` | ✅ | Percentile of n_filers within S&P 500 that quarter |
| CAR benchmark rationale | ✅ | Sector ETF (not SPY) to remove sector-wide movements |
| SPY benchmark retained as robustness | ✅ | `car_event_spy` column in final_dataset.parquet |
| Event window rationale ([0,+1]) | ✅ | Avoids pre-announcement leakage on day -1 |

---

## 4. Analysis

| Item | Status | Notes |
|------|--------|-------|
| Quintile sort (descriptive) | ✅ | Q1: +0.56%, Q5: −0.30%, spread = 0.86% |
| Regression with controls | ✅ | HC3 robust SEs; quarter fixed effects |
| Channel test | ✅ | eps_expected_growth → crowding_rank; p = 0.57 (not significant) |
| Interaction term | ✅ | crowding_rank × eps_expected_growth in regression |
| ML model for feature importance | ✅ | Random Forest, 5-fold walk-forward CV, OOS R² and directional accuracy |
| Results table in proposal | ✅ | All 6 findings reported including null results |

---

## 5. Robustness

| Item | Status | Notes |
|------|--------|-------|
| SPY vs. sector ETF benchmark | ✅ | Both computed; both in dataset |
| Significance difference disclosed | ✅ | SPY p=0.043; sector ETF p=0.125 — explained in proposal |
| Effect magnitude (economic significance) | ✅ | 0.86% per quarter ≈ 3.4% annualized |
| Null results reported | ✅ | Channel test, growth quintile sort — both not significant |

---

## 6. Code Quality

| Item | Status | Notes |
|------|--------|-------|
| All scripts in `code/` | ✅ | 7 numbered pipeline scripts |
| Pipeline reproducible end-to-end | ✅ | `python run_all.py` runs steps 1–7 |
| Automated test suite | ✅ | 37 tests in `tests/`; run with `pytest` |
| All specifications documented | ✅ | `specs_tried.md` has 13 decision entries |
| Hard-coded values avoided | ✅ | Paths in `config.py`; parameters at top of each script |

---

## 7. Known Limitations

| Limitation | Mitigation |
|------------|-----------|
| Only 611 of 2,536 rows have crowding data (100 filers/quarter cap) | Direction consistent; noted in results |
| 4% of CUSIPs unmapped | 392/408 is high coverage; excluded tickers appear random |
| Short sample (2021–2024) | Only 3 full years; crowding effect may differ in other regimes |
| Sector adjustment weakens significance | Disclosed honestly; both benchmarks in dataset |
| Calendar-fiscal quarter alignment approximation | Conservative rule: most recent calendar quarter on or before fpedats |
