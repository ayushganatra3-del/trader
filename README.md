# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-10T21:50:05.000175+00:00 · 92117 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £74.45 (-25.55%)

Closed trades 329, win rate 38.3%, fees £8.34, max drawdown -26.28%.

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

### Market regime (QQQ, 2026-12-10)

**Correction** since 2026-11-13 · level correction · 6 distribution days in 25 sessions · timing exposure 0% · VXN 33.68 · VIX 25.99 · last follow-through day 2026-11-11

Best bullish scores: SQQQ 5.9, PLTR 4.9, META 4.5, LABU 4.0, COIN 0.8, QQQ 0.7

### AI bees (Jev: typesafe/jev-1.13)

Today: 47964 decisions in 3867 calls, $0.5926 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-10T21:50 | 0 / 1 / 4 | cash |  |
| Breezy | 2026-12-10T21:50 | 0 / 5 / 0 | cash |  |
| Boozy | 2026-12-10T21:50 | 1 / 4 / 0 | cash |  |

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
| 1 | Copy: Warren Buffett (BRK-B) | copy | 114.64 | 14.64 | 0 | — | 8.99 | 2.98 | -5.59 | 1 |
| 2 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 110.27 | 10.27 | 34 | 55.9 | 11.72 | 1.83 | -14.37 | 27 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 109.56 | 9.56 | 48 | 41.7 | 3.72 | 0.81 | -9.11 | 27 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 102.58 | 2.58 | 0 | — | -0.15 | 0.09 | -6.60 | 0 |
| 5 | Gap and go | momentum | 101.87 | 1.87 | 267 | 32.6 | 10.20 | 3.23 | -4.07 | 199 |
| 6 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 7 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 98.90 | -1.10 | 0 | — | -1.72 | -0.22 | -12.24 | 1 |
| 9 | Three white soldiers · 1h | momentum | 96.52 | -3.48 | 31 | 25.8 | -0.57 | -0.39 | -4.56 | 21 |
| 10 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -5.53 | -4.43 | -5.73 | 1 |
| 11 | Copy: Insider buying | copy | 94.71 | -5.29 | 77 | 48.1 | 1.15 | 0.37 | -13.09 | 71 |
| 12 | Hold SPY | benchmark | 93.85 | -6.14 | 0 | — | -9.62 | -2.38 | -11.43 | 1 |
| 13 | Day trade: Stocks in Play ORB | daytrade | 92.19 | -7.82 | 209 | 32.5 | -6.77 | -7.83 | -7.17 | 44 |
| 14 | Agent (rotation) | meta | 91.03 | -8.97 | 326 | 33.1 | -2.63 | -0.63 | -8.79 | 250 |
| 15 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 90.14 | -9.86 | 53 | 24.5 | -10.64 | -1.41 | -24.11 | 43 |
| 16 | Copy: Congress Democrats (NANC) | copy | 89.73 | -10.27 | 0 | — | -13.55 | -2.78 | -16.07 | 1 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 88.43 | -11.57 | 33 | 18.2 | -10.39 | -7.37 | -11.58 | 20 |
| 18 | Trend pullback · 1h | trend | 87.67 | -12.33 | 130 | 22.3 | -5.88 | -5.67 | -7.44 | 20 |
| 19 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -15.85 | -4.39 | -16.43 | 1 |
| 20 | Opening range 30m | breakout | 86.90 | -13.10 | 578 | 35.1 | -1.68 | -0.38 | -10.11 | 487 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.09 | -0.99 | -26.65 | 5 |
| 22 | Squeeze breakout · 1h | breakout | 81.18 | -18.82 | 97 | 20.6 | -15.13 | -4.92 | -15.80 | 59 |
| 23 | Daily: Bullish score | daily | 80.13 | -19.87 | 26 | 23.1 | -17.47 | -4.45 | -18.08 | 18 |
| 24 | Agent (aggressive) | meta | 79.92 | -20.08 | 150 | 40.0 | -5.17 | -1.39 | -11.99 | 96 |
| 25 | Opening range 15m | breakout | 76.92 | -23.08 | 756 | 32.9 | -13.31 | -3.50 | -17.13 | 648 |
| 26 | VWAP reversion · 1h | reversion | 75.30 | -24.70 | 214 | 40.2 | -23.65 | -4.16 | -24.93 | 158 |
| 27 | Agent | meta | 74.45 | -25.55 | 329 | 38.3 | -21.55 | -4.60 | -23.45 | 224 |
| 28 | Connors RSI(2) · 1h | reversion | 72.98 | -27.02 | 278 | 39.6 | -16.98 | -6.89 | -18.07 | 73 |
| 29 | Parabolic SAR · 1h | trend | 72.54 | -27.46 | 273 | 30.0 | -26.99 | -5.70 | -27.56 | 190 |
| 30 | Volume breakout · 1h | breakout | 71.48 | -28.52 | 235 | 33.6 | -20.42 | -8.99 | -20.52 | 56 |
| 31 | Max aggression: 5-day momentum ⏸ | meta | 71.16 | -28.84 | 32 | 37.5 | -58.90 | -2.80 | -67.33 | 22 |
| 32 | Copy: Cathie Wood (ARKK) | copy | 70.60 | -29.40 | 3 | 0.0 | -22.27 | -2.56 | -29.13 | 1 |
| 33 | Keltner breakout · 1h | breakout | 69.24 | -30.76 | 178 | 24.7 | -30.69 | -7.07 | -30.99 | 145 |
| 34 | Donchian 55/20 · 1h | breakout | 68.99 | -31.01 | 116 | 13.8 | -31.92 | -7.96 | -32.26 | 79 |
| 35 | Ichimoku · 1h | trend | 68.91 | -31.09 | 141 | 14.9 | -27.71 | -6.73 | -27.79 | 95 |
| 36 | ADX DI cross · 1h | trend | 67.57 | -32.43 | 330 | 21.2 | -41.41 | -7.10 | -41.51 | 303 |
| 37 | Daily: Momentum burst | daily | 65.79 | -34.21 | 36 | 16.7 | -36.40 | -4.93 | -36.52 | 31 |
| 38 | Max aggression: 1-day momentum ⏸ | meta | 65.03 | -34.97 | 41 | 26.8 | -61.13 | -3.87 | -62.43 | 35 |
| 39 | Supertrend · 1h | trend | 64.97 | -35.03 | 264 | 22.0 | -40.11 | -6.80 | -40.39 | 215 |
| 40 | Bollinger breakout · 1h | breakout | 62.38 | -37.62 | 258 | 24.8 | -36.34 | -8.97 | -36.62 | 194 |
| 41 | RSI momentum · 1h | momentum | 61.60 | -38.40 | 243 | 16.9 | -40.50 | -8.18 | -41.46 | 186 |
| 42 | MACD zero-line · 1h | trend | 61.41 | -38.59 | 238 | 21.8 | -32.70 | -7.57 | -32.70 | 189 |
| 43 | Donchian 20/10 · 1h | breakout | 60.89 | -39.12 | 227 | 19.4 | -38.04 | -7.42 | -39.01 | 180 |
| 44 | Hold BTC | benchmark | 60.54 | -39.45 | 6 | 0.0 | -42.85 | -4.83 | -51.56 | 1 |
| 45 | Stochastic reversion · 1h | reversion | 60.15 | -39.85 | 516 | 37.2 | -39.09 | -4.02 | -40.32 | 443 |
| 46 | Heikin-Ashi · 1h | trend | 59.62 | -40.38 | 687 | 25.2 | -41.95 | -7.15 | -43.50 | 598 |
| 47 | EMA 20/50 cross · 1h | trend | 59.34 | -40.66 | 166 | 9.0 | -37.74 | -9.64 | -37.81 | 116 |
| 48 | OBV trend · 1h | momentum | 57.90 | -42.10 | 413 | 19.4 | -41.14 | -9.31 | -41.86 | 203 |
| 49 | ROC + volume · 1h | momentum | 57.37 | -42.63 | 557 | 27.1 | -39.02 | -6.98 | -39.61 | 309 |
| 50 | Triple EMA stack · 1h | trend | 57.14 | -42.87 | 216 | 14.4 | -40.58 | -9.38 | -41.06 | 150 |
| 51 | EMA 9/21 cross · 1h | trend | 56.41 | -43.59 | 367 | 13.9 | -40.14 | -8.12 | -40.46 | 287 |
| 52 | MACD cross · 1h | trend | 53.09 | -46.91 | 591 | 22.5 | -53.53 | -8.33 | -55.27 | 492 |
| 53 | MFI reversion · 1h | reversion | 52.37 | -47.63 | 655 | 32.5 | -39.62 | -5.51 | -43.41 | 186 |
| 54 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -59.88 | -9.58 | -59.95 | 664 |
| 55 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -56.88 | -9.19 | -57.78 | 578 |
| 56 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.99 | -37.44 | -99.00 | 5327 |
| 57 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -83.88 | -29.79 | -83.98 | 1377 |
| 58 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.42 | -41.55 | -93.45 | 2309 |
| 59 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -90.61 | -26.24 | -90.66 | 1843 |
| 60 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.68 | -30.16 | -89.73 | 2157 |
| 61 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -85.40 | -25.70 | -85.44 | 1766 |
| 62 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.89 | -42.83 | -97.89 | 3332 |
| 63 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.96 | -42.76 | -95.96 | 3183 |
| 64 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.43 | -32.74 | -92.56 | 2145 |
| 65 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -78.62 | -29.09 | -78.81 | 1483 |
| 66 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.74 | -55.07 | -99.74 | 6265 |
| 67 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.83 | -32.36 | -92.85 | 2431 |
| 68 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.61 | -35.20 | -93.64 | 2975 |
| 69 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.78 | -58.40 | -99.78 | 5882 |
| 70 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.49 | -37.12 | -92.49 | 2132 |
| 71 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -50.10 | -18.52 | -50.10 | 649 |
| 72 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -81.53 | -22.72 | -81.64 | 1735 |
| 73 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -58.40 | -11.12 | -58.98 | 1119 |
| 74 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.70 | -47.40 | -96.70 | 3038 |
| 75 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -23.40 | -2.71 | -32.16 | 208 |
| 76 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -48.40 | -7.19 | -50.83 | 492 |
| 77 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.21 | -55.17 | -99.21 | 5103 |
| 78 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 79 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -70.41 | -21.63 | -70.43 | 1197 |
| 80 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -94.22 | -37.94 | -94.22 | 2624 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -42.07 | -4.69 | -47.98 | 261 |
| 82 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -42.30 | -4.90 | -43.95 | 436 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.68 | -28.83 | -82.76 | 1564 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.76 | -60.61 | -99.76 | 6410 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -93.03 | -29.64 | -93.04 | 2515 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.28 | -21.63 | -86.28 | 2028 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.98 | -28.58 | -91.99 | 2132 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.39 | -47.86 | -98.39 | 4022 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.72 | -42.58 | -90.72 | 2213 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -66.38 | -27.34 | -66.38 | 756 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -68.22 | -20.14 | -68.54 | 1083 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.64 | -16.76 | -86.65 | 1840 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.33 | -46.58 | -98.33 | 4418 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.92 | -92.97 | -99.92 | 7921 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -40.43 | -5.12 | -44.92 | 283 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-10T21:00 | Donchian 55/20 · 1h | sell | XRP-USD | 18.06 | 0.02 | exit signal |
| 2026-12-10T20:55 | Agent (rotation) | sell | SQQQ | 8.04 | 0.47 | selected signal exited |
| 2026-12-10T20:55 | Day trade: Noise-area momentum · TQQQ/SQQQ | sell | SQQQ | 109.56 | 3.26 | target is flat |
| 2026-12-10T20:55 | Day trade: Last half hour · TQQQ/SQQQ | sell | SQQQ | 88.43 | 0.28 | target is flat |
| 2026-12-10T20:55 | Agent (aggressive) | sell | AMZN | 39.99 | 0.06 | selected signal exited |
| 2026-12-10T20:55 | Agent | sell | PLTR | 29.70 | -0.22 | selected signal exited |
| 2026-12-10T20:55 | Agent | sell | AMZN | 14.89 | 0.02 | selected signal exited |
| 2026-12-10T20:55 | MFI reversion · 1h | buy | MSTR | 13.14 | — | entry |
| 2026-12-10T20:55 | MFI reversion · 1h | buy | AMD | 13.14 | — | entry |
| 2026-12-10T20:55 | OBV trend · 1h | sell | META | 14.50 | 0.09 | target is flat |
| 2026-12-10T20:55 | Opening range 30m | sell | SQQQ | 22.72 | 1.33 | end-of-day flatten |
| 2026-12-10T20:55 | Opening range 15m | sell | SQQQ | 20.12 | 1.18 | end-of-day flatten |
| 2026-12-10T20:55 | Gap and go | sell | SQQQ | 26.64 | 1.56 | end-of-day flatten |
| 2026-12-10T20:35 | Agent | sell | LABU | 15.08 | 0.20 | selected signal exited |
| 2026-12-10T20:30 | Day trade: Last half hour · TQQQ/SQQQ | buy | SQQQ | 88.15 | — | entry |
| 2026-12-10T20:30 | Agent (aggressive) | buy | AMZN | 39.93 | — | following Stochastic reversion |
| 2026-12-10T20:30 | Agent | buy | PLTR | 14.94 | — | rebalance up |
| 2026-12-10T20:30 | Agent | buy | AMZN | 14.87 | — | following Stochastic reversion |
| 2026-12-10T20:30 | MFI reversion · 1h | buy | NVDA | 13.15 | — | entry signal |
| 2026-12-10T20:30 | VWAP reversion · 1h | buy | SOXL | 7.49 | — | entry signal |
| 2026-12-10T20:30 | VWAP reversion · 1h | buy | MSTR | 7.60 | — | entry signal |
| 2026-12-10T20:30 | VWAP reversion · 1h | buy | LABU | 7.60 | — | entry signal |
| 2026-12-10T20:30 | VWAP reversion · 1h | buy | COIN | 7.60 | — | entry signal |
| 2026-12-10T20:30 | VWAP reversion · 1h | buy | BITX | 7.60 | — | entry signal |
| 2026-12-10T20:30 | VWAP reversion · 1h | buy | AMD | 7.60 | — | entry signal |
| 2026-12-10T20:30 | VWAP reversion · 1h | sell | SOL-USD | 11.32 | -0.21 | rebalance down |
| 2026-12-10T20:30 | VWAP reversion · 1h | sell | META | 11.41 | -0.01 | rebalance down |
| 2026-12-10T20:30 | VWAP reversion · 1h | sell | ETH-USD | 11.67 | 0.01 | rebalance down |
| 2026-12-10T20:30 | VWAP reversion · 1h | sell | BTC-USD | 10.84 | -0.05 | rebalance down |
| 2026-12-10T20:30 | RSI momentum · 1h | sell | PLTR | 14.65 | -0.35 | exit signal |
| 2026-12-10T20:20 | Agent (aggressive) | sell | NVDA | 39.98 | 0.11 | selected signal exited |
| 2026-12-10T20:20 | Agent | sell | NVDA | 14.93 | 0.04 | selected signal exited |
| 2026-12-10T20:20 | VWAP reversion · 1h | buy | META | 19.01 | — | entry |
| 2026-12-10T20:00 | Agent (aggressive) | buy | NVDA | 39.88 | — | following MFI reversion |
| 2026-12-10T20:00 | Agent | buy | NVDA | 14.89 | — | following MFI reversion |
| 2026-12-10T20:00 | Agent | sell | PLTR | 14.81 | -0.09 | rebalance down |
| 2026-12-10T19:45 | Agent | buy | PLTR | 14.88 | — | rebalance up |
| 2026-12-10T19:45 | Agent | sell | NVDA | 14.85 | -0.07 | selected signal exited |
| 2026-12-10T19:40 | Agent | buy | NVDA | 14.91 | — | following MFI reversion |
| 2026-12-10T19:40 | Agent | sell | PLTR | 14.92 | -0.08 | rebalance down |

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-12 21:50:05.000175+00:00 -> 2026-12-10 22:00:05.000175+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
