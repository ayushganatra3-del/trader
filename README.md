# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-03T14:35:05.000150+00:00 · 82902 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £76.18 (-23.82%)

Closed trades 275, win rate 36.7%, fees £7.34, max drawdown -26.28%.

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | 2026-12-03 | SHMD 12%, KYMR 12%, PLTR 12%, COHR 12%, ET 12%, BH 12%, HOOD 12%, TEAM 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: The read operation timed out |

### Market regime (QQQ, 2026-12-02)

**Correction** since 2026-11-13 · level correction · 4 distribution days in 25 sessions · timing exposure 0% · VXN 26.46 · VIX 18.38 · last follow-through day 2026-11-11

Best bullish scores: TSLA 7.0, PLTR 6.4, AMZN 6.2, LABU 5.3, IWM 4.0, META 3.7

### AI bees (Jev: typesafe/jev-1.13)

Today: 11460 decisions in 2232 calls, $0.1596 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-03T14:35 | 4 / 7 / 19 | AMD 21% |  |
| Breezy | 2026-12-03T14:35 | 0 / 23 / 7 | cash |  |
| Boozy | 2026-12-03T14:35 | 4 / 25 / 1 | COIN 58% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| CCI reversion | IWM | 3.76 | +1.70% | 11 |
| CCI reversion | TNA | 3.50 | +7.76% | 12 |
| Stochastic reversion | LABU | 3.33 | +13.59% | 8 |
| Triple EMA stack | LABU | 3.27 | +11.89% | 9 |
| Williams %R | TNA | 3.13 | +6.80% | 15 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 119.91 | 19.91 | 29 | 62.1 | 24.69 | 3.64 | -6.78 | 26 |
| 2 | Copy: Warren Buffett (BRK-B) | copy | 116.67 | 16.67 | 0 | — | 14.76 | 4.92 | -4.89 | 1 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 107.13 | 7.13 | 43 | 41.9 | 3.29 | 0.73 | -9.11 | 28 |
| 4 | Copy: Insider buying | copy | 104.09 | 4.09 | 70 | 45.7 | 11.06 | 1.70 | -16.77 | 64 |
| 5 | Daily: SMA 20/50 cross · AAPL | daily | 103.75 | 3.75 | 0 | — | 3.80 | 1.10 | -6.60 | 0 |
| 6 | Copy: Hedge-fund gurus (GURU) | copy | 100.34 | 0.34 | 0 | — | 1.56 | 0.46 | -12.24 | 1 |
| 7 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 8 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 9 | Gap and go | momentum | 99.04 | -0.96 | 253 | 32.0 | 4.32 | 1.46 | -4.78 | 208 |
| 10 | Agent (rotation) | meta | 98.24 | -1.76 | 269 | 33.8 | 6.30 | 2.06 | -4.98 | 184 |
| 11 | Hold SPY | benchmark | 97.41 | -2.59 | 0 | — | -4.67 | -1.12 | -11.71 | 1 |
| 12 | Three white soldiers · 1h | momentum | 96.57 | -3.42 | 28 | 25.0 | -1.72 | -1.18 | -6.05 | 24 |
| 13 | Day trade: Stocks in Play ORB | daytrade | 95.21 | -4.79 | 185 | 33.5 | -1.56 | -1.58 | -4.17 | 47 |
| 14 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -6.30 | -4.25 | -7.38 | 1 |
| 15 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 94.80 | -5.20 | 47 | 25.5 | -6.68 | -0.81 | -20.12 | 43 |
| 16 | Copy: Congress Democrats (NANC) | copy | 93.88 | -6.12 | 0 | — | -8.56 | -1.73 | -17.03 | 1 |
| 17 | Opening range 30m | breakout | 90.14 | -9.86 | 528 | 36.4 | -1.49 | -0.36 | -10.44 | 524 |
| 18 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 89.24 | -10.76 | 30 | 16.7 | -10.77 | -7.71 | -10.91 | 21 |
| 19 | Trend pullback · 1h | trend | 88.61 | -11.39 | 126 | 23.0 | -4.31 | -3.36 | -5.90 | 19 |
| 20 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -18.12 | -4.26 | -20.94 | 1 |
| 21 | Max aggression: 5-day momentum | meta | 85.53 | -14.46 | 29 | 41.4 | -40.62 | -1.48 | -67.33 | 20 |
| 22 | Daily: Bullish score | daily | 83.57 | -16.43 | 22 | 18.2 | -17.78 | -4.03 | -19.02 | 17 |
| 23 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -16.70 | -1.14 | -26.65 | 5 |
| 24 | VWAP reversion · 1h | reversion | 82.21 | -17.79 | 196 | 40.3 | -17.66 | -3.48 | -20.11 | 148 |
| 25 | Squeeze breakout · 1h | breakout | 81.20 | -18.80 | 89 | 19.1 | -15.68 | -5.86 | -16.63 | 62 |
| 26 | Opening range 15m | breakout | 80.21 | -19.79 | 696 | 33.2 | -13.27 | -3.50 | -19.39 | 682 |
| 27 | Parabolic SAR · 1h | trend | 78.36 | -21.64 | 239 | 30.5 | -26.15 | -6.09 | -28.20 | 181 |
| 28 | Agent (aggressive) | meta | 78.22 | -21.78 | 126 | 35.7 | -10.40 | -2.70 | -13.73 | 90 |
| 29 | Volume breakout · 1h | breakout | 77.84 | -22.16 | 209 | 33.5 | -18.96 | -8.20 | -20.42 | 61 |
| 30 | Max aggression: 1-day momentum | meta | 77.04 | -22.95 | 37 | 29.7 | -48.72 | -2.71 | -63.62 | 36 |
| 31 | Copy: Cathie Wood (ARKK) | copy | 76.30 | -23.70 | 3 | 0.0 | -17.71 | -1.91 | -33.66 | 1 |
| 32 | Agent | meta | 76.18 | -23.82 | 275 | 36.7 | -24.40 | -5.29 | -26.51 | 207 |
| 33 | Keltner breakout · 1h | breakout | 74.95 | -25.05 | 158 | 24.1 | -22.47 | -5.54 | -23.86 | 140 |
| 34 | Connors RSI(2) · 1h | reversion | 74.51 | -25.49 | 264 | 39.0 | -15.47 | -6.90 | -15.69 | 65 |
| 35 | Donchian 55/20 · 1h | breakout | 74.07 | -25.93 | 101 | 11.9 | -26.83 | -6.86 | -27.52 | 76 |
| 36 | ADX DI cross · 1h | trend | 73.84 | -26.16 | 282 | 20.2 | -35.23 | -6.24 | -38.01 | 279 |
| 37 | Daily: Momentum burst | daily | 73.43 | -26.57 | 32 | 18.8 | -29.36 | -3.87 | -35.32 | 27 |
| 38 | Ichimoku · 1h | trend | 73.14 | -26.86 | 127 | 15.0 | -26.18 | -6.45 | -26.48 | 95 |
| 39 | Supertrend · 1h | trend | 69.20 | -30.80 | 230 | 18.3 | -36.52 | -6.52 | -39.16 | 209 |
| 40 | Bollinger breakout · 1h | breakout | 66.93 | -33.07 | 232 | 24.1 | -31.86 | -8.11 | -32.61 | 193 |
| 41 | OBV trend · 1h | momentum | 66.16 | -33.84 | 352 | 19.0 | -37.56 | -9.43 | -38.29 | 211 |
| 42 | RSI momentum · 1h | momentum | 65.58 | -34.42 | 213 | 15.5 | -39.49 | -8.34 | -40.04 | 190 |
| 43 | Stochastic reversion · 1h | reversion | 64.73 | -35.27 | 450 | 39.1 | -36.77 | -3.92 | -42.44 | 427 |
| 44 | EMA 20/50 cross · 1h | trend | 63.88 | -36.12 | 145 | 9.7 | -35.50 | -9.88 | -35.74 | 117 |
| 45 | Donchian 20/10 · 1h | breakout | 63.81 | -36.19 | 198 | 16.2 | -35.85 | -7.50 | -39.47 | 187 |
| 46 | Triple EMA stack · 1h | trend | 63.67 | -36.33 | 187 | 14.4 | -37.57 | -9.05 | -38.30 | 149 |
| 47 | ROC + volume · 1h | momentum | 63.36 | -36.64 | 506 | 27.3 | -34.18 | -6.19 | -36.55 | 312 |
| 48 | Hold BTC ⏸ | benchmark | 62.98 | -37.02 | 4 | 0.0 | -37.55 | -6.19 | -41.40 | 1 |
| 49 | MACD zero-line · 1h ⏸ | trend | 62.82 | -37.18 | 222 | 20.7 | -35.09 | -8.34 | -36.14 | 191 |
| 50 | Heikin-Ashi · 1h | trend | 61.56 | -38.44 | 618 | 24.1 | -43.56 | -7.98 | -44.76 | 605 |
| 51 | EMA 9/21 cross · 1h | trend | 60.63 | -39.37 | 330 | 12.4 | -42.26 | -8.72 | -45.54 | 300 |
| 52 | MFI reversion · 1h | reversion | 59.23 | -40.77 | 583 | 32.4 | -38.96 | -5.56 | -38.97 | 190 |
| 53 | MACD cross · 1h | trend | 56.80 | -43.20 | 534 | 22.5 | -52.38 | -9.49 | -53.55 | 493 |
| 54 | Agent (ML meta-label) | meta | 55.57 | -44.43 | 2129 | 25.8 | -27.88 | -3.58 | -32.84 | 259 |
| 55 | CCI reversion · 1h | reversion | 54.47 | -45.53 | 501 | 39.3 | -48.48 | -7.50 | -53.07 | 492 |
| 56 | VWAP momentum · 1h | momentum | 51.21 | -48.79 | 1206 | 22.6 | -58.23 | -11.59 | -58.33 | 1157 |
| 57 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -55.93 | -9.13 | -58.21 | 699 |
| 58 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -57.07 | -9.53 | -58.69 | 578 |
| 59 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.89 | -38.90 | -98.89 | 5308 |
| 60 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -82.06 | -29.33 | -82.23 | 1375 |
| 61 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.12 | -38.40 | -93.18 | 2331 |
| 62 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -89.40 | -27.35 | -89.75 | 1851 |
| 63 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -88.83 | -28.85 | -89.06 | 2180 |
| 64 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -86.04 | -23.44 | -86.08 | 1826 |
| 65 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.84 | -41.69 | -97.90 | 3324 |
| 66 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.94 | -40.07 | -95.96 | 3271 |
| 67 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.26 | -31.57 | -92.29 | 2121 |
| 68 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -79.04 | -28.36 | -79.07 | 1511 |
| 69 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.72 | -56.23 | -99.73 | 6175 |
| 70 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -91.90 | -31.17 | -92.09 | 2438 |
| 71 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.61 | -32.66 | -93.61 | 3044 |
| 72 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.78 | -59.23 | -99.79 | 5934 |
| 73 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.40 | -37.44 | -92.55 | 2165 |
| 74 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -48.90 | -18.00 | -48.90 | 658 |
| 75 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -75.81 | -20.25 | -76.29 | 1584 |
| 76 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.93 | -43.50 | -96.94 | 3149 |
| 77 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.12 | -58.05 | -99.14 | 5040 |
| 78 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 79 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -67.58 | -21.22 | -67.60 | 1180 |
| 80 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.68 | -37.15 | -93.83 | 2619 |
| 81 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -39.27 | -4.69 | -43.93 | 440 |
| 82 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -42.84 | -5.40 | -50.76 | 278 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -80.71 | -26.66 | -81.05 | 1594 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.74 | -66.66 | -99.74 | 6349 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -91.94 | -31.17 | -92.05 | 2471 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -85.00 | -20.08 | -85.29 | 1990 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -92.12 | -32.90 | -92.23 | 2126 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.26 | -47.47 | -98.29 | 3979 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -89.18 | -40.48 | -89.46 | 2152 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -65.28 | -25.84 | -65.41 | 750 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -69.30 | -22.11 | -69.47 | 1134 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -85.89 | -19.62 | -86.46 | 1822 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.16 | -50.05 | -98.19 | 4328 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.92 | -87.23 | -99.92 | 8108 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -43.69 | -5.92 | -52.53 | 305 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-03T14:35 | Max aggression: 5-day momentum | buy | SOXL | 85.58 | — | entry |
| 2026-12-03T14:35 | Agent (rotation) | sell | UPRO | 8.03 | -0.13 | selected signal exited |
| 2026-12-03T14:35 | Agent (rotation) | sell | SPY | 8.12 | -0.03 | selected signal exited |
| 2026-12-03T14:35 | Day trade: ORB 5m · TQQQ/SQQQ | buy | TQQQ | 94.85 | — | entry |
| 2026-12-03T14:35 | Agent (ML meta-label) | buy | ETH-USD | 13.70 | — | entry |
| 2026-12-03T14:35 | Daily: Bullish score | buy | PLTR | 20.90 | — | entry |
| 2026-12-03T14:35 | Daily: Bullish score | buy | AMZN | 20.90 | — | entry |
| 2026-12-03T14:35 | Daily: Momentum burst | buy | LABU | 18.36 | — | entry |
| 2026-12-03T14:35 | MFI reversion · 1h | buy | XRP-USD | 8.48 | — | rebalance up |
| 2026-12-03T14:35 | MFI reversion · 1h | buy | MSTR | 11.86 | — | entry |
| 2026-12-03T14:35 | MFI reversion · 1h | sell | BITX | 9.93 | -2.34 | stop-loss |
| 2026-12-03T14:35 | MFI reversion · 1h | sell | AMZN | 9.04 | -0.16 | target is flat |
| 2026-12-03T14:35 | MFI reversion · 1h | sell | AAPL | 5.06 | -0.05 | target is flat |
| 2026-12-03T14:35 | CCI reversion · 1h | buy | SQQQ | 4.12 | — | rebalance up |
| 2026-12-03T14:35 | CCI reversion · 1h | buy | MSFT | 8.22 | — | rebalance up |
| 2026-12-03T14:35 | CCI reversion · 1h | buy | AAPL | 4.46 | — | rebalance up |
| 2026-12-03T14:35 | VWAP reversion · 1h | buy | AMZN | 20.56 | — | entry |
| 2026-12-03T14:35 | Bollinger reversion · 1h | sell | MSFT | 13.07 | -0.16 | Kill switch: down 50% from peak |
| 2026-12-03T14:35 | Three white soldiers · 1h | sell | UPRO | 19.92 | 1.32 | target is flat |
| 2026-12-03T14:35 | Three white soldiers · 1h | sell | SPY | 24.29 | 0.62 | target is flat |
| 2026-12-03T14:35 | Volume breakout · 1h | buy | TSLA | 19.47 | — | entry |
| 2026-12-03T14:35 | Volume breakout · 1h | buy | PLTR | 19.47 | — | entry |
| 2026-12-03T14:35 | Volume breakout · 1h | sell | IWM | 19.49 | -0.18 | target is flat |
| 2026-12-03T14:35 | Keltner breakout · 1h | buy | TSLA | 4.90 | — | rebalance up |
| 2026-12-03T14:35 | Keltner breakout · 1h | buy | TQQQ | 8.27 | — | rebalance up |
| 2026-12-03T14:35 | Keltner breakout · 1h | buy | QQQ | 4.96 | — | rebalance up |
| 2026-12-03T14:35 | Keltner breakout · 1h | buy | PLTR | 4.66 | — | rebalance up |
| 2026-12-03T14:35 | Keltner breakout · 1h | buy | LABU | 4.57 | — | rebalance up |
| 2026-12-03T14:35 | Keltner breakout · 1h | buy | AMD | 7.30 | — | rebalance up |
| 2026-12-03T14:35 | Keltner breakout · 1h | sell | UPRO | 7.38 | -0.16 | stop-loss |
| 2026-12-03T14:35 | Keltner breakout · 1h | sell | TNA | 7.50 | 0.28 | stop-loss |
| 2026-12-03T14:35 | Keltner breakout · 1h | sell | META | 7.44 | 0.08 | stop-loss |
| 2026-12-03T14:35 | Keltner breakout · 1h | sell | IWM | 7.49 | 0.14 | stop-loss |
| 2026-12-03T14:35 | Bollinger breakout · 1h | buy | TSLA | 6.82 | — | rebalance up |
| 2026-12-03T14:35 | Bollinger breakout · 1h | buy | PLTR | 10.29 | — | rebalance up |
| 2026-12-03T14:35 | Bollinger breakout · 1h | buy | LABU | 10.14 | — | rebalance up |
| 2026-12-03T14:35 | Bollinger breakout · 1h | sell | TNA | 6.34 | 0.23 | stop-loss |
| 2026-12-03T14:35 | Bollinger breakout · 1h | sell | MSTR | 8.47 | -1.47 | stop-loss |
| 2026-12-03T14:35 | Bollinger breakout · 1h | sell | META | 9.70 | 0.01 | stop-loss |
| 2026-12-03T14:35 | Bollinger breakout · 1h | sell | IWM | 9.76 | 0.09 | stop-loss |

## Data problems on the last tick

- AXIA: yfinance: $AXIA: possibly delisted; no price data found  (5m 2026-10-05 14:35:05.000150+00:00 -> 2026-12-03 14:45:05.000150+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
