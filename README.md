# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-17T19:40:05.000110+00:00 · 101980 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £74.76 (-25.24%)

Closed trades 352, win rate 39.5%, fees £8.82, max drawdown -26.28%.

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | 2026-12-17 | FLG 12%, RBCAA 12%, UTI 12%, PROK 12%, SKYD 12%, BHVN 12%, HOOD 12%, TEAM 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: <urlopen error timed out> |

### Market regime (QQQ, 2026-12-16)

**Correction** since 2026-11-13 · level correction · 7 distribution days in 25 sessions · timing exposure 0% · VXN 30.50 · VIX 23.77 · last follow-through day 2026-11-11

Best bullish scores: SQQQ 6.8, PLTR 6.2, META 6.0, AMD 2.4, LABU 1.3, TQQQ 0.8

### AI bees (Jev: typesafe/jev-1.13)

Today: 40659 decisions in 3507 calls, $0.5028 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-17T19:40 | 8 / 11 / 11 | AMD 15% |  |
| Breezy | 2026-12-17T19:40 | 0 / 25 / 5 | cash |  |
| Boozy | 2026-12-17T19:40 | 7 / 19 / 4 | COIN 61% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| Z-score reversion | SQQQ | 3.06 | +9.21% | 8 |
| RSI(14) reversion | ETHU | 2.32 | +8.82% | 8 |
| Z-score reversion | ETHU | 2.17 | +9.17% | 9 |
| VWAP reversion | BITX | 1.88 | +2.86% | 5 |
| Three white soldiers | BITX | 1.85 | +6.06% | 3 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Copy: Warren Buffett (BRK-B) | copy | 115.80 | 15.80 | 0 | — | 5.87 | 1.99 | -7.50 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 112.77 | 12.77 | 51 | 41.2 | 8.14 | 1.76 | -9.11 | 23 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 104.93 | 4.93 | 36 | 52.8 | -1.53 | -0.02 | -20.87 | 27 |
| 4 | Gap and go | momentum | 104.10 | 4.10 | 296 | 35.1 | 13.47 | 3.86 | -4.07 | 228 |
| 5 | Three white soldiers · 1h | momentum | 103.60 | 3.60 | 35 | 25.7 | 7.95 | 2.17 | -4.14 | 22 |
| 6 | Copy: Insider buying | copy | 101.01 | 1.01 | 86 | 45.3 | 2.42 | 0.55 | -13.58 | 68 |
| 7 | Copy: Hedge-fund gurus (GURU) | copy | 100.27 | 0.27 | 0 | — | 1.32 | 0.40 | -11.91 | 1 |
| 8 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 9 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 10 | Daily: SMA 20/50 cross · AAPL | daily | 99.77 | -0.23 | 0 | — | -4.28 | -0.96 | -10.18 | 0 |
| 11 | Hold SPY | benchmark | 96.58 | -3.42 | 0 | — | -6.78 | -1.51 | -11.08 | 1 |
| 12 | Agent (rotation) | meta | 95.80 | -4.20 | 366 | 34.4 | -1.00 | -0.11 | -9.58 | 231 |
| 13 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -1.73 | -1.81 | -3.80 | 1 |
| 14 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 93.34 | -6.66 | 57 | 24.6 | -12.55 | -1.68 | -27.00 | 43 |
| 15 | Day trade: Stocks in Play ORB | daytrade | 93.01 | -6.99 | 225 | 32.4 | -3.33 | -1.85 | -7.39 | 49 |
| 16 | Copy: Congress Democrats (NANC) | copy | 92.78 | -7.22 | 0 | — | -8.60 | -1.61 | -14.21 | 1 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 88.23 | -11.77 | 34 | 17.6 | -9.18 | -7.35 | -10.02 | 17 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -5.08 | -1.75 | -11.12 | 1 |
| 19 | Opening range 30m | breakout | 85.97 | -14.03 | 619 | 35.2 | -3.96 | -1.11 | -10.11 | 501 |
| 20 | Trend pullback · 1h | trend | 85.84 | -14.16 | 136 | 22.8 | -9.41 | -6.19 | -10.56 | 24 |
| 21 | Squeeze breakout · 1h | breakout | 83.31 | -16.70 | 101 | 19.8 | -10.80 | -3.31 | -14.81 | 62 |
| 22 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -12.78 | -0.83 | -26.65 | 3 |
| 23 | Agent (aggressive) | meta | 78.31 | -21.68 | 161 | 40.4 | -7.10 | -2.00 | -11.73 | 87 |
| 24 | Daily: Bullish score | daily | 78.21 | -21.79 | 27 | 22.2 | -13.73 | -3.59 | -15.75 | 19 |
| 25 | Copy: Cathie Wood (ARKK) | copy | 77.01 | -22.99 | 3 | 0.0 | -9.58 | -0.87 | -27.46 | 1 |
| 26 | Parabolic SAR · 1h | trend | 76.07 | -23.93 | 288 | 28.8 | -24.33 | -3.85 | -33.84 | 199 |
| 27 | Opening range 15m | breakout | 75.45 | -24.55 | 811 | 32.7 | -14.52 | -3.87 | -18.79 | 658 |
| 28 | Agent | meta | 74.76 | -25.24 | 352 | 39.5 | -19.40 | -4.10 | -23.53 | 214 |
| 29 | VWAP reversion · 1h | reversion | 74.48 | -25.52 | 239 | 40.6 | -21.64 | -3.80 | -24.36 | 136 |
| 30 | Volume breakout · 1h | breakout | 73.99 | -26.01 | 240 | 34.2 | -16.34 | -7.04 | -18.08 | 64 |
| 31 | Connors RSI(2) · 1h | reversion | 71.86 | -28.14 | 294 | 39.5 | -13.44 | -6.84 | -13.44 | 69 |
| 32 | Keltner breakout · 1h | breakout | 71.24 | -28.76 | 183 | 24.6 | -24.85 | -5.21 | -29.46 | 152 |
| 33 | ADX DI cross · 1h | trend | 69.20 | -30.80 | 345 | 20.3 | -37.60 | -6.05 | -41.89 | 305 |
| 34 | Donchian 55/20 · 1h | breakout | 69.11 | -30.89 | 121 | 13.2 | -30.13 | -7.63 | -32.39 | 88 |
| 35 | Ichimoku · 1h | trend | 68.14 | -31.86 | 145 | 14.5 | -25.35 | -6.86 | -26.13 | 93 |
| 36 | Max aggression: 1-day momentum | meta | 66.67 | -33.33 | 45 | 28.9 | -47.02 | -2.05 | -61.17 | 35 |
| 37 | Bollinger breakout · 1h | breakout | 66.58 | -33.42 | 266 | 24.8 | -29.31 | -5.80 | -35.38 | 198 |
| 38 | MACD zero-line · 1h | trend | 66.45 | -33.55 | 246 | 21.5 | -24.27 | -4.56 | -29.91 | 187 |
| 39 | Daily: Momentum burst | daily | 66.15 | -33.85 | 41 | 14.6 | -33.04 | -4.36 | -38.38 | 31 |
| 40 | Supertrend · 1h | trend | 65.87 | -34.13 | 275 | 21.5 | -31.14 | -4.93 | -37.46 | 212 |
| 41 | RSI momentum · 1h | momentum | 64.73 | -35.27 | 252 | 16.7 | -36.37 | -6.70 | -41.13 | 186 |
| 42 | Donchian 20/10 · 1h | breakout | 64.45 | -35.55 | 237 | 19.4 | -30.52 | -5.30 | -36.52 | 180 |
| 43 | Max aggression: 5-day momentum | meta | 63.77 | -36.23 | 36 | 33.3 | -57.99 | -2.35 | -70.02 | 24 |
| 44 | EMA 20/50 cross · 1h | trend | 62.19 | -37.81 | 172 | 9.9 | -29.89 | -6.76 | -33.41 | 118 |
| 45 | Stochastic reversion · 1h | reversion | 62.14 | -37.86 | 595 | 37.8 | -35.72 | -3.51 | -41.92 | 446 |
| 46 | Heikin-Ashi · 1h | trend | 60.15 | -39.85 | 736 | 24.6 | -39.78 | -6.01 | -44.59 | 614 |
| 47 | Hold BTC | benchmark | 59.01 | -40.99 | 7 | 14.3 | -43.93 | -4.82 | -51.56 | 1 |
| 48 | Triple EMA stack · 1h | trend | 58.68 | -41.32 | 226 | 13.7 | -35.70 | -7.43 | -38.65 | 158 |
| 49 | ROC + volume · 1h | momentum | 58.33 | -41.67 | 586 | 27.1 | -39.60 | -6.74 | -43.06 | 325 |
| 50 | OBV trend · 1h | momentum | 56.98 | -43.02 | 439 | 18.9 | -41.27 | -8.92 | -43.88 | 206 |
| 51 | EMA 9/21 cross · 1h | trend | 56.33 | -43.67 | 384 | 13.5 | -36.43 | -6.24 | -41.32 | 285 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -58.33 | -8.57 | -62.29 | 645 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -53.71 | -8.17 | -57.89 | 593 |
| 54 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -99.02 | -35.23 | -99.07 | 5417 |
| 55 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -82.64 | -24.76 | -83.92 | 1349 |
| 56 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.62 | -37.04 | -92.91 | 2248 |
| 57 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -89.32 | -24.07 | -89.95 | 1806 |
| 58 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.22 | -28.82 | -89.61 | 2129 |
| 59 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -83.70 | -22.71 | -84.35 | 1732 |
| 60 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.56 | -39.13 | -97.66 | 3277 |
| 61 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.85 | -39.80 | -95.91 | 3176 |
| 62 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.15 | -31.11 | -92.23 | 2130 |
| 63 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -78.62 | -27.70 | -79.34 | 1486 |
| 64 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.73 | -50.44 | -99.73 | 6105 |
| 65 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -49.92 | -7.00 | -54.40 | 508 |
| 66 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -91.69 | -28.24 | -92.13 | 2400 |
| 67 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.11 | -32.44 | -93.12 | 2927 |
| 68 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.77 | -58.50 | -99.77 | 5770 |
| 69 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.12 | -35.85 | -92.15 | 2094 |
| 70 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -51.73 | -20.90 | -52.04 | 645 |
| 71 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -82.80 | -23.63 | -83.02 | 1803 |
| 72 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -58.54 | -9.80 | -62.00 | 1144 |
| 73 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.60 | -46.44 | -96.60 | 3065 |
| 74 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -35.27 | -3.35 | -42.08 | 230 |
| 75 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -41.79 | -5.53 | -48.15 | 492 |
| 76 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.15 | -50.96 | -99.15 | 4970 |
| 77 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 78 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -69.63 | -20.58 | -70.01 | 1218 |
| 79 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -94.21 | -37.28 | -94.21 | 2630 |
| 80 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -36.27 | -3.92 | -42.29 | 436 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -36.34 | -3.64 | -45.17 | 267 |
| 82 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.61 | -28.60 | -82.75 | 1570 |
| 83 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.75 | -56.65 | -99.75 | 6254 |
| 84 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.52 | -28.13 | -92.64 | 2484 |
| 85 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.18 | -21.56 | -86.38 | 1935 |
| 86 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.31 | -27.87 | -91.58 | 2068 |
| 87 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.34 | -46.32 | -98.34 | 3951 |
| 88 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.44 | -39.82 | -90.64 | 2209 |
| 89 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -67.65 | -28.07 | -67.65 | 798 |
| 90 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -64.45 | -16.46 | -66.50 | 1078 |
| 91 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.38 | -16.35 | -86.75 | 1797 |
| 92 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.25 | -44.15 | -98.25 | 4307 |
| 93 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.91 | -99.62 | -99.91 | 7893 |
| 94 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 95 | MFI reversion · 1h ⛔ | reversion | 49.66 | -50.34 | 717 | 32.2 | -33.20 | -4.38 | -42.06 | 197 |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -39.48 | -4.90 | -45.85 | 261 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-17T19:30 | Agent (rotation) | buy | NVDA | 4.89 | — | rebalance up |
| 2026-12-17T19:30 | Agent (rotation) | sell | TQQQ | 4.01 | 0.15 | selected signal exited |
| 2026-12-17T19:30 | Agent (rotation) | sell | QQQ | 3.91 | 0.04 | selected signal exited |
| 2026-12-17T19:30 | Agent (rotation) | sell | MSFT | 1.98 | -0.01 | selected signal exited |
| 2026-12-17T19:30 | Agent (rotation) | sell | COIN | 2.24 | 0.03 | selected signal exited |
| 2026-12-17T19:30 | OBV trend · 1h | buy | AMZN | 3.73 | — | entry signal |
| 2026-12-17T19:30 | OBV trend · 1h | sell | DOGE-USD | 3.19 | 0.08 | rebalance down |
| 2026-12-17T19:30 | Triple EMA stack · 1h | buy | TQQQ | 2.75 | — | entry signal |
| 2026-12-17T19:30 | Triple EMA stack · 1h | buy | SOXL | 4.89 | — | entry |
| 2026-12-17T19:30 | Triple EMA stack · 1h | buy | QQQ | 4.89 | — | entry |
| 2026-12-17T19:30 | Triple EMA stack · 1h | buy | LABU | 4.89 | — | entry signal |
| 2026-12-17T19:30 | Triple EMA stack · 1h | sell | SOL-USD | 3.43 | 0.04 | rebalance down |
| 2026-12-17T19:30 | Triple EMA stack · 1h | sell | PLTR | 3.45 | 0.18 | rebalance down |
| 2026-12-17T19:30 | Triple EMA stack · 1h | sell | META | 3.43 | 0.15 | rebalance down |
| 2026-12-17T19:30 | Triple EMA stack · 1h | sell | DOGE-USD | 3.55 | 0.11 | rebalance down |
| 2026-12-17T19:30 | Triple EMA stack · 1h | sell | AMD | 3.55 | 0.29 | rebalance down |
| 2026-12-17T19:30 | EMA 20/50 cross · 1h | buy | TSLA | 4.44 | — | entry |
| 2026-12-17T19:30 | EMA 20/50 cross · 1h | buy | TQQQ | 4.44 | — | entry |
| 2026-12-17T19:30 | EMA 20/50 cross · 1h | buy | LABU | 4.44 | — | entry signal |
| 2026-12-17T19:30 | EMA 20/50 cross · 1h | buy | AMZN | 4.44 | — | entry signal |
| 2026-12-17T19:30 | EMA 20/50 cross · 1h | sell | XRP-USD | 3.36 | 0.08 | rebalance down |
| 2026-12-17T19:30 | EMA 20/50 cross · 1h | sell | SOL-USD | 3.28 | 0.05 | rebalance down |
| 2026-12-17T19:30 | EMA 20/50 cross · 1h | sell | PLTR | 3.31 | 0.16 | rebalance down |
| 2026-12-17T19:30 | EMA 20/50 cross · 1h | sell | META | 3.29 | 0.31 | rebalance down |
| 2026-12-17T19:30 | EMA 20/50 cross · 1h | sell | BTC-USD | 3.23 | 0.03 | rebalance down |
| 2026-12-17T19:30 | EMA 20/50 cross · 1h | sell | AMD | 3.40 | 0.28 | rebalance down |
| 2026-12-17T19:30 | Gap and go | buy | TECL | 9.70 | — | rebalance up |
| 2026-12-17T19:30 | Gap and go | buy | SOXL | 9.60 | — | rebalance up |
| 2026-12-17T19:30 | Gap and go | buy | PLTR | 10.35 | — | rebalance up |
| 2026-12-17T19:30 | Gap and go | buy | NVDA | 7.86 | — | rebalance up |
| 2026-12-17T19:30 | Gap and go | buy | GOOGL | 9.91 | — | rebalance up |
| 2026-12-17T19:30 | Gap and go | buy | AMD | 9.83 | — | rebalance up |
| 2026-12-17T19:30 | Gap and go | sell | TQQQ | 7.52 | 0.28 | stop-loss |
| 2026-12-17T19:30 | Gap and go | sell | QQQ | 7.34 | 0.08 | stop-loss |
| 2026-12-17T19:30 | Gap and go | sell | MSFT | 6.47 | -0.04 | stop-loss |
| 2026-12-17T19:30 | Gap and go | sell | COIN | 7.37 | 0.11 | stop-loss |
| 2026-12-17T19:20 | Opening range 15m | buy | BITX | 3.60 | — | entry |
| 2026-12-17T19:20 | Opening range 15m | sell | TSLA | 4.07 | -0.06 | stop-loss |
| 2026-12-17T19:10 | Agent (rotation) | sell | LABU | 1.84 | -0.01 | selected signal exited |
| 2026-12-17T19:10 | Gap and go | sell | LABU | 6.02 | -0.03 | stop-loss |

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-19 19:40:05.000110+00:00 -> 2026-12-17 19:50:05.000110+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
