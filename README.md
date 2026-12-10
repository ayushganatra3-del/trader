# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-10T18:20:05.000190+00:00 · 91911 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £74.93 (-25.07%)

Closed trades 321, win rate 37.7%, fees £8.18, max drawdown -26.28%.

| Holding | Value £ | P/L £ |
|---|---:|---:|
| LABU | 15.02 | +0.06 |
| PLTR | 14.88 | -0.19 |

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

Today: 33174 decisions in 3249 calls, $0.4178 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-10T18:20 | 16 / 13 / 1 | cash |  |
| Breezy | 2026-12-10T18:20 | 0 / 23 / 7 | cash |  |
| Boozy | 2026-12-10T18:20 | 13 / 17 / 0 | BITX 72% |  |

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
| 1 | Copy: Warren Buffett (BRK-B) | copy | 114.20 | 14.20 | 0 | — | 9.23 | 3.07 | -5.59 | 1 |
| 2 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 110.27 | 10.27 | 34 | 55.9 | 11.56 | 1.81 | -14.37 | 28 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 107.83 | 7.83 | 47 | 40.4 | 2.38 | 0.58 | -9.11 | 27 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 102.69 | 2.69 | 0 | — | 2.07 | 0.59 | -6.60 | 0 |
| 5 | Gap and go | momentum | 101.45 | 1.45 | 266 | 32.3 | 9.57 | 3.06 | -4.07 | 201 |
| 6 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 7 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 98.54 | -1.46 | 0 | — | -1.72 | -0.22 | -12.24 | 1 |
| 9 | Three white soldiers · 1h | momentum | 96.52 | -3.48 | 31 | 25.8 | -1.38 | -0.97 | -5.33 | 22 |
| 10 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -5.98 | -4.73 | -6.01 | 1 |
| 11 | Copy: Insider buying | copy | 94.76 | -5.24 | 77 | 48.1 | 1.58 | 0.43 | -13.09 | 71 |
| 12 | Hold SPY | benchmark | 94.01 | -5.99 | 0 | — | -9.29 | -2.29 | -11.50 | 1 |
| 13 | Day trade: Stocks in Play ORB | daytrade | 92.19 | -7.82 | 209 | 32.5 | -7.80 | -7.03 | -8.19 | 45 |
| 14 | Agent (rotation) | meta | 90.93 | -9.07 | 325 | 32.9 | -1.21 | -0.24 | -8.69 | 233 |
| 15 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 90.14 | -9.86 | 53 | 24.5 | -10.64 | -1.41 | -24.11 | 43 |
| 16 | Copy: Congress Democrats (NANC) | copy | 89.72 | -10.28 | 0 | — | -13.17 | -2.71 | -16.07 | 1 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 88.15 | -11.85 | 32 | 15.6 | -11.07 | -7.94 | -11.31 | 20 |
| 18 | Trend pullback · 1h | trend | 87.51 | -12.49 | 130 | 22.3 | -3.06 | -2.16 | -7.44 | 21 |
| 19 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -17.04 | -4.68 | -17.19 | 1 |
| 20 | Opening range 30m | breakout | 86.54 | -13.46 | 577 | 35.0 | -2.99 | -0.75 | -10.11 | 490 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.09 | -0.99 | -26.65 | 5 |
| 22 | Squeeze breakout · 1h | breakout | 81.18 | -18.82 | 97 | 20.6 | -14.12 | -5.09 | -14.73 | 56 |
| 23 | Daily: Bullish score | daily | 80.42 | -19.58 | 26 | 23.1 | -17.19 | -4.40 | -18.05 | 18 |
| 24 | Agent (aggressive) | meta | 79.66 | -20.34 | 147 | 38.8 | -4.50 | -1.19 | -11.99 | 96 |
| 25 | Opening range 15m | breakout | 76.60 | -23.40 | 755 | 32.8 | -15.41 | -4.00 | -17.14 | 655 |
| 26 | VWAP reversion · 1h | reversion | 76.01 | -23.99 | 214 | 40.2 | -22.45 | -3.99 | -25.04 | 152 |
| 27 | Agent | meta | 74.93 | -25.07 | 321 | 37.7 | -22.45 | -4.79 | -23.99 | 231 |
| 28 | Connors RSI(2) · 1h | reversion | 73.06 | -26.94 | 278 | 39.6 | -16.76 | -6.78 | -18.01 | 72 |
| 29 | Parabolic SAR · 1h | trend | 72.11 | -27.89 | 272 | 30.1 | -28.47 | -6.07 | -28.78 | 192 |
| 30 | Volume breakout · 1h | breakout | 71.48 | -28.52 | 235 | 33.6 | -20.49 | -9.00 | -20.60 | 56 |
| 31 | Max aggression: 5-day momentum ⏸ | meta | 71.16 | -28.84 | 32 | 37.5 | -59.68 | -2.82 | -67.33 | 22 |
| 32 | Copy: Cathie Wood (ARKK) | copy | 70.98 | -29.02 | 3 | 0.0 | -22.59 | -2.59 | -30.10 | 1 |
| 33 | Keltner breakout · 1h | breakout | 69.03 | -30.97 | 178 | 24.7 | -30.47 | -7.06 | -30.48 | 143 |
| 34 | Ichimoku · 1h | trend | 69.02 | -30.98 | 140 | 15.0 | -27.59 | -6.73 | -27.65 | 95 |
| 35 | Donchian 55/20 · 1h | breakout | 68.86 | -31.14 | 115 | 13.0 | -31.93 | -7.97 | -32.26 | 79 |
| 36 | ADX DI cross · 1h | trend | 67.65 | -32.35 | 330 | 21.2 | -41.26 | -7.14 | -41.34 | 306 |
| 37 | Daily: Momentum burst | daily | 66.25 | -33.75 | 36 | 16.7 | -35.66 | -4.83 | -35.96 | 31 |
| 38 | Max aggression: 1-day momentum ⏸ | meta | 65.03 | -34.97 | 41 | 26.8 | -61.12 | -3.90 | -63.11 | 36 |
| 39 | Supertrend · 1h | trend | 64.96 | -35.04 | 262 | 21.8 | -38.47 | -6.54 | -38.63 | 216 |
| 40 | Bollinger breakout · 1h | breakout | 62.20 | -37.80 | 258 | 24.8 | -36.63 | -9.02 | -36.63 | 195 |
| 41 | RSI momentum · 1h | momentum | 61.46 | -38.53 | 242 | 16.9 | -40.39 | -8.07 | -41.44 | 185 |
| 42 | MACD zero-line · 1h | trend | 61.41 | -38.59 | 238 | 21.8 | -33.00 | -7.78 | -33.00 | 188 |
| 43 | Stochastic reversion · 1h | reversion | 60.76 | -39.24 | 516 | 37.2 | -38.55 | -3.94 | -40.71 | 432 |
| 44 | Hold BTC | benchmark | 60.73 | -39.27 | 6 | 0.0 | -42.38 | -4.79 | -51.56 | 1 |
| 45 | Donchian 20/10 · 1h | breakout | 60.54 | -39.46 | 227 | 19.4 | -37.52 | -7.34 | -38.22 | 181 |
| 46 | EMA 20/50 cross · 1h | trend | 59.69 | -40.31 | 166 | 9.0 | -35.39 | -8.42 | -35.65 | 115 |
| 47 | Heikin-Ashi · 1h | trend | 59.30 | -40.70 | 687 | 25.2 | -42.40 | -7.29 | -43.69 | 600 |
| 48 | OBV trend · 1h | momentum | 57.52 | -42.48 | 411 | 19.2 | -41.61 | -9.47 | -42.15 | 204 |
| 49 | Triple EMA stack · 1h | trend | 57.37 | -42.63 | 215 | 14.4 | -40.48 | -9.54 | -40.96 | 151 |
| 50 | ROC + volume · 1h | momentum | 57.06 | -42.94 | 557 | 27.1 | -39.30 | -7.05 | -39.62 | 312 |
| 51 | EMA 9/21 cross · 1h | trend | 56.39 | -43.61 | 366 | 13.9 | -40.09 | -8.12 | -40.40 | 288 |
| 52 | MACD cross · 1h | trend | 53.10 | -46.90 | 590 | 22.5 | -53.52 | -8.36 | -55.42 | 495 |
| 53 | MFI reversion · 1h | reversion | 52.83 | -47.16 | 655 | 32.5 | -39.72 | -5.63 | -43.31 | 184 |
| 54 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -57.27 | -9.12 | -57.68 | 677 |
| 55 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -57.72 | -9.50 | -59.00 | 585 |
| 56 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -99.01 | -37.45 | -99.01 | 5355 |
| 57 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -83.84 | -29.77 | -84.00 | 1378 |
| 58 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.43 | -41.47 | -93.48 | 2320 |
| 59 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -90.77 | -26.15 | -90.86 | 1850 |
| 60 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.65 | -30.17 | -89.73 | 2156 |
| 61 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -85.60 | -25.82 | -85.60 | 1778 |
| 62 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.88 | -42.58 | -97.89 | 3327 |
| 63 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.97 | -42.65 | -95.98 | 3206 |
| 64 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.56 | -32.66 | -92.67 | 2154 |
| 65 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -78.75 | -29.13 | -78.97 | 1487 |
| 66 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.74 | -55.24 | -99.74 | 6268 |
| 67 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.92 | -32.42 | -92.93 | 2438 |
| 68 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.72 | -35.51 | -93.74 | 2986 |
| 69 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.78 | -58.03 | -99.78 | 5890 |
| 70 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.47 | -37.12 | -92.48 | 2134 |
| 71 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -50.00 | -18.43 | -50.00 | 650 |
| 72 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -81.69 | -22.68 | -81.83 | 1744 |
| 73 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -59.25 | -11.39 | -59.67 | 1131 |
| 74 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.75 | -47.40 | -96.76 | 3049 |
| 75 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -26.70 | -2.96 | -35.97 | 179 |
| 76 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -47.60 | -7.06 | -50.63 | 492 |
| 77 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.20 | -54.61 | -99.21 | 5097 |
| 78 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 79 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -70.41 | -21.60 | -70.44 | 1193 |
| 80 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -94.20 | -38.27 | -94.21 | 2624 |
| 81 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -41.36 | -4.81 | -43.88 | 442 |
| 82 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -41.64 | -4.66 | -47.98 | 260 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.81 | -28.81 | -82.93 | 1572 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.75 | -60.60 | -99.76 | 6404 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.95 | -29.65 | -92.97 | 2508 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.22 | -21.61 | -86.26 | 2038 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.93 | -28.55 | -91.96 | 2127 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.38 | -47.85 | -98.39 | 4025 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.58 | -42.28 | -90.60 | 2200 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -66.58 | -27.35 | -66.58 | 762 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -68.40 | -20.13 | -68.66 | 1087 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.45 | -16.78 | -86.49 | 1823 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.32 | -47.31 | -98.32 | 4404 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.92 | -93.32 | -99.92 | 7933 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -42.43 | -5.42 | -47.41 | 288 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-10T18:05 | Agent | buy | LABU | 14.96 | — | following Stochastic reversion |
| 2026-12-10T18:05 | ROC + volume · 1h | sell | PLTR | 13.95 | -0.37 | stop-loss |
| 2026-12-10T18:05 | MACD cross · 1h | buy | TSLA | 2.94 | — | rebalance up |
| 2026-12-10T18:05 | MACD cross · 1h | buy | SQQQ | 3.36 | — | rebalance up |
| 2026-12-10T18:05 | MACD cross · 1h | sell | AMD | 5.26 | -0.11 | stop-loss |
| 2026-12-10T18:00 | VWAP reversion · 1h | sell | MSFT | 18.80 | -0.31 | stop-loss |
| 2026-12-10T17:55 | OBV trend · 1h | sell | META | 14.25 | -0.12 | target is flat |
| 2026-12-10T17:30 | Agent | sell | PLTR | 14.98 | -0.08 | rebalance down |
| 2026-12-10T17:30 | Stochastic reversion · 1h | buy | XRP-USD | 3.41 | — | rebalance up |
| 2026-12-10T17:30 | Stochastic reversion · 1h | buy | TNA | 6.77 | — | entry signal |
| 2026-12-10T17:30 | Stochastic reversion · 1h | buy | IWM | 6.77 | — | entry signal |
| 2026-12-10T17:30 | Stochastic reversion · 1h | sell | SOL-USD | 3.38 | -0.04 | rebalance down |
| 2026-12-10T17:30 | Stochastic reversion · 1h | sell | META | 3.23 | 0.00 | rebalance down |
| 2026-12-10T17:30 | Stochastic reversion · 1h | sell | ETH-USD | 3.51 | 0.01 | rebalance down |
| 2026-12-10T17:30 | Stochastic reversion · 1h | sell | DOGE-USD | 3.42 | -0.02 | rebalance down |
| 2026-12-10T17:30 | Stochastic reversion · 1h | sell | BTC-USD | 3.40 | -0.03 | rebalance down |
| 2026-12-10T17:30 | Donchian 55/20 · 1h | buy | SQQQ | 17.14 | — | entry signal |
| 2026-12-10T17:30 | Heikin-Ashi · 1h | buy | SQQQ | 14.78 | — | entry signal |
| 2026-12-10T17:30 | MACD cross · 1h | buy | NVDA | 3.21 | — | rebalance up |
| 2026-12-10T17:30 | MACD cross · 1h | buy | MSTR | 3.06 | — | rebalance up |
| 2026-12-10T17:30 | MACD cross · 1h | buy | ETHU | 4.07 | — | rebalance up |
| 2026-12-10T17:30 | MACD cross · 1h | buy | BITX | 4.23 | — | rebalance up |
| 2026-12-10T17:30 | MACD cross · 1h | sell | PLTR | 5.93 | 0.06 | exit signal |
| 2026-12-10T17:30 | MACD cross · 1h | sell | COIN | 4.75 | -0.02 | exit signal |
| 2026-12-10T17:00 | Day trade: Noise-area momentum · TQQQ/SQQQ | buy | SQQQ | 106.30 | — | entry |
| 2026-12-10T17:00 | Stochastic reversion · 1h | buy | XRP-USD | 1.45 | — | entry signal |
| 2026-12-10T17:00 | EMA 20/50 cross · 1h | buy | XRP-USD | 4.87 | — | rebalance up |
| 2026-12-10T17:00 | EMA 20/50 cross · 1h | buy | PLTR | 5.09 | — | rebalance up |
| 2026-12-10T17:00 | EMA 20/50 cross · 1h | buy | META | 4.99 | — | rebalance up |
| 2026-12-10T17:00 | EMA 20/50 cross · 1h | buy | ETH-USD | 4.83 | — | rebalance up |
| 2026-12-10T17:00 | EMA 20/50 cross · 1h | sell | BTC-USD | 12.01 | 0.22 | exit signal |
| 2026-12-10T16:55 | Agent | sell | LABU | 15.20 | 0.25 | selected signal exited |
| 2026-12-10T16:55 | MFI reversion · 1h | sell | QQQ | 13.37 | -0.14 | target is flat |
| 2026-12-10T16:55 | OBV trend · 1h | buy | META | 14.37 | — | entry |
| 2026-12-10T16:45 | Agent (aggressive) | sell | AMZN | 39.64 | -0.37 | selected signal exited |
| 2026-12-10T16:45 | Agent | sell | AMZN | 14.92 | -0.14 | selected signal exited |
| 2026-12-10T16:45 | MACD cross · 1h | buy | TSLA | 2.70 | — | rebalance up |
| 2026-12-10T16:45 | MACD cross · 1h | buy | PLTR | 2.72 | — | rebalance up |
| 2026-12-10T16:45 | MACD cross · 1h | sell | TQQQ | 2.81 | -0.07 | stop-loss |
| 2026-12-10T16:35 | Agent | buy | LABU | 14.96 | — | following Stochastic reversion |

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-12 18:20:05.000190+00:00 -> 2026-12-10 18:30:05.000190+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
