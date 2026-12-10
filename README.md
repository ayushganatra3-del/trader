# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-10T17:50:05.000158+00:00 · 91882 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £74.92 (-25.08%)

Closed trades 321, win rate 37.7%, fees £8.17, max drawdown -26.28%.

| Holding | Value £ | P/L £ |
|---|---:|---:|
| PLTR | 14.92 | -0.14 |

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | 2026-12-10 | KYMR 12%, LOMA 12%, NTZ 12%, ET 12%, BHVN 12%, TEAM 12%, HOOD 12%, CBIO 12% | Refresh failed: OpenInsider unreachable: GET https://openinsider.com/screener: <urlopen error [Errno 111] Connection refused> | GET http://openinsider.com/screener: <urlopen error timed out> |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: <urlopen error timed out> |

### Market regime (QQQ, 2026-12-09)

**Correction** since 2026-11-13 · level correction · 5 distribution days in 25 sessions · timing exposure 0% · VXN 28.87 · VIX 20.73 · last follow-through day 2026-11-11

Best bullish scores: PLTR 6.7, LABU 5.2, AAPL 4.4, SQQQ 4.2, META 4.1, AMZN 3.1

### AI bees (Jev: typesafe/jev-1.13)

Today: 30552 decisions in 3162 calls, $0.3871 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-10T17:50 | 1 / 7 / 22 | cash |  |
| Breezy | 2026-12-10T17:50 | 0 / 24 / 6 | cash |  |
| Boozy | 2026-12-10T17:50 | 4 / 18 / 8 | COIN 51% |  |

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
| 1 | Copy: Warren Buffett (BRK-B) | copy | 114.17 | 14.17 | 0 | — | 9.21 | 3.06 | -5.59 | 1 |
| 2 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 110.27 | 10.27 | 34 | 55.9 | 11.56 | 1.81 | -14.37 | 28 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 107.08 | 7.08 | 47 | 40.4 | 1.67 | 0.46 | -9.11 | 27 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 103.00 | 3.00 | 0 | — | 2.67 | 0.67 | -6.60 | 0 |
| 5 | Gap and go | momentum | 101.27 | 1.27 | 266 | 32.3 | 9.37 | 3.01 | -4.07 | 201 |
| 6 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 7 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 98.54 | -1.46 | 0 | — | -1.72 | -0.22 | -12.24 | 1 |
| 9 | Three white soldiers · 1h | momentum | 96.52 | -3.48 | 31 | 25.8 | -1.38 | -0.97 | -5.33 | 22 |
| 10 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -5.95 | -4.73 | -6.01 | 1 |
| 11 | Copy: Insider buying | copy | 95.15 | -4.85 | 77 | 48.1 | 2.04 | 0.51 | -13.09 | 71 |
| 12 | Hold SPY | benchmark | 94.14 | -5.86 | 0 | — | -9.12 | -2.26 | -11.46 | 1 |
| 13 | Day trade: Stocks in Play ORB | daytrade | 92.19 | -7.82 | 209 | 32.5 | -7.80 | -7.03 | -8.19 | 45 |
| 14 | Agent (rotation) | meta | 91.00 | -9.00 | 325 | 32.9 | -1.11 | -0.22 | -8.69 | 233 |
| 15 | Copy: Congress Democrats (NANC) | copy | 90.24 | -9.76 | 0 | — | -12.66 | -2.62 | -16.07 | 1 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 90.14 | -9.86 | 53 | 24.5 | -10.64 | -1.41 | -24.11 | 43 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 88.15 | -11.85 | 32 | 15.6 | -11.07 | -7.94 | -11.31 | 20 |
| 18 | Trend pullback · 1h | trend | 87.42 | -12.58 | 130 | 22.3 | -3.15 | -2.24 | -7.44 | 21 |
| 19 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -16.95 | -4.68 | -17.19 | 1 |
| 20 | Opening range 30m | breakout | 86.39 | -13.61 | 577 | 35.0 | -3.16 | -0.81 | -10.11 | 490 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.09 | -0.99 | -26.65 | 5 |
| 22 | Squeeze breakout · 1h | breakout | 81.18 | -18.82 | 97 | 20.6 | -13.88 | -5.00 | -14.50 | 57 |
| 23 | Daily: Bullish score | daily | 80.49 | -19.52 | 26 | 23.1 | -17.14 | -4.39 | -18.05 | 18 |
| 24 | Agent (aggressive) | meta | 79.66 | -20.34 | 147 | 38.8 | -4.89 | -1.31 | -11.99 | 96 |
| 25 | Opening range 15m | breakout | 76.46 | -23.54 | 755 | 32.8 | -15.56 | -4.05 | -17.14 | 655 |
| 26 | VWAP reversion · 1h | reversion | 75.97 | -24.03 | 213 | 40.4 | -23.17 | -4.12 | -25.13 | 152 |
| 27 | Agent | meta | 74.92 | -25.08 | 321 | 37.7 | -21.88 | -4.66 | -23.45 | 220 |
| 28 | Connors RSI(2) · 1h | reversion | 73.06 | -26.94 | 278 | 39.6 | -16.76 | -6.78 | -18.01 | 72 |
| 29 | Parabolic SAR · 1h | trend | 72.09 | -27.91 | 272 | 30.1 | -28.49 | -6.08 | -28.78 | 192 |
| 30 | Volume breakout · 1h | breakout | 71.48 | -28.52 | 235 | 33.6 | -20.49 | -9.00 | -20.60 | 56 |
| 31 | Copy: Cathie Wood (ARKK) | copy | 71.18 | -28.82 | 3 | 0.0 | -22.45 | -2.57 | -30.13 | 1 |
| 32 | Max aggression: 5-day momentum ⏸ | meta | 71.16 | -28.84 | 32 | 37.5 | -59.73 | -2.82 | -67.33 | 22 |
| 33 | Ichimoku · 1h | trend | 69.08 | -30.92 | 140 | 15.0 | -27.48 | -6.70 | -27.48 | 95 |
| 34 | Keltner breakout · 1h | breakout | 69.03 | -30.97 | 178 | 24.7 | -30.75 | -7.11 | -30.75 | 145 |
| 35 | Donchian 55/20 · 1h | breakout | 68.70 | -31.30 | 115 | 13.0 | -32.09 | -8.00 | -32.26 | 79 |
| 36 | ADX DI cross · 1h | trend | 67.74 | -32.26 | 330 | 21.2 | -41.38 | -7.18 | -41.38 | 308 |
| 37 | Daily: Momentum burst | daily | 66.57 | -33.43 | 36 | 16.7 | -35.33 | -4.77 | -35.64 | 31 |
| 38 | Max aggression: 1-day momentum ⏸ | meta | 65.03 | -34.97 | 41 | 26.8 | -60.99 | -3.89 | -63.11 | 36 |
| 39 | Supertrend · 1h | trend | 64.98 | -35.02 | 262 | 21.8 | -38.56 | -6.57 | -38.72 | 216 |
| 40 | Bollinger breakout · 1h | breakout | 62.20 | -37.80 | 258 | 24.8 | -36.62 | -9.01 | -36.62 | 195 |
| 41 | MACD zero-line · 1h | trend | 61.41 | -38.59 | 238 | 21.8 | -33.00 | -7.78 | -33.00 | 188 |
| 42 | RSI momentum · 1h | momentum | 61.40 | -38.60 | 242 | 16.9 | -40.44 | -8.08 | -41.41 | 185 |
| 43 | Stochastic reversion · 1h | reversion | 60.76 | -39.24 | 516 | 37.2 | -38.47 | -3.93 | -40.62 | 432 |
| 44 | Hold BTC | benchmark | 60.54 | -39.46 | 6 | 0.0 | -42.57 | -4.81 | -51.56 | 1 |
| 45 | Donchian 20/10 · 1h | breakout | 60.43 | -39.57 | 227 | 19.4 | -37.57 | -7.34 | -38.20 | 181 |
| 46 | EMA 20/50 cross · 1h | trend | 59.74 | -40.26 | 166 | 9.0 | -35.34 | -8.42 | -35.48 | 115 |
| 47 | Heikin-Ashi · 1h | trend | 59.20 | -40.80 | 687 | 25.2 | -42.71 | -7.36 | -43.89 | 601 |
| 48 | OBV trend · 1h | momentum | 57.47 | -42.53 | 410 | 19.3 | -41.36 | -9.47 | -41.72 | 204 |
| 49 | Triple EMA stack · 1h | trend | 57.45 | -42.55 | 215 | 14.4 | -40.23 | -9.53 | -40.75 | 151 |
| 50 | ROC + volume · 1h | momentum | 57.05 | -42.95 | 556 | 27.2 | -39.42 | -7.07 | -39.73 | 312 |
| 51 | EMA 9/21 cross · 1h | trend | 56.38 | -43.62 | 366 | 13.9 | -40.22 | -8.15 | -40.40 | 289 |
| 52 | MACD cross · 1h | trend | 53.13 | -46.87 | 589 | 22.6 | -53.52 | -8.36 | -55.42 | 495 |
| 53 | MFI reversion · 1h | reversion | 52.77 | -47.23 | 655 | 32.5 | -39.85 | -5.64 | -43.37 | 184 |
| 54 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -57.41 | -9.15 | -57.58 | 677 |
| 55 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -57.03 | -9.21 | -58.27 | 583 |
| 56 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -99.02 | -37.48 | -99.03 | 5373 |
| 57 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -83.98 | -29.83 | -84.09 | 1382 |
| 58 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.43 | -41.48 | -93.48 | 2322 |
| 59 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -90.71 | -26.21 | -90.80 | 1849 |
| 60 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.74 | -30.15 | -89.81 | 2161 |
| 61 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -85.62 | -25.82 | -85.62 | 1779 |
| 62 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.88 | -42.54 | -97.89 | 3322 |
| 63 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.99 | -42.63 | -96.00 | 3211 |
| 64 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.62 | -32.95 | -92.69 | 2156 |
| 65 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -78.82 | -29.13 | -79.00 | 1488 |
| 66 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.73 | -55.20 | -99.73 | 6255 |
| 67 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.90 | -32.41 | -92.92 | 2438 |
| 68 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.75 | -35.55 | -93.77 | 2991 |
| 69 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.78 | -57.84 | -99.78 | 5876 |
| 70 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.43 | -37.06 | -92.46 | 2133 |
| 71 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -50.00 | -18.43 | -50.00 | 650 |
| 72 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -81.62 | -22.73 | -81.77 | 1744 |
| 73 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -59.35 | -11.39 | -59.69 | 1132 |
| 74 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.76 | -47.49 | -96.77 | 3051 |
| 75 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -28.83 | -3.24 | -38.18 | 179 |
| 76 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -47.65 | -7.08 | -50.67 | 492 |
| 77 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.20 | -54.55 | -99.20 | 5095 |
| 78 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 79 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -70.46 | -21.64 | -70.46 | 1195 |
| 80 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -94.17 | -38.34 | -94.18 | 2621 |
| 81 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -40.84 | -4.68 | -43.26 | 442 |
| 82 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -41.75 | -4.66 | -47.98 | 260 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.83 | -28.85 | -82.92 | 1573 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.75 | -60.56 | -99.75 | 6386 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.93 | -29.64 | -92.93 | 2508 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.19 | -21.52 | -86.21 | 2024 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -92.01 | -28.82 | -92.01 | 2133 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.38 | -47.96 | -98.39 | 4010 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.58 | -42.28 | -90.58 | 2203 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -66.41 | -27.37 | -66.41 | 759 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -68.45 | -20.12 | -68.66 | 1087 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.41 | -16.77 | -86.41 | 1817 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.31 | -47.45 | -98.31 | 4399 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.92 | -93.32 | -99.92 | 7938 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -42.31 | -5.41 | -47.25 | 286 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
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
| 2026-12-10T16:35 | ADX DI cross · 1h | buy | META | 3.40 | — | rebalance up |
| 2026-12-10T16:30 | Day trade: Noise-area momentum · TQQQ/SQQQ | sell | SQQQ | 106.30 | -0.49 | target is flat |
| 2026-12-10T16:30 | ADX DI cross · 1h | sell | MSFT | 13.60 | -0.12 | exit signal |
| 2026-12-10T16:30 | ADX DI cross · 1h | sell | COIN | 13.28 | -0.39 | exit signal |
| 2026-12-10T16:30 | ADX DI cross · 1h | sell | AAPL | 13.77 | -0.13 | exit signal |
| 2026-12-10T16:30 | Parabolic SAR · 1h | buy | SQQQ | 18.01 | — | entry signal |
| 2026-12-10T16:30 | Supertrend · 1h | buy | XRP-USD | 5.83 | — | rebalance up |

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-12 17:50:05.000158+00:00 -> 2026-12-10 18:00:05.000158+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
