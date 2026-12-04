# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-04T00:35:05.000138+00:00 · 83415 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £76.65 (-23.35%)

Closed trades 285, win rate 36.8%, fees £7.53, max drawdown -26.28%.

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
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: <urlopen error timed out> |

### Market regime (QQQ, 2026-12-03)

**Correction** since 2026-11-13 · level correction · 4 distribution days in 25 sessions · timing exposure 0% · VXN 26.46 · VIX 18.46 · last follow-through day 2026-11-11

Best bullish scores: TSLA 6.6, LABU 5.5, PLTR 5.0, AMZN 4.5, IWM 4.0, AMD 3.6

### AI bees (Jev: typesafe/jev-1.13)

Today: 525 decisions in 105 calls, $0.0074 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-04T00:35 | 2 / 2 / 1 | cash |  |
| Breezy | 2026-12-04T00:35 | 0 / 5 / 0 | cash |  |
| Boozy | 2026-12-04T00:35 | 2 / 3 / 0 | SOL-USD 54% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| CCI reversion | TNA | 3.62 | +9.11% | 13 |
| CCI reversion | IWM | 3.57 | +2.06% | 12 |
| Stochastic reversion | LABU | 3.50 | +15.73% | 8 |
| Stochastic reversion | TNA | 3.49 | +11.81% | 12 |
| Williams %R | IWM | 3.33 | +1.90% | 13 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 120.97 | 20.97 | 30 | 63.3 | 24.68 | 3.64 | -7.40 | 26 |
| 2 | Copy: Warren Buffett (BRK-B) | copy | 116.32 | 16.32 | 0 | — | 13.92 | 4.64 | -4.89 | 1 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 107.52 | 7.52 | 44 | 43.2 | 2.19 | 0.54 | -9.11 | 28 |
| 4 | Copy: Insider buying | copy | 104.54 | 4.54 | 71 | 46.5 | 11.90 | 1.81 | -16.77 | 64 |
| 5 | Daily: SMA 20/50 cross · AAPL | daily | 103.66 | 3.66 | 0 | — | 3.13 | 0.93 | -6.60 | 0 |
| 6 | Gap and go | momentum | 100.43 | 0.43 | 255 | 32.2 | 7.11 | 2.32 | -4.07 | 206 |
| 7 | Copy: Hedge-fund gurus (GURU) | copy | 100.24 | 0.24 | 0 | — | 1.47 | 0.44 | -12.24 | 1 |
| 8 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 9 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 10 | Agent (rotation) | meta | 98.20 | -1.80 | 288 | 34.7 | 5.80 | 1.90 | -4.98 | 203 |
| 11 | Hold SPY | benchmark | 98.10 | -1.90 | 0 | — | -4.37 | -1.04 | -11.71 | 1 |
| 12 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 96.95 | -3.05 | 48 | 27.1 | -4.53 | -0.47 | -20.12 | 43 |
| 13 | Three white soldiers · 1h | momentum | 96.52 | -3.48 | 31 | 25.8 | -1.77 | -1.22 | -6.05 | 26 |
| 14 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -6.07 | -4.20 | -7.38 | 1 |
| 15 | Day trade: Stocks in Play ORB | daytrade | 94.97 | -5.04 | 190 | 33.2 | -2.21 | -2.23 | -4.79 | 51 |
| 16 | Copy: Congress Democrats (NANC) | copy | 94.41 | -5.59 | 0 | — | -8.58 | -1.74 | -17.03 | 1 |
| 17 | Max aggression: 5-day momentum | meta | 93.04 | -6.96 | 29 | 41.4 | -37.55 | -1.22 | -67.33 | 20 |
| 18 | Opening range 30m | breakout | 90.16 | -9.84 | 547 | 36.4 | -0.81 | -0.15 | -10.32 | 534 |
| 19 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 89.24 | -10.76 | 30 | 16.7 | -10.14 | -7.31 | -10.76 | 20 |
| 20 | Trend pullback · 1h | trend | 88.44 | -11.56 | 126 | 23.0 | -4.32 | -3.37 | -6.20 | 20 |
| 21 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -17.53 | -4.22 | -20.94 | 1 |
| 22 | Daily: Bullish score | daily | 83.90 | -16.10 | 22 | 18.2 | -17.57 | -4.15 | -19.02 | 17 |
| 23 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.18 | -0.99 | -26.65 | 5 |
| 24 | VWAP reversion · 1h | reversion | 82.17 | -17.83 | 197 | 40.1 | -17.70 | -3.49 | -20.11 | 148 |
| 25 | Squeeze breakout · 1h | breakout | 81.20 | -18.80 | 89 | 19.1 | -15.02 | -5.52 | -16.11 | 65 |
| 26 | Opening range 15m | breakout | 80.24 | -19.76 | 713 | 33.9 | -12.82 | -3.36 | -19.41 | 691 |
| 27 | Parabolic SAR · 1h | trend | 80.15 | -19.85 | 242 | 31.4 | -23.93 | -5.57 | -27.24 | 185 |
| 28 | Max aggression: 1-day momentum | meta | 79.88 | -20.11 | 37 | 29.7 | -47.18 | -2.53 | -63.62 | 35 |
| 29 | Agent (aggressive) | meta | 79.13 | -20.87 | 130 | 36.9 | -12.86 | -3.11 | -17.16 | 95 |
| 30 | Volume breakout · 1h | breakout | 78.00 | -22.00 | 220 | 35.0 | -18.00 | -7.78 | -20.33 | 62 |
| 31 | Agent | meta | 76.65 | -23.35 | 285 | 36.8 | -24.19 | -5.14 | -26.65 | 219 |
| 32 | Keltner breakout · 1h | breakout | 76.39 | -23.61 | 158 | 24.1 | -20.00 | -4.84 | -22.94 | 139 |
| 33 | Copy: Cathie Wood (ARKK) | copy | 76.05 | -23.95 | 3 | 0.0 | -18.37 | -2.03 | -33.66 | 1 |
| 34 | ADX DI cross · 1h | trend | 74.98 | -25.02 | 290 | 21.4 | -36.29 | -6.40 | -40.59 | 289 |
| 35 | Daily: Momentum burst | daily | 74.81 | -25.19 | 32 | 18.8 | -28.23 | -3.65 | -35.32 | 27 |
| 36 | Donchian 55/20 · 1h | breakout | 74.70 | -25.30 | 101 | 11.9 | -27.29 | -7.20 | -28.58 | 78 |
| 37 | Connors RSI(2) · 1h | reversion | 74.55 | -25.45 | 266 | 39.5 | -15.60 | -6.96 | -15.84 | 68 |
| 38 | Ichimoku · 1h | trend | 73.98 | -26.02 | 128 | 15.6 | -25.33 | -6.19 | -26.48 | 95 |
| 39 | Supertrend · 1h | trend | 70.09 | -29.91 | 235 | 19.1 | -34.70 | -6.20 | -38.37 | 210 |
| 40 | Bollinger breakout · 1h | breakout | 67.61 | -32.39 | 232 | 24.1 | -30.97 | -8.00 | -32.53 | 192 |
| 41 | OBV trend · 1h | momentum | 67.44 | -32.56 | 356 | 19.1 | -36.19 | -8.82 | -37.82 | 202 |
| 42 | RSI momentum · 1h | momentum | 66.72 | -33.28 | 214 | 15.4 | -38.94 | -8.17 | -40.57 | 187 |
| 43 | ROC + volume · 1h | momentum | 64.94 | -35.06 | 510 | 27.8 | -31.21 | -5.52 | -35.35 | 314 |
| 44 | Triple EMA stack · 1h | trend | 64.90 | -35.10 | 188 | 14.4 | -34.36 | -8.09 | -36.00 | 149 |
| 45 | Donchian 20/10 · 1h | breakout | 64.86 | -35.14 | 201 | 17.4 | -35.23 | -7.41 | -40.28 | 187 |
| 46 | EMA 20/50 cross · 1h | trend | 64.68 | -35.32 | 145 | 9.7 | -34.14 | -9.39 | -35.15 | 115 |
| 47 | Stochastic reversion · 1h | reversion | 64.16 | -35.84 | 457 | 39.2 | -38.16 | -4.05 | -42.88 | 429 |
| 48 | Hold BTC | benchmark | 63.16 | -36.84 | 4 | 0.0 | -37.50 | -5.94 | -41.40 | 1 |
| 49 | MACD zero-line · 1h | trend | 62.82 | -37.18 | 222 | 20.7 | -33.59 | -8.13 | -34.27 | 186 |
| 50 | EMA 9/21 cross · 1h | trend | 61.77 | -38.23 | 332 | 12.7 | -38.05 | -8.00 | -42.39 | 296 |
| 51 | Heikin-Ashi · 1h | trend | 60.16 | -39.84 | 631 | 23.9 | -44.47 | -7.97 | -45.10 | 605 |
| 52 | MFI reversion · 1h | reversion | 57.70 | -42.30 | 595 | 32.4 | -40.70 | -5.56 | -42.04 | 196 |
| 53 | MACD cross · 1h | trend | 56.52 | -43.48 | 543 | 22.5 | -51.19 | -9.30 | -52.54 | 486 |
| 54 | CCI reversion · 1h | reversion | 53.85 | -46.15 | 507 | 39.3 | -48.23 | -7.52 | -52.27 | 498 |
| 55 | Agent (ML meta-label) | meta | 52.52 | -47.48 | 2180 | 25.6 | -30.25 | -3.81 | -30.86 | 261 |
| 56 | VWAP momentum · 1h | momentum | 52.03 | -47.97 | 1222 | 23.0 | -57.58 | -11.49 | -58.64 | 1148 |
| 57 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -54.35 | -8.81 | -57.10 | 693 |
| 58 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -56.83 | -9.24 | -57.95 | 585 |
| 59 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.91 | -38.64 | -98.91 | 5340 |
| 60 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -82.26 | -29.58 | -82.38 | 1363 |
| 61 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.12 | -39.74 | -93.12 | 2337 |
| 62 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -89.79 | -28.27 | -89.88 | 1866 |
| 63 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.05 | -29.54 | -89.06 | 2195 |
| 64 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -86.18 | -23.80 | -86.18 | 1842 |
| 65 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.86 | -41.78 | -97.90 | 3341 |
| 66 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.98 | -40.91 | -95.99 | 3267 |
| 67 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.36 | -32.62 | -92.37 | 2163 |
| 68 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -78.41 | -27.09 | -78.78 | 1498 |
| 69 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.72 | -53.31 | -99.73 | 6200 |
| 70 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -91.92 | -31.35 | -92.00 | 2443 |
| 71 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.61 | -33.19 | -93.61 | 3025 |
| 72 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.78 | -58.32 | -99.79 | 5952 |
| 73 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.30 | -35.82 | -92.59 | 2175 |
| 74 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -48.67 | -17.84 | -48.67 | 650 |
| 75 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -76.17 | -20.90 | -76.17 | 1603 |
| 76 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.95 | -45.27 | -96.99 | 3157 |
| 77 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.12 | -54.42 | -99.13 | 5055 |
| 78 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 79 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -67.71 | -21.42 | -67.84 | 1177 |
| 80 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.69 | -37.34 | -93.82 | 2640 |
| 81 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -38.23 | -4.53 | -42.10 | 437 |
| 82 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -40.84 | -5.16 | -49.03 | 285 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -80.95 | -27.42 | -81.10 | 1600 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.74 | -61.04 | -99.74 | 6356 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.03 | -30.96 | -92.23 | 2480 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -85.26 | -19.85 | -85.74 | 2011 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.88 | -31.82 | -92.08 | 2138 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.25 | -45.45 | -98.28 | 3998 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -89.39 | -41.07 | -89.39 | 2177 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -65.62 | -26.68 | -65.69 | 757 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -69.35 | -22.06 | -69.66 | 1131 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -85.45 | -19.73 | -86.40 | 1805 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.17 | -47.25 | -98.18 | 4338 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.92 | -82.59 | -99.92 | 8101 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -45.98 | -6.28 | -53.79 | 302 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-04T00:35 | Agent (ML meta-label) | buy | BTC-USD | 13.14 | — | entry |
| 2026-12-04T00:30 | Agent (ML meta-label) | sell | XRP-USD | 7.57 | 0.08 | selected signal exited |
| 2026-12-04T00:30 | Agent (ML meta-label) | sell | DOGE-USD | 7.51 | 0.02 | selected signal exited |
| 2026-12-04T00:30 | Agent (ML meta-label) | sell | BTC-USD | 7.54 | 0.05 | selected signal exited |
| 2026-12-04T00:25 | Agent (ML meta-label) | sell | ETH-USD | 7.47 | -0.02 | selected signal exited |
| 2026-12-04T00:20 | Agent (ML meta-label) | buy | XRP-USD | 7.49 | — | entry |
| 2026-12-04T00:20 | Agent (ML meta-label) | buy | ETH-USD | 7.49 | — | entry |
| 2026-12-04T00:20 | Agent (ML meta-label) | buy | DOGE-USD | 7.49 | — | entry |
| 2026-12-04T00:20 | Agent (ML meta-label) | buy | BTC-USD | 7.49 | — | entry |
| 2026-12-04T00:05 | Agent (ML meta-label) | sell | ETH-USD | 8.70 | -0.06 | selected signal exited |
| 2026-12-04T00:05 | Agent (ML meta-label) | sell | DOGE-USD | 8.74 | -0.02 | selected signal exited |
| 2026-12-04T00:05 | Agent (ML meta-label) | sell | BTC-USD | 8.71 | -0.05 | selected signal exited |
| 2026-12-04T00:00 | Agent (ML meta-label) | buy | ETH-USD | 8.76 | — | entry |
| 2026-12-04T00:00 | Agent (ML meta-label) | buy | DOGE-USD | 8.76 | — | entry |
| 2026-12-04T00:00 | Agent (ML meta-label) | buy | BTC-USD | 8.76 | — | entry |
| 2026-12-04T00:00 | Hold BTC | buy | BTC-USD | 62.98 | — | entry |
| 2026-12-04T00:00 | MFI reversion · 1h | buy | SOL-USD | 7.19 | — | entry |
| 2026-12-04T00:00 | MFI reversion · 1h | buy | ETH-USD | 7.19 | — | entry |
| 2026-12-04T00:00 | MFI reversion · 1h | buy | DOGE-USD | 7.19 | — | entry |
| 2026-12-04T00:00 | MFI reversion · 1h | buy | BTC-USD | 7.19 | — | entry |
| 2026-12-04T00:00 | Heikin-Ashi · 1h | sell | ETH-USD | 14.89 | -0.27 | exit signal |
| 2026-12-04T00:00 | ADX DI cross · 1h | buy | ETH-USD | 6.50 | — | rebalance up |
| 2026-12-04T00:00 | ADX DI cross · 1h | sell | DOGE-USD | 7.41 | -0.10 | exit signal |
| 2026-12-04T00:00 | MACD cross · 1h | buy | XRP-USD | 7.05 | — | entry |
| 2026-12-04T00:00 | MACD cross · 1h | buy | SOL-USD | 7.05 | — | entry |
| 2026-12-04T00:00 | MACD cross · 1h | buy | ETH-USD | 7.05 | — | entry |
| 2026-12-04T00:00 | MACD cross · 1h | buy | BTC-USD | 7.05 | — | entry |
| 2026-12-04T00:00 | EMA 9/21 cross · 1h | buy | SOL-USD | 3.86 | — | entry signal |
| 2026-12-03T23:00 | CCI reversion · 1h | buy | XRP-USD | 10.80 | — | entry |
| 2026-12-03T23:00 | CCI reversion · 1h | sell | SOL-USD | 9.46 | 0.44 | exit signal |
| 2026-12-03T23:00 | CCI reversion · 1h | sell | ETH-USD | 9.35 | 0.44 | exit signal |
| 2026-12-03T23:00 | Heikin-Ashi · 1h | buy | SOL-USD | 15.15 | — | entry signal |
| 2026-12-03T23:00 | Heikin-Ashi · 1h | buy | ETH-USD | 15.15 | — | entry signal |
| 2026-12-03T23:00 | Heikin-Ashi · 1h | buy | DOGE-USD | 15.15 | — | entry signal |
| 2026-12-03T23:00 | EMA 9/21 cross · 1h | buy | ETH-USD | 4.12 | — | entry signal |
| 2026-12-03T22:00 | Stochastic reversion · 1h | sell | DOGE-USD | 8.38 | 0.45 | exit signal |
| 2026-12-03T22:00 | ADX DI cross · 1h | buy | ETH-USD | 1.87 | — | entry signal |
| 2026-12-03T22:00 | ADX DI cross · 1h | buy | DOGE-USD | 7.51 | — | entry signal |
| 2026-12-03T21:00 | Stochastic reversion · 1h | sell | SOL-USD | 8.50 | 0.57 | exit signal |
| 2026-12-03T21:00 | Stochastic reversion · 1h | sell | ETH-USD | 8.46 | 0.44 | exit signal |

## Data problems on the last tick

- AXIA: yfinance: $AXIA: possibly delisted; no price data found  (5m 2026-10-06 00:35:05.000138+00:00 -> 2026-12-04 00:45:05.000138+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
