# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-16T15:50:05.000191+00:00 · 100326 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £75.31 (-24.69%)

Closed trades 344, win rate 39.0%, fees £8.68, max drawdown -26.28%.

| Holding | Value £ | P/L £ |
|---|---:|---:|
| ETHU | 15.17 | +0.11 |
| SQQQ | 14.96 | +0.10 |

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | 2026-12-16 | FLG 12%, UTI 12%, PROK 12%, SKYD 12%, BHVN 12%, HOOD 12%, TEAM 12%, CBIO 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: <urlopen error timed out> |

### Market regime (QQQ, 2026-12-15)

**Correction** since 2026-11-13 · level correction · 7 distribution days in 25 sessions · timing exposure 0% · VXN 32.04 · VIX 25.40 · last follow-through day 2026-11-11

Best bullish scores: SQQQ 7.3, META 5.4, PLTR 4.6, LABU 0.5, ETHU 0.5, MSTR 0.5

### AI bees (Jev: typesafe/jev-1.13)

Today: 20064 decisions in 2826 calls, $0.2642 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-16T15:50 | 6 / 23 / 2 | cash |  |
| Breezy | 2026-12-16T15:50 | 0 / 30 / 1 | cash |  |
| Boozy | 2026-12-16T15:50 | 6 / 25 / 0 | COIN 60% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| Z-score reversion | SQQQ | 2.51 | +7.17% | 5 |
| CCI reversion | SQQQ | 2.44 | +9.20% | 12 |
| RSI(14) reversion | SQQQ | 2.28 | +3.44% | 4 |
| RSI(14) reversion | ETHU | 1.93 | +7.47% | 7 |
| Z-score reversion | ETHU | 1.93 | +8.36% | 8 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Copy: Warren Buffett (BRK-B) | copy | 114.17 | 14.17 | 0 | — | 4.99 | 1.90 | -7.50 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 109.79 | 9.79 | 51 | 41.2 | 8.86 | 1.74 | -9.11 | 25 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 105.81 | 5.81 | 35 | 54.3 | 3.67 | 0.72 | -17.99 | 25 |
| 4 | Gap and go | momentum | 101.50 | 1.50 | 280 | 32.5 | 10.90 | 3.33 | -4.07 | 205 |
| 5 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 6 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 7 | Daily: SMA 20/50 cross · AAPL | daily | 98.61 | -1.39 | 0 | — | -5.55 | -1.14 | -10.02 | 0 |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 96.41 | -3.59 | 0 | — | -3.08 | -0.48 | -11.91 | 1 |
| 9 | Three white soldiers · 1h | momentum | 96.08 | -3.92 | 34 | 23.5 | -0.05 | 0.00 | -4.14 | 20 |
| 10 | Copy: Insider buying | copy | 95.33 | -4.67 | 82 | 45.1 | -2.26 | -0.18 | -13.58 | 67 |
| 11 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -2.78 | -2.75 | -3.80 | 1 |
| 12 | Hold SPY | benchmark | 93.08 | -6.92 | 0 | — | -10.32 | -2.61 | -11.08 | 1 |
| 13 | Agent (rotation) | meta | 90.61 | -9.39 | 345 | 31.9 | -4.03 | -1.24 | -9.39 | 212 |
| 14 | Day trade: Stocks in Play ORB | daytrade | 89.85 | -10.15 | 220 | 31.4 | -7.82 | -6.76 | -7.82 | 42 |
| 15 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 89.09 | -10.91 | 57 | 24.6 | -11.82 | -1.53 | -27.00 | 43 |
| 16 | Copy: Congress Democrats (NANC) | copy | 89.08 | -10.92 | 0 | — | -12.99 | -2.70 | -14.29 | 1 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 88.43 | -11.57 | 33 | 18.2 | -10.39 | -7.66 | -11.31 | 17 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -8.19 | -2.71 | -11.12 | 1 |
| 19 | Trend pullback · 1h | trend | 85.21 | -14.79 | 134 | 22.4 | -9.44 | -7.11 | -10.67 | 23 |
| 20 | Opening range 30m | breakout | 85.04 | -14.96 | 609 | 34.8 | -5.78 | -1.70 | -10.11 | 481 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -16.93 | -1.28 | -26.65 | 3 |
| 22 | Agent (aggressive) | meta | 80.78 | -19.22 | 157 | 40.8 | -3.70 | -0.96 | -11.73 | 90 |
| 23 | Squeeze breakout · 1h | breakout | 80.05 | -19.95 | 101 | 19.8 | -16.27 | -5.74 | -16.41 | 62 |
| 24 | Daily: Bullish score | daily | 79.56 | -20.44 | 27 | 22.2 | -14.16 | -3.65 | -15.43 | 18 |
| 25 | Agent | meta | 75.31 | -24.69 | 344 | 39.0 | -19.08 | -4.02 | -23.45 | 216 |
| 26 | Opening range 15m | breakout | 74.26 | -25.74 | 798 | 32.5 | -16.54 | -4.58 | -18.25 | 634 |
| 27 | VWAP reversion · 1h | reversion | 73.27 | -26.73 | 235 | 39.6 | -23.45 | -4.21 | -24.36 | 135 |
| 28 | Connors RSI(2) · 1h | reversion | 73.01 | -26.99 | 293 | 39.6 | -12.74 | -6.48 | -13.91 | 69 |
| 29 | Copy: Cathie Wood (ARKK) | copy | 72.37 | -27.63 | 3 | 0.0 | -17.20 | -2.04 | -27.46 | 1 |
| 30 | Volume breakout · 1h | breakout | 72.17 | -27.83 | 238 | 34.0 | -19.33 | -8.48 | -19.42 | 52 |
| 31 | Parabolic SAR · 1h | trend | 68.70 | -31.30 | 287 | 28.9 | -31.46 | -6.72 | -33.16 | 194 |
| 32 | Donchian 55/20 · 1h | breakout | 68.28 | -31.72 | 120 | 13.3 | -31.80 | -8.02 | -32.86 | 80 |
| 33 | Keltner breakout · 1h | breakout | 67.80 | -32.20 | 182 | 24.7 | -30.95 | -7.21 | -31.37 | 137 |
| 34 | Ichimoku · 1h | trend | 67.68 | -32.32 | 145 | 14.5 | -27.35 | -6.92 | -27.51 | 95 |
| 35 | Daily: Momentum burst | daily | 65.32 | -34.68 | 40 | 15.0 | -36.49 | -4.89 | -37.69 | 31 |
| 36 | ADX DI cross · 1h | trend | 64.74 | -35.26 | 345 | 20.3 | -42.73 | -7.63 | -43.25 | 286 |
| 37 | Max aggression: 1-day momentum ⏸ | meta | 62.32 | -37.68 | 45 | 28.9 | -58.75 | -3.52 | -60.11 | 35 |
| 38 | Max aggression: 5-day momentum | meta | 62.14 | -37.86 | 35 | 34.3 | -68.25 | -3.72 | -69.97 | 24 |
| 39 | Supertrend · 1h | trend | 62.02 | -37.98 | 274 | 21.5 | -36.21 | -6.33 | -38.44 | 191 |
| 40 | Bollinger breakout · 1h | breakout | 61.17 | -38.83 | 266 | 24.8 | -36.77 | -9.15 | -37.33 | 190 |
| 41 | MACD zero-line · 1h | trend | 60.31 | -39.69 | 246 | 21.5 | -29.91 | -6.95 | -30.04 | 169 |
| 42 | RSI momentum · 1h | momentum | 59.61 | -40.39 | 251 | 16.7 | -39.02 | -8.01 | -39.43 | 177 |
| 43 | EMA 20/50 cross · 1h | trend | 58.99 | -41.01 | 172 | 9.9 | -38.06 | -8.21 | -38.29 | 109 |
| 44 | Donchian 20/10 · 1h | breakout | 58.71 | -41.29 | 236 | 19.5 | -37.48 | -7.41 | -38.33 | 175 |
| 45 | Stochastic reversion · 1h | reversion | 57.95 | -42.05 | 570 | 35.4 | -38.68 | -4.05 | -40.66 | 445 |
| 46 | Triple EMA stack · 1h | trend | 55.47 | -44.53 | 226 | 13.7 | -39.45 | -7.99 | -39.54 | 146 |
| 47 | Hold BTC | benchmark | 55.21 | -44.79 | 7 | 14.3 | -47.81 | -5.59 | -51.56 | 1 |
| 48 | Heikin-Ashi · 1h | trend | 55.09 | -44.91 | 734 | 24.4 | -44.42 | -7.76 | -44.42 | 614 |
| 49 | OBV trend · 1h | momentum | 54.44 | -45.56 | 438 | 18.9 | -44.87 | -9.60 | -45.20 | 202 |
| 50 | ROC + volume · 1h | momentum | 52.99 | -47.01 | 578 | 26.8 | -43.87 | -8.05 | -44.09 | 313 |
| 51 | EMA 9/21 cross · 1h | trend | 52.69 | -47.31 | 383 | 13.3 | -41.93 | -8.09 | -41.99 | 278 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -61.13 | -10.19 | -61.57 | 662 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -56.44 | -9.50 | -56.86 | 587 |
| 54 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -99.14 | -39.54 | -99.14 | 5453 |
| 55 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -84.32 | -30.08 | -84.34 | 1366 |
| 56 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.20 | -40.49 | -93.22 | 2264 |
| 57 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -90.55 | -27.01 | -90.63 | 1826 |
| 58 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.82 | -30.98 | -89.87 | 2120 |
| 59 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -84.36 | -24.66 | -84.36 | 1728 |
| 60 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.83 | -42.95 | -97.83 | 3301 |
| 61 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -96.15 | -42.27 | -96.16 | 3165 |
| 62 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -91.91 | -31.48 | -91.91 | 2044 |
| 63 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -79.36 | -29.20 | -79.46 | 1460 |
| 64 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.75 | -54.07 | -99.76 | 6237 |
| 65 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -54.98 | -8.73 | -55.25 | 490 |
| 66 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.54 | -32.05 | -92.54 | 2389 |
| 67 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.17 | -33.30 | -93.20 | 2922 |
| 68 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.79 | -58.74 | -99.79 | 5825 |
| 69 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.41 | -37.02 | -92.45 | 2113 |
| 70 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -51.88 | -21.33 | -52.19 | 633 |
| 71 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -83.38 | -24.39 | -83.42 | 1798 |
| 72 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -63.02 | -12.41 | -63.36 | 1148 |
| 73 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.76 | -46.78 | -96.76 | 2999 |
| 74 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -41.92 | -4.43 | -44.12 | 239 |
| 75 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -47.33 | -7.20 | -47.64 | 480 |
| 76 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.23 | -53.68 | -99.23 | 5060 |
| 77 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 78 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -70.51 | -21.43 | -70.68 | 1184 |
| 79 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -94.37 | -37.91 | -94.38 | 2606 |
| 80 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -41.96 | -5.00 | -42.32 | 433 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -45.75 | -5.39 | -46.06 | 263 |
| 82 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.75 | -29.36 | -82.92 | 1533 |
| 83 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.76 | -59.60 | -99.76 | 6357 |
| 84 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -93.16 | -29.33 | -93.17 | 2559 |
| 85 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -87.22 | -22.51 | -87.29 | 2025 |
| 86 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -92.04 | -29.74 | -92.07 | 2141 |
| 87 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.42 | -47.98 | -98.43 | 4022 |
| 88 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -91.01 | -43.00 | -91.06 | 2205 |
| 89 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -67.09 | -28.15 | -67.09 | 767 |
| 90 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -67.62 | -20.37 | -67.62 | 1052 |
| 91 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -87.21 | -16.88 | -87.30 | 1878 |
| 92 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.35 | -45.49 | -98.36 | 4404 |
| 93 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.92 | -96.36 | -99.92 | 7842 |
| 94 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 95 | MFI reversion · 1h ⛔ | reversion | 49.66 | -50.34 | 717 | 32.2 | -39.40 | -5.80 | -41.98 | 191 |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -46.04 | -6.34 | -46.47 | 267 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-16T15:45 | Agent (aggressive) | sell | SQQQ | 40.51 | 0.51 | rebalance down |
| 2026-12-16T15:45 | Agent | buy | ETHU | 15.06 | — | following RSI(14) reversion, Z-score reversion |
| 2026-12-16T15:45 | Agent | sell | SQQQ | 15.41 | 0.19 | rebalance down |
| 2026-12-16T15:45 | Stochastic reversion · 1h | sell | COIN | 2.77 | -0.15 | stop-loss |
| 2026-12-16T15:45 | Opening range 30m | sell | PLTR | 21.13 | -0.30 | stop-loss |
| 2026-12-16T15:45 | Opening range 15m | sell | PLTR | 18.44 | -0.26 | stop-loss |
| 2026-12-16T15:40 | Stochastic reversion · 1h | sell | XRP-USD | 3.18 | -0.05 | stop-loss |
| 2026-12-16T15:40 | Stochastic reversion · 1h | sell | SOL-USD | 2.85 | -0.05 | stop-loss |
| 2026-12-16T15:40 | Opening range 30m | sell | META | 21.08 | -0.35 | stop-loss |
| 2026-12-16T15:40 | Opening range 15m | sell | META | 18.31 | -0.30 | stop-loss |
| 2026-12-16T15:35 | Opening range 30m | sell | AAPL | 21.28 | -0.16 | stop-loss |
| 2026-12-16T15:35 | Opening range 15m | buy | SQQQ | 18.57 | — | entry signal |
| 2026-12-16T15:35 | Opening range 15m | sell | AAPL | 18.57 | -0.14 | stop-loss |
| 2026-12-16T15:30 | Agent (rotation) | sell | META | 7.55 | -0.01 | selected signal exited |
| 2026-12-16T15:30 | Stochastic reversion · 1h | buy | TNA | 2.49 | — | entry signal |
| 2026-12-16T15:30 | Stochastic reversion · 1h | buy | IWM | 3.06 | — | entry signal |
| 2026-12-16T15:30 | Stochastic reversion · 1h | buy | AAPL | 3.06 | — | entry signal |
| 2026-12-16T15:30 | Volume breakout · 1h | sell | TSLA | 17.98 | -0.08 | exit signal |
| 2026-12-16T15:30 | Squeeze breakout · 1h | buy | AMD | 20.04 | — | entry signal |
| 2026-12-16T15:30 | Keltner breakout · 1h | buy | AMD | 16.97 | — | entry signal |
| 2026-12-16T15:30 | Bollinger breakout · 1h | buy | AMD | 15.31 | — | entry signal |
| 2026-12-16T15:30 | Donchian 20/10 · 1h | buy | AMD | 14.74 | — | entry signal |
| 2026-12-16T15:30 | OBV trend · 1h | buy | META | 13.63 | — | entry signal |
| 2026-12-16T15:30 | RSI momentum · 1h | buy | AMD | 14.91 | — | entry signal |
| 2026-12-16T15:30 | ROC + volume · 1h | buy | SOXL | 10.64 | — | entry signal |
| 2026-12-16T15:30 | ROC + volume · 1h | buy | PLTR | 10.64 | — | entry signal |
| 2026-12-16T15:30 | ROC + volume · 1h | buy | META | 10.64 | — | entry signal |
| 2026-12-16T15:30 | ROC + volume · 1h | buy | AMD | 10.64 | — | entry signal |
| 2026-12-16T15:30 | ROC + volume · 1h | sell | SQQQ | 2.74 | -0.00 | rebalance down |
| 2026-12-16T15:30 | Trend pullback · 1h | buy | META | 21.34 | — | entry signal |
| 2026-12-16T15:30 | ADX DI cross · 1h | buy | PLTR | 16.25 | — | entry signal |
| 2026-12-16T15:30 | Parabolic SAR · 1h | buy | SOXL | 16.83 | — | entry signal |
| 2026-12-16T15:30 | Parabolic SAR · 1h | buy | META | 17.24 | — | entry signal |
| 2026-12-16T15:30 | Parabolic SAR · 1h | buy | AMD | 17.24 | — | entry signal |
| 2026-12-16T15:30 | Supertrend · 1h | buy | AMD | 15.51 | — | entry signal |
| 2026-12-16T15:30 | MACD zero-line · 1h | buy | AMD | 15.10 | — | entry signal |
| 2026-12-16T15:30 | Triple EMA stack · 1h | buy | META | 13.90 | — | entry signal |
| 2026-12-16T15:30 | EMA 9/21 cross · 1h | buy | META | 13.21 | — | entry signal |
| 2026-12-16T15:30 | EMA 9/21 cross · 1h | buy | AMD | 13.21 | — | entry signal |
| 2026-12-16T15:30 | Gap and go | sell | META | 25.36 | -0.02 | exit signal |

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-18 15:50:05.000191+00:00 -> 2026-12-16 16:00:05.000191+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
