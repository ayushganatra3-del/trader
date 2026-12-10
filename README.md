# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-10T17:20:05.000132+00:00 · 91852 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £74.98 (-25.02%)

Closed trades 321, win rate 37.7%, fees £8.16, max drawdown -26.28%.

| Holding | Value £ | P/L £ |
|---|---:|---:|
| PLTR | 29.97 | -0.16 |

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

Today: 27849 decisions in 3072 calls, $0.3555 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-10T17:20 | 3 / 10 / 16 | cash |  |
| Breezy | 2026-12-10T17:20 | 0 / 24 / 5 | cash |  |
| Boozy | 2026-12-10T17:20 | 4 / 21 / 4 | ETHU 63% |  |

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
| 1 | Copy: Warren Buffett (BRK-B) | copy | 114.29 | 14.29 | 0 | — | 9.26 | 3.04 | -5.54 | 1 |
| 2 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 110.27 | 10.27 | 34 | 55.9 | 11.56 | 1.81 | -14.37 | 28 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 106.54 | 6.54 | 47 | 40.4 | 1.02 | 0.34 | -9.11 | 27 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 103.26 | 3.26 | 0 | — | 2.77 | 0.70 | -6.60 | 0 |
| 5 | Gap and go | momentum | 101.14 | 1.14 | 266 | 32.3 | 9.20 | 2.96 | -4.07 | 201 |
| 6 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 7 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 98.68 | -1.32 | 0 | — | -1.72 | -0.22 | -12.24 | 1 |
| 9 | Three white soldiers · 1h | momentum | 96.52 | -3.48 | 31 | 25.8 | -1.38 | -0.97 | -5.33 | 22 |
| 10 | Copy: Insider buying | copy | 95.59 | -4.41 | 77 | 48.1 | 2.46 | 0.57 | -13.09 | 71 |
| 11 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -5.89 | -4.73 | -6.01 | 1 |
| 12 | Hold SPY | benchmark | 94.49 | -5.51 | 0 | — | -8.89 | -2.22 | -11.46 | 1 |
| 13 | Day trade: Stocks in Play ORB | daytrade | 92.19 | -7.82 | 209 | 32.5 | -7.80 | -7.03 | -8.19 | 45 |
| 14 | Agent (rotation) | meta | 91.12 | -8.88 | 325 | 32.9 | -1.03 | -0.19 | -8.69 | 233 |
| 15 | Copy: Congress Democrats (NANC) | copy | 90.44 | -9.56 | 0 | — | -12.64 | -2.62 | -16.07 | 1 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 90.14 | -9.86 | 53 | 24.5 | -10.64 | -1.41 | -24.11 | 43 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 88.15 | -11.85 | 32 | 15.6 | -11.07 | -7.94 | -11.31 | 20 |
| 18 | Trend pullback · 1h | trend | 87.40 | -12.60 | 130 | 22.3 | -3.24 | -2.31 | -7.44 | 21 |
| 19 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -16.79 | -4.68 | -17.19 | 1 |
| 20 | Opening range 30m | breakout | 86.28 | -13.72 | 577 | 35.0 | -3.32 | -0.85 | -10.11 | 490 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.09 | -0.99 | -26.65 | 5 |
| 22 | Squeeze breakout · 1h | breakout | 81.18 | -18.82 | 97 | 20.6 | -13.88 | -5.00 | -14.50 | 57 |
| 23 | Daily: Bullish score | daily | 80.57 | -19.43 | 26 | 23.1 | -17.01 | -4.37 | -18.05 | 18 |
| 24 | Agent (aggressive) | meta | 79.66 | -20.34 | 147 | 38.8 | -4.50 | -1.19 | -11.99 | 96 |
| 25 | Opening range 15m | breakout | 76.37 | -23.63 | 755 | 32.8 | -15.75 | -4.10 | -17.19 | 655 |
| 26 | VWAP reversion · 1h | reversion | 76.23 | -23.77 | 213 | 40.4 | -22.93 | -4.08 | -25.04 | 152 |
| 27 | Agent | meta | 74.98 | -25.02 | 321 | 37.7 | -22.45 | -4.80 | -23.99 | 230 |
| 28 | Connors RSI(2) · 1h | reversion | 73.06 | -26.94 | 278 | 39.6 | -16.76 | -6.78 | -18.01 | 72 |
| 29 | Parabolic SAR · 1h | trend | 72.10 | -27.90 | 272 | 30.1 | -28.55 | -6.09 | -28.78 | 192 |
| 30 | Copy: Cathie Wood (ARKK) | copy | 71.59 | -28.41 | 3 | 0.0 | -22.11 | -2.52 | -30.12 | 1 |
| 31 | Volume breakout · 1h | breakout | 71.48 | -28.52 | 235 | 33.6 | -20.49 | -9.00 | -20.60 | 56 |
| 32 | Max aggression: 5-day momentum ⏸ | meta | 71.16 | -28.84 | 32 | 37.5 | -59.43 | -2.80 | -67.33 | 22 |
| 33 | Ichimoku · 1h | trend | 69.15 | -30.85 | 140 | 15.0 | -27.43 | -6.69 | -27.48 | 95 |
| 34 | Keltner breakout · 1h | breakout | 69.03 | -30.97 | 178 | 24.7 | -30.61 | -7.10 | -30.62 | 144 |
| 35 | Donchian 55/20 · 1h | breakout | 68.63 | -31.37 | 115 | 13.0 | -32.19 | -8.03 | -32.25 | 78 |
| 36 | ADX DI cross · 1h | trend | 67.83 | -32.17 | 330 | 21.2 | -41.37 | -7.19 | -41.38 | 308 |
| 37 | Daily: Momentum burst | daily | 66.83 | -33.17 | 36 | 16.7 | -35.16 | -4.75 | -35.64 | 31 |
| 38 | Supertrend · 1h | trend | 65.12 | -34.88 | 262 | 21.8 | -38.41 | -6.54 | -38.62 | 216 |
| 39 | Max aggression: 1-day momentum ⏸ | meta | 65.03 | -34.97 | 41 | 26.8 | -60.88 | -3.88 | -63.11 | 36 |
| 40 | Bollinger breakout · 1h | breakout | 62.20 | -37.80 | 258 | 24.8 | -36.62 | -9.01 | -36.62 | 195 |
| 41 | MACD zero-line · 1h | trend | 61.41 | -38.59 | 238 | 21.8 | -32.56 | -7.49 | -32.56 | 189 |
| 42 | RSI momentum · 1h | momentum | 61.38 | -38.62 | 242 | 16.9 | -40.28 | -8.09 | -41.20 | 185 |
| 43 | Stochastic reversion · 1h | reversion | 60.96 | -39.04 | 516 | 37.2 | -38.56 | -3.95 | -40.80 | 431 |
| 44 | Hold BTC | benchmark | 60.80 | -39.20 | 6 | 0.0 | -42.43 | -4.79 | -51.56 | 1 |
| 45 | Donchian 20/10 · 1h | breakout | 60.35 | -39.65 | 227 | 19.4 | -37.60 | -7.33 | -38.13 | 181 |
| 46 | EMA 20/50 cross · 1h | trend | 59.86 | -40.14 | 166 | 9.0 | -36.44 | -8.78 | -36.62 | 116 |
| 47 | Heikin-Ashi · 1h | trend | 59.13 | -40.87 | 687 | 25.2 | -42.82 | -7.39 | -43.94 | 601 |
| 48 | Triple EMA stack · 1h | trend | 57.54 | -42.46 | 215 | 14.4 | -39.66 | -9.48 | -40.20 | 150 |
| 49 | OBV trend · 1h | momentum | 57.48 | -42.52 | 410 | 19.3 | -41.33 | -9.45 | -41.65 | 204 |
| 50 | ROC + volume · 1h | momentum | 57.04 | -42.96 | 556 | 27.2 | -39.36 | -7.06 | -39.62 | 312 |
| 51 | EMA 9/21 cross · 1h | trend | 56.41 | -43.59 | 366 | 13.9 | -40.27 | -8.16 | -40.40 | 289 |
| 52 | MACD cross · 1h | trend | 53.33 | -46.67 | 587 | 22.3 | -53.40 | -8.36 | -55.41 | 495 |
| 53 | MFI reversion · 1h | reversion | 52.94 | -47.06 | 655 | 32.5 | -39.67 | -5.62 | -43.37 | 184 |
| 54 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -57.32 | -9.12 | -57.62 | 679 |
| 55 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -57.78 | -9.51 | -59.01 | 584 |
| 56 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -99.02 | -37.48 | -99.02 | 5380 |
| 57 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -84.00 | -29.75 | -84.09 | 1381 |
| 58 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.47 | -41.42 | -93.51 | 2323 |
| 59 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -90.72 | -26.20 | -90.81 | 1850 |
| 60 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.69 | -30.16 | -89.76 | 2159 |
| 61 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -85.71 | -25.82 | -85.71 | 1783 |
| 62 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.89 | -42.57 | -97.90 | 3325 |
| 63 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.99 | -42.68 | -96.01 | 3215 |
| 64 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.62 | -32.92 | -92.68 | 2158 |
| 65 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -78.86 | -29.14 | -79.00 | 1488 |
| 66 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.74 | -55.18 | -99.74 | 6262 |
| 67 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.91 | -32.42 | -92.93 | 2439 |
| 68 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.78 | -35.57 | -93.80 | 2993 |
| 69 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.78 | -57.67 | -99.78 | 5885 |
| 70 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.49 | -37.16 | -92.53 | 2137 |
| 71 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -50.00 | -18.43 | -50.00 | 650 |
| 72 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -81.63 | -22.72 | -81.78 | 1743 |
| 73 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -59.35 | -11.38 | -59.63 | 1136 |
| 74 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.77 | -47.57 | -96.78 | 3051 |
| 75 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -28.64 | -3.47 | -36.68 | 175 |
| 76 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -47.54 | -7.05 | -50.62 | 492 |
| 77 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.20 | -54.34 | -99.20 | 5099 |
| 78 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 79 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -70.52 | -21.66 | -70.52 | 1196 |
| 80 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -94.17 | -38.34 | -94.19 | 2622 |
| 81 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -41.47 | -4.83 | -43.88 | 442 |
| 82 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -41.65 | -4.66 | -47.98 | 260 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.88 | -28.88 | -82.94 | 1577 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.75 | -60.53 | -99.75 | 6391 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.94 | -29.49 | -92.95 | 2509 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.25 | -21.55 | -86.28 | 2040 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -92.06 | -28.97 | -92.08 | 2136 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.38 | -47.83 | -98.39 | 4010 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.62 | -42.28 | -90.62 | 2206 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -66.24 | -27.31 | -66.24 | 756 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -68.50 | -20.10 | -68.66 | 1087 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.32 | -16.74 | -86.39 | 1818 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.30 | -47.58 | -98.31 | 4403 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.92 | -93.31 | -99.92 | 7941 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -40.74 | -5.11 | -46.03 | 291 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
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
| 2026-12-10T16:30 | Supertrend · 1h | buy | MSTR | 3.79 | — | rebalance up |
| 2026-12-10T16:30 | Supertrend · 1h | buy | ETHU | 3.54 | — | rebalance up |
| 2026-12-10T16:30 | Supertrend · 1h | sell | COIN | 8.02 | 0.04 | exit signal |
| 2026-12-10T16:30 | Supertrend · 1h | sell | AAPL | 8.11 | -0.12 | exit signal |
| 2026-12-10T16:30 | MACD cross · 1h | buy | SQQQ | 5.34 | — | entry signal |
| 2026-12-10T16:30 | MACD cross · 1h | sell | QQQ | 3.36 | -0.02 | exit signal |
| 2026-12-10T16:25 | Agent | sell | LABU | 14.72 | -0.27 | selected signal exited |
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

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-12 17:20:05.000132+00:00 -> 2026-12-10 17:30:05.000132+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
