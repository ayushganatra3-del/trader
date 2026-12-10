# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-10T16:20:05.000131+00:00 · 91795 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £74.86 (-25.14%)

Closed trades 318, win rate 37.7%, fees £8.13, max drawdown -26.28%.

| Holding | Value £ | P/L £ |
|---|---:|---:|
| AMZN | 14.97 | -0.09 |
| LABU | 14.79 | -0.20 |
| PLTR | 29.98 | -0.14 |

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

Today: 22725 decisions in 2901 calls, $0.2955 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-10T16:20 | 5 / 23 / 2 | ETHU 14% |  |
| Breezy | 2026-12-10T16:20 | 0 / 28 / 2 | cash |  |
| Boozy | 2026-12-10T16:20 | 7 / 23 / 0 | ETHU 70% |  |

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
| 1 | Copy: Warren Buffett (BRK-B) | copy | 114.62 | 14.62 | 0 | — | 9.82 | 3.23 | -5.03 | 1 |
| 2 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 110.27 | 10.27 | 34 | 55.9 | 11.56 | 1.81 | -14.37 | 28 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 105.86 | 5.86 | 46 | 41.3 | 0.53 | 0.25 | -9.11 | 26 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 103.67 | 3.67 | 0 | — | 3.45 | 0.85 | -6.60 | 0 |
| 5 | Gap and go | momentum | 100.74 | 0.74 | 266 | 32.3 | 8.81 | 2.85 | -4.07 | 201 |
| 6 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 7 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 98.53 | -1.47 | 0 | — | -1.72 | -0.22 | -12.24 | 1 |
| 9 | Three white soldiers · 1h | momentum | 96.52 | -3.48 | 31 | 25.8 | -1.38 | -0.97 | -5.33 | 22 |
| 10 | Copy: Insider buying | copy | 95.34 | -4.66 | 77 | 48.1 | 2.35 | 0.56 | -13.09 | 71 |
| 11 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -5.92 | -4.73 | -6.01 | 1 |
| 12 | Hold SPY | benchmark | 94.77 | -5.23 | 0 | — | -8.40 | -2.12 | -11.46 | 1 |
| 13 | Day trade: Stocks in Play ORB | daytrade | 92.19 | -7.82 | 209 | 32.5 | -6.77 | -7.83 | -7.17 | 44 |
| 14 | Agent (rotation) | meta | 90.93 | -9.07 | 325 | 32.9 | -1.18 | -0.24 | -8.60 | 233 |
| 15 | Copy: Congress Democrats (NANC) | copy | 90.51 | -9.49 | 0 | — | -12.45 | -2.58 | -16.07 | 1 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 90.14 | -9.86 | 53 | 24.5 | -10.64 | -1.41 | -24.11 | 43 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 88.15 | -11.85 | 32 | 15.6 | -11.07 | -7.94 | -11.31 | 20 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -16.87 | -4.68 | -17.19 | 1 |
| 19 | Trend pullback · 1h | trend | 87.07 | -12.93 | 130 | 22.3 | -3.53 | -2.52 | -7.44 | 21 |
| 20 | Opening range 30m | breakout | 85.94 | -14.06 | 577 | 35.0 | -3.66 | -0.96 | -10.11 | 490 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.09 | -0.99 | -26.65 | 5 |
| 22 | Squeeze breakout · 1h | breakout | 81.18 | -18.82 | 97 | 20.6 | -13.88 | -5.00 | -14.50 | 57 |
| 23 | Daily: Bullish score | daily | 80.58 | -19.42 | 26 | 23.1 | -17.12 | -4.36 | -18.05 | 18 |
| 24 | Agent (aggressive) | meta | 79.78 | -20.22 | 146 | 39.0 | -4.28 | -1.12 | -11.99 | 96 |
| 25 | VWAP reversion · 1h | reversion | 76.22 | -23.78 | 213 | 40.4 | -22.62 | -4.01 | -25.07 | 153 |
| 26 | Opening range 15m | breakout | 76.06 | -23.94 | 755 | 32.8 | -16.05 | -4.20 | -17.19 | 655 |
| 27 | Agent | meta | 74.86 | -25.14 | 318 | 37.7 | -22.46 | -4.80 | -23.99 | 229 |
| 28 | Connors RSI(2) · 1h | reversion | 73.06 | -26.94 | 278 | 39.6 | -16.76 | -6.78 | -18.01 | 72 |
| 29 | Parabolic SAR · 1h | trend | 72.11 | -27.89 | 272 | 30.1 | -28.49 | -6.08 | -28.78 | 191 |
| 30 | Copy: Cathie Wood (ARKK) | copy | 71.76 | -28.24 | 3 | 0.0 | -21.66 | -2.49 | -30.16 | 1 |
| 31 | Volume breakout · 1h | breakout | 71.48 | -28.52 | 235 | 33.6 | -20.49 | -9.00 | -20.60 | 56 |
| 32 | Max aggression: 5-day momentum ⏸ | meta | 71.16 | -28.84 | 32 | 37.5 | -59.27 | -2.79 | -67.33 | 22 |
| 33 | Ichimoku · 1h | trend | 69.16 | -30.84 | 140 | 15.0 | -27.39 | -6.68 | -27.48 | 95 |
| 34 | Keltner breakout · 1h | breakout | 69.03 | -30.97 | 178 | 24.7 | -30.47 | -7.06 | -30.48 | 143 |
| 35 | Donchian 55/20 · 1h | breakout | 68.57 | -31.43 | 115 | 13.0 | -33.17 | -8.15 | -33.19 | 79 |
| 36 | ADX DI cross · 1h | trend | 68.05 | -31.95 | 327 | 21.1 | -40.83 | -7.11 | -41.00 | 308 |
| 37 | Daily: Momentum burst | daily | 66.83 | -33.17 | 36 | 16.7 | -35.04 | -4.73 | -35.64 | 31 |
| 38 | Max aggression: 1-day momentum ⏸ | meta | 65.03 | -34.97 | 41 | 26.8 | -60.80 | -3.88 | -63.11 | 36 |
| 39 | Supertrend · 1h | trend | 65.02 | -34.98 | 260 | 21.5 | -38.43 | -6.54 | -38.61 | 216 |
| 40 | Bollinger breakout · 1h | breakout | 62.20 | -37.80 | 258 | 24.8 | -36.64 | -9.02 | -36.64 | 195 |
| 41 | MACD zero-line · 1h | trend | 61.41 | -38.59 | 238 | 21.8 | -32.56 | -7.49 | -32.56 | 189 |
| 42 | RSI momentum · 1h | momentum | 61.14 | -38.86 | 242 | 16.9 | -40.80 | -8.22 | -41.47 | 186 |
| 43 | Stochastic reversion · 1h | reversion | 61.00 | -39.00 | 516 | 37.2 | -39.12 | -4.04 | -41.53 | 431 |
| 44 | Hold BTC | benchmark | 60.61 | -39.39 | 6 | 0.0 | -42.51 | -4.80 | -51.56 | 1 |
| 45 | Donchian 20/10 · 1h | breakout | 60.11 | -39.89 | 227 | 19.4 | -37.58 | -7.29 | -37.89 | 181 |
| 46 | EMA 20/50 cross · 1h | trend | 59.96 | -40.04 | 165 | 8.5 | -36.25 | -8.77 | -36.62 | 116 |
| 47 | Heikin-Ashi · 1h | trend | 59.13 | -40.87 | 687 | 25.2 | -42.93 | -7.41 | -44.04 | 602 |
| 48 | Triple EMA stack · 1h | trend | 57.70 | -42.30 | 215 | 14.4 | -39.54 | -9.49 | -40.34 | 150 |
| 49 | OBV trend · 1h | momentum | 57.35 | -42.65 | 410 | 19.3 | -42.28 | -9.57 | -42.28 | 205 |
| 50 | ROC + volume · 1h | momentum | 56.82 | -43.18 | 556 | 27.2 | -38.42 | -6.73 | -38.49 | 313 |
| 51 | EMA 9/21 cross · 1h | trend | 56.38 | -43.62 | 366 | 13.9 | -40.28 | -8.16 | -40.39 | 289 |
| 52 | MACD cross · 1h | trend | 53.35 | -46.65 | 585 | 22.4 | -53.45 | -8.39 | -55.56 | 495 |
| 53 | MFI reversion · 1h | reversion | 52.82 | -47.18 | 654 | 32.6 | -40.32 | -5.63 | -44.26 | 184 |
| 54 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -57.38 | -9.19 | -57.54 | 677 |
| 55 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -57.89 | -9.46 | -59.11 | 589 |
| 56 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -99.02 | -37.41 | -99.03 | 5398 |
| 57 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -84.17 | -29.83 | -84.23 | 1385 |
| 58 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.49 | -41.39 | -93.51 | 2326 |
| 59 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -90.77 | -26.28 | -90.82 | 1851 |
| 60 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.86 | -29.97 | -89.92 | 2164 |
| 61 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -85.81 | -25.84 | -85.81 | 1788 |
| 62 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.89 | -42.61 | -97.90 | 3327 |
| 63 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -96.04 | -42.63 | -96.04 | 3218 |
| 64 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.67 | -33.01 | -92.72 | 2157 |
| 65 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -79.25 | -28.78 | -79.32 | 1493 |
| 66 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.73 | -55.06 | -99.73 | 6249 |
| 67 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.94 | -32.42 | -92.94 | 2449 |
| 68 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.79 | -35.52 | -93.81 | 2999 |
| 69 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.78 | -57.56 | -99.78 | 5874 |
| 70 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.51 | -37.19 | -92.54 | 2137 |
| 71 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -49.99 | -18.43 | -50.01 | 652 |
| 72 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -81.93 | -22.72 | -81.96 | 1747 |
| 73 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -59.70 | -11.49 | -59.84 | 1138 |
| 74 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.78 | -47.67 | -96.78 | 3052 |
| 75 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -28.98 | -3.40 | -37.25 | 180 |
| 76 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -46.67 | -6.93 | -49.83 | 493 |
| 77 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.20 | -54.08 | -99.20 | 5102 |
| 78 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 79 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -70.59 | -21.66 | -70.60 | 1201 |
| 80 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -94.17 | -38.37 | -94.17 | 2631 |
| 81 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -41.44 | -4.82 | -43.84 | 441 |
| 82 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -41.80 | -4.67 | -47.98 | 260 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.92 | -28.93 | -82.95 | 1581 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.75 | -60.32 | -99.76 | 6399 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.80 | -29.77 | -92.83 | 2517 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.23 | -21.55 | -86.32 | 2045 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.91 | -28.98 | -91.94 | 2143 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.39 | -47.86 | -98.39 | 4017 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.58 | -42.24 | -90.58 | 2205 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -66.24 | -27.31 | -66.24 | 761 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -68.68 | -20.04 | -68.79 | 1088 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.37 | -16.73 | -86.47 | 1823 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.30 | -47.72 | -98.31 | 4402 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.92 | -93.07 | -99.92 | 7956 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -42.71 | -5.46 | -47.66 | 287 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-10T16:10 | Agent | buy | PLTR | 15.08 | — | rebalance up |
| 2026-12-10T16:00 | Max aggression: 5-day momentum | sell | COIN | 71.16 | -4.32 | Daily loss limit (6%) hit; paused until tomorrow (UTC) |
| 2026-12-10T16:00 | Day trade: Noise-area momentum · TQQQ/SQQQ | buy | SQQQ | 106.78 | — | entry |
| 2026-12-10T16:00 | OBV trend · 1h | sell | XRP-USD | 14.40 | -0.19 | exit signal |
| 2026-12-10T16:00 | OBV trend · 1h | sell | COIN | 13.92 | -0.67 | stop-loss |
| 2026-12-10T16:00 | MACD cross · 1h | buy | AMD | 3.05 | — | rebalance up |
| 2026-12-10T16:00 | MACD cross · 1h | sell | LABU | 2.30 | -0.12 | stop-loss |
| 2026-12-10T16:00 | EMA 20/50 cross · 1h | buy | BTC-USD | 3.23 | — | rebalance up |
| 2026-12-10T16:00 | EMA 20/50 cross · 1h | sell | COIN | 7.24 | -0.35 | stop-loss |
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

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-12 16:20:05.000131+00:00 -> 2026-12-10 16:30:05.000131+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
