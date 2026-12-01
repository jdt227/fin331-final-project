# Audit Response — Token Ticklers (jdt227), Checkpoint 3

**Response to:** `audits/04_instructor_audit.md` (CP3) and open CP2 findings  
**Date:** 2026-12-01  
**Branch:** feat/estimate-crowding  

---

## B1 · Blocking · Licensed IBES data in git history

**Status: Acknowledged — partial fix, full history rewrite deferred**

We acknowledge this is a licensing violation. `inputs/ibes/ibes_consensus.parquet` (WRDS IBES statsum_epsus) was committed to the public branch in commit `e2c90a2` and should not have been.

What we have done:
- Added `inputs/ibes/*.parquet` to `.gitignore` so the file will not be re-committed
- The file is excluded from all future commits

What remains: Removing the file from the full git history using `git filter-repo` and force-pushing all branches. This requires coordinating with all teammates (each must delete and re-clone after the rewrite). We are disclosing this as an open item to be completed immediately after the Dec 1 presentation.

In the meantime: the file is not referenced in `README.md` as a committed asset. `code/get_ibes.py` documents how to pull it from WRDS directly.

---

## B2 · Blocking · Pipeline cannot be rebuilt from a fresh clone

**Status: Partially fixed — key intermediates now committed; full offline rerun still requires IBES**

Since the CP3 audit, we have committed the following files that were previously git-ignored:
- `inputs/ticker_sectors.parquet` — sector ETF map (from yfinance, not licensed)
- `inputs/cusip_ticker_map.parquet` — CUSIP → ticker mapping (from OpenFIGI, free API)
- All files in `outputs/` — final tables and figures

What still cannot run offline from a fresh clone:
- Steps 1–3 require SEC EDGAR downloads (acknowledged in README, same as CP2 pipeline)
- Step 4 (IBES pull) requires a WRDS account and Python 3.11 — documented in README and run_all.py comment
- `inputs/final_dataset.parquet` is git-ignored (contains derived data from licensed IBES)

Workaround for auditors: `outputs/final_dataset.parquet` and `outputs/final_dataset.csv` are committed (or can be derived from committed CSVs), so `code/06_analysis.py` and `code/07_ml_model.py` can run if `final_dataset.parquet` is copied from `outputs/` to `inputs/`. We will document this clearly in the README.

---

## B3 · Major · Sample linked by ticker strings across sources

**Status: Disclosed as a known limitation**

We acknowledge this finding. IBES tickers are IBES's own identifiers and do not reliably match exchange tickers. The correct fix is to link through CUSIP (IBES `cusip`/`ncusip` field) or through the WRDS IBES–CRSP link table.

Why we did not fix it before Dec 1:
- Fixing this requires re-pulling IBES with the CUSIP field, re-running the CUSIP → ticker map through OpenFIGI, and rebuilding the full dataset — a multi-hour pipeline change
- The 143-ticker sample we have is real and internally consistent; the limitation is that it is a non-random subset of the S&P 500 (biased toward smaller/newer firms with cleaner IBES codes)

This is disclosed as a threat to validity in `PROPOSAL.md` and `README.md`. The direction of bias is: older, larger firms (JPM, BAC, XOM) are excluded, so our crowding finding may not generalize to the most liquid, most institutionally held stocks — which is precisely where crowding dynamics are most economically relevant.

---

## B4 · Major · Two pipelines, submitted one deletes the other

**Status: Resolved — see below**

The team has two separate pipelines:
- `main` branch: Jacob's pipeline (`src/` scripts, GitHub Pages dashboard, Fama-MacBeth regressions, breadth-of-ownership measure)
- `feat/estimate-crowding` branch: Brauston's extension (`code/` scripts, Streamlit dashboard, IBES analyst estimates, sector-adjusted CAR, ML model)

**Decision:** Both pipelines are part of the project. Jacob's `main` pipeline is the primary reproducible pipeline with the stronger audit trail. `feat/estimate-crowding` is the analytical extension that adds IBES data and the estimate-driven crowding hypothesis.

For the Dec 1 presentation we are presenting from `feat/estimate-crowding` because it contains the IBES-based analysis and the presentation file. The teams' `STATUS.md` and `README.md` will be updated to make this clear.

Required files restored in `feat/estimate-crowding`:
- `audits/01_self_audit.md` ✅ (re-added before Dec 1)
- `README.md` ✅ (fully rewritten — no longer one line)
- `STATUS.md` ✅ present

---

## Open CP2 findings

### A2 · Numbers don't trace to outputs; quintile convention undocumented

**Status: Partially addressed**

- Quintile convention: stocks sorted into 5 equal bins by `crowding_rank` within each calendar quarter using `pd.qcut`. Q1 = least crowded, Q5 = most crowded. This is now documented in `code/06_analysis.py` (comments) but not yet in `specs_tried.md`. We will add it.
- NVDA leave-one-out: this result was in `specs_tried.md` only. We acknowledge it should trace to `outputs/`. Deferring the full leave-one-out table to post-presentation.

### A4 · Real-data steps need SEC; versions unpinned

**Status: Disclosed as a known limitation**

`requirements.txt` still uses `>=` version floors rather than pinned versions. Full pinning with `pip freeze` is on our to-do list but was not completed before Dec 1. The audit environment was able to install and run the dashboard successfully from the requirements file as written.

---

## Minor fixes made before Dec 1

- Dashboard header corrected from "Syracuse University" to "Lehigh University" (commit on Dec 1)
- `audits/hand_check.md` updated from synthetic placeholder to real data verification
- `audits/01_self_audit.md` created (was missing at CP3 audit time)
- `README.md` fully rewritten with threats to validity, repo structure, key results
