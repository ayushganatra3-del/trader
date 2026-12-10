# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-10T15:50:05.000119+00:00 · 91766 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £75.22 (-24.78%)

Closed trades 318, win rate 37.7%, fees £8.12, max drawdown -26.28%.

| Holding | Value £ | P/L £ |
|---|---:|---:|
| AMZN | 15.02 | -0.04 |
| LABU | 14.96 | -0.03 |
| PLTR | 15.04 | -0.01 |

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

Today: 20085 decisions in 2814 calls, $0.2645 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-10T15:50 | 0 / 17 / 13 | cash |  |
| Breezy | 2026-12-10T15:50 | 0 / 27 / 3 | cash |  |
| Boozy | 2026-12-10T15:50 | 3 / 25 / 2 | COIN 61% |  |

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
| 1 | Copy: Warren Buffett (BRK-B) | copy | 115.08 | 15.08 | 0 | — | 10.16 | 3.39 | -4.89 | 1 |
| 2 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 110.27 | 10.27 | 34 | 55.9 | 11.56 | 1.81 | -14.37 | 28 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 106.78 | 6.78 | 46 | 41.3 | 1.40 | 0.41 | -9.11 | 25 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 104.35 | 4.36 | 0 | — | 4.19 | 1.03 | -6.60 | 0 |
| 5 | Gap and go | momentum | 100.43 | 0.43 | 266 | 32.3 | 8.47 | 2.75 | -4.07 | 201 |
| 6 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 7 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 98.53 | -1.47 | 0 | — | -1.72 | -0.22 | -12.24 | 1 |
| 9 | Three white soldiers · 1h | momentum | 96.52 | -3.48 | 31 | 25.8 | -1.38 | -0.97 | -5.33 | 22 |
| 10 | Copy: Insider buying | copy | 95.89 | -4.11 | 77 | 48.1 | 3.00 | 0.66 | -13.09 | 71 |
| 11 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -5.87 | -4.73 | -6.01 | 1 |
| 12 | Hold SPY | benchmark | 95.09 | -4.91 | 0 | — | -8.14 | -2.05 | -11.46 | 1 |
| 13 | Day trade: Stocks in Play ORB | daytrade | 92.19 | -7.82 | 209 | 32.5 | -7.80 | -7.03 | -8.19 | 45 |
| 14 | Agent (rotation) | meta | 91.01 | -8.98 | 325 | 32.9 | -1.08 | -0.21 | -8.56 | 233 |
| 15 | Copy: Congress Democrats (NANC) | copy | 90.87 | -9.13 | 0 | — | -12.22 | -2.54 | -16.16 | 1 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 90.14 | -9.86 | 53 | 24.5 | -10.64 | -1.41 | -24.11 | 43 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 88.15 | -11.85 | 32 | 15.6 | -11.07 | -7.94 | -11.31 | 20 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -16.74 | -4.68 | -17.19 | 1 |
| 19 | Trend pullback · 1h | trend | 87.03 | -12.97 | 130 | 22.3 | -3.58 | -2.56 | -7.44 | 21 |
| 20 | Opening range 30m | breakout | 85.67 | -14.33 | 577 | 35.0 | -3.96 | -1.05 | -10.11 | 490 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.09 | -0.99 | -26.65 | 5 |
| 22 | Squeeze breakout · 1h | breakout | 81.18 | -18.82 | 97 | 20.6 | -13.88 | -5.00 | -14.50 | 57 |
| 23 | Daily: Bullish score | daily | 80.79 | -19.20 | 26 | 23.1 | -16.90 | -4.29 | -18.05 | 18 |
| 24 | Agent (aggressive) | meta | 79.93 | -20.07 | 146 | 39.0 | -4.10 | -1.07 | -11.99 | 96 |
| 25 | VWAP reversion · 1h | reversion | 76.25 | -23.75 | 213 | 40.4 | -22.66 | -4.01 | -25.13 | 153 |
| 26 | Opening range 15m | breakout | 75.83 | -24.17 | 755 | 32.8 | -16.31 | -4.28 | -17.19 | 655 |
| 27 | Agent | meta | 75.22 | -24.78 | 318 | 37.7 | -23.12 | -4.90 | -25.00 | 230 |
| 28 | Connors RSI(2) · 1h | reversion | 73.06 | -26.94 | 278 | 39.6 | -16.76 | -6.78 | -18.01 | 72 |
| 29 | Parabolic SAR · 1h | trend | 72.40 | -27.61 | 272 | 30.1 | -28.21 | -6.01 | -28.51 | 191 |
| 30 | Copy: Cathie Wood (ARKK) | copy | 72.03 | -27.97 | 3 | 0.0 | -21.46 | -2.45 | -30.16 | 1 |
| 31 | Max aggression: 5-day momentum | meta | 71.75 | -28.25 | 31 | 38.7 | -59.03 | -2.77 | -67.33 | 22 |
| 32 | Volume breakout · 1h | breakout | 71.48 | -28.52 | 235 | 33.6 | -20.49 | -9.00 | -20.60 | 56 |
| 33 | Ichimoku · 1h | trend | 69.35 | -30.65 | 140 | 15.0 | -27.20 | -6.65 | -27.36 | 95 |
| 34 | Keltner breakout · 1h | breakout | 69.03 | -30.97 | 178 | 24.7 | -31.06 | -7.23 | -31.06 | 143 |
| 35 | Donchian 55/20 · 1h | breakout | 68.66 | -31.34 | 115 | 13.0 | -33.09 | -8.13 | -33.19 | 79 |
| 36 | ADX DI cross · 1h | trend | 68.52 | -31.48 | 327 | 21.1 | -40.61 | -7.11 | -40.82 | 309 |
| 37 | Daily: Momentum burst | daily | 67.14 | -32.86 | 36 | 16.7 | -34.74 | -4.68 | -35.48 | 31 |
| 38 | Supertrend · 1h | trend | 65.17 | -34.83 | 260 | 21.5 | -38.38 | -6.55 | -38.63 | 216 |
| 39 | Max aggression: 1-day momentum ⏸ | meta | 65.03 | -34.97 | 41 | 26.8 | -60.39 | -3.85 | -63.11 | 36 |
| 40 | Bollinger breakout · 1h | breakout | 62.20 | -37.80 | 258 | 24.8 | -36.62 | -9.01 | -36.62 | 195 |
| 41 | MACD zero-line · 1h | trend | 61.41 | -38.59 | 238 | 21.8 | -32.56 | -7.49 | -32.56 | 189 |
| 42 | RSI momentum · 1h | momentum | 61.10 | -38.90 | 242 | 16.9 | -40.84 | -8.23 | -41.47 | 186 |
| 43 | Stochastic reversion · 1h | reversion | 61.02 | -38.98 | 516 | 37.2 | -38.29 | -3.92 | -40.75 | 431 |
| 44 | Hold BTC | benchmark | 60.54 | -39.46 | 6 | 0.0 | -42.74 | -4.81 | -51.56 | 1 |
| 45 | EMA 20/50 cross · 1h | trend | 60.16 | -39.84 | 164 | 8.5 | -36.05 | -8.76 | -36.41 | 116 |
| 46 | Donchian 20/10 · 1h | breakout | 59.91 | -40.09 | 227 | 19.4 | -37.74 | -7.30 | -37.86 | 181 |
| 47 | Heikin-Ashi · 1h | trend | 59.13 | -40.87 | 687 | 25.2 | -42.96 | -7.42 | -44.08 | 602 |
| 48 | Triple EMA stack · 1h | trend | 57.92 | -42.08 | 215 | 14.4 | -39.21 | -9.43 | -40.15 | 150 |
| 49 | OBV trend · 1h | momentum | 57.53 | -42.47 | 408 | 19.4 | -43.08 | -9.87 | -43.10 | 209 |
| 50 | ROC + volume · 1h | momentum | 56.79 | -43.21 | 556 | 27.2 | -38.52 | -6.74 | -38.56 | 313 |
| 51 | EMA 9/21 cross · 1h | trend | 56.45 | -43.55 | 366 | 13.9 | -40.24 | -8.15 | -40.37 | 289 |
| 52 | MACD cross · 1h | trend | 53.53 | -46.47 | 584 | 22.4 | -53.21 | -8.38 | -55.56 | 495 |
| 53 | MFI reversion · 1h | reversion | 53.02 | -46.98 | 654 | 32.6 | -40.14 | -5.60 | -44.31 | 184 |
| 54 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -57.28 | -9.16 | -57.67 | 677 |
| 55 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -57.22 | -9.19 | -58.39 | 588 |
| 56 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -99.03 | -37.50 | -99.03 | 5403 |
| 57 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -84.14 | -29.69 | -84.20 | 1389 |
| 58 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.52 | -41.30 | -93.52 | 2330 |
| 59 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -90.79 | -26.32 | -90.82 | 1852 |
| 60 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.91 | -30.02 | -89.91 | 2168 |
| 61 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -85.80 | -25.75 | -85.83 | 1791 |
| 62 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.90 | -42.67 | -97.90 | 3331 |
| 63 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -96.04 | -42.67 | -96.04 | 3219 |
| 64 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.66 | -33.23 | -92.68 | 2160 |
| 65 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -79.31 | -28.77 | -79.32 | 1493 |
| 66 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.74 | -54.98 | -99.74 | 6241 |
| 67 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.92 | -32.41 | -92.92 | 2449 |
| 68 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.82 | -35.51 | -93.83 | 3001 |
| 69 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.78 | -57.49 | -99.78 | 5879 |
| 70 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.51 | -37.25 | -92.53 | 2139 |
| 71 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -49.99 | -18.43 | -50.01 | 652 |
| 72 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -81.83 | -22.67 | -81.87 | 1749 |
| 73 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -60.00 | -11.55 | -60.01 | 1139 |
| 74 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.80 | -47.73 | -96.81 | 3055 |
| 75 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -26.12 | -2.98 | -38.40 | 176 |
| 76 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -46.53 | -6.91 | -49.73 | 493 |
| 77 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.20 | -53.82 | -99.21 | 5104 |
| 78 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 79 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -70.58 | -21.66 | -70.58 | 1204 |
| 80 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -94.18 | -38.38 | -94.18 | 2635 |
| 81 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -40.84 | -4.68 | -43.21 | 441 |
| 82 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -41.93 | -4.68 | -47.98 | 260 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.94 | -28.90 | -82.94 | 1581 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.75 | -60.27 | -99.75 | 6400 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.84 | -29.51 | -92.88 | 2520 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.21 | -21.49 | -86.31 | 2041 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -92.02 | -29.08 | -92.02 | 2138 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.39 | -47.84 | -98.39 | 4022 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.59 | -42.18 | -90.59 | 2201 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -66.17 | -27.28 | -66.19 | 760 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -68.98 | -19.93 | -69.08 | 1090 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.35 | -16.71 | -86.44 | 1819 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.29 | -47.83 | -98.31 | 4405 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.91 | -91.53 | -99.91 | 7965 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -42.67 | -5.46 | -47.62 | 287 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-10T15:50 | Agent | buy | PLTR | 15.05 | — | following Z-score reversion, Stochastic reversion |
| 2026-12-10T15:45 | Agent (aggressive) | buy | AMZN | 40.01 | — | following Stochastic reversion |
| 2026-12-10T15:45 | Agent | buy | AMZN | 15.06 | — | following Stochastic reversion |
| 2026-12-10T15:40 | EMA 9/21 cross · 1h | buy | META | 2.84 | — | rebalance up |
| 2026-12-10T15:35 | Stochastic reversion · 1h | buy | SOL-USD | 3.42 | — | rebalance up |
| 2026-12-10T15:35 | Stochastic reversion · 1h | buy | META | 3.85 | — | rebalance up |
| 2026-12-10T15:35 | Stochastic reversion · 1h | buy | ETH-USD | 3.37 | — | rebalance up |
| 2026-12-10T15:35 | Stochastic reversion · 1h | buy | DOGE-USD | 3.39 | — | rebalance up |
| 2026-12-10T15:35 | Stochastic reversion · 1h | buy | BTC-USD | 3.39 | — | rebalance up |
| 2026-12-10T15:35 | Stochastic reversion · 1h | sell | SPY | 6.82 | -0.07 | stop-loss |
| 2026-12-10T15:35 | Donchian 20/10 · 1h | sell | MSTR | 14.56 | -0.70 | stop-loss |
| 2026-12-10T15:35 | EMA 9/21 cross · 1h | buy | PLTR | 2.97 | — | rebalance up |
| 2026-12-10T15:35 | EMA 9/21 cross · 1h | sell | MSTR | 10.96 | -0.50 | stop-loss |
| 2026-12-10T15:35 | EMA 9/21 cross · 1h | sell | AAPL | 11.26 | -0.08 | stop-loss |
| 2026-12-10T15:30 | OBV trend · 1h | buy | SQQQ | 14.40 | — | entry signal |
| 2026-12-10T15:30 | ROC + volume · 1h | buy | SQQQ | 14.20 | — | entry signal |
| 2026-12-10T15:30 | Trend pullback · 1h | buy | SQQQ | 21.76 | — | entry signal |
| 2026-12-10T15:30 | ADX DI cross · 1h | buy | MSFT | 13.72 | — | entry signal |
| 2026-12-10T15:30 | ADX DI cross · 1h | buy | META | 13.72 | — | entry signal |
| 2026-12-10T15:30 | ADX DI cross · 1h | sell | MSTR | 13.63 | -0.58 | exit signal |
| 2026-12-10T15:30 | ADX DI cross · 1h | sell | LABU | 11.50 | -0.18 | exit signal |
| 2026-12-10T15:30 | Parabolic SAR · 1h | buy | META | 18.08 | — | entry signal |
| 2026-12-10T15:30 | Supertrend · 1h | buy | COIN | 3.35 | — | rebalance up |
| 2026-12-10T15:30 | Supertrend · 1h | sell | BITX | 4.57 | -0.60 | exit signal |
| 2026-12-10T15:30 | Triple EMA stack · 1h | buy | META | 14.47 | — | entry signal |
| 2026-12-10T15:25 | MFI reversion · 1h | sell | TNA | 13.18 | -0.33 | stop-loss |
| 2026-12-10T15:25 | Stochastic reversion · 1h | buy | NVDA | 3.35 | — | rebalance up |
| 2026-12-10T15:25 | Stochastic reversion · 1h | sell | UPRO | 3.82 | -0.14 | stop-loss |
| 2026-12-10T15:25 | Stochastic reversion · 1h | sell | GOOGL | 6.11 | -0.07 | stop-loss |
| 2026-12-10T15:25 | Opening range 15m | sell | TSLA | 18.81 | -0.17 | stop-loss |
| 2026-12-10T15:20 | Agent (rotation) | buy | SQQQ | 7.57 | — | following Bollinger reversion |
| 2026-12-10T15:20 | Day trade: Open breakout · TQQQ/SQQQ | sell | TQQQ | 110.27 | -4.67 | target is flat |
| 2026-12-10T15:20 | Day trade: ORB 5m · TQQQ/SQQQ | sell | TQQQ | 90.14 | -2.27 | target is flat |
| 2026-12-10T15:20 | Opening range 30m | buy | SQQQ | 21.39 | — | entry signal |
| 2026-12-10T15:20 | Opening range 15m | buy | SQQQ | 18.94 | — | entry signal |
| 2026-12-10T15:20 | Gap and go | buy | SQQQ | 25.08 | — | entry signal |
| 2026-12-10T15:15 | Agent (aggressive) | sell | SQQQ | 40.48 | 0.93 | selected signal exited |
| 2026-12-10T15:15 | Agent | sell | SQQQ | 15.34 | 0.35 | selected signal exited |
| 2026-12-10T15:15 | ROC + volume · 1h | sell | MSTR | 14.19 | -0.30 | target is flat |
| 2026-12-10T15:10 | MACD cross · 1h | buy | COIN | 2.70 | — | rebalance up |

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-12 15:50:05.000119+00:00 -> 2026-12-10 16:00:05.000119+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
