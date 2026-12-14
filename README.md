# Pankou AI Quant — Open 14D Football Prediction Audit & xG Dataset

![Last Sync](https://img.shields.io/badge/Last%20Sync-2026-12-14-00e599?style=flat-square)
![7D Verified Hit Rate](https://img.shields.io/badge/7D%20Verified%20Accuracy-67.5%25-38bdf8?style=flat-square)
![Historical Sample](https://img.shields.io/badge/Calibrated%20Sample-53,161%20Matches-fbbf24?style=flat-square)
![License](https://img.shields.io/badge/Data%20License-MIT-94a3b8?style=flat-square)

Public, append-only statistical audit ledger and open Bivariate Poisson / xG dataset published daily by **[Pankou AI Quant](https://pankou.me)**.

Every settled match — **wins and losses alike** — is logged here in plain CSV format so researchers, data scientists, and quantitative analysts can independently verify model calibration in Python, R, or Excel without retroactive edits.

---

## Live 7-Day Rolling Audit Summary

- **Last Updated:** `2026-12-14 08:39 UTC`
- **7-Day Verified Accuracy:** **67.5%** (`56 / 83` settled calls)
- **7-Day Exact Score Hits:** **15**
- **Active Coverage:** `24` global leagues · `53,161` historical matches calibrated

| Date (UTC) | Verified Hits / Settled | Accuracy | Exact Scores | Raw Audit File |
| :--- | :---: | :---: | :---: | :---: |
| `2026-12-13` | 9 / 20 | **45.0%** | 2 | [CSV](data/daily/2026-12-13.csv) |
| `2026-12-12` | 16 / 20 | **80.0%** | 4 | [CSV](data/daily/2026-12-12.csv) |
| `2026-12-11` | 5 / 8 | **62.5%** | 1 | [CSV](data/daily/2026-12-11.csv) |
| `2026-12-10` | 9 / 10 | **90.0%** | 2 | [CSV](data/daily/2026-12-10.csv) |
| `2026-12-09` | 5 / 10 | **50.0%** | 3 | [CSV](data/daily/2026-12-09.csv) |
| `2026-12-08` | 7 / 10 | **70.0%** | 2 | [CSV](data/daily/2026-12-08.csv) |
| `2026-12-07` | 5 / 5 | **100.0%** | 1 | [CSV](data/daily/2026-12-07.csv) |

> Full interactive ledger & daily match breakdowns: **[pankou.me/track-record](https://pankou.me/track-record)**

---

## Included Open Datasets

| File | Description | Format |
| :--- | :--- | :--- |
| [`data/rolling_7d_audit.csv`](data/rolling_7d_audit.csv) | Complete 7-day rolling settled predictions with decimal odds, full-time scores & WIN/LOSS flags | CSV (UTF-8) |
| [`data/daily/YYYY-MM-DD.csv`](data/daily/) | Immutable daily settled audit snapshots | CSV (UTF-8) |
| [`data/kaggle_xg_poisson_snapshot.csv`](data/kaggle_xg_poisson_snapshot.csv) | Live Elo, xG, 1X2 probabilities, Over 2.5, BTTS & Risk Gate grades across 109 global fixtures | CSV (UTF-8) |

---

## Quick Verification in Python (Pandas)

```python
import pandas as pd

df = pd.read_csv("data/rolling_7d_audit.csv")
print("Total settled:", len(df))
print("Primary hit rate:", f"{(df['Primary_Result'] == 'WIN').mean():.1%}")
print("Exact score hits:", (df["Exact_Score_Hit"] == "YES").sum())
```

---

## Methodology: 14D Physical Odds Conservation & Bivariate Poisson

Rather than fitting opaque black-box rules on small samples, the engine enforces six mathematical conservation invariants across European 1X2 consensus, Asian Handicap water balance, and official Correct Score (CRS) distributions:

1. **Marginal Sector Conservation:** The 4×4+ Bivariate Poisson score matrix $P^*(h, a)$ strictly preserves Home / Draw / Away marginal probabilities.
2. **Power-Law De-Vig Conservation:** Solves $\sum (1 / O_i)^k = 1$ to strip bookmaker overround cleanly across 300+ European bookmakers.
3. **Asymmetric Risk Gate (`INTERCEPT` / `TRAP` / `SAFE`):** Flags sharp Asian line collapses, side reversals, and high-juice favorite traps before kickoff.

### Live Web Tools & Open Channels
- **Interactive 14D Dashboard & Screener:** [https://pankou.me](https://pankou.me)
- **Live Dropping Odds & Steam Tracker:** [pankou.me/dropping-odds](https://pankou.me/dropping-odds)
- **Anti-Trap Safe Accumulator Hub:** [pankou.me/accumulator-tips](https://pankou.me/accumulator-tips)
- **BTTS & Over 2.5 Poisson Screeners:** [BTTS Predictions](https://pankou.me/btts-predictions) · [Over 2.5 Goals](https://pankou.me/over-2-5-goals)
- **Automated Free Telegram Alerts:** [@PankouQuant](https://t.me/PankouQuant)

---

*Disclaimer: All datasets and probability models are published strictly for statistical research, benchmarking, and informational purposes only (18+).*
