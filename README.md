# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-10T00:28:05.000092+00:00 · 90856 ticks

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
| Copy: Insider buying | 2026-12-09 | KYMR 12%, LOMA 12%, NTZ 12%, ET 12%, BHVN 12%, HOOD 12%, TEAM 12%, CBIO 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: <urlopen error timed out> |

### Market regime (QQQ, 2026-12-09)

**Correction** since 2026-11-13 · level correction · 5 distribution days in 25 sessions · timing exposure 0% · VXN 28.87 · VIX 20.73 · last follow-through day 2026-11-11

Best bullish scores: PLTR 6.7, LABU 5.2, AAPL 4.4, SQQQ 4.2, META 4.1, AMZN 3.1

### AI bees (Jev: typesafe/jev-1.13)

Today: 420 decisions in 84 calls, $0.0059 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-10T00:28 | 1 / 0 / 4 | cash |  |
| Breezy | 2026-12-10T00:28 | 0 / 5 / 0 | cash |  |
| Boozy | 2026-12-10T00:28 | 1 / 4 / 0 | cash |  |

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
| 1 | Copy: Warren Buffett (BRK-B) | copy | 115.05 | 15.05 | 0 | — | 10.92 | 3.61 | -4.89 | 1 |
| 2 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 114.94 | 14.94 | 33 | 57.6 | 16.29 | 2.48 | -10.74 | 27 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 106.78 | 6.78 | 46 | 41.3 | 1.40 | 0.40 | -9.11 | 25 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 104.83 | 4.83 | 0 | — | 5.98 | 1.64 | -6.60 | 0 |
| 5 | Gap and go | momentum | 100.31 | 0.31 | 266 | 32.3 | 8.48 | 2.73 | -4.07 | 200 |
| 6 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 7 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 98.47 | -1.53 | 0 | — | -1.15 | -0.10 | -12.24 | 1 |
| 9 | Copy: Insider buying | copy | 96.73 | -3.27 | 77 | 48.1 | 4.54 | 0.90 | -13.09 | 71 |
| 10 | Three white soldiers · 1h | momentum | 96.52 | -3.48 | 31 | 25.8 | -0.57 | -0.39 | -4.56 | 21 |
| 11 | Hold SPY | benchmark | 95.72 | -4.28 | 0 | — | -6.71 | -1.66 | -11.46 | 1 |
| 12 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -6.10 | -4.78 | -6.05 | 1 |
| 13 | Day trade: Stocks in Play ORB | daytrade | 92.93 | -7.07 | 205 | 32.7 | -6.26 | -7.17 | -6.66 | 41 |
| 14 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 92.41 | -7.59 | 52 | 25.0 | -8.10 | -1.01 | -22.19 | 43 |
| 15 | Copy: Congress Democrats (NANC) | copy | 91.66 | -8.34 | 0 | — | -10.84 | -2.21 | -16.29 | 1 |
| 16 | Agent (rotation) | meta | 91.22 | -8.78 | 325 | 32.9 | -2.29 | -0.53 | -8.52 | 233 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 88.15 | -11.85 | 32 | 15.6 | -11.07 | -7.86 | -11.31 | 20 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -17.35 | -4.73 | -17.31 | 1 |
| 19 | Trend pullback · 1h | trend | 86.80 | -13.20 | 129 | 22.5 | -5.14 | -3.99 | -7.16 | 22 |
| 20 | Opening range 30m | breakout | 85.57 | -14.43 | 577 | 35.0 | -3.51 | -0.91 | -10.11 | 501 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.09 | -0.99 | -26.65 | 5 |
| 22 | Squeeze breakout · 1h | breakout | 81.18 | -18.82 | 97 | 20.6 | -15.64 | -5.21 | -16.25 | 62 |
| 23 | Daily: Bullish score | daily | 80.44 | -19.56 | 25 | 20.0 | -17.00 | -4.29 | -18.05 | 19 |
| 24 | Agent (aggressive) | meta | 79.10 | -20.90 | 145 | 38.6 | -5.74 | -1.55 | -11.99 | 94 |
| 25 | VWAP reversion · 1h | reversion | 77.07 | -22.93 | 210 | 40.0 | -21.65 | -3.78 | -25.26 | 149 |
| 26 | Opening range 15m | breakout | 75.91 | -24.09 | 754 | 32.9 | -15.81 | -4.08 | -17.40 | 667 |
| 27 | Max aggression: 5-day momentum | meta | 75.78 | -24.22 | 31 | 38.7 | -52.82 | -2.20 | -67.33 | 22 |
| 28 | Agent | meta | 74.95 | -25.05 | 317 | 37.5 | -21.17 | -4.48 | -23.45 | 216 |
| 29 | Copy: Cathie Wood (ARKK) | copy | 73.05 | -26.95 | 3 | 0.0 | -19.84 | -2.24 | -30.16 | 1 |
| 30 | Connors RSI(2) · 1h | reversion | 72.88 | -27.12 | 276 | 39.5 | -16.76 | -6.72 | -18.01 | 72 |
| 31 | Volume breakout · 1h | breakout | 72.44 | -27.56 | 233 | 33.9 | -19.96 | -8.43 | -21.28 | 58 |
| 32 | Parabolic SAR · 1h | trend | 72.42 | -27.57 | 271 | 30.3 | -28.82 | -6.13 | -29.88 | 196 |
| 33 | Max aggression: 1-day momentum | meta | 70.76 | -29.24 | 40 | 27.5 | -56.30 | -3.41 | -63.11 | 35 |
| 34 | ADX DI cross · 1h | trend | 70.50 | -29.50 | 323 | 21.4 | -37.97 | -6.54 | -38.51 | 305 |
| 35 | Ichimoku · 1h | trend | 70.35 | -29.65 | 138 | 15.2 | -27.30 | -6.64 | -27.91 | 98 |
| 36 | Donchian 55/20 · 1h | breakout | 69.48 | -30.52 | 114 | 13.2 | -32.99 | -8.05 | -33.48 | 82 |
| 37 | Keltner breakout · 1h | breakout | 69.47 | -30.53 | 177 | 24.9 | -29.12 | -6.52 | -29.42 | 143 |
| 38 | Daily: Momentum burst | daily | 67.49 | -32.51 | 36 | 16.7 | -34.18 | -4.54 | -34.95 | 28 |
| 39 | Supertrend · 1h | trend | 66.46 | -33.54 | 255 | 21.6 | -36.69 | -6.18 | -37.77 | 214 |
| 40 | Bollinger breakout · 1h | breakout | 64.76 | -35.24 | 255 | 25.1 | -32.68 | -8.01 | -34.19 | 196 |
| 41 | Hold BTC | benchmark | 63.42 | -36.58 | 6 | 0.0 | -38.93 | -4.31 | -51.56 | 1 |
| 42 | MACD zero-line · 1h | trend | 62.55 | -37.45 | 234 | 21.8 | -31.38 | -7.16 | -32.63 | 190 |
| 43 | RSI momentum · 1h | momentum | 62.08 | -37.92 | 237 | 17.3 | -39.47 | -7.85 | -40.18 | 191 |
| 44 | Stochastic reversion · 1h | reversion | 62.07 | -37.93 | 508 | 37.6 | -37.19 | -3.76 | -41.10 | 430 |
| 45 | EMA 20/50 cross · 1h | trend | 61.47 | -38.53 | 162 | 8.6 | -35.09 | -8.57 | -36.11 | 119 |
| 46 | Donchian 20/10 · 1h | breakout | 61.34 | -38.66 | 221 | 19.5 | -35.59 | -6.85 | -36.36 | 183 |
| 47 | OBV trend · 1h | momentum | 60.02 | -39.98 | 400 | 19.2 | -39.34 | -9.11 | -40.44 | 204 |
| 48 | Heikin-Ashi · 1h | trend | 59.39 | -40.61 | 685 | 25.3 | -43.47 | -7.45 | -44.94 | 608 |
| 49 | Triple EMA stack · 1h | trend | 59.30 | -40.70 | 210 | 14.3 | -38.32 | -9.26 | -39.19 | 151 |
| 50 | ROC + volume · 1h | momentum | 58.41 | -41.59 | 546 | 27.7 | -35.28 | -6.18 | -36.33 | 315 |
| 51 | EMA 9/21 cross · 1h | trend | 57.36 | -42.64 | 359 | 13.9 | -39.20 | -7.84 | -40.02 | 291 |
| 52 | MACD cross · 1h | trend | 55.54 | -44.46 | 579 | 22.1 | -50.41 | -7.86 | -55.55 | 497 |
| 53 | MFI reversion · 1h | reversion | 53.84 | -46.16 | 652 | 32.7 | -39.10 | -5.32 | -45.16 | 184 |
| 54 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -56.02 | -8.74 | -57.73 | 674 |
| 55 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -56.21 | -8.68 | -58.69 | 585 |
| 56 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -99.00 | -36.04 | -99.00 | 5382 |
| 57 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -83.40 | -29.42 | -83.40 | 1377 |
| 58 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.32 | -40.26 | -93.32 | 2339 |
| 59 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -90.77 | -25.84 | -90.85 | 1852 |
| 60 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.85 | -29.63 | -89.85 | 2185 |
| 61 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -86.15 | -24.72 | -86.16 | 1813 |
| 62 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.90 | -41.29 | -97.90 | 3342 |
| 63 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -96.14 | -41.06 | -96.14 | 3240 |
| 64 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.67 | -32.27 | -92.67 | 2173 |
| 65 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -79.14 | -28.12 | -79.14 | 1502 |
| 66 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.72 | -50.91 | -99.73 | 6226 |
| 67 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.79 | -31.52 | -92.80 | 2453 |
| 68 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.72 | -33.15 | -93.72 | 3020 |
| 69 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.78 | -54.59 | -99.78 | 5901 |
| 70 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.45 | -35.86 | -92.45 | 2137 |
| 71 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -50.56 | -18.61 | -50.56 | 656 |
| 72 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -81.29 | -22.13 | -81.29 | 1738 |
| 73 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -59.51 | -11.34 | -59.61 | 1145 |
| 74 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.81 | -45.96 | -96.81 | 3070 |
| 75 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -24.48 | -2.33 | -34.64 | 215 |
| 76 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -45.10 | -6.57 | -49.86 | 489 |
| 77 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.18 | -50.42 | -99.19 | 5084 |
| 78 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 79 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -70.06 | -21.08 | -70.06 | 1202 |
| 80 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -94.01 | -37.14 | -94.01 | 2635 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -38.13 | -4.17 | -47.98 | 260 |
| 82 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -39.79 | -4.46 | -42.83 | 439 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.84 | -28.20 | -82.84 | 1578 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.74 | -55.30 | -99.75 | 6385 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.65 | -28.26 | -92.71 | 2495 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -85.44 | -20.58 | -85.57 | 2022 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.58 | -27.89 | -91.70 | 2120 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.29 | -44.27 | -98.31 | 3995 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.52 | -40.35 | -90.53 | 2199 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -66.21 | -26.73 | -66.44 | 764 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -68.20 | -19.52 | -68.20 | 1098 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -85.64 | -16.05 | -86.30 | 1790 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.20 | -45.07 | -98.21 | 4372 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.91 | -78.65 | -99.91 | 7994 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -40.84 | -5.13 | -48.47 | 287 |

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

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-12 00:28:05.000092+00:00 -> 2026-12-10 00:38:05.000092+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
