# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-10T00:57:05.000115+00:00 · 90885 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £74.95 (-25.05%)

Closed trades 317, win rate 37.5%, fees £8.09, max drawdown -26.28%.

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | 2026-12-09 | KYMR 12%, LOMA 12%, NTZ 12%, ET 12%, BHVN 12%, TEAM 12%, HOOD 12%, CBIO 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: <urlopen error timed out> |

### Market regime (QQQ, 2026-12-09)

**Correction** since 2026-11-13 · level correction · 5 distribution days in 25 sessions · timing exposure 0% · VXN 28.87 · VIX 20.73 · last follow-through day 2026-11-11

Best bullish scores: PLTR 6.7, LABU 5.2, AAPL 4.4, SQQQ 4.2, META 4.1, AMZN 3.1

### AI bees (Jev: typesafe/jev-1.13)

Today: 855 decisions in 171 calls, $0.0121 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-10T00:57 | 0 / 3 / 2 | cash |  |
| Breezy | 2026-12-10T00:57 | 0 / 5 / 0 | cash |  |
| Boozy | 2026-12-10T00:57 | 3 / 2 / 0 | cash |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| Bollinger reversion | SQQQ | 2.33 | +5.13% | 14 |
| Stochastic reversion | AMZN | 2.27 | +1.11% | 13 |
| Stochastic reversion | LABU | 2.24 | +11.27% | 13 |
| Z-score reversion | PLTR | 2.24 | +2.24% | 5 |
| Stochastic reversion | PLTR | 2.10 | +3.94% | 15 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 114.94 | 14.94 | 33 | 57.6 | 16.29 | 2.50 | -10.74 | 27 |
| 2 | Copy: Warren Buffett (BRK-B) | copy | 114.93 | 14.93 | 0 | — | 10.92 | 3.61 | -4.89 | 1 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 106.78 | 6.78 | 46 | 41.3 | 1.40 | 0.41 | -9.11 | 25 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 104.72 | 4.72 | 0 | — | 5.98 | 1.33 | -6.60 | 0 |
| 5 | Gap and go | momentum | 100.31 | 0.31 | 266 | 32.3 | 8.57 | 2.78 | -4.07 | 200 |
| 6 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 7 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 98.37 | -1.63 | 0 | — | -1.15 | -0.10 | -12.24 | 1 |
| 9 | Copy: Insider buying | copy | 96.64 | -3.36 | 77 | 48.1 | 4.54 | 0.90 | -13.09 | 71 |
| 10 | Three white soldiers · 1h | momentum | 96.52 | -3.48 | 31 | 25.8 | -0.57 | -0.39 | -4.56 | 21 |
| 11 | Hold SPY | benchmark | 95.61 | -4.39 | 0 | — | -6.71 | -1.73 | -11.46 | 1 |
| 12 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -6.10 | -4.73 | -6.05 | 1 |
| 13 | Day trade: Stocks in Play ORB | daytrade | 92.93 | -7.07 | 205 | 32.7 | -6.14 | -7.30 | -6.54 | 41 |
| 14 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 92.41 | -7.59 | 52 | 25.0 | -8.10 | -1.06 | -22.19 | 43 |
| 15 | Copy: Congress Democrats (NANC) | copy | 91.56 | -8.44 | 0 | — | -10.84 | -2.26 | -16.29 | 1 |
| 16 | Agent (rotation) | meta | 91.19 | -8.81 | 325 | 32.9 | -1.88 | -0.42 | -8.52 | 232 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 88.15 | -11.85 | 32 | 15.6 | -11.07 | -7.94 | -11.31 | 20 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -17.35 | -4.68 | -17.31 | 1 |
| 19 | Trend pullback · 1h | trend | 86.75 | -13.25 | 129 | 22.5 | -5.14 | -4.03 | -7.16 | 22 |
| 20 | Opening range 30m | breakout | 85.57 | -14.43 | 577 | 35.0 | -3.51 | -1.05 | -10.11 | 501 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.09 | -0.99 | -26.65 | 5 |
| 22 | Squeeze breakout · 1h | breakout | 81.18 | -18.82 | 97 | 20.6 | -15.29 | -5.13 | -15.84 | 60 |
| 23 | Daily: Bullish score | daily | 80.40 | -19.60 | 25 | 20.0 | -17.00 | -4.35 | -18.05 | 19 |
| 24 | Agent (aggressive) | meta | 79.10 | -20.90 | 145 | 38.6 | -5.74 | -1.57 | -11.99 | 94 |
| 25 | VWAP reversion · 1h | reversion | 77.00 | -23.00 | 210 | 40.0 | -21.65 | -3.81 | -25.26 | 149 |
| 26 | Opening range 15m | breakout | 75.91 | -24.09 | 754 | 32.9 | -15.60 | -4.20 | -17.40 | 666 |
| 27 | Max aggression: 5-day momentum | meta | 75.70 | -24.30 | 31 | 38.7 | -52.82 | -2.22 | -67.33 | 22 |
| 28 | Agent | meta | 74.95 | -25.05 | 317 | 37.5 | -20.98 | -4.47 | -23.45 | 216 |
| 29 | Copy: Cathie Wood (ARKK) | copy | 72.97 | -27.02 | 3 | 0.0 | -19.84 | -2.23 | -30.16 | 1 |
| 30 | Connors RSI(2) · 1h | reversion | 72.84 | -27.16 | 276 | 39.5 | -16.76 | -6.78 | -18.01 | 72 |
| 31 | Volume breakout · 1h | breakout | 72.40 | -27.60 | 233 | 33.9 | -20.18 | -8.52 | -21.49 | 59 |
| 32 | Parabolic SAR · 1h | trend | 72.38 | -27.62 | 271 | 30.3 | -28.82 | -6.19 | -29.88 | 196 |
| 33 | Max aggression: 1-day momentum | meta | 70.68 | -29.32 | 40 | 27.5 | -56.30 | -3.44 | -63.11 | 35 |
| 34 | ADX DI cross · 1h | trend | 70.38 | -29.62 | 323 | 21.4 | -38.01 | -6.60 | -38.51 | 305 |
| 35 | Ichimoku · 1h | trend | 70.26 | -29.74 | 138 | 15.2 | -27.35 | -6.71 | -27.91 | 98 |
| 36 | Keltner breakout · 1h | breakout | 69.46 | -30.55 | 177 | 24.9 | -29.04 | -6.56 | -29.40 | 143 |
| 37 | Donchian 55/20 · 1h | breakout | 69.25 | -30.75 | 114 | 13.2 | -33.17 | -8.18 | -33.48 | 82 |
| 38 | Daily: Momentum burst | daily | 67.47 | -32.53 | 36 | 16.7 | -34.18 | -4.57 | -34.95 | 28 |
| 39 | Supertrend · 1h | trend | 66.29 | -33.70 | 255 | 21.6 | -37.54 | -6.41 | -38.77 | 216 |
| 40 | Bollinger breakout · 1h | breakout | 64.70 | -35.30 | 255 | 25.1 | -32.68 | -8.08 | -34.19 | 196 |
| 41 | Hold BTC | benchmark | 63.00 | -37.00 | 6 | 0.0 | -39.39 | -4.47 | -51.56 | 1 |
| 42 | MACD zero-line · 1h | trend | 62.24 | -37.76 | 234 | 21.8 | -31.65 | -7.30 | -32.63 | 190 |
| 43 | Stochastic reversion · 1h | reversion | 62.01 | -37.99 | 508 | 37.6 | -37.19 | -3.78 | -41.10 | 430 |
| 44 | RSI momentum · 1h | momentum | 61.82 | -38.18 | 237 | 17.3 | -39.66 | -7.98 | -40.18 | 191 |
| 45 | EMA 20/50 cross · 1h | trend | 61.20 | -38.80 | 162 | 8.6 | -35.31 | -8.72 | -36.11 | 119 |
| 46 | Donchian 20/10 · 1h | breakout | 61.15 | -38.85 | 221 | 19.5 | -35.78 | -6.96 | -36.36 | 183 |
| 47 | OBV trend · 1h | momentum | 59.76 | -40.24 | 400 | 19.2 | -39.58 | -9.27 | -40.44 | 204 |
| 48 | Heikin-Ashi · 1h | trend | 59.24 | -40.76 | 685 | 25.3 | -43.55 | -7.53 | -44.94 | 608 |
| 49 | Triple EMA stack · 1h | trend | 59.00 | -41.00 | 210 | 14.3 | -38.60 | -9.45 | -39.19 | 151 |
| 50 | ROC + volume · 1h | momentum | 58.26 | -41.74 | 546 | 27.7 | -35.82 | -6.36 | -36.32 | 316 |
| 51 | EMA 9/21 cross · 1h | trend | 57.16 | -42.84 | 359 | 13.9 | -39.36 | -7.95 | -40.02 | 291 |
| 52 | MACD cross · 1h | trend | 55.43 | -44.57 | 579 | 22.1 | -50.47 | -7.95 | -55.55 | 497 |
| 53 | MFI reversion · 1h | reversion | 53.82 | -46.18 | 652 | 32.7 | -39.76 | -5.54 | -45.16 | 185 |
| 54 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -55.90 | -8.76 | -57.78 | 673 |
| 55 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -56.21 | -8.74 | -58.69 | 585 |
| 56 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -99.00 | -36.21 | -99.00 | 5376 |
| 57 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -83.54 | -29.87 | -83.54 | 1377 |
| 58 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.29 | -40.02 | -93.29 | 2336 |
| 59 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -90.81 | -25.87 | -90.85 | 1852 |
| 60 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.85 | -29.30 | -89.85 | 2185 |
| 61 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -86.18 | -25.15 | -86.18 | 1814 |
| 62 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.91 | -41.09 | -97.91 | 3343 |
| 63 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -96.11 | -40.86 | -96.11 | 3240 |
| 64 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.69 | -33.35 | -92.69 | 2175 |
| 65 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -79.15 | -27.82 | -79.15 | 1502 |
| 66 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.72 | -51.17 | -99.73 | 6229 |
| 67 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.80 | -31.30 | -92.80 | 2453 |
| 68 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.76 | -34.46 | -93.76 | 3020 |
| 69 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.78 | -54.13 | -99.78 | 5899 |
| 70 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.45 | -35.59 | -92.45 | 2137 |
| 71 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -50.19 | -18.32 | -50.19 | 655 |
| 72 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -81.40 | -21.98 | -81.40 | 1738 |
| 73 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -59.67 | -11.45 | -59.67 | 1145 |
| 74 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.81 | -45.78 | -96.81 | 3070 |
| 75 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -32.59 | -3.79 | -41.89 | 205 |
| 76 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -45.09 | -6.61 | -49.86 | 490 |
| 77 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.19 | -51.01 | -99.19 | 5084 |
| 78 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 79 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -70.06 | -21.05 | -70.06 | 1202 |
| 80 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -94.02 | -36.94 | -94.02 | 2635 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -38.13 | -4.20 | -47.98 | 260 |
| 82 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -39.79 | -4.50 | -42.83 | 439 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.86 | -27.92 | -82.86 | 1578 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.75 | -55.70 | -99.75 | 6385 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.65 | -28.52 | -92.71 | 2495 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -85.45 | -20.89 | -85.57 | 2023 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.62 | -28.05 | -91.68 | 2118 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.30 | -45.23 | -98.31 | 3999 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.52 | -39.99 | -90.54 | 2199 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -66.47 | -26.58 | -66.47 | 765 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -68.21 | -19.32 | -68.21 | 1098 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -85.71 | -16.31 | -86.30 | 1794 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.21 | -45.85 | -98.21 | 4375 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.91 | -78.00 | -99.91 | 7990 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -40.84 | -5.18 | -48.47 | 287 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-10T00:01 | Heikin-Ashi · 1h | buy | ETH-USD | 14.92 | — | entry signal |
| 2026-12-10T00:01 | Heikin-Ashi · 1h | buy | DOGE-USD | 14.92 | — | entry signal |
| 2026-12-09T22:00 | ADX DI cross · 1h | buy | XRP-USD | 10.07 | — | entry signal |
| 2026-12-09T21:00 | MACD cross · 1h | sell | DOGE-USD | 2.37 | -0.05 | exit signal |
| 2026-12-09T20:55 | Agent | sell | AMZN | 15.09 | 0.07 | selected signal exited |
| 2026-12-09T20:55 | Opening range 15m | sell | PLTR | 19.10 | 0.13 | end-of-day flatten |
| 2026-12-09T20:35 | Agent | sell | LABU | 14.92 | -0.07 | selected signal exited |
| 2026-12-09T20:30 | VWAP reversion · 1h | buy | MSFT | 19.11 | — | entry signal |
| 2026-12-09T20:30 | VWAP reversion · 1h | buy | META | 19.11 | — | entry signal |
| 2026-12-09T20:30 | VWAP reversion · 1h | buy | AAPL | 19.11 | — | entry signal |
| 2026-12-09T20:30 | OBV trend · 1h | buy | SQQQ | 7.07 | — | entry signal |
| 2026-12-09T20:30 | OBV trend · 1h | buy | COIN | 8.52 | — | entry signal |
| 2026-12-09T20:30 | OBV trend · 1h | sell | XRP-USD | 3.44 | -0.02 | rebalance down |
| 2026-12-09T20:30 | OBV trend · 1h | sell | PLTR | 3.34 | -0.01 | rebalance down |
| 2026-12-09T20:30 | OBV trend · 1h | sell | ETH-USD | 3.41 | -0.03 | rebalance down |
| 2026-12-09T20:30 | OBV trend · 1h | sell | BTC-USD | 3.43 | 0.08 | rebalance down |
| 2026-12-09T20:30 | ROC + volume · 1h | buy | SQQQ | 5.28 | — | entry signal |
| 2026-12-09T20:30 | ROC + volume · 1h | sell | TQQQ | 3.14 | -0.13 | exit signal |
| 2026-12-09T20:30 | ROC + volume · 1h | sell | TECL | 3.18 | -0.15 | exit signal |
| 2026-12-09T20:30 | ROC + volume · 1h | sell | QQQ | 3.26 | -0.06 | exit signal |
| 2026-12-09T20:30 | Heikin-Ashi · 1h | sell | PLTR | 14.83 | -0.02 | exit signal |
| 2026-12-09T20:30 | Parabolic SAR · 1h | sell | AMZN | 18.07 | -0.26 | exit signal |
| 2026-12-09T20:30 | Triple EMA stack · 1h | buy | XRP-USD | 4.22 | — | rebalance up |
| 2026-12-09T20:30 | Triple EMA stack · 1h | buy | PLTR | 3.11 | — | rebalance up |
| 2026-12-09T20:30 | Triple EMA stack · 1h | buy | ETH-USD | 3.21 | — | rebalance up |
| 2026-12-09T20:30 | Triple EMA stack · 1h | buy | DOGE-USD | 3.38 | — | rebalance up |
| 2026-12-09T20:30 | Triple EMA stack · 1h | sell | META | 6.44 | -0.09 | exit signal |
| 2026-12-09T20:30 | EMA 20/50 cross · 1h | buy | COIN | 7.59 | — | entry signal |
| 2026-12-09T20:30 | EMA 9/21 cross · 1h | sell | AMZN | 5.11 | -0.11 | exit signal |
| 2026-12-09T20:25 | RSI momentum · 1h | buy | PLTR | 2.89 | — | rebalance up |
| 2026-12-09T20:20 | Agent (aggressive) | sell | NVDA | 39.33 | -0.44 | selected signal exited |
| 2026-12-09T20:20 | Agent | buy | LABU | 14.99 | — | following Connors RSI(2), Stochastic reversion |
| 2026-12-09T20:20 | Agent | sell | NVDA | 14.86 | -0.17 | selected signal exited |
| 2026-12-09T20:00 | Volume breakout · 1h | sell | BTC-USD | 14.56 | -0.26 | exit signal |
| 2026-12-09T20:00 | OBV trend · 1h | buy | XRP-USD | 4.51 | — | rebalance up |
| 2026-12-09T20:00 | OBV trend · 1h | buy | PLTR | 4.30 | — | rebalance up |
| 2026-12-09T20:00 | OBV trend · 1h | buy | ETH-USD | 4.47 | — | rebalance up |
| 2026-12-09T20:00 | OBV trend · 1h | buy | BTC-USD | 4.45 | — | rebalance up |
| 2026-12-09T20:00 | OBV trend · 1h | sell | DOGE-USD | 7.41 | -0.12 | exit signal |
| 2026-12-09T20:00 | ROC + volume · 1h | buy | XRP-USD | 4.52 | — | entry signal |

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-12 00:57:05.000115+00:00 -> 2026-12-10 01:07:05.000115+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
