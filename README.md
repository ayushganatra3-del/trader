# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-10T06:55:05.000134+00:00 · 91241 ticks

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
| Copy: Insider buying | 2026-12-10 | KYMR 12%, LOMA 12%, NTZ 12%, ET 12%, BHVN 12%, TEAM 12%, HOOD 12%, CBIO 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: <urlopen error timed out> |

### Market regime (QQQ, 2026-12-09)

**Correction** since 2026-11-13 · level correction · 5 distribution days in 25 sessions · timing exposure 0% · VXN 28.87 · VIX 20.73 · last follow-through day 2026-11-11

Best bullish scores: PLTR 6.7, LABU 5.2, AAPL 4.4, SQQQ 4.2, META 4.1, AMZN 3.1

### AI bees (Jev: typesafe/jev-1.13)

Today: 6195 decisions in 1239 calls, $0.0868 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-10T06:55 | 3 / 2 / 0 | XRP-USD 15% |  |
| Breezy | 2026-12-10T06:55 | 0 / 5 / 0 | cash |  |
| Boozy | 2026-12-10T06:55 | 3 / 2 / 0 | ETH-USD 57% |  |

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
| 1 | Copy: Warren Buffett (BRK-B) | copy | 115.06 | 15.06 | 0 | — | 10.92 | 3.61 | -4.89 | 1 |
| 2 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 114.94 | 14.94 | 33 | 57.6 | 16.29 | 2.50 | -10.74 | 27 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 106.78 | 6.78 | 46 | 41.3 | 1.40 | 0.41 | -9.11 | 25 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 104.84 | 4.84 | 0 | — | 5.98 | 1.33 | -6.60 | 0 |
| 5 | Gap and go | momentum | 100.31 | 0.31 | 266 | 32.3 | 8.48 | 2.75 | -4.07 | 200 |
| 6 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 7 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 98.48 | -1.51 | 0 | — | -1.15 | -0.10 | -12.24 | 1 |
| 9 | Copy: Insider buying | copy | 96.74 | -3.26 | 77 | 48.1 | 4.54 | 0.90 | -13.09 | 71 |
| 10 | Three white soldiers · 1h | momentum | 96.52 | -3.48 | 31 | 25.8 | -0.57 | -0.39 | -4.56 | 21 |
| 11 | Hold SPY | benchmark | 95.73 | -4.27 | 0 | — | -6.71 | -1.73 | -11.46 | 1 |
| 12 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -6.10 | -4.73 | -6.05 | 1 |
| 13 | Day trade: Stocks in Play ORB | daytrade | 92.93 | -7.07 | 205 | 32.7 | -5.65 | -7.34 | -6.06 | 41 |
| 14 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 92.41 | -7.59 | 52 | 25.0 | -8.10 | -1.06 | -22.19 | 43 |
| 15 | Copy: Congress Democrats (NANC) | copy | 91.67 | -8.33 | 0 | — | -10.84 | -2.26 | -16.29 | 1 |
| 16 | Agent (rotation) | meta | 91.22 | -8.78 | 325 | 32.9 | -1.88 | -0.42 | -8.52 | 232 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 88.15 | -11.85 | 32 | 15.6 | -11.07 | -7.94 | -11.31 | 20 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -17.35 | -4.68 | -17.31 | 1 |
| 19 | Trend pullback · 1h | trend | 86.80 | -13.20 | 129 | 22.5 | -5.14 | -4.03 | -7.16 | 22 |
| 20 | Opening range 30m | breakout | 85.57 | -14.43 | 577 | 35.0 | -3.51 | -1.05 | -10.11 | 501 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.09 | -0.99 | -26.65 | 5 |
| 22 | Squeeze breakout · 1h | breakout | 81.18 | -18.82 | 97 | 20.6 | -15.14 | -5.07 | -15.74 | 59 |
| 23 | Daily: Bullish score | daily | 80.45 | -19.55 | 25 | 20.0 | -17.00 | -4.35 | -18.05 | 19 |
| 24 | Agent (aggressive) | meta | 79.10 | -20.90 | 145 | 38.6 | -5.74 | -1.57 | -11.99 | 94 |
| 25 | VWAP reversion · 1h | reversion | 77.07 | -22.93 | 210 | 40.0 | -21.65 | -3.81 | -25.26 | 149 |
| 26 | Opening range 15m | breakout | 75.91 | -24.09 | 754 | 32.9 | -15.60 | -4.20 | -17.40 | 666 |
| 27 | Max aggression: 5-day momentum | meta | 75.79 | -24.21 | 31 | 38.7 | -52.82 | -2.22 | -67.33 | 22 |
| 28 | Agent | meta | 74.95 | -25.05 | 317 | 37.5 | -20.98 | -4.47 | -23.45 | 216 |
| 29 | Copy: Cathie Wood (ARKK) | copy | 73.06 | -26.94 | 3 | 0.0 | -19.84 | -2.23 | -30.16 | 1 |
| 30 | Connors RSI(2) · 1h | reversion | 72.88 | -27.12 | 276 | 39.5 | -16.76 | -6.78 | -18.01 | 72 |
| 31 | Volume breakout · 1h | breakout | 72.44 | -27.56 | 233 | 33.9 | -20.18 | -8.52 | -21.49 | 59 |
| 32 | Parabolic SAR · 1h | trend | 72.43 | -27.57 | 271 | 30.3 | -28.79 | -6.18 | -29.71 | 195 |
| 33 | Max aggression: 1-day momentum | meta | 70.77 | -29.23 | 40 | 27.5 | -56.30 | -3.44 | -63.11 | 35 |
| 34 | ADX DI cross · 1h | trend | 70.42 | -29.59 | 324 | 21.3 | -38.44 | -6.71 | -38.91 | 307 |
| 35 | Ichimoku · 1h | trend | 70.14 | -29.86 | 138 | 15.2 | -27.53 | -6.77 | -27.91 | 99 |
| 36 | Keltner breakout · 1h | breakout | 69.47 | -30.53 | 177 | 24.9 | -29.11 | -6.58 | -29.41 | 143 |
| 37 | Donchian 55/20 · 1h | breakout | 69.11 | -30.89 | 114 | 13.2 | -33.36 | -8.24 | -33.64 | 82 |
| 38 | Daily: Momentum burst | daily | 67.49 | -32.51 | 36 | 16.7 | -34.18 | -4.57 | -34.95 | 28 |
| 39 | Supertrend · 1h | trend | 66.23 | -33.77 | 257 | 21.8 | -37.01 | -6.30 | -37.77 | 214 |
| 40 | Bollinger breakout · 1h | breakout | 64.76 | -35.24 | 255 | 25.1 | -32.56 | -8.04 | -34.19 | 195 |
| 41 | Stochastic reversion · 1h | reversion | 62.09 | -37.91 | 508 | 37.6 | -37.11 | -3.77 | -40.97 | 429 |
| 42 | MACD zero-line · 1h | trend | 61.86 | -38.14 | 237 | 21.9 | -32.10 | -7.41 | -32.63 | 190 |
| 43 | Hold BTC | benchmark | 61.74 | -38.26 | 6 | 0.0 | -41.16 | -4.64 | -51.56 | 1 |
| 44 | RSI momentum · 1h | momentum | 61.51 | -38.49 | 239 | 17.2 | -40.38 | -8.17 | -40.58 | 192 |
| 45 | Donchian 20/10 · 1h | breakout | 60.98 | -39.02 | 222 | 19.4 | -36.21 | -7.07 | -36.46 | 183 |
| 46 | EMA 20/50 cross · 1h | trend | 60.92 | -39.08 | 163 | 8.6 | -35.96 | -8.92 | -36.43 | 120 |
| 47 | Heikin-Ashi · 1h | trend | 59.13 | -40.87 | 687 | 25.2 | -43.65 | -7.55 | -44.94 | 608 |
| 48 | OBV trend · 1h | momentum | 59.04 | -40.96 | 405 | 19.5 | -40.33 | -9.46 | -40.75 | 205 |
| 49 | Triple EMA stack · 1h | trend | 58.62 | -41.38 | 213 | 14.6 | -38.82 | -9.49 | -39.49 | 149 |
| 50 | ROC + volume · 1h | momentum | 57.98 | -42.02 | 551 | 27.4 | -36.22 | -6.45 | -36.32 | 316 |
| 51 | EMA 9/21 cross · 1h | trend | 56.94 | -43.06 | 362 | 14.1 | -39.85 | -8.11 | -40.02 | 293 |
| 52 | MACD cross · 1h | trend | 55.39 | -44.61 | 583 | 22.5 | -50.64 | -8.00 | -55.55 | 497 |
| 53 | MFI reversion · 1h | reversion | 53.84 | -46.16 | 652 | 32.7 | -39.72 | -5.53 | -45.16 | 185 |
| 54 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -55.97 | -8.79 | -57.78 | 673 |
| 55 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -56.30 | -8.77 | -58.67 | 587 |
| 56 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -99.03 | -36.60 | -99.03 | 5401 |
| 57 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -83.64 | -29.92 | -83.68 | 1382 |
| 58 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.21 | -40.15 | -93.22 | 2330 |
| 59 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -90.77 | -25.87 | -90.82 | 1854 |
| 60 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.76 | -29.41 | -89.76 | 2182 |
| 61 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -86.11 | -25.29 | -86.13 | 1812 |
| 62 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.91 | -41.34 | -97.91 | 3344 |
| 63 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.92 | -41.10 | -95.93 | 3223 |
| 64 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.62 | -32.93 | -92.64 | 2171 |
| 65 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -78.79 | -27.84 | -78.82 | 1495 |
| 66 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.73 | -53.33 | -99.73 | 6246 |
| 67 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.70 | -31.45 | -92.70 | 2446 |
| 68 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.79 | -34.67 | -93.79 | 3019 |
| 69 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.78 | -55.57 | -99.78 | 5896 |
| 70 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.47 | -35.90 | -92.49 | 2141 |
| 71 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -50.05 | -18.32 | -50.05 | 653 |
| 72 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -81.35 | -22.10 | -81.35 | 1737 |
| 73 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -59.54 | -11.47 | -59.81 | 1144 |
| 74 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.74 | -45.92 | -96.75 | 3062 |
| 75 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -27.52 | -2.88 | -39.53 | 201 |
| 76 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -45.13 | -6.63 | -49.86 | 488 |
| 77 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.19 | -52.21 | -99.19 | 5090 |
| 78 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 79 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -69.94 | -21.13 | -69.94 | 1200 |
| 80 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.95 | -37.28 | -93.95 | 2630 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -38.13 | -4.20 | -47.98 | 260 |
| 82 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -39.83 | -4.51 | -42.79 | 438 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.70 | -28.09 | -82.71 | 1573 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.75 | -56.68 | -99.75 | 6388 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.69 | -28.92 | -92.70 | 2500 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -85.60 | -21.14 | -85.64 | 2029 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.75 | -28.55 | -91.79 | 2116 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.32 | -45.97 | -98.32 | 4007 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.54 | -40.93 | -90.56 | 2198 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -66.02 | -26.55 | -66.11 | 759 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -68.07 | -19.53 | -68.08 | 1096 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -85.93 | -16.48 | -86.34 | 1807 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.25 | -47.12 | -98.26 | 4386 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.91 | -82.98 | -99.91 | 7983 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -40.84 | -5.18 | -48.47 | 287 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-10T06:00 | RSI momentum · 1h | buy | XRP-USD | 3.33 | — | rebalance up |
| 2026-12-10T06:00 | RSI momentum · 1h | buy | ETH-USD | 3.47 | — | rebalance up |
| 2026-12-10T06:00 | RSI momentum · 1h | sell | BTC-USD | 8.61 | -0.23 | exit signal |
| 2026-12-10T06:00 | EMA 9/21 cross · 1h | buy | XRP-USD | 3.28 | — | rebalance up |
| 2026-12-10T06:00 | EMA 9/21 cross · 1h | buy | ETH-USD | 2.95 | — | rebalance up |
| 2026-12-10T06:00 | EMA 9/21 cross · 1h | sell | SOL-USD | 5.09 | -0.14 | exit signal |
| 2026-12-10T06:00 | EMA 9/21 cross · 1h | sell | BTC-USD | 5.46 | 0.11 | exit signal |
| 2026-12-10T05:00 | OBV trend · 1h | buy | XRP-USD | 14.76 | — | entry signal |
| 2026-12-10T05:00 | Ichimoku · 1h | buy | XRP-USD | 17.52 | — | entry signal |
| 2026-12-10T05:00 | Triple EMA stack · 1h | buy | XRP-USD | 4.74 | — | rebalance up |
| 2026-12-10T05:00 | Triple EMA stack · 1h | buy | ETH-USD | 4.92 | — | rebalance up |
| 2026-12-10T05:00 | Triple EMA stack · 1h | sell | SOL-USD | 11.72 | -0.17 | exit signal |
| 2026-12-10T05:00 | Triple EMA stack · 1h | sell | BTC-USD | 11.61 | 0.17 | exit signal |
| 2026-12-10T03:00 | Stochastic reversion · 1h | buy | DOGE-USD | 1.26 | — | entry signal |
| 2026-12-10T02:00 | Donchian 20/10 · 1h | buy | XRP-USD | 3.34 | — | rebalance up |
| 2026-12-10T02:00 | Donchian 20/10 · 1h | buy | ETH-USD | 3.33 | — | rebalance up |
| 2026-12-10T02:00 | Donchian 20/10 · 1h | buy | BTC-USD | 3.31 | — | rebalance up |
| 2026-12-10T02:00 | Donchian 20/10 · 1h | sell | SOL-USD | 6.66 | -0.23 | exit signal |
| 2026-12-10T02:00 | OBV trend · 1h | sell | ETH-USD | 11.52 | -0.20 | exit signal |
| 2026-12-10T02:00 | OBV trend · 1h | sell | DOGE-USD | 11.76 | -0.18 | exit signal |
| 2026-12-10T02:00 | OBV trend · 1h | sell | BTC-USD | 11.70 | -0.03 | exit signal |
| 2026-12-10T02:00 | RSI momentum · 1h | sell | SOL-USD | 8.67 | -0.24 | exit signal |
| 2026-12-10T02:00 | ROC + volume · 1h | sell | ETH-USD | 8.16 | -0.17 | exit signal |
| 2026-12-10T02:00 | Supertrend · 1h | buy | SOL-USD | 6.01 | — | entry |
| 2026-12-10T02:00 | Supertrend · 1h | sell | DOGE-USD | 4.91 | -0.25 | exit signal |
| 2026-12-10T02:00 | Supertrend · 1h | sell | BTC-USD | 4.94 | 0.02 | exit signal |
| 2026-12-10T02:00 | MACD zero-line · 1h | sell | ETH-USD | 15.32 | -0.19 | exit signal |
| 2026-12-10T02:00 | MACD cross · 1h | sell | ETH-USD | 2.45 | 0.04 | exit signal |
| 2026-12-10T02:00 | EMA 9/21 cross · 1h | sell | DOGE-USD | 5.04 | -0.19 | exit signal |
| 2026-12-10T01:50 | Triple EMA stack · 1h | buy | SOL-USD | 4.47 | — | rebalance up |
| 2026-12-10T01:50 | Triple EMA stack · 1h | buy | BTC-USD | 3.30 | — | rebalance up |
| 2026-12-10T01:50 | Triple EMA stack · 1h | sell | DOGE-USD | 9.70 | -0.29 | stop-loss |
| 2026-12-10T01:50 | EMA 20/50 cross · 1h | sell | DOGE-USD | 6.58 | -0.23 | stop-loss |
| 2026-12-10T01:35 | ROC + volume · 1h | sell | BTC-USD | 8.22 | -0.10 | stop-loss |
| 2026-12-10T01:00 | OBV trend · 1h | buy | ETH-USD | 3.15 | — | rebalance up |
| 2026-12-10T01:00 | OBV trend · 1h | buy | DOGE-USD | 11.94 | — | entry |
| 2026-12-10T01:00 | OBV trend · 1h | buy | BTC-USD | 3.42 | — | rebalance up |
| 2026-12-10T01:00 | OBV trend · 1h | sell | XRP-USD | 8.56 | 0.01 | exit signal |
| 2026-12-10T01:00 | OBV trend · 1h | sell | SOL-USD | 9.96 | -0.10 | exit signal |
| 2026-12-10T01:00 | ROC + volume · 1h | buy | ETH-USD | 3.81 | — | rebalance up |

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-12 06:55:05.000134+00:00 -> 2026-12-10 07:05:05.000134+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
