# Hand Check — Real Data Verification

**Date:** 2026-11-30  
**Data:** Real WRDS IBES + SEC EDGAR 13F + yfinance returns  
**Purpose:** Spot-check that merges and calculations in the pipeline are correct.

---

## 1. IBES Data Spot Check

Pulled from `inputs/ibes/ibes_consensus.parquet` — most recent 2 quarters per ticker for 4 large-caps.

| ibes_ticker | fpedats    | eps_consensus_t | eps_actual | n_analysts_t |
|-------------|------------|-----------------|------------|--------------|
| AAPL        | 2023-12-31 | 2.09            | 2.180      | 27           |
| AAPL        | 2024-03-31 | 1.51            | 1.530      | 26           |
| MSFT        | 2023-12-31 | 2.78            | 2.930      | 36           |
| MSFT        | 2024-03-31 | 2.82            | 2.940      | 33           |
| NVDA        | 2023-10-31 | 0.33            | 0.402      | 32           |
| NVDA        | 2024-01-31 | 0.45            | 0.516      | 31           |
| JNJ         | 2023-12-31 | 2.28            | 2.290      | 11           |
| JNJ         | 2024-03-31 | 2.63            | 2.710      | 15           |

**Check:** All actuals exceed consensus (positive surprise). Analyst counts are reasonable for large-caps.

---

## 2. Crowding Spot Check

AAPL crowding from `inputs/final_dataset.parquet`:

| ticker | fpedats    | n_filers | crowding_rank |
|--------|------------|----------|---------------|
| AAPL   | 2022-03-31 | 47       | 0.992         |
| AAPL   | 2022-09-30 | 46       | 0.998         |
| AAPL   | 2022-12-31 | 53       | 1.000         |
| AAPL   | 2023-03-31 | 51       | 1.000         |
| AAPL   | 2023-09-30 | 24       | 1.000         |
| AAPL   | 2023-12-31 | 48       | 1.000         |

**Check:** AAPL is consistently the most crowded stock (rank = 1.00), which is correct — it is universally held by large institutions.

---

## 3. Look-Ahead Check

Crowding rank is applied with a 1-quarter lag. AAPL's crowding rank of 0.992 from 2022-03-31 (13F period end) would be used to predict CAR at the Q2 2022 earnings announcement (reported in July 2022), not Q1. The `date_filed` for Q1 2022 13Fs is mid-May 2022, which precedes the Q2 2022 earnings window. No look-ahead bias.

---

## 4. CAR Spot Check — NVDA AI Earnings Beat

NVDA's fiscal Q1 2024 earnings (fiscal period ending 2023-04-30) were announced 2023-05-24, the first quarter with AI-driven guidance explosion. From `inputs/final_dataset.parquet`:

| ticker | fpedats    | anndats_act | car_event (sector-adj) | car_event_spy (SPY-adj) |
|--------|------------|-------------|------------------------|-------------------------|
| NVDA   | 2023-04-30 | 2023-05-24  | +20.8%                 | +23.7%                  |

**Check:** NVDA rose ~24% the day of its AI earnings beat. The sector-adjusted return (+20.8%) is lower than SPY-adjusted (+23.7%), which makes sense — the XLK tech ETF also rose on NVDA's news, so sector adjustment removes some of that broad-tech tailwind.

---

## 5. CUSIP → Ticker Map Spot Check

From `inputs/cusip_ticker_map.parquet` (OpenFIGI API, 392/408 CUSIPs mapped):

| CUSIP      | Mapped ticker | Expected | Match? |
|------------|---------------|----------|--------|
| 037833100  | AAPL          | AAPL     | ✓      |
| 594918104  | MSFT          | MSFT     | ✓      |
| 00206R102  | T             | T (AT&T) | ✓      |
| 002824100  | ABT           | ABT      | ✓      |

**Result:** 4/4 known CUSIPs mapped correctly. 16 of 408 CUSIPs (4%) were unmapped and excluded.

---

## Summary

| Check | Result |
|-------|--------|
| IBES consensus vs. actual | Actuals above consensus for all 8 rows checked — plausible |
| AAPL crowding rank | 0.99–1.00 across all quarters — correct (most widely held stock) |
| Look-ahead bias | 1-quarter lag confirmed — no future data used |
| NVDA AI earnings CAR | +20.8% sector-adj, +23.7% SPY-adj on May 24, 2023 — consistent with known event |
| CUSIP mapping | 4/4 known mappings correct |
