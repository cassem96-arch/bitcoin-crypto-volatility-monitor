# RESULTS: Bitcoin & Ethereum Volatility vs. Macro Risk Monitor

*Independent portfolio project built on public data (FRED), Jan 2024 – Dec 2026.*

All numbers below were computed by `python src/pipeline.py` from the raw FRED snapshot in `data/raw/`. Analysis window: **2024-01-01 to 2026-12-16** (773 trading days).

## Data cleaning log

- Frequency: **daily** (warm-up from `2023-09-01`)
- Rows loaded (incl. warm-up): **1204**
- Holiday / all-missing rows dropped: **0**
- Partial rows after common end date dropped: **1**
- Single-series gap values forward-filled: **47**
- Missing values remaining after cleaning: **0**
- Observations in 2024-2026 analysis window: **773**

## Period summary (2024-01-01 to 2026-12-16)

| Series | Start (Pre-2024) | Latest | 2024-2026 Change | Min (Date) | Max (Date) | Unusual Moves | Latest Trend |
|---|---|---|---|---|---|---|---|
| Bitcoin (Coinbase USD) (`CBBTCUSD`) | $42,056.30 | $44,770.85 | +6.45% | $39,547.64 (2024-01-22) | $123,365.63 (2025-08-12) | 66 | Downtrend |
| Ethereum (Coinbase USD) (`CBETHUSD`) | $2,297.44 | $1,435.58 | -37.51% | $1,328.01 (2026-12-04) | $4,831.24 (2025-08-21) | 62 | Downtrend |
| CBOE Volatility Index (VIX) (`VIXCLS`) | 12.45 | 23.77 | +11.32 | 11.86 (2024-05-21) | 52.33 (2025-04-08) | 65 | Uptrend |
| 10-Year Treasury Yield (`DGS10`) | 3.88% | 4.90% | +1.02 pp | 3.63% (2024-09-16) | 5.31% (2026-10-05) | 48 | Downtrend |

## Calendar-year breakdown (2024, 2025, 2026 YTD)

| Series | Year | Observations | Start | End | Year Change | Unusual Moves | Up Flags | Down Flags |
|---|---|---|---|---|---|---|---|---|
| Bitcoin (Coinbase USD) | 2024 | 262 | $42,056.30 | $94,383.59 | +124.42% | 19 | 14 | 5 |
| Bitcoin (Coinbase USD) | 2025 | 261 | $94,383.59 | $87,696.00 | -7.09% | 23 | 13 | 10 |
| Bitcoin (Coinbase USD) | 2026 | 250 | $87,696.00 | $44,770.85 | -48.95% | 24 | 11 | 13 |
| Ethereum (Coinbase USD) | 2024 | 262 | $2,297.44 | $3,353.32 | +45.96% | 22 | 14 | 8 |
| Ethereum (Coinbase USD) | 2025 | 261 | $3,353.32 | $2,975.96 | -11.25% | 17 | 7 | 10 |
| Ethereum (Coinbase USD) | 2026 | 250 | $2,975.96 | $1,435.58 | -51.76% | 23 | 10 | 13 |
| CBOE Volatility Index (VIX) | 2024 | 262 | 12.45 | 17.35 | +4.90 | 21 | 15 | 6 |
| CBOE Volatility Index (VIX) | 2025 | 261 | 17.35 | 14.95 | -2.40 | 21 | 14 | 7 |
| CBOE Volatility Index (VIX) | 2026 | 250 | 14.95 | 23.77 | +8.82 | 23 | 13 | 10 |
| 10-Year Treasury Yield | 2024 | 262 | 3.88% | 4.58% | +0.70 pp | 20 | 14 | 6 |
| 10-Year Treasury Yield | 2025 | 261 | 4.58% | 4.18% | -0.40 pp | 12 | 5 | 7 |
| 10-Year Treasury Yield | 2026 | 250 | 4.18% | 4.90% | +0.72 pp | 16 | 8 | 8 |

## Regime analysis (CBOE VIX terciles)

Tercile cut points computed from `VIXCLS` over the analysis window: Low <= **15.57**, Medium, High > **18.16**.

| Series | Regime | Observations | Avg Level | Avg Change | Avg |Change| | Unusual Moves | Share Flagged |
|---|---|---|---|---|---|---|---|
| Bitcoin (Coinbase USD) | Low | 259 | $74,848.49 | +0.39% | +2.14% | 20 | 7.7% |
| Bitcoin (Coinbase USD) | Medium | 256 | $87,996.05 | +0.11% | +1.82% | 23 | 9.0% |
| Bitcoin (Coinbase USD) | High | 258 | $77,521.61 | -0.34% | +2.27% | 23 | 8.9% |
| Ethereum (Coinbase USD) | Low | 259 | $3,162.44 | +0.45% | +2.56% | 17 | 6.6% |
| Ethereum (Coinbase USD) | Medium | 256 | $2,874.99 | +0.13% | +2.77% | 22 | 8.6% |
| Ethereum (Coinbase USD) | High | 258 | $2,272.52 | -0.51% | +3.23% | 23 | 8.9% |
| CBOE Volatility Index (VIX) | Low | 259 | 14.09 | -0.15 | +0.47 | 10 | 3.9% |
| CBOE Volatility Index (VIX) | Medium | 256 | 16.73 | -0.13 | +0.83 | 16 | 6.2% |
| CBOE Volatility Index (VIX) | High | 258 | 22.38 | +0.33 | +2.06 | 39 | 15.1% |
| 10-Year Treasury Yield | Low | 259 | 4.34% | +0.00 pp | +0.04 pp | 13 | 5.0% |
| 10-Year Treasury Yield | Medium | 256 | 4.38% | +0.00 pp | +0.03 pp | 11 | 4.3% |
| 10-Year Treasury Yield | High | 258 | 4.36% | +0.00 pp | +0.04 pp | 24 | 9.3% |
