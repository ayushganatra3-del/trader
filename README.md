# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-18T17:00:05.000134+00:00 · 103244 ticks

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

Today: 26277 decisions in 3021 calls, $0.3359 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-18T17:00 | 0 / 17 / 13 | cash |  |
| Breezy | 2026-12-18T17:00 | 0 / 25 / 5 | cash |  |
| Boozy | 2026-12-18T17:00 | 5 / 23 / 2 | MSTR 69% |  |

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
| 1 | Copy: Warren Buffett (BRK-B) | copy | 118.49 | 18.49 | 0 | — | 8.27 | 2.64 | -7.50 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 113.74 | 13.74 | 52 | 42.3 | 9.22 | 1.95 | -9.11 | 24 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 105.58 | 5.58 | 37 | 54.1 | 0.36 | 0.25 | -20.87 | 27 |
| 4 | Gap and go | momentum | 104.12 | 4.12 | 302 | 36.1 | 13.74 | 3.93 | -4.07 | 221 |
| 5 | Copy: Insider buying | copy | 102.64 | 2.64 | 86 | 45.3 | 10.44 | 1.71 | -13.58 | 66 |
| 6 | Daily: SMA 20/50 cross · AAPL | daily | 102.53 | 2.53 | 0 | — | -1.76 | -0.28 | -10.18 | 0 |
| 7 | Three white soldiers · 1h | momentum | 102.01 | 2.01 | 36 | 27.8 | 6.49 | 1.62 | -4.14 | 22 |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 100.29 | 0.29 | 0 | — | 0.87 | 0.32 | -11.91 | 1 |
| 9 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 10 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 11 | Hold SPY | benchmark | 98.02 | -1.98 | 0 | — | -5.26 | -1.11 | -11.08 | 1 |
| 12 | Day trade: Stocks in Play ORB | daytrade | 96.09 | -3.91 | 229 | 33.6 | -0.33 | -0.09 | -7.39 | 53 |
| 13 | Agent (rotation) | meta | 96.02 | -3.98 | 379 | 35.6 | 0.97 | 0.35 | -9.58 | 245 |
| 14 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -2.45 | -2.62 | -3.80 | 1 |
| 15 | Copy: Congress Democrats (NANC) | copy | 94.47 | -5.53 | 0 | — | -6.94 | -1.23 | -14.21 | 1 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 92.98 | -7.02 | 59 | 25.4 | -12.77 | -1.70 | -27.00 | 44 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 87.71 | -12.29 | 35 | 17.1 | -9.72 | -7.74 | -10.02 | 18 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -7.13 | -2.56 | -11.12 | 1 |
| 19 | Opening range 30m | breakout | 86.87 | -13.13 | 637 | 36.1 | -3.06 | -0.81 | -10.11 | 516 |
| 20 | Trend pullback · 1h | trend | 85.83 | -14.17 | 136 | 22.8 | -8.81 | -5.94 | -9.98 | 24 |
| 21 | Squeeze breakout · 1h | breakout | 84.88 | -15.12 | 102 | 19.6 | -7.50 | -2.08 | -13.28 | 62 |
| 22 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.47 | -1.08 | -26.65 | 3 |
| 23 | Agent (aggressive) | meta | 80.45 | -19.55 | 163 | 41.1 | -4.80 | -1.24 | -11.73 | 86 |
| 24 | Daily: Bullish score | daily | 79.35 | -20.65 | 28 | 21.4 | -13.42 | -3.37 | -15.90 | 19 |
| 25 | Copy: Cathie Wood (ARKK) | copy | 78.86 | -21.14 | 3 | 0.0 | -7.81 | -0.63 | -27.46 | 1 |
| 26 | Opening range 15m | breakout | 76.82 | -23.18 | 830 | 33.7 | -13.52 | -3.51 | -18.79 | 675 |
| 27 | Agent | meta | 75.68 | -24.32 | 355 | 39.7 | -19.37 | -4.08 | -23.53 | 214 |
| 28 | Parabolic SAR · 1h | trend | 75.50 | -24.50 | 292 | 28.8 | -25.25 | -4.18 | -33.80 | 198 |
| 29 | VWAP reversion · 1h | reversion | 74.48 | -25.52 | 239 | 40.6 | -21.87 | -3.85 | -24.36 | 137 |
| 30 | Volume breakout · 1h | breakout | 73.35 | -26.65 | 254 | 35.4 | -16.66 | -7.24 | -17.88 | 62 |
| 31 | Keltner breakout · 1h | breakout | 71.92 | -28.09 | 190 | 25.3 | -24.30 | -5.06 | -29.65 | 154 |
| 32 | Connors RSI(2) · 1h | reversion | 71.50 | -28.50 | 295 | 39.3 | -13.56 | -6.59 | -13.80 | 71 |
| 33 | ADX DI cross · 1h | trend | 69.76 | -30.24 | 353 | 20.7 | -36.56 | -5.89 | -41.82 | 311 |
| 34 | Donchian 55/20 · 1h | breakout | 69.37 | -30.63 | 124 | 12.9 | -29.83 | -7.58 | -32.31 | 89 |
| 35 | Ichimoku · 1h | trend | 69.36 | -30.64 | 145 | 14.5 | -22.55 | -5.91 | -24.63 | 89 |
| 36 | Daily: Momentum burst | daily | 67.84 | -32.16 | 41 | 14.6 | -33.02 | -4.21 | -38.38 | 38 |
| 37 | MACD zero-line · 1h | trend | 67.50 | -32.50 | 251 | 23.1 | -23.18 | -4.32 | -30.20 | 186 |
| 38 | Bollinger breakout · 1h | breakout | 67.42 | -32.58 | 271 | 25.5 | -27.77 | -5.31 | -35.19 | 199 |
| 39 | Supertrend · 1h | trend | 66.41 | -33.59 | 280 | 22.1 | -31.18 | -4.89 | -38.09 | 216 |
| 40 | RSI momentum · 1h | momentum | 65.50 | -34.50 | 257 | 17.1 | -35.08 | -6.23 | -41.62 | 185 |
| 41 | Donchian 20/10 · 1h | breakout | 65.05 | -34.95 | 243 | 19.8 | -29.70 | -5.15 | -36.38 | 182 |
| 42 | Max aggression: 1-day momentum ⏸ | meta | 64.23 | -35.77 | 46 | 30.4 | -40.78 | -1.52 | -57.01 | 35 |
| 43 | EMA 20/50 cross · 1h | trend | 62.79 | -37.21 | 175 | 10.3 | -27.86 | -6.53 | -31.57 | 113 |
| 44 | Stochastic reversion · 1h | reversion | 62.41 | -37.59 | 599 | 38.2 | -34.40 | -3.36 | -40.68 | 446 |
| 45 | Max aggression: 5-day momentum ⏸ | meta | 61.43 | -38.57 | 37 | 35.1 | -56.31 | -2.13 | -67.77 | 23 |
| 46 | Heikin-Ashi · 1h | trend | 60.99 | -39.02 | 745 | 25.1 | -37.27 | -5.45 | -43.39 | 611 |
| 47 | Triple EMA stack · 1h | trend | 59.16 | -40.84 | 231 | 14.7 | -33.89 | -7.20 | -37.09 | 158 |
| 48 | ROC + volume · 1h | momentum | 59.11 | -40.89 | 602 | 28.1 | -35.35 | -5.41 | -42.08 | 326 |
| 49 | Hold BTC | benchmark | 58.40 | -41.60 | 7 | 14.3 | -44.36 | -4.96 | -51.56 | 1 |
| 50 | EMA 9/21 cross · 1h | trend | 57.02 | -42.98 | 390 | 13.8 | -34.21 | -6.10 | -40.04 | 288 |
| 51 | OBV trend · 1h | momentum | 57.01 | -42.99 | 446 | 19.1 | -43.18 | -8.52 | -47.00 | 216 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -56.00 | -8.02 | -60.74 | 655 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -52.78 | -7.97 | -57.27 | 593 |
| 54 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -99.00 | -35.80 | -99.01 | 5452 |
| 55 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -82.64 | -25.70 | -83.53 | 1356 |
| 56 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.33 | -36.59 | -92.50 | 2248 |
| 57 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -89.38 | -24.59 | -89.75 | 1822 |
| 58 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -88.97 | -28.20 | -89.33 | 2154 |
| 59 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -83.59 | -22.50 | -84.35 | 1751 |
| 60 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.52 | -39.47 | -97.58 | 3301 |
| 61 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.76 | -39.49 | -95.84 | 3212 |
| 62 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.29 | -31.29 | -92.40 | 2158 |
| 63 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -78.09 | -26.84 | -78.78 | 1502 |
| 64 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.72 | -49.17 | -99.73 | 6132 |
| 65 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -49.21 | -6.92 | -54.68 | 498 |
| 66 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -91.51 | -27.73 | -91.89 | 2425 |
| 67 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.17 | -31.44 | -93.28 | 2946 |
| 68 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.76 | -56.35 | -99.77 | 5811 |
| 69 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.07 | -35.73 | -92.20 | 2111 |
| 70 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -51.50 | -20.63 | -51.90 | 650 |
| 71 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -83.09 | -24.21 | -83.43 | 1854 |
| 72 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -57.23 | -9.52 | -61.18 | 1146 |
| 73 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.47 | -44.71 | -96.52 | 3065 |
| 74 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -29.76 | -3.19 | -37.93 | 237 |
| 75 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -38.91 | -4.95 | -48.15 | 484 |
| 76 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.14 | -50.86 | -99.16 | 4986 |
| 77 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 78 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -69.11 | -19.79 | -69.68 | 1222 |
| 79 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -94.00 | -35.76 | -94.13 | 2652 |
| 80 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -35.92 | -3.89 | -41.31 | 428 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -37.43 | -3.76 | -45.17 | 262 |
| 82 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -81.99 | -27.72 | -82.30 | 1577 |
| 83 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.74 | -56.48 | -99.74 | 6263 |
| 84 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.39 | -28.06 | -92.57 | 2495 |
| 85 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.30 | -21.84 | -86.77 | 1967 |
| 86 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -90.92 | -27.08 | -91.23 | 2069 |
| 87 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.32 | -46.33 | -98.35 | 3969 |
| 88 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.51 | -40.36 | -90.65 | 2244 |
| 89 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -67.76 | -27.74 | -68.22 | 815 |
| 90 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -63.60 | -16.04 | -65.96 | 1100 |
| 91 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.48 | -16.40 | -86.69 | 1786 |
| 92 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.27 | -44.74 | -98.29 | 4316 |
| 93 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.91 | -91.07 | -99.91 | 7939 |
| 94 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 95 | MFI reversion · 1h ⛔ | reversion | 49.66 | -50.34 | 717 | 32.2 | -31.57 | -3.89 | -42.25 | 201 |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -39.57 | -5.00 | -45.00 | 268 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-18T17:00 | Bollinger breakout · 1h | buy | DOGE-USD | 3.75 | — | entry signal |
| 2026-12-18T17:00 | ROC + volume · 1h | buy | QQQ | 1.49 | — | entry |
| 2026-12-18T17:00 | ROC + volume · 1h | buy | MSFT | 2.46 | — | entry |
| 2026-12-18T17:00 | ROC + volume · 1h | buy | LABU | 2.46 | — | entry |
| 2026-12-18T17:00 | ROC + volume · 1h | sell | UPRO | 2.99 | 0.15 | rebalance down |
| 2026-12-18T17:00 | ROC + volume · 1h | sell | TQQQ | 3.02 | 0.16 | rebalance down |
| 2026-12-18T17:00 | Heikin-Ashi · 1h | buy | DOGE-USD | 4.07 | — | entry signal |
| 2026-12-18T17:00 | Heikin-Ashi · 1h | buy | BTC-USD | 4.07 | — | entry signal |
| 2026-12-18T17:00 | Heikin-Ashi · 1h | sell | AMZN | 3.50 | 0.07 | rebalance down |
| 2026-12-18T17:00 | Ichimoku · 1h | buy | ETH-USD | 7.55 | — | entry signal |
| 2026-12-18T17:00 | Ichimoku · 1h | sell | SOXL | 3.82 | 0.06 | rebalance down |
| 2026-12-18T17:00 | Ichimoku · 1h | sell | META | 3.73 | 0.05 | rebalance down |
| 2026-12-18T17:00 | ADX DI cross · 1h | buy | SOL-USD | 3.88 | — | entry signal |
| 2026-12-18T17:00 | ADX DI cross · 1h | buy | BTC-USD | 3.88 | — | entry signal |
| 2026-12-18T17:00 | Parabolic SAR · 1h | buy | DOGE-USD | 10.58 | — | entry signal |
| 2026-12-18T17:00 | Supertrend · 1h | buy | SOL-USD | 1.22 | — | entry signal |
| 2026-12-18T17:00 | Supertrend · 1h | buy | DOGE-USD | 2.55 | — | entry signal |
| 2026-12-18T17:00 | Supertrend · 1h | buy | BTC-USD | 2.55 | — | entry signal |
| 2026-12-18T16:35 | Day trade: Open breakout · TQQQ/SQQQ | buy | TQQQ | 105.12 | — | entry |
| 2026-12-18T16:35 | OBV trend · 1h | buy | NVDA | 4.05 | — | entry |
| 2026-12-18T16:35 | OBV trend · 1h | sell | SPY | 4.05 | -0.00 | target is flat |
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

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-20 17:00:05.000134+00:00 -> 2026-12-18 17:10:05.000134+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
