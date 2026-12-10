# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-10T20:20:05.000165+00:00 · 92028 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £74.41 (-25.59%)

Closed trades 326, win rate 38.0%, fees £8.29, max drawdown -26.28%.

| Holding | Value £ | P/L £ |
|---|---:|---:|
| LABU | 14.98 | +0.10 |
| PLTR | 14.83 | -0.14 |

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | 2026-12-10 | KYMR 12%, LOMA 12%, NTZ 12%, ET 12%, BHVN 12%, TEAM 12%, HOOD 12%, CBIO 12% | Refresh failed: OpenInsider unreachable: GET https://openinsider.com/screener: <urlopen error [Errno 111] Connection refused> | GET http://openinsider.com/screener: timed out |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: <urlopen error timed out> |

### Market regime (QQQ, 2026-12-09)

**Correction** since 2026-11-13 · level correction · 5 distribution days in 25 sessions · timing exposure 0% · VXN 28.87 · VIX 20.73 · last follow-through day 2026-11-11

Best bullish scores: PLTR 6.7, LABU 5.2, AAPL 4.4, SQQQ 4.2, META 4.1, AMZN 3.1

### AI bees (Jev: typesafe/jev-1.13)

Today: 43740 decisions in 3600 calls, $0.5414 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-10T20:20 | 3 / 12 / 16 | cash |  |
| Breezy | 2026-12-10T20:20 | 0 / 30 / 1 | cash |  |
| Boozy | 2026-12-10T20:20 | 5 / 24 / 2 | MSTR 79% |  |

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
| 1 | Copy: Warren Buffett (BRK-B) | copy | 114.35 | 14.36 | 0 | — | 8.91 | 2.95 | -5.59 | 1 |
| 2 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 110.27 | 10.27 | 34 | 55.9 | 11.72 | 1.83 | -14.37 | 27 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 108.97 | 8.97 | 47 | 40.4 | 3.28 | 0.74 | -9.11 | 27 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 102.58 | 2.58 | 0 | — | 0.02 | 0.13 | -6.60 | 0 |
| 5 | Gap and go | momentum | 101.73 | 1.73 | 266 | 32.3 | 10.08 | 3.21 | -4.07 | 199 |
| 6 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 7 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 98.73 | -1.27 | 0 | — | -1.72 | -0.22 | -12.24 | 1 |
| 9 | Three white soldiers · 1h | momentum | 96.52 | -3.48 | 31 | 25.8 | -0.57 | -0.39 | -4.56 | 21 |
| 10 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -5.53 | -4.43 | -5.73 | 1 |
| 11 | Copy: Insider buying | copy | 94.74 | -5.26 | 77 | 48.1 | 1.35 | 0.40 | -13.09 | 71 |
| 12 | Hold SPY | benchmark | 93.92 | -6.08 | 0 | — | -9.40 | -2.33 | -11.43 | 1 |
| 13 | Day trade: Stocks in Play ORB | daytrade | 92.19 | -7.82 | 209 | 32.5 | -7.80 | -7.03 | -8.19 | 45 |
| 14 | Agent (rotation) | meta | 91.00 | -9.00 | 325 | 32.9 | -2.60 | -0.62 | -8.79 | 250 |
| 15 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 90.14 | -9.86 | 53 | 24.5 | -10.64 | -1.41 | -24.11 | 43 |
| 16 | Copy: Congress Democrats (NANC) | copy | 89.57 | -10.43 | 0 | — | -13.56 | -2.78 | -16.07 | 1 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 88.15 | -11.85 | 32 | 15.6 | -10.67 | -7.65 | -11.06 | 19 |
| 18 | Trend pullback · 1h | trend | 87.49 | -12.51 | 130 | 22.3 | -5.99 | -5.81 | -7.44 | 20 |
| 19 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -15.85 | -4.39 | -16.43 | 1 |
| 20 | Opening range 30m | breakout | 86.78 | -13.22 | 577 | 35.0 | -1.79 | -0.41 | -10.11 | 487 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.09 | -0.99 | -26.65 | 5 |
| 22 | Squeeze breakout · 1h | breakout | 81.18 | -18.82 | 97 | 20.6 | -15.30 | -4.98 | -15.90 | 60 |
| 23 | Daily: Bullish score | daily | 80.18 | -19.82 | 26 | 23.1 | -17.38 | -4.43 | -18.05 | 18 |
| 24 | Agent (aggressive) | meta | 79.86 | -20.14 | 149 | 39.6 | -5.24 | -1.41 | -11.99 | 95 |
| 25 | Opening range 15m | breakout | 76.81 | -23.19 | 755 | 32.8 | -13.41 | -3.53 | -17.13 | 648 |
| 26 | VWAP reversion · 1h | reversion | 76.04 | -23.96 | 214 | 40.2 | -22.75 | -4.02 | -24.93 | 152 |
| 27 | Agent | meta | 74.41 | -25.59 | 326 | 38.0 | -21.56 | -4.61 | -23.45 | 223 |
| 28 | Connors RSI(2) · 1h | reversion | 73.01 | -26.99 | 278 | 39.6 | -16.88 | -6.84 | -18.07 | 73 |
| 29 | Parabolic SAR · 1h | trend | 72.21 | -27.79 | 273 | 30.0 | -27.13 | -5.74 | -27.37 | 189 |
| 30 | Volume breakout · 1h | breakout | 71.48 | -28.52 | 235 | 33.6 | -20.49 | -9.00 | -20.60 | 56 |
| 31 | Max aggression: 5-day momentum ⏸ | meta | 71.16 | -28.84 | 32 | 37.5 | -58.88 | -2.80 | -67.33 | 22 |
| 32 | Copy: Cathie Wood (ARKK) | copy | 70.63 | -29.37 | 3 | 0.0 | -22.10 | -2.54 | -29.13 | 1 |
| 33 | Keltner breakout · 1h | breakout | 69.06 | -30.95 | 178 | 24.7 | -30.72 | -7.07 | -30.87 | 144 |
| 34 | Donchian 55/20 · 1h | breakout | 68.98 | -31.02 | 115 | 13.0 | -31.88 | -7.95 | -32.26 | 79 |
| 35 | Ichimoku · 1h | trend | 68.91 | -31.09 | 141 | 14.9 | -27.71 | -6.73 | -27.79 | 95 |
| 36 | ADX DI cross · 1h | trend | 67.49 | -32.51 | 330 | 21.2 | -42.17 | -7.28 | -42.18 | 308 |
| 37 | Daily: Momentum burst | daily | 66.61 | -33.38 | 36 | 16.7 | -35.43 | -4.79 | -36.22 | 31 |
| 38 | Max aggression: 1-day momentum ⏸ | meta | 65.03 | -34.97 | 41 | 26.8 | -60.96 | -3.86 | -62.43 | 35 |
| 39 | Supertrend · 1h | trend | 64.90 | -35.10 | 264 | 22.0 | -39.57 | -6.69 | -39.74 | 214 |
| 40 | Bollinger breakout · 1h | breakout | 62.22 | -37.78 | 258 | 24.8 | -36.48 | -8.97 | -36.62 | 194 |
| 41 | RSI momentum · 1h | momentum | 61.46 | -38.54 | 242 | 16.9 | -40.58 | -8.20 | -41.62 | 186 |
| 42 | MACD zero-line · 1h | trend | 61.41 | -38.59 | 238 | 21.8 | -32.76 | -7.59 | -32.76 | 189 |
| 43 | Donchian 20/10 · 1h | breakout | 60.71 | -39.29 | 227 | 19.4 | -38.24 | -7.46 | -39.07 | 180 |
| 44 | Hold BTC | benchmark | 60.70 | -39.30 | 6 | 0.0 | -42.56 | -4.81 | -51.56 | 1 |
| 45 | Stochastic reversion · 1h | reversion | 60.52 | -39.48 | 516 | 37.2 | -38.63 | -3.97 | -40.32 | 441 |
| 46 | EMA 20/50 cross · 1h | trend | 59.51 | -40.49 | 166 | 9.0 | -37.45 | -9.67 | -37.59 | 116 |
| 47 | Heikin-Ashi · 1h | trend | 59.46 | -40.54 | 687 | 25.2 | -42.05 | -7.18 | -43.48 | 598 |
| 48 | OBV trend · 1h | momentum | 57.67 | -42.33 | 412 | 19.2 | -41.22 | -9.30 | -41.86 | 203 |
| 49 | ROC + volume · 1h | momentum | 57.21 | -42.79 | 557 | 27.1 | -39.05 | -6.97 | -39.50 | 308 |
| 50 | Triple EMA stack · 1h | trend | 57.17 | -42.83 | 216 | 14.4 | -40.53 | -9.38 | -40.92 | 150 |
| 51 | EMA 9/21 cross · 1h | trend | 56.32 | -43.68 | 367 | 13.9 | -40.37 | -8.17 | -40.45 | 288 |
| 52 | MACD cross · 1h | trend | 53.21 | -46.79 | 591 | 22.5 | -53.34 | -8.33 | -55.27 | 492 |
| 53 | MFI reversion · 1h | reversion | 52.64 | -47.36 | 655 | 32.5 | -39.29 | -5.47 | -43.41 | 183 |
| 54 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -59.39 | -9.53 | -59.57 | 663 |
| 55 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -56.72 | -9.17 | -57.80 | 578 |
| 56 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.99 | -37.47 | -99.00 | 5329 |
| 57 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -83.87 | -29.82 | -83.99 | 1377 |
| 58 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.40 | -41.61 | -93.44 | 2309 |
| 59 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -90.61 | -26.20 | -90.69 | 1846 |
| 60 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.63 | -30.16 | -89.71 | 2158 |
| 61 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -85.55 | -25.81 | -85.57 | 1773 |
| 62 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.88 | -42.77 | -97.88 | 3332 |
| 63 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -96.02 | -42.77 | -96.03 | 3189 |
| 64 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.43 | -32.69 | -92.55 | 2145 |
| 65 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -78.64 | -29.12 | -78.89 | 1486 |
| 66 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.74 | -55.18 | -99.74 | 6256 |
| 67 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.84 | -32.39 | -92.86 | 2434 |
| 68 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.64 | -35.32 | -93.67 | 2979 |
| 69 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.78 | -58.28 | -99.78 | 5889 |
| 70 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.45 | -37.12 | -92.45 | 2132 |
| 71 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -50.10 | -18.52 | -50.10 | 649 |
| 72 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -81.23 | -22.76 | -81.39 | 1730 |
| 73 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -58.37 | -11.11 | -58.98 | 1119 |
| 74 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.70 | -47.24 | -96.70 | 3041 |
| 75 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -27.01 | -3.12 | -36.33 | 205 |
| 76 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -47.92 | -7.13 | -50.83 | 492 |
| 77 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.20 | -55.09 | -99.20 | 5099 |
| 78 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 79 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -70.33 | -21.62 | -70.40 | 1197 |
| 80 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -94.19 | -38.11 | -94.20 | 2625 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -41.73 | -4.66 | -47.98 | 261 |
| 82 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -41.91 | -4.84 | -44.00 | 432 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.67 | -28.78 | -82.78 | 1565 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.75 | -60.76 | -99.75 | 6405 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.98 | -29.67 | -92.99 | 2508 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.17 | -21.66 | -86.19 | 2026 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.88 | -28.74 | -91.91 | 2115 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.37 | -48.10 | -98.38 | 4012 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.71 | -42.47 | -90.71 | 2215 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -66.23 | -27.27 | -66.23 | 753 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -68.38 | -20.16 | -68.67 | 1086 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.56 | -16.76 | -86.57 | 1837 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.31 | -47.03 | -98.31 | 4410 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.92 | -93.18 | -99.92 | 7927 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -40.07 | -5.08 | -44.92 | 283 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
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
| 2026-12-10T19:30 | Stochastic reversion · 1h | buy | TECL | 2.89 | — | entry signal |
| 2026-12-10T19:30 | Stochastic reversion · 1h | buy | SPY | 2.89 | — | entry signal |
| 2026-12-10T19:30 | Stochastic reversion · 1h | buy | SOXL | 2.89 | — | entry signal |
| 2026-12-10T19:30 | Stochastic reversion · 1h | buy | QQQ | 2.89 | — | entry signal |
| 2026-12-10T19:30 | Stochastic reversion · 1h | buy | MSFT | 2.89 | — | entry |
| 2026-12-10T19:30 | Stochastic reversion · 1h | buy | GOOGL | 2.89 | — | entry signal |
| 2026-12-10T19:30 | Stochastic reversion · 1h | buy | AMZN | 2.89 | — | entry signal |
| 2026-12-10T19:30 | Stochastic reversion · 1h | buy | AMD | 2.89 | — | entry signal |
| 2026-12-10T19:30 | Stochastic reversion · 1h | buy | AAPL | 2.89 | — | entry signal |
| 2026-12-10T19:30 | Stochastic reversion · 1h | sell | TNA | 3.79 | -0.05 | rebalance down |
| 2026-12-10T19:30 | Stochastic reversion · 1h | sell | SOL-USD | 3.87 | -0.05 | rebalance down |
| 2026-12-10T19:30 | Stochastic reversion · 1h | sell | META | 3.87 | 0.00 | rebalance down |
| 2026-12-10T19:30 | Stochastic reversion · 1h | sell | IWM | 3.85 | -0.01 | rebalance down |
| 2026-12-10T19:30 | Stochastic reversion · 1h | sell | ETH-USD | 3.86 | 0.01 | rebalance down |
| 2026-12-10T19:30 | Stochastic reversion · 1h | sell | DOGE-USD | 3.88 | -0.02 | rebalance down |
| 2026-12-10T19:30 | Stochastic reversion · 1h | sell | BTC-USD | 3.85 | -0.04 | rebalance down |
| 2026-12-10T19:30 | Connors RSI(2) · 1h | buy | PLTR | 18.26 | — | entry signal |
| 2026-12-10T19:30 | Connors RSI(2) · 1h | buy | LABU | 18.26 | — | entry signal |
| 2026-12-10T19:30 | Ichimoku · 1h | sell | PLTR | 17.46 | -0.07 | exit signal |
| 2026-12-10T19:30 | Parabolic SAR · 1h | sell | PLTR | 17.85 | -0.18 | exit signal |
| 2026-12-10T19:30 | MACD cross · 1h | buy | NVDA | 3.02 | — | rebalance up |
| 2026-12-10T19:30 | MACD cross · 1h | buy | ETHU | 3.04 | — | rebalance up |
| 2026-12-10T19:30 | MACD cross · 1h | buy | BITX | 3.04 | — | rebalance up |
| 2026-12-10T19:30 | MACD cross · 1h | sell | MSTR | 7.52 | -0.08 | exit signal |
| 2026-12-10T19:25 | Agent (aggressive) | sell | AMZN | 39.93 | 0.10 | selected signal exited |
| 2026-12-10T19:25 | Agent | buy | PLTR | 14.89 | — | rebalance up |
| 2026-12-10T19:25 | Agent | sell | TSLA | 14.89 | 0.01 | selected signal exited |
| 2026-12-10T19:25 | Agent | sell | AMZN | 14.99 | 0.04 | selected signal exited |
| 2026-12-10T19:25 | Supertrend · 1h | buy | SQQQ | 3.25 | — | rebalance up |
| 2026-12-10T19:20 | Agent | buy | TSLA | 14.88 | — | following MFI reversion |

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-12 20:20:05.000165+00:00 -> 2026-12-10 20:30:05.000165+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
