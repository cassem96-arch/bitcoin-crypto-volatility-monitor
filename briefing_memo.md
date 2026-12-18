# Market Briefing Memo: Bitcoin & Ethereum Volatility vs. Macro Risk Monitor

**As of 2026-12-16**  |  Prepared by Elliot Cassem

*Independent portfolio project built on public data (FRED), Jan 2024 – Dec 2026.*

## Bottom line

As of **2026-12-16**, **Bitcoin (Coinbase USD) (`CBBTCUSD`)** stood at **$44,770.85**, a move of **+6.45%** since the end of 2023. Its moving-average trend currently reads **Downtrend**, with **66** unusual-move alerts flagged across the 773-trading day window.

## Current dashboard snapshot

- **Bitcoin (Coinbase USD) (`CBBTCUSD`)**: latest **$44,770.85** (+6.45% since end-2023), range $39,547.64 to $123,365.63, currently in **Downtrend** (MA20: $53,468.87, MA50: $67,838.47).
- **Ethereum (Coinbase USD) (`CBETHUSD`)**: latest **$1,435.58** (-37.51% since end-2023), range $1,328.01 to $4,831.24, currently in **Downtrend** (MA20: $1,560.13, MA50: $1,979.53).
- **CBOE Volatility Index (VIX) (`VIXCLS`)**: latest **23.77** (+11.32 since end-2023), range 11.86 to 52.33, currently in **Uptrend** (MA20: 24.23, MA50: 21.18).
- **10-Year Treasury Yield (`DGS10`)**: latest **4.90%** (+1.02 pp since end-2023), range 3.63% to 5.31%, currently in **Downtrend** (MA20: 4.95%, MA50: 5.01%).

## Extremes and risk alerts

- **Bitcoin (Coinbase USD) period low**: $39,547.64 on **2024-01-22**.
- **Bitcoin (Coinbase USD) period high**: $123,365.63 on **2025-08-12**.
- **Regime thresholds (CBOE VIX)**: Low <= **15.57**, High > **18.16**.

## What to watch

- Whether Bitcoin and Ethereum drawdowns deepen during high-VIX equity stress regimes.
- Whether crypto unusual-move clusters coincide with sharp moves in 10-year Treasury yields.

*Data: Federal Reserve Bank of St. Louis (FRED) series CBBTCUSD, CBETHUSD, VIXCLS, DGS10. Every figure is computed directly by `src/pipeline.py`; see `RESULTS.md`. Portfolio demonstration only; not investment advice.*
