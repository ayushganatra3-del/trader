# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-18T16:30:05.000155+00:00 · 103214 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £75.68 (-24.32%)

Closed trades 355, win rate 39.7%, fees £8.88, max drawdown -26.28%.

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | 2026-12-18 | FLG 12%, RBCAA 12%, UTI 12%, PROK 12%, SKYD 12%, HOOD 12%, TEAM 12%, BHVN 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: <urlopen error timed out> |

### Market regime (QQQ, 2026-12-17)

**Correction** since 2026-11-13 · level correction · 5 distribution days in 25 sessions · timing exposure 0% · VXN 27.11 · VIX 20.38 · last follow-through day 2026-11-11

Best bullish scores: PLTR 6.5, META 6.3, AMD 4.3, LABU 4.2, QQQ 3.4, AMZN 3.4

### AI bees (Jev: typesafe/jev-1.13)

Today: 23571 decisions in 2931 calls, $0.3045 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-18T16:30 | 7 / 14 / 8 | BTC-USD 14% |  |
| Breezy | 2026-12-18T16:30 | 0 / 28 / 1 | cash |  |
| Boozy | 2026-12-18T16:30 | 6 / 22 / 1 | BITX 77% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| RSI(14) reversion | ETHU | 2.03 | +7.95% | 7 |
| MFI reversion | BITX | 2.00 | +9.64% | 8 |
| VWAP reversion | BITX | 1.96 | +2.65% | 4 |
| Z-score reversion | ETHU | 1.92 | +8.30% | 8 |
| Squeeze breakout | ETHU | 1.90 | +10.00% | 3 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Copy: Warren Buffett (BRK-B) | copy | 118.56 | 18.56 | 0 | — | 8.34 | 2.66 | -7.50 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 112.92 | 12.92 | 52 | 42.3 | 8.44 | 1.81 | -9.11 | 24 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 105.12 | 5.12 | 37 | 54.1 | -0.08 | 0.19 | -20.87 | 26 |
| 4 | Gap and go | momentum | 104.15 | 4.15 | 302 | 36.1 | 13.77 | 3.94 | -4.07 | 221 |
| 5 | Daily: SMA 20/50 cross · AAPL | daily | 102.59 | 2.59 | 0 | — | -1.70 | -0.27 | -10.18 | 0 |
| 6 | Copy: Insider buying | copy | 102.37 | 2.37 | 86 | 45.3 | 10.12 | 1.66 | -13.58 | 66 |
| 7 | Three white soldiers · 1h | momentum | 101.85 | 1.85 | 36 | 27.8 | 6.33 | 1.58 | -4.14 | 22 |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 100.29 | 0.29 | 0 | — | 0.87 | 0.32 | -11.91 | 1 |
| 9 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 10 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 11 | Hold SPY | benchmark | 97.86 | -2.14 | 0 | — | -5.42 | -1.15 | -11.08 | 1 |
| 12 | Day trade: Stocks in Play ORB | daytrade | 96.33 | -3.67 | 229 | 33.6 | -0.10 | 0.02 | -7.39 | 53 |
| 13 | Agent (rotation) | meta | 95.75 | -4.25 | 379 | 35.6 | 0.68 | 0.28 | -9.58 | 245 |
| 14 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -2.45 | -2.62 | -3.80 | 1 |
| 15 | Copy: Congress Democrats (NANC) | copy | 94.16 | -5.84 | 0 | — | -7.25 | -1.31 | -14.21 | 1 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 92.98 | -7.02 | 59 | 25.4 | -12.77 | -1.70 | -27.00 | 44 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 87.71 | -12.29 | 35 | 17.1 | -9.72 | -7.74 | -10.02 | 18 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -7.13 | -2.56 | -11.12 | 1 |
| 19 | Opening range 30m | breakout | 86.71 | -13.29 | 637 | 36.1 | -3.24 | -0.87 | -10.11 | 512 |
| 20 | Trend pullback · 1h | trend | 85.54 | -14.46 | 136 | 22.8 | -9.11 | -6.15 | -9.98 | 24 |
| 21 | Squeeze breakout · 1h | breakout | 84.65 | -15.35 | 102 | 19.6 | -7.73 | -2.15 | -13.28 | 62 |
| 22 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.47 | -1.08 | -26.65 | 3 |
| 23 | Agent (aggressive) | meta | 80.45 | -19.55 | 163 | 41.1 | -4.80 | -1.24 | -11.73 | 86 |
| 24 | Daily: Bullish score | daily | 79.41 | -20.59 | 28 | 21.4 | -13.37 | -3.35 | -15.90 | 19 |
| 25 | Copy: Cathie Wood (ARKK) | copy | 78.46 | -21.55 | 3 | 0.0 | -8.28 | -0.69 | -27.46 | 1 |
| 26 | Opening range 15m | breakout | 76.73 | -23.27 | 830 | 33.7 | -13.70 | -3.57 | -18.79 | 672 |
| 27 | Agent | meta | 75.68 | -24.32 | 355 | 39.7 | -19.37 | -4.08 | -23.53 | 214 |
| 28 | Parabolic SAR · 1h | trend | 75.40 | -24.60 | 292 | 28.8 | -25.35 | -4.20 | -33.80 | 197 |
| 29 | VWAP reversion · 1h | reversion | 74.48 | -25.52 | 239 | 40.6 | -21.64 | -3.80 | -24.36 | 136 |
| 30 | Volume breakout · 1h | breakout | 73.30 | -26.70 | 254 | 35.4 | -17.10 | -7.61 | -17.88 | 60 |
| 31 | Keltner breakout · 1h | breakout | 71.71 | -28.29 | 190 | 25.3 | -24.46 | -5.11 | -29.44 | 153 |
| 32 | Connors RSI(2) · 1h | reversion | 71.26 | -28.74 | 295 | 39.3 | -13.77 | -6.71 | -13.77 | 71 |
| 33 | ADX DI cross · 1h | trend | 69.71 | -30.29 | 353 | 20.7 | -36.61 | -5.90 | -41.82 | 309 |
| 34 | Donchian 55/20 · 1h | breakout | 68.86 | -31.14 | 124 | 12.9 | -30.26 | -7.77 | -32.31 | 89 |
| 35 | Ichimoku · 1h | trend | 68.82 | -31.18 | 145 | 14.5 | -23.06 | -6.11 | -24.63 | 88 |
| 36 | Daily: Momentum burst | daily | 67.40 | -32.60 | 41 | 14.6 | -33.46 | -4.29 | -38.38 | 38 |
| 37 | Bollinger breakout · 1h | breakout | 67.25 | -32.75 | 271 | 25.5 | -27.97 | -5.37 | -35.19 | 198 |
| 38 | MACD zero-line · 1h | trend | 67.08 | -32.92 | 251 | 23.1 | -23.64 | -4.45 | -30.20 | 186 |
| 39 | Supertrend · 1h | trend | 66.18 | -33.82 | 280 | 22.1 | -31.44 | -4.95 | -38.09 | 213 |
| 40 | RSI momentum · 1h | momentum | 65.19 | -34.81 | 257 | 17.1 | -35.40 | -6.33 | -41.62 | 185 |
| 41 | Donchian 20/10 · 1h | breakout | 64.68 | -35.32 | 243 | 19.8 | -30.06 | -5.25 | -36.38 | 181 |
| 42 | Max aggression: 1-day momentum ⏸ | meta | 64.23 | -35.77 | 46 | 30.4 | -41.44 | -1.56 | -57.01 | 35 |
| 43 | Stochastic reversion · 1h | reversion | 62.63 | -37.37 | 599 | 38.2 | -34.00 | -3.30 | -40.68 | 445 |
| 44 | EMA 20/50 cross · 1h | trend | 62.45 | -37.55 | 175 | 10.3 | -28.24 | -6.69 | -31.57 | 113 |
| 45 | Max aggression: 5-day momentum ⏸ | meta | 61.43 | -38.57 | 37 | 35.1 | -57.71 | -2.24 | -67.77 | 23 |
| 46 | Heikin-Ashi · 1h | trend | 60.82 | -39.19 | 745 | 25.1 | -37.43 | -5.49 | -43.39 | 606 |
| 47 | ROC + volume · 1h | momentum | 58.93 | -41.07 | 602 | 28.1 | -35.67 | -5.49 | -42.08 | 325 |
| 48 | Triple EMA stack · 1h | trend | 58.79 | -41.20 | 231 | 14.7 | -34.28 | -7.35 | -37.09 | 158 |
| 49 | Hold BTC | benchmark | 58.64 | -41.36 | 7 | 14.3 | -43.97 | -4.92 | -51.56 | 1 |
| 50 | OBV trend · 1h | momentum | 56.70 | -43.30 | 445 | 19.1 | -43.47 | -8.63 | -47.00 | 216 |
| 51 | EMA 9/21 cross · 1h | trend | 56.69 | -43.31 | 390 | 13.8 | -34.53 | -6.19 | -40.04 | 288 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -55.90 | -7.99 | -60.74 | 655 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -52.71 | -7.95 | -57.27 | 593 |
| 54 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -99.00 | -35.87 | -99.02 | 5449 |
| 55 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -82.62 | -25.67 | -83.53 | 1355 |
| 56 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.43 | -36.74 | -92.57 | 2252 |
| 57 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -89.38 | -24.60 | -89.75 | 1819 |
| 58 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -88.98 | -28.27 | -89.33 | 2150 |
| 59 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -83.62 | -22.60 | -84.32 | 1748 |
| 60 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.53 | -39.55 | -97.58 | 3299 |
| 61 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.84 | -40.36 | -95.91 | 3212 |
| 62 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.27 | -31.06 | -92.36 | 2151 |
| 63 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -78.16 | -27.03 | -78.78 | 1502 |
| 64 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.72 | -49.42 | -99.73 | 6130 |
| 65 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -49.34 | -6.96 | -54.68 | 497 |
| 66 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -91.53 | -27.80 | -91.90 | 2422 |
| 67 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.17 | -31.47 | -93.28 | 2945 |
| 68 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.77 | -56.56 | -99.77 | 5808 |
| 69 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.09 | -35.81 | -92.20 | 2108 |
| 70 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -51.50 | -20.64 | -51.90 | 651 |
| 71 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -82.97 | -24.02 | -83.36 | 1857 |
| 72 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -57.29 | -9.54 | -61.18 | 1145 |
| 73 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.47 | -44.79 | -96.52 | 3062 |
| 74 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -26.51 | -2.73 | -36.73 | 217 |
| 75 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -38.71 | -4.91 | -48.15 | 484 |
| 76 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.14 | -51.33 | -99.16 | 4985 |
| 77 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 78 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -69.19 | -19.92 | -69.68 | 1221 |
| 79 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -94.01 | -35.84 | -94.14 | 2651 |
| 80 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -35.58 | -3.84 | -41.29 | 427 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -37.35 | -3.75 | -45.17 | 262 |
| 82 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.05 | -27.80 | -82.34 | 1577 |
| 83 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.74 | -56.48 | -99.74 | 6262 |
| 84 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.42 | -28.18 | -92.57 | 2494 |
| 85 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.39 | -22.00 | -86.77 | 1967 |
| 86 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -90.85 | -26.84 | -91.23 | 2079 |
| 87 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.32 | -46.21 | -98.35 | 3969 |
| 88 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.52 | -40.47 | -90.65 | 2243 |
| 89 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -67.76 | -28.04 | -68.10 | 818 |
| 90 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -63.97 | -16.08 | -66.27 | 1103 |
| 91 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.47 | -16.39 | -86.69 | 1785 |
| 92 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.26 | -44.63 | -98.29 | 4314 |
| 93 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.91 | -90.90 | -99.91 | 7928 |
| 94 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 95 | MFI reversion · 1h ⛔ | reversion | 49.66 | -50.34 | 717 | 32.2 | -31.34 | -3.85 | -42.25 | 200 |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -39.41 | -4.97 | -44.98 | 268 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-18T16:30 | Agent (rotation) | buy | TQQQ | 31.92 | — | entry |
| 2026-12-18T16:30 | Day trade: Noise-area momentum · TQQQ/SQQQ | buy | TQQQ | 112.97 | — | entry |
| 2026-12-18T16:30 | Connors RSI(2) · 1h | buy | LABU | 17.82 | — | entry signal |
| 2026-12-18T16:30 | Keltner breakout · 1h | buy | AAPL | 4.22 | — | entry signal |
| 2026-12-18T16:30 | OBV trend · 1h | buy | XRP-USD | 1.44 | — | entry |
| 2026-12-18T16:30 | OBV trend · 1h | buy | UPRO | 4.05 | — | entry signal |
| 2026-12-18T16:30 | OBV trend · 1h | buy | TSLA | 4.05 | — | entry |
| 2026-12-18T16:30 | OBV trend · 1h | buy | SPY | 4.05 | — | entry signal |
| 2026-12-18T16:30 | OBV trend · 1h | buy | ETH-USD | 4.05 | — | entry |
| 2026-12-18T16:30 | OBV trend · 1h | buy | DOGE-USD | 4.05 | — | entry |
| 2026-12-18T16:30 | OBV trend · 1h | sell | SOXL | 2.99 | 0.02 | rebalance down |
| 2026-12-18T16:30 | OBV trend · 1h | sell | QQQ | 3.03 | 0.04 | rebalance down |
| 2026-12-18T16:30 | OBV trend · 1h | sell | PLTR | 3.47 | 0.35 | rebalance down |
| 2026-12-18T16:30 | OBV trend · 1h | sell | META | 3.10 | 0.16 | rebalance down |
| 2026-12-18T16:30 | OBV trend · 1h | sell | LABU | 2.85 | -0.04 | rebalance down |
| 2026-12-18T16:30 | OBV trend · 1h | sell | AMZN | 3.10 | 0.07 | rebalance down |
| 2026-12-18T16:30 | OBV trend · 1h | sell | AMD | 3.17 | 0.28 | rebalance down |
| 2026-12-18T16:30 | Heikin-Ashi · 1h | buy | MSFT | 6.08 | — | entry signal |
| 2026-12-18T16:30 | Heikin-Ashi · 1h | buy | META | 6.08 | — | entry signal |
| 2026-12-18T16:30 | EMA 20/50 cross · 1h | buy | UPRO | 1.84 | — | entry signal |
| 2026-12-18T16:30 | EMA 20/50 cross · 1h | buy | SPY | 4.46 | — | entry signal |
| 2026-12-18T16:30 | EMA 20/50 cross · 1h | buy | GOOGL | 4.46 | — | entry signal |
| 2026-12-18T16:00 | Stochastic reversion · 1h | buy | XRP-USD | 5.22 | — | rebalance up |
| 2026-12-18T16:00 | Stochastic reversion · 1h | buy | SQQQ | 5.71 | — | rebalance up |
| 2026-12-18T16:00 | Stochastic reversion · 1h | sell | SOL-USD | 10.41 | 0.10 | exit signal |
| 2026-12-18T16:00 | Stochastic reversion · 1h | sell | ETH-USD | 10.79 | 0.46 | exit signal |
| 2026-12-18T16:00 | Stochastic reversion · 1h | sell | DOGE-USD | 10.50 | 0.19 | exit signal |
| 2026-12-18T16:00 | Stochastic reversion · 1h | sell | BTC-USD | 10.42 | 0.12 | exit signal |
| 2026-12-18T16:00 | Keltner breakout · 1h | buy | ETH-USD | 4.47 | — | entry signal |
| 2026-12-18T16:00 | Bollinger breakout · 1h | buy | ETH-USD | 3.95 | — | entry signal |
| 2026-12-18T16:00 | RSI momentum · 1h | buy | ETH-USD | 1.69 | — | entry signal |
| 2026-12-18T16:00 | RSI momentum · 1h | buy | DOGE-USD | 3.25 | — | entry signal |
| 2026-12-18T16:00 | ROC + volume · 1h | buy | BTC-USD | 2.56 | — | entry signal |
| 2026-12-18T16:00 | ROC + volume · 1h | sell | ETHU | 2.96 | 0.13 | rebalance down |
| 2026-12-18T16:00 | Supertrend · 1h | buy | ETH-USD | 2.87 | — | entry signal |
| 2026-12-18T16:00 | EMA 9/21 cross · 1h | buy | DOGE-USD | 1.90 | — | entry signal |
| 2026-12-18T15:50 | Agent (aggressive) | sell | ETHU | 40.17 | 1.02 | selected signal exited |
| 2026-12-18T15:50 | Agent | sell | ETHU | 30.54 | 0.56 | selected signal exited |
| 2026-12-18T15:45 | Agent (aggressive) | sell | BITX | 40.27 | 1.11 | selected signal exited |
| 2026-12-18T15:45 | Agent | sell | BITX | 15.36 | 0.43 | selected signal exited |

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-20 16:30:05.000155+00:00 -> 2026-12-18 16:40:05.000155+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
