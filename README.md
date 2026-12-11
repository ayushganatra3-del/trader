# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-11T17:10:05.000132+00:00 · 93264 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £74.66 (-25.34%)

Closed trades 333, win rate 38.1%, fees £8.41, max drawdown -26.28%.

| Holding | Value £ | P/L £ |
|---|---:|---:|
| UPRO | 15.17 | +0.21 |

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | 2026-12-11 | UTI 12%, LOMA 12%, NTZ 12%, BHVN 12%, TEAM 12%, SKYD 12%, CBIO 12%, LRN 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: <urlopen error timed out> |

### Market regime (QQQ, 2026-12-10)

**Correction** since 2026-11-13 · level correction · 6 distribution days in 25 sessions · timing exposure 0% · VXN 34.14 · VIX 26.23 · last follow-through day 2026-11-11

Best bullish scores: SQQQ 5.9, PLTR 4.9, META 4.5, LABU 4.0, COIN 0.8, QQQ 0.7

### AI bees (Jev: typesafe/jev-1.13)

Today: 27240 decisions in 3057 calls, $0.3476 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-11T17:10 | 9 / 19 / 2 | SOXL 14%, TECL 14%, AMD 14% |  |
| Breezy | 2026-12-11T17:10 | 0 / 27 / 3 | cash |  |
| Boozy | 2026-12-11T17:10 | 10 / 19 / 1 | ETHU 76% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| Bollinger reversion | SQQQ | 2.63 | +7.37% | 13 |
| MACD zero-line | UPRO | 1.80 | +1.29% | 3 |
| Z-score reversion | SOXL | 1.77 | +11.00% | 6 |
| Squeeze breakout | AMD | 1.74 | +9.44% | 6 |
| ROC + volume | AMD | 1.70 | +9.46% | 8 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Copy: Warren Buffett (BRK-B) | copy | 114.11 | 14.11 | 0 | — | 8.65 | 2.87 | -5.82 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 113.01 | 13.01 | 48 | 41.7 | 7.00 | 1.34 | -9.11 | 28 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 110.27 | 10.27 | 34 | 55.9 | 11.72 | 1.83 | -14.37 | 27 |
| 4 | Gap and go | momentum | 103.56 | 3.56 | 267 | 32.6 | 12.03 | 3.70 | -4.07 | 201 |
| 5 | Daily: SMA 20/50 cross · AAPL | daily | 102.24 | 2.24 | 0 | — | -0.34 | 0.04 | -6.60 | 0 |
| 6 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 7 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 96.68 | -3.32 | 0 | — | -3.70 | -0.61 | -12.24 | 1 |
| 9 | Three white soldiers · 1h | momentum | 96.52 | -3.48 | 31 | 25.8 | -0.57 | -0.39 | -4.56 | 21 |
| 10 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -5.53 | -4.43 | -5.73 | 1 |
| 11 | Hold SPY | benchmark | 94.61 | -5.39 | 0 | — | -8.75 | -2.13 | -11.43 | 1 |
| 12 | Copy: Insider buying | copy | 94.12 | -5.88 | 77 | 48.1 | 0.81 | 0.31 | -13.09 | 74 |
| 13 | Day trade: Stocks in Play ORB | daytrade | 92.70 | -7.30 | 211 | 32.2 | -6.25 | -6.88 | -7.21 | 48 |
| 14 | Agent (rotation) | meta | 90.88 | -9.12 | 326 | 33.1 | -2.39 | -0.56 | -8.83 | 235 |
| 15 | Copy: Congress Democrats (NANC) | copy | 90.19 | -9.81 | 0 | — | -12.98 | -2.64 | -16.07 | 1 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 89.47 | -10.53 | 54 | 24.1 | -11.30 | -1.51 | -24.67 | 44 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 88.43 | -11.57 | 33 | 18.2 | -10.39 | -7.37 | -11.58 | 20 |
| 18 | Opening range 30m | breakout | 88.27 | -11.73 | 578 | 35.1 | -0.46 | -0.03 | -10.11 | 506 |
| 19 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -15.85 | -4.39 | -16.43 | 1 |
| 20 | Trend pullback · 1h | trend | 85.71 | -14.29 | 131 | 22.1 | -7.83 | -6.05 | -8.89 | 20 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.09 | -0.99 | -26.65 | 5 |
| 22 | Squeeze breakout · 1h | breakout | 81.18 | -18.82 | 97 | 20.6 | -15.30 | -4.98 | -15.90 | 60 |
| 23 | Agent (aggressive) | meta | 79.55 | -20.45 | 153 | 39.9 | -4.81 | -1.29 | -11.99 | 96 |
| 24 | Daily: Bullish score | daily | 79.47 | -20.53 | 27 | 22.2 | -18.09 | -4.63 | -18.69 | 18 |
| 25 | Opening range 15m | breakout | 78.19 | -21.81 | 757 | 32.9 | -12.29 | -3.17 | -17.13 | 668 |
| 26 | VWAP reversion · 1h | reversion | 75.37 | -24.63 | 224 | 40.2 | -23.59 | -4.09 | -25.81 | 156 |
| 27 | Agent | meta | 74.66 | -25.34 | 333 | 38.1 | -20.96 | -4.45 | -23.45 | 221 |
| 28 | Connors RSI(2) · 1h | reversion | 72.76 | -27.24 | 280 | 39.6 | -17.13 | -6.96 | -18.07 | 75 |
| 29 | Parabolic SAR · 1h | trend | 72.47 | -27.53 | 273 | 30.0 | -26.26 | -5.51 | -27.33 | 187 |
| 30 | Volume breakout · 1h | breakout | 71.72 | -28.28 | 235 | 33.6 | -22.34 | -9.25 | -22.61 | 59 |
| 31 | Copy: Cathie Wood (ARKK) | copy | 71.02 | -28.98 | 3 | 0.0 | -21.69 | -2.47 | -29.13 | 1 |
| 32 | Ichimoku · 1h | trend | 68.91 | -31.09 | 141 | 14.9 | -27.44 | -6.65 | -27.51 | 94 |
| 33 | Keltner breakout · 1h | breakout | 68.59 | -31.41 | 179 | 24.6 | -30.83 | -7.12 | -30.91 | 143 |
| 34 | Donchian 55/20 · 1h | breakout | 68.26 | -31.74 | 116 | 13.8 | -31.64 | -7.89 | -31.86 | 77 |
| 35 | Max aggression: 5-day momentum | meta | 68.11 | -31.89 | 32 | 37.5 | -61.30 | -3.03 | -67.33 | 23 |
| 36 | ADX DI cross · 1h | trend | 67.83 | -32.17 | 331 | 21.1 | -41.18 | -7.04 | -41.67 | 302 |
| 37 | Daily: Momentum burst | daily | 64.50 | -35.50 | 39 | 15.4 | -37.37 | -5.10 | -37.54 | 31 |
| 38 | Supertrend · 1h | trend | 63.57 | -36.43 | 266 | 21.8 | -40.66 | -6.93 | -40.76 | 214 |
| 39 | Max aggression: 1-day momentum | meta | 62.24 | -37.76 | 41 | 26.8 | -63.98 | -4.19 | -64.47 | 36 |
| 40 | Bollinger breakout · 1h | breakout | 61.80 | -38.20 | 259 | 24.7 | -36.91 | -9.17 | -36.98 | 195 |
| 41 | MACD zero-line · 1h | trend | 61.41 | -38.59 | 238 | 21.8 | -32.00 | -7.37 | -32.03 | 186 |
| 42 | RSI momentum · 1h | momentum | 60.90 | -39.10 | 243 | 16.9 | -40.04 | -8.07 | -40.13 | 182 |
| 43 | Stochastic reversion · 1h | reversion | 60.85 | -39.15 | 530 | 36.8 | -38.11 | -3.86 | -40.32 | 453 |
| 44 | Donchian 20/10 · 1h | breakout | 60.20 | -39.80 | 227 | 19.4 | -38.51 | -7.55 | -38.87 | 180 |
| 45 | EMA 20/50 cross · 1h | trend | 59.92 | -40.08 | 168 | 9.5 | -37.08 | -9.24 | -37.99 | 116 |
| 46 | Hold BTC | benchmark | 59.71 | -40.29 | 7 | 14.3 | -43.54 | -4.89 | -51.56 | 1 |
| 47 | Heikin-Ashi · 1h | trend | 58.45 | -41.55 | 690 | 25.1 | -42.85 | -7.35 | -43.29 | 600 |
| 48 | OBV trend · 1h | momentum | 57.29 | -42.71 | 414 | 19.6 | -42.03 | -9.32 | -42.09 | 201 |
| 49 | Triple EMA stack · 1h | trend | 56.86 | -43.14 | 217 | 14.3 | -39.18 | -8.95 | -39.48 | 146 |
| 50 | ROC + volume · 1h | momentum | 56.70 | -43.30 | 558 | 27.1 | -40.47 | -7.22 | -40.53 | 315 |
| 51 | EMA 9/21 cross · 1h | trend | 55.47 | -44.53 | 368 | 13.9 | -40.98 | -8.36 | -41.03 | 288 |
| 52 | MFI reversion · 1h | reversion | 52.23 | -47.77 | 662 | 32.6 | -40.36 | -5.65 | -43.41 | 192 |
| 53 | MACD cross · 1h | trend | 52.06 | -47.94 | 598 | 22.2 | -54.57 | -8.58 | -55.24 | 500 |
| 54 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -60.99 | -9.84 | -61.69 | 683 |
| 55 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -57.14 | -9.21 | -57.98 | 599 |
| 56 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -99.05 | -37.70 | -99.07 | 5415 |
| 57 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -83.71 | -29.42 | -84.01 | 1386 |
| 58 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.06 | -40.30 | -93.18 | 2294 |
| 59 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -90.74 | -26.42 | -90.87 | 1868 |
| 60 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.68 | -30.15 | -89.74 | 2171 |
| 61 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -85.00 | -25.07 | -85.00 | 1747 |
| 62 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.87 | -42.61 | -97.90 | 3351 |
| 63 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.84 | -41.54 | -95.91 | 3186 |
| 64 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.46 | -33.02 | -92.53 | 2156 |
| 65 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -78.15 | -28.22 | -78.42 | 1473 |
| 66 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.75 | -54.26 | -99.75 | 6312 |
| 67 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.71 | -31.85 | -92.82 | 2443 |
| 68 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.34 | -33.88 | -93.36 | 2949 |
| 69 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.78 | -57.63 | -99.79 | 5913 |
| 70 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.46 | -36.96 | -92.56 | 2151 |
| 71 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -50.09 | -18.47 | -50.14 | 649 |
| 72 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -81.54 | -22.73 | -81.94 | 1758 |
| 73 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -58.30 | -11.03 | -59.77 | 1131 |
| 74 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.60 | -46.71 | -96.60 | 3024 |
| 75 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -25.69 | -3.21 | -33.48 | 199 |
| 76 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -49.96 | -7.52 | -51.16 | 506 |
| 77 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.23 | -54.52 | -99.25 | 5139 |
| 78 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 79 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -69.54 | -20.86 | -70.01 | 1193 |
| 80 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -94.16 | -37.46 | -94.22 | 2633 |
| 81 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -41.44 | -4.74 | -43.60 | 441 |
| 82 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -43.05 | -4.84 | -47.98 | 271 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.45 | -28.60 | -82.57 | 1566 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.76 | -60.06 | -99.77 | 6459 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -93.18 | -29.34 | -93.35 | 2563 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.39 | -21.28 | -86.65 | 2061 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.95 | -29.18 | -92.02 | 2157 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.43 | -47.81 | -98.45 | 4058 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.91 | -43.02 | -90.96 | 2246 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -65.43 | -25.99 | -65.91 | 749 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -67.51 | -19.71 | -67.97 | 1087 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -87.18 | -16.94 | -87.30 | 1867 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.34 | -46.29 | -98.36 | 4439 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.91 | -89.46 | -99.92 | 7959 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -41.48 | -5.30 | -44.92 | 292 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-11T17:00 | Agent (aggressive) | buy | UPRO | 39.69 | — | following MACD zero-line |
| 2026-12-11T16:50 | MFI reversion · 1h | buy | TECL | 3.46 | — | rebalance up |
| 2026-12-11T16:50 | MFI reversion · 1h | sell | MSFT | 5.76 | -0.01 | target is flat |
| 2026-12-11T16:45 | Day trade: Stocks in Play ORB | sell | GOOGL | 23.09 | -0.14 | target is flat |
| 2026-12-11T16:45 | Agent (aggressive) | sell | TSLA | 39.58 | -0.23 | selected signal exited |
| 2026-12-11T16:45 | Agent | sell | TSLA | 14.87 | -0.09 | selected signal exited |
| 2026-12-11T16:45 | MFI reversion · 1h | buy | TECL | 2.33 | — | entry |
| 2026-12-11T16:40 | Agent (aggressive) | buy | TSLA | 39.81 | — | following MFI reversion |
| 2026-12-11T16:40 | Agent (aggressive) | sell | UPRO | 40.38 | 0.57 | selected signal exited |
| 2026-12-11T16:40 | Agent | buy | TSLA | 14.95 | — | following MFI reversion |
| 2026-12-11T16:40 | Agent | sell | AMD | 14.91 | -0.04 | selected signal exited |
| 2026-12-11T16:35 | Day trade: Stocks in Play ORB | buy | GOOGL | 23.23 | — | entry |
| 2026-12-11T16:35 | ROC + volume · 1h | sell | SQQQ | 14.16 | -0.05 | stop-loss |
| 2026-12-11T16:30 | MFI reversion · 1h | buy | NVDA | 5.80 | — | entry signal |
| 2026-12-11T16:30 | MFI reversion · 1h | buy | GOOGL | 5.80 | — | entry signal |
| 2026-12-11T16:30 | MFI reversion · 1h | buy | AAPL | 5.80 | — | entry signal |
| 2026-12-11T16:30 | MFI reversion · 1h | sell | MSFT | 2.88 | 0.01 | rebalance down |
| 2026-12-11T16:30 | MFI reversion · 1h | sell | LABU | 4.75 | -0.10 | rebalance down |
| 2026-12-11T16:30 | MFI reversion · 1h | sell | ETH-USD | 4.63 | 0.02 | rebalance down |
| 2026-12-11T16:30 | MFI reversion · 1h | sell | BTC-USD | 2.89 | 0.01 | rebalance down |
| 2026-12-11T16:30 | MFI reversion · 1h | sell | AMZN | 4.60 | 0.02 | rebalance down |
| 2026-12-11T16:30 | Stochastic reversion · 1h | buy | MSTR | 3.20 | — | entry signal |
| 2026-12-11T16:30 | Connors RSI(2) · 1h | buy | SQQQ | 18.20 | — | entry signal |
| 2026-12-11T16:30 | OBV trend · 1h | sell | SQQQ | 14.42 | 0.02 | exit signal |
| 2026-12-11T16:30 | Heikin-Ashi · 1h | buy | META | 14.63 | — | entry signal |
| 2026-12-11T16:30 | Heikin-Ashi · 1h | buy | AMZN | 14.63 | — | entry signal |
| 2026-12-11T16:30 | Heikin-Ashi · 1h | sell | SQQQ | 14.46 | -0.32 | exit signal |
| 2026-12-11T16:30 | ADX DI cross · 1h | buy | AMZN | 16.97 | — | entry signal |
| 2026-12-11T16:30 | MACD cross · 1h | buy | NVDA | 4.67 | — | entry signal |
| 2026-12-11T16:30 | MACD cross · 1h | buy | LABU | 6.49 | — | entry signal |
| 2026-12-11T16:30 | MACD cross · 1h | buy | AMD | 6.49 | — | entry signal |
| 2026-12-11T16:30 | MACD cross · 1h | sell | SQQQ | 5.65 | -0.22 | rebalance down |
| 2026-12-11T16:30 | MACD cross · 1h | sell | SOXL | 4.20 | 0.19 | rebalance down |
| 2026-12-11T16:30 | MACD cross · 1h | sell | META | 3.91 | 0.05 | rebalance down |
| 2026-12-11T16:30 | MACD cross · 1h | sell | ETHU | 3.89 | 0.03 | rebalance down |
| 2026-12-11T16:25 | Agent | buy | AMD | 14.95 | — | following Squeeze breakout, ROC + volume |
| 2026-12-11T16:25 | Keltner breakout · 1h | sell | SQQQ | 16.59 | -0.67 | stop-loss |
| 2026-12-11T16:25 | Bollinger breakout · 1h | sell | SQQQ | 14.94 | -0.60 | stop-loss |
| 2026-12-11T16:20 | Agent (aggressive) | sell | SQQQ | 39.07 | -0.89 | selected signal exited |
| 2026-12-11T16:20 | Agent | sell | SQQQ | 14.65 | -0.33 | selected signal exited |

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-13 17:10:05.000132+00:00 -> 2026-12-11 17:20:05.000132+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
