# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-24T15:15:05.000185+00:00 · 111679 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £76.79 (-23.21%)

Closed trades 371, win rate 40.4%, fees £9.14, max drawdown -26.28%.

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | 2026-12-23 | NNI 12%, KOD 12%, KNOP 12%, FLG 12%, RBCAA 12%, PROK 12%, PRLD 12%, HOOD 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: <urlopen error timed out> |

### Market regime (QQQ, 2026-12-23)

**Correction** since 2026-11-13 · level correction · 1 distribution days in 25 sessions · timing exposure 0% · VXN 21.07 · VIX 15.68 · last follow-through day 2026-11-11

Best bullish scores: AMZN 6.5, TSLA 6.2, PLTR 5.9, QQQ 5.6, META 5.2, AMD 4.5

### AI bees (Jev: typesafe/jev-1.13)

Today: 16911 decisions in 2712 calls, $0.2261 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-24T15:15 | 7 / 20 / 4 | NANC 20%, BTC-USD 16%, ETH-USD 14% |  |
| Breezy | 2026-12-24T15:15 | 0 / 27 / 4 | cash |  |
| Boozy | 2026-12-24T15:15 | 6 / 24 / 1 | COIN 75% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| CCI reversion | SOXL | 3.82 | +18.38% | 14 |
| CCI reversion | AMZN | 2.71 | +2.19% | 10 |
| Z-score reversion | ETHU | 2.43 | +5.82% | 6 |
| RSI(14) reversion | BITX | 2.25 | +7.92% | 4 |
| RSI(14) reversion | ETHU | 2.25 | +6.09% | 4 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Copy: Warren Buffett (BRK-B) | copy | 120.64 | 20.64 | 0 | — | 7.86 | 2.71 | -7.50 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 113.47 | 13.47 | 54 | 42.6 | 8.72 | 1.91 | -9.11 | 22 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 106.70 | 6.70 | 40 | 55.0 | 2.74 | 0.58 | -20.87 | 27 |
| 4 | Gap and go | momentum | 106.40 | 6.40 | 312 | 35.9 | 16.24 | 4.27 | -4.07 | 221 |
| 5 | Copy: Insider buying | copy | 103.66 | 3.66 | 91 | 45.1 | 18.24 | 2.46 | -13.58 | 70 |
| 6 | Daily: SMA 20/50 cross · AAPL | daily | 103.16 | 3.16 | 1 | 100.0 | -2.13 | -0.40 | -10.18 | 0 |
| 7 | Copy: Hedge-fund gurus (GURU) | copy | 101.51 | 1.51 | 0 | — | 0.60 | 0.27 | -11.91 | 1 |
| 8 | Three white soldiers · 1h | momentum | 100.54 | 0.54 | 39 | 28.2 | 4.86 | 1.25 | -3.51 | 22 |
| 9 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 10 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 11 | Hold SPY | benchmark | 99.64 | -0.36 | 0 | — | -2.98 | -0.49 | -10.89 | 1 |
| 12 | Agent (rotation) | meta | 98.05 | -1.95 | 398 | 35.9 | 0.40 | 0.21 | -9.40 | 249 |
| 13 | Day trade: Stocks in Play ORB | daytrade | 97.15 | -2.85 | 248 | 35.5 | -4.29 | -3.45 | -7.14 | 39 |
| 14 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 96.11 | -3.89 | 62 | 27.4 | -7.86 | -0.90 | -27.00 | 43 |
| 15 | Copy: Congress Democrats (NANC) | copy | 95.48 | -4.52 | 0 | — | -4.66 | -0.77 | -14.03 | 1 |
| 16 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -2.40 | -2.59 | -3.80 | 1 |
| 17 | Squeeze breakout · 1h | breakout | 88.56 | -11.45 | 110 | 24.5 | -1.99 | -0.41 | -12.40 | 61 |
| 18 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 87.43 | -12.57 | 36 | 16.7 | -7.75 | -6.89 | -7.82 | 16 |
| 19 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -7.09 | -2.55 | -11.12 | 1 |
| 20 | Opening range 30m | breakout | 85.16 | -14.84 | 680 | 36.5 | -5.85 | -1.59 | -10.29 | 503 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -13.21 | -0.88 | -26.65 | 3 |
| 22 | Agent (aggressive) | meta | 81.79 | -18.21 | 174 | 42.0 | -6.12 | -1.58 | -11.99 | 87 |
| 23 | Trend pullback · 1h | trend | 81.11 | -18.89 | 158 | 22.2 | -11.59 | -4.16 | -14.50 | 44 |
| 24 | Daily: Bullish score | daily | 80.89 | -19.11 | 28 | 21.4 | -9.76 | -2.39 | -15.17 | 18 |
| 25 | Copy: Cathie Wood (ARKK) | copy | 80.16 | -19.84 | 3 | 0.0 | -5.40 | -0.36 | -27.46 | 1 |
| 26 | Parabolic SAR · 1h | trend | 77.44 | -22.56 | 305 | 29.5 | -25.24 | -4.09 | -33.35 | 203 |
| 27 | Agent | meta | 76.79 | -23.21 | 371 | 40.4 | -19.24 | -4.00 | -23.75 | 198 |
| 28 | Opening range 15m | breakout | 74.56 | -25.43 | 880 | 34.3 | -14.85 | -3.91 | -18.78 | 653 |
| 29 | VWAP reversion · 1h | reversion | 72.88 | -27.12 | 247 | 40.5 | -21.54 | -3.80 | -22.82 | 124 |
| 30 | Keltner breakout · 1h | breakout | 72.33 | -27.67 | 212 | 28.8 | -27.13 | -5.65 | -32.05 | 154 |
| 31 | Volume breakout · 1h | breakout | 71.99 | -28.01 | 279 | 35.1 | -15.93 | -6.16 | -16.54 | 62 |
| 32 | ADX DI cross · 1h | trend | 71.00 | -29.00 | 372 | 21.8 | -28.95 | -4.40 | -35.67 | 301 |
| 33 | Ichimoku · 1h | trend | 70.83 | -29.17 | 150 | 16.0 | -19.84 | -4.36 | -23.96 | 100 |
| 34 | Bollinger breakout · 1h | breakout | 70.72 | -29.28 | 296 | 29.1 | -23.82 | -4.28 | -33.98 | 195 |
| 35 | Daily: Momentum burst | daily | 69.48 | -30.52 | 51 | 31.4 | -29.28 | -3.59 | -37.58 | 34 |
| 36 | Connors RSI(2) · 1h | reversion | 69.47 | -30.53 | 333 | 40.5 | -14.15 | -6.73 | -15.37 | 96 |
| 37 | Max aggression: 1-day momentum | meta | 68.90 | -31.10 | 49 | 30.6 | -16.30 | -0.09 | -55.29 | 35 |
| 38 | Donchian 55/20 · 1h | breakout | 68.54 | -31.46 | 133 | 13.5 | -26.12 | -6.19 | -28.55 | 92 |
| 39 | Supertrend · 1h | trend | 67.62 | -32.38 | 298 | 24.8 | -27.15 | -4.20 | -33.49 | 206 |
| 40 | RSI momentum · 1h | momentum | 66.66 | -33.34 | 270 | 18.9 | -26.72 | -4.64 | -34.56 | 187 |
| 41 | Donchian 20/10 · 1h | breakout | 65.92 | -34.08 | 259 | 23.6 | -27.23 | -4.67 | -34.70 | 181 |
| 42 | MACD zero-line · 1h | trend | 65.23 | -34.77 | 276 | 27.2 | -23.68 | -4.63 | -28.13 | 174 |
| 43 | Max aggression: 5-day momentum | meta | 64.52 | -35.48 | 38 | 34.2 | -51.49 | -1.69 | -67.08 | 24 |
| 44 | Hold BTC | benchmark | 64.04 | -35.96 | 7 | 14.3 | -39.03 | -3.76 | -49.74 | 1 |
| 45 | Stochastic reversion · 1h | reversion | 62.92 | -37.08 | 631 | 39.6 | -34.01 | -3.25 | -40.51 | 435 |
| 46 | EMA 20/50 cross · 1h | trend | 62.14 | -37.86 | 185 | 10.8 | -23.75 | -4.85 | -28.22 | 115 |
| 47 | Heikin-Ashi · 1h | trend | 61.96 | -38.04 | 792 | 26.0 | -34.13 | -4.90 | -39.48 | 615 |
| 48 | ROC + volume · 1h | momentum | 61.95 | -38.05 | 644 | 29.8 | -30.28 | -4.36 | -40.43 | 322 |
| 49 | Triple EMA stack · 1h | trend | 59.09 | -40.91 | 251 | 15.1 | -26.26 | -4.90 | -31.26 | 158 |
| 50 | EMA 9/21 cross · 1h | trend | 58.05 | -41.95 | 407 | 15.2 | -26.99 | -4.46 | -34.54 | 276 |
| 51 | OBV trend · 1h | momentum | 56.35 | -43.65 | 481 | 20.6 | -38.55 | -7.74 | -41.21 | 226 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -55.98 | -7.80 | -60.15 | 643 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -54.92 | -8.39 | -57.14 | 589 |
| 54 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.87 | -33.13 | -98.91 | 5395 |
| 55 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -82.58 | -23.50 | -83.31 | 1351 |
| 56 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -91.63 | -35.23 | -91.81 | 2239 |
| 57 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -88.65 | -22.84 | -89.04 | 1804 |
| 58 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -88.11 | -26.42 | -88.33 | 2146 |
| 59 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -82.51 | -22.57 | -82.70 | 1761 |
| 60 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.24 | -35.99 | -97.30 | 3234 |
| 61 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.42 | -37.78 | -95.50 | 3229 |
| 62 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -91.71 | -31.50 | -91.88 | 2240 |
| 63 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -76.26 | -26.10 | -76.35 | 1481 |
| 64 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.71 | -48.96 | -99.71 | 6009 |
| 65 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -44.97 | -5.78 | -52.88 | 479 |
| 66 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -90.38 | -26.32 | -90.51 | 2389 |
| 67 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.41 | -33.38 | -93.42 | 2942 |
| 68 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.73 | -52.87 | -99.73 | 5730 |
| 69 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -91.55 | -32.20 | -91.66 | 2096 |
| 70 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -53.67 | -23.00 | -53.70 | 667 |
| 71 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -83.60 | -23.73 | -84.13 | 1919 |
| 72 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -55.47 | -8.99 | -59.51 | 1149 |
| 73 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -95.90 | -42.94 | -95.96 | 3076 |
| 74 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -32.75 | -3.59 | -34.59 | 197 |
| 75 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -41.39 | -5.35 | -48.64 | 479 |
| 76 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.15 | -50.17 | -99.15 | 4897 |
| 77 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 78 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -67.27 | -18.31 | -67.82 | 1242 |
| 79 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.10 | -33.49 | -93.20 | 2642 |
| 80 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -35.04 | -3.68 | -40.87 | 413 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -36.58 | -3.79 | -42.49 | 247 |
| 82 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -80.97 | -26.23 | -81.54 | 1585 |
| 83 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.72 | -54.13 | -99.72 | 6171 |
| 84 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.37 | -27.63 | -92.40 | 2404 |
| 85 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.25 | -22.15 | -86.29 | 1899 |
| 86 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.57 | -27.71 | -91.64 | 2082 |
| 87 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.35 | -44.88 | -98.35 | 3899 |
| 88 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.67 | -39.27 | -90.73 | 2239 |
| 89 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -64.37 | -22.97 | -65.28 | 825 |
| 90 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -61.41 | -15.11 | -63.15 | 1107 |
| 91 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.57 | -16.49 | -86.63 | 1804 |
| 92 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.23 | -43.26 | -98.23 | 4251 |
| 93 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.90 | -96.44 | -99.90 | 7819 |
| 94 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 95 | MFI reversion · 1h ⛔ | reversion | 49.66 | -50.34 | 717 | 32.2 | -30.50 | -3.92 | -41.91 | 184 |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -40.78 | -5.13 | -45.65 | 257 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-24T15:15 | Trend pullback · 1h | buy | TSLA | 6.99 | — | rebalance up |
| 2026-12-24T15:15 | Trend pullback · 1h | buy | QQQ | 6.93 | — | rebalance up |
| 2026-12-24T15:15 | Trend pullback · 1h | buy | PLTR | 7.04 | — | rebalance up |
| 2026-12-24T15:15 | Trend pullback · 1h | buy | AMD | 8.77 | — | rebalance up |
| 2026-12-24T15:15 | Trend pullback · 1h | sell | SOL-USD | 13.78 | 0.57 | take-profit |
| 2026-12-24T15:15 | Trend pullback · 1h | sell | DOGE-USD | 13.60 | 0.12 | take-profit |
| 2026-12-24T15:15 | Opening range 30m | buy | TQQQ | 7.08 | — | entry signal |
| 2026-12-24T15:15 | Opening range 30m | buy | TNA | 7.10 | — | entry |
| 2026-12-24T15:15 | Opening range 30m | buy | TECL | 7.10 | — | entry signal |
| 2026-12-24T15:15 | Opening range 30m | buy | QQQ | 7.10 | — | entry signal |
| 2026-12-24T15:15 | Opening range 30m | buy | IWM | 7.10 | — | entry |
| 2026-12-24T15:15 | Opening range 30m | sell | UPRO | 4.96 | 0.00 | rebalance down |
| 2026-12-24T15:15 | Opening range 30m | sell | SPY | 4.95 | -0.00 | rebalance down |
| 2026-12-24T15:15 | Opening range 30m | sell | MSTR | 5.13 | 0.08 | rebalance down |
| 2026-12-24T15:15 | Opening range 30m | sell | ETHU | 5.24 | 0.12 | rebalance down |
| 2026-12-24T15:15 | Opening range 30m | sell | COIN | 5.06 | 0.05 | rebalance down |
| 2026-12-24T15:15 | Opening range 30m | sell | BITX | 5.21 | 0.11 | rebalance down |
| 2026-12-24T15:15 | Opening range 30m | sell | AAPL | 4.94 | -0.00 | rebalance down |
| 2026-12-24T15:05 | Agent (rotation) | buy | COIN | 8.09 | — | entry |
| 2026-12-24T15:05 | Trend pullback · 1h | buy | DOGE-USD | 11.32 | — | rebalance up |
| 2026-12-24T15:05 | Trend pullback · 1h | sell | ETH-USD | 13.68 | 0.46 | take-profit |
| 2026-12-24T15:05 | Opening range 30m | buy | UPRO | 12.04 | — | entry signal |
| 2026-12-24T15:05 | Opening range 30m | buy | SPY | 12.04 | — | entry signal |
| 2026-12-24T15:05 | Opening range 30m | buy | MSTR | 12.04 | — | entry signal |
| 2026-12-24T15:05 | Opening range 30m | buy | ETHU | 12.04 | — | entry signal |
| 2026-12-24T15:05 | Opening range 30m | buy | COIN | 12.04 | — | entry signal |
| 2026-12-24T15:05 | Opening range 30m | buy | BITX | 12.04 | — | entry signal |
| 2026-12-24T15:05 | Opening range 30m | buy | AAPL | 12.04 | — | entry signal |
| 2026-12-24T15:05 | Gap and go | buy | COIN | 25.64 | — | entry signal |
| 2026-12-24T15:00 | Volume breakout · 1h | buy | XRP-USD | 17.89 | — | entry signal |
| 2026-12-24T15:00 | Volume breakout · 1h | buy | BTC-USD | 17.89 | — | entry signal |
| 2026-12-24T15:00 | Donchian 55/20 · 1h | buy | XRP-USD | 6.84 | — | entry signal |
| 2026-12-24T15:00 | ROC + volume · 1h | buy | SOL-USD | 3.89 | — | entry signal |
| 2026-12-24T15:00 | Trend pullback · 1h | buy | DOGE-USD | 2.16 | — | entry |
| 2026-12-24T15:00 | Trend pullback · 1h | buy | AMD | 11.54 | — | entry |
| 2026-12-24T15:00 | Trend pullback · 1h | sell | BTC-USD | 13.70 | 0.47 | take-profit |
| 2026-12-24T14:55 | Opening range 15m | buy | TQQQ | 7.37 | — | entry signal |
| 2026-12-24T14:55 | Opening range 15m | buy | SOXL | 7.38 | — | entry signal |
| 2026-12-24T14:55 | Opening range 15m | buy | QQQ | 7.38 | — | entry signal |
| 2026-12-24T14:55 | Opening range 15m | buy | PLTR | 7.38 | — | entry signal |

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
