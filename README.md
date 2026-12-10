# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-10T19:20:05.000123+00:00 · 91970 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £74.36 (-25.64%)

Closed trades 322, win rate 37.6%, fees £8.22, max drawdown -26.28%.

| Holding | Value £ | P/L £ |
|---|---:|---:|
| AMZN | 14.95 | -0.00 |
| LABU | 14.87 | -0.01 |
| PLTR | 14.88 | -0.22 |
| TSLA | 14.87 | -0.01 |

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

Today: 38523 decisions in 3426 calls, $0.4805 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-10T19:20 | 1 / 9 / 20 | cash |  |
| Breezy | 2026-12-10T19:20 | 0 / 23 / 7 | cash |  |
| Boozy | 2026-12-10T19:20 | 4 / 20 / 6 | COIN 65% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| Bollinger reversion | SQQQ | 2.33 | +5.13% | 14 |
| Stochastic reversion | AMZN | 2.27 | +1.11% | 13 |
| MFI reversion | TSLA | 2.24 | +3.28% | 5 |
| Stochastic reversion | LABU | 2.24 | +11.27% | 13 |
| Z-score reversion | PLTR | 2.24 | +2.24% | 5 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Copy: Warren Buffett (BRK-B) | copy | 114.55 | 14.55 | 0 | — | 9.38 | 3.11 | -5.59 | 1 |
| 2 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 110.27 | 10.27 | 34 | 55.9 | 11.56 | 1.81 | -14.37 | 28 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 109.04 | 9.04 | 47 | 40.4 | 3.38 | 0.75 | -9.11 | 27 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 102.69 | 2.69 | 0 | — | 1.27 | 0.55 | -6.60 | 0 |
| 5 | Gap and go | momentum | 101.75 | 1.75 | 266 | 32.3 | 10.11 | 3.21 | -4.07 | 199 |
| 6 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 7 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 98.69 | -1.31 | 0 | — | -1.72 | -0.22 | -12.24 | 1 |
| 9 | Three white soldiers · 1h | momentum | 96.52 | -3.48 | 31 | 25.8 | -1.38 | -0.97 | -5.33 | 22 |
| 10 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -6.04 | -4.73 | -6.01 | 1 |
| 11 | Copy: Insider buying | copy | 94.50 | -5.50 | 77 | 48.1 | 1.06 | 0.35 | -13.09 | 71 |
| 12 | Hold SPY | benchmark | 93.92 | -6.08 | 0 | — | -9.47 | -2.36 | -11.45 | 1 |
| 13 | Day trade: Stocks in Play ORB | daytrade | 92.19 | -7.82 | 209 | 32.5 | -7.80 | -7.03 | -8.19 | 45 |
| 14 | Agent (rotation) | meta | 90.91 | -9.09 | 325 | 32.9 | -1.68 | -0.38 | -8.73 | 235 |
| 15 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 90.14 | -9.86 | 53 | 24.5 | -10.64 | -1.41 | -24.11 | 43 |
| 16 | Copy: Congress Democrats (NANC) | copy | 89.65 | -10.35 | 0 | — | -13.47 | -2.77 | -16.09 | 1 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 88.15 | -11.85 | 32 | 15.6 | -11.07 | -7.94 | -11.31 | 20 |
| 18 | Trend pullback · 1h | trend | 87.55 | -12.45 | 130 | 22.3 | -3.09 | -2.19 | -7.44 | 21 |
| 19 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -17.18 | -4.68 | -17.19 | 1 |
| 20 | Opening range 30m | breakout | 86.80 | -13.20 | 577 | 35.0 | -2.75 | -0.68 | -10.11 | 490 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.09 | -0.99 | -26.65 | 5 |
| 22 | Squeeze breakout · 1h | breakout | 81.18 | -18.82 | 97 | 20.6 | -13.88 | -5.00 | -14.50 | 57 |
| 23 | Daily: Bullish score | daily | 80.23 | -19.77 | 26 | 23.1 | -17.52 | -4.47 | -18.05 | 18 |
| 24 | Agent (aggressive) | meta | 79.65 | -20.35 | 147 | 38.8 | -4.69 | -1.25 | -11.99 | 96 |
| 25 | Opening range 15m | breakout | 76.82 | -23.18 | 755 | 32.8 | -15.19 | -3.93 | -17.13 | 655 |
| 26 | VWAP reversion · 1h | reversion | 75.83 | -24.17 | 214 | 40.2 | -23.52 | -4.20 | -25.07 | 151 |
| 27 | Agent | meta | 74.36 | -25.64 | 322 | 37.6 | -21.73 | -4.63 | -23.45 | 227 |
| 28 | Connors RSI(2) · 1h | reversion | 73.06 | -26.94 | 278 | 39.6 | -16.82 | -6.81 | -18.07 | 71 |
| 29 | Parabolic SAR · 1h | trend | 72.13 | -27.87 | 272 | 30.1 | -28.16 | -6.01 | -28.66 | 191 |
| 30 | Volume breakout · 1h | breakout | 71.48 | -28.52 | 235 | 33.6 | -20.49 | -9.00 | -20.60 | 56 |
| 31 | Max aggression: 5-day momentum ⏸ | meta | 71.16 | -28.84 | 32 | 37.5 | -59.64 | -2.82 | -67.33 | 22 |
| 32 | Copy: Cathie Wood (ARKK) | copy | 70.58 | -29.42 | 3 | 0.0 | -22.69 | -2.62 | -29.68 | 1 |
| 33 | Keltner breakout · 1h | breakout | 69.07 | -30.93 | 178 | 24.7 | -30.62 | -7.10 | -30.72 | 145 |
| 34 | Donchian 55/20 · 1h | breakout | 68.98 | -31.02 | 115 | 13.0 | -31.87 | -7.95 | -32.26 | 79 |
| 35 | Ichimoku · 1h | trend | 68.85 | -31.15 | 140 | 15.0 | -27.79 | -6.76 | -27.81 | 95 |
| 36 | ADX DI cross · 1h | trend | 67.50 | -32.50 | 330 | 21.2 | -42.28 | -7.32 | -42.30 | 309 |
| 37 | Daily: Momentum burst | daily | 66.18 | -33.82 | 36 | 16.7 | -35.85 | -4.85 | -36.22 | 31 |
| 38 | Max aggression: 1-day momentum ⏸ | meta | 65.03 | -34.97 | 41 | 26.8 | -61.55 | -3.93 | -63.11 | 36 |
| 39 | Supertrend · 1h | trend | 64.76 | -35.24 | 264 | 22.0 | -38.76 | -6.57 | -38.82 | 216 |
| 40 | Bollinger breakout · 1h | breakout | 62.23 | -37.77 | 258 | 24.8 | -36.45 | -8.97 | -36.55 | 195 |
| 41 | RSI momentum · 1h | momentum | 61.50 | -38.50 | 242 | 16.9 | -40.57 | -8.12 | -41.55 | 186 |
| 42 | MACD zero-line · 1h | trend | 61.41 | -38.59 | 238 | 21.8 | -33.00 | -7.78 | -33.00 | 188 |
| 43 | Donchian 20/10 · 1h | breakout | 60.72 | -39.28 | 227 | 19.4 | -38.16 | -7.44 | -39.00 | 180 |
| 44 | Hold BTC | benchmark | 60.53 | -39.47 | 6 | 0.0 | -42.60 | -4.82 | -51.56 | 1 |
| 45 | Stochastic reversion · 1h | reversion | 60.50 | -39.50 | 516 | 37.2 | -38.86 | -3.98 | -40.58 | 434 |
| 46 | Heikin-Ashi · 1h | trend | 59.47 | -40.53 | 687 | 25.2 | -42.26 | -7.26 | -43.69 | 600 |
| 47 | EMA 20/50 cross · 1h | trend | 59.43 | -40.57 | 166 | 9.0 | -35.78 | -8.42 | -35.86 | 115 |
| 48 | OBV trend · 1h | momentum | 57.66 | -42.34 | 412 | 19.2 | -41.64 | -9.54 | -42.07 | 205 |
| 49 | ROC + volume · 1h | momentum | 57.22 | -42.78 | 557 | 27.1 | -39.08 | -7.02 | -39.54 | 311 |
| 50 | Triple EMA stack · 1h | trend | 57.20 | -42.80 | 216 | 14.4 | -39.69 | -9.13 | -40.24 | 151 |
| 51 | EMA 9/21 cross · 1h | trend | 56.35 | -43.65 | 367 | 13.9 | -40.25 | -8.15 | -40.29 | 287 |
| 52 | MACD cross · 1h | trend | 53.05 | -46.95 | 590 | 22.5 | -53.33 | -8.27 | -55.11 | 493 |
| 53 | MFI reversion · 1h | reversion | 52.54 | -47.46 | 655 | 32.5 | -40.22 | -5.71 | -43.37 | 184 |
| 54 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -57.91 | -9.26 | -57.92 | 675 |
| 55 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -57.64 | -9.50 | -58.68 | 581 |
| 56 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -99.00 | -37.43 | -99.01 | 5343 |
| 57 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -83.77 | -29.72 | -83.91 | 1376 |
| 58 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.35 | -41.49 | -93.39 | 2311 |
| 59 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -90.63 | -26.16 | -90.73 | 1846 |
| 60 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.57 | -30.18 | -89.68 | 2153 |
| 61 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -85.56 | -25.79 | -85.56 | 1776 |
| 62 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.88 | -42.72 | -97.88 | 3317 |
| 63 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.98 | -42.71 | -95.99 | 3193 |
| 64 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.51 | -32.45 | -92.65 | 2154 |
| 65 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -78.62 | -29.10 | -78.89 | 1485 |
| 66 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.74 | -55.24 | -99.74 | 6280 |
| 67 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.84 | -32.38 | -92.86 | 2431 |
| 68 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.68 | -35.43 | -93.71 | 2983 |
| 69 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.78 | -58.29 | -99.78 | 5883 |
| 70 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.45 | -37.15 | -92.45 | 2130 |
| 71 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -50.08 | -18.50 | -50.08 | 651 |
| 72 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -81.53 | -22.58 | -81.67 | 1734 |
| 73 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -58.96 | -11.30 | -59.52 | 1129 |
| 74 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.73 | -47.25 | -96.73 | 3044 |
| 75 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -20.03 | -2.22 | -33.19 | 175 |
| 76 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -49.01 | -7.39 | -51.71 | 493 |
| 77 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.20 | -55.16 | -99.20 | 5109 |
| 78 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 79 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -70.22 | -21.52 | -70.32 | 1189 |
| 80 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -94.19 | -38.20 | -94.20 | 2620 |
| 81 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -41.12 | -4.77 | -43.36 | 437 |
| 82 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -41.90 | -4.68 | -47.98 | 260 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.72 | -28.73 | -82.89 | 1569 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.75 | -60.89 | -99.75 | 6403 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.98 | -29.67 | -92.99 | 2508 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.18 | -21.66 | -86.18 | 2033 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.92 | -28.46 | -91.93 | 2137 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.37 | -48.15 | -98.37 | 4010 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.67 | -42.50 | -90.67 | 2211 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -66.29 | -27.27 | -66.29 | 753 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -68.27 | -20.14 | -68.66 | 1086 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.49 | -16.79 | -86.49 | 1834 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.31 | -47.05 | -98.31 | 4414 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.92 | -93.36 | -99.92 | 7921 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -41.61 | -5.26 | -46.15 | 287 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-10T19:20 | Agent | buy | TSLA | 14.88 | — | following MFI reversion |
| 2026-12-10T19:20 | Agent | buy | LABU | 14.88 | — | following Stochastic reversion |
| 2026-12-10T19:15 | Agent | sell | LABU | 14.67 | -0.29 | selected signal exited |
| 2026-12-10T19:10 | ADX DI cross · 1h | buy | PLTR | 3.38 | — | rebalance up |
| 2026-12-10T19:05 | Agent | sell | PLTR | 14.88 | -0.18 | rebalance down |
| 2026-12-10T19:00 | Supertrend · 1h | buy | PLTR | 3.28 | — | rebalance up |
| 2026-12-10T19:00 | Supertrend · 1h | buy | ETHU | 5.43 | — | rebalance up |
| 2026-12-10T19:00 | Supertrend · 1h | sell | XRP-USD | 10.79 | 0.02 | exit signal |
| 2026-12-10T18:45 | Agent | buy | PLTR | 15.08 | — | rebalance up |
| 2026-12-10T18:45 | OBV trend · 1h | buy | META | 14.41 | — | entry |
| 2026-12-10T18:35 | Agent (aggressive) | buy | AMZN | 39.83 | — | following Stochastic reversion |
| 2026-12-10T18:35 | Agent | buy | AMZN | 14.95 | — | following Stochastic reversion |
| 2026-12-10T18:30 | Stochastic reversion · 1h | buy | LABU | 3.06 | — | entry signal |
| 2026-12-10T18:30 | Stochastic reversion · 1h | sell | NVDA | 3.06 | -0.08 | rebalance down |
| 2026-12-10T18:30 | Keltner breakout · 1h | buy | SQQQ | 17.26 | — | entry signal |
| 2026-12-10T18:30 | Bollinger breakout · 1h | buy | SQQQ | 15.55 | — | entry signal |
| 2026-12-10T18:30 | OBV trend · 1h | sell | PLTR | 14.19 | -0.21 | exit signal |
| 2026-12-10T18:30 | Supertrend · 1h | buy | SQQQ | 4.27 | — | rebalance up |
| 2026-12-10T18:30 | Supertrend · 1h | buy | PLTR | 4.75 | — | rebalance up |
| 2026-12-10T18:30 | Supertrend · 1h | buy | META | 4.93 | — | rebalance up |
| 2026-12-10T18:30 | Supertrend · 1h | sell | MSTR | 10.63 | -0.45 | exit signal |
| 2026-12-10T18:30 | Triple EMA stack · 1h | sell | META | 14.14 | -0.33 | exit signal |
| 2026-12-10T18:30 | EMA 9/21 cross · 1h | sell | META | 13.88 | -0.24 | exit signal |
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

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-12 19:20:05.000123+00:00 -> 2026-12-10 19:30:05.000123+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
