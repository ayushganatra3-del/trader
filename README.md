# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-14T14:44:05.000132+00:00 · 97410 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £74.65 (-25.35%)

Closed trades 336, win rate 38.4%, fees £8.44, max drawdown -26.28%.

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | 2026-12-14 | UTI 12%, LOMA 12%, SKYD 12%, BHVN 12%, TEAM 12%, CBIO 12%, GLXY 12%, MELI 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: <urlopen error timed out> |

### Market regime (QQQ, 2026-12-11)

**Correction** since 2026-11-13 · level correction · 6 distribution days in 25 sessions · timing exposure 0% · VXN 31.02 · VIX 23.25 · last follow-through day 2026-11-11

Best bullish scores: META 6.2, SQQQ 5.5, PLTR 4.7, LABU 1.3, QQQ 0.8, SOXL 0.8

### AI bees (Jev: typesafe/jev-1.13)

Today: 13170 decisions in 2634 calls, $0.1841 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-14T14:44 | 0 / 1 / 4 | cash |  |
| Breezy | 2026-12-14T14:44 | 0 / 5 / 0 | cash |  |
| Boozy | 2026-12-14T14:44 | 1 / 4 / 0 | cash |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| Z-score reversion | SQQQ | 2.03 | +5.21% | 4 |
| Z-score reversion | SOXL | 2.03 | +13.18% | 5 |
| CCI reversion | SQQQ | 1.94 | +6.97% | 10 |
| RSI(14) reversion | SQQQ | 1.82 | +2.37% | 3 |
| Candlestick reversal | SOXL | 1.71 | +9.58% | 11 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Copy: Warren Buffett (BRK-B) | copy | 114.28 | 14.28 | 0 | — | 8.45 | 2.73 | -5.83 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 110.97 | 10.97 | 49 | 42.9 | 7.53 | 1.45 | -9.11 | 25 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 110.21 | 10.21 | 34 | 55.9 | 7.12 | 1.20 | -14.41 | 27 |
| 4 | Gap and go | momentum | 103.12 | 3.12 | 269 | 33.1 | 13.16 | 3.98 | -4.07 | 200 |
| 5 | Daily: SMA 20/50 cross · AAPL | daily | 102.13 | 2.13 | 0 | — | -2.08 | -0.39 | -6.60 | 0 |
| 6 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 7 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 97.09 | -2.91 | 0 | — | -3.61 | -0.58 | -12.24 | 1 |
| 9 | Three white soldiers · 1h | momentum | 96.32 | -3.68 | 33 | 24.2 | -0.92 | -0.63 | -4.59 | 21 |
| 10 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -4.86 | -3.86 | -4.88 | 1 |
| 11 | Hold SPY | benchmark | 94.97 | -5.03 | 0 | — | -8.52 | -2.05 | -11.39 | 1 |
| 12 | Copy: Insider buying | copy | 93.78 | -6.22 | 80 | 46.2 | -0.83 | 0.04 | -13.58 | 65 |
| 13 | Day trade: Stocks in Play ORB | daytrade | 91.71 | -8.29 | 213 | 31.9 | -8.35 | -7.48 | -8.35 | 45 |
| 14 | Agent (rotation) | meta | 90.81 | -9.19 | 331 | 32.6 | -5.23 | -1.42 | -8.94 | 256 |
| 15 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 90.78 | -9.22 | 54 | 24.1 | -11.50 | -1.53 | -24.71 | 43 |
| 16 | Copy: Congress Democrats (NANC) | copy | 90.13 | -9.87 | 0 | — | -13.32 | -2.66 | -16.07 | 1 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 88.43 | -11.57 | 33 | 18.2 | -10.17 | -7.13 | -11.21 | 19 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -13.98 | -3.81 | -14.15 | 1 |
| 19 | Opening range 30m | breakout | 86.87 | -13.13 | 595 | 35.1 | -0.42 | -0.02 | -10.11 | 489 |
| 20 | Trend pullback · 1h | trend | 85.33 | -14.67 | 131 | 22.1 | -8.13 | -6.52 | -9.28 | 18 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.09 | -0.99 | -26.65 | 5 |
| 22 | Squeeze breakout · 1h | breakout | 80.15 | -19.85 | 101 | 19.8 | -14.75 | -5.23 | -14.75 | 60 |
| 23 | Agent (aggressive) | meta | 79.71 | -20.29 | 155 | 40.6 | -4.96 | -1.29 | -11.99 | 91 |
| 24 | Daily: Bullish score | daily | 79.50 | -20.50 | 27 | 22.2 | -18.18 | -4.62 | -18.22 | 18 |
| 25 | Opening range 15m | breakout | 77.02 | -22.98 | 774 | 32.9 | -12.35 | -3.20 | -17.13 | 641 |
| 26 | VWAP reversion · 1h | reversion | 75.30 | -24.70 | 225 | 40.4 | -21.54 | -3.73 | -23.97 | 143 |
| 27 | Agent | meta | 74.65 | -25.35 | 336 | 38.4 | -20.65 | -4.33 | -23.45 | 212 |
| 28 | Connors RSI(2) · 1h | reversion | 72.88 | -27.12 | 291 | 39.5 | -16.36 | -6.62 | -17.37 | 78 |
| 29 | Volume breakout · 1h | breakout | 71.86 | -28.14 | 235 | 33.6 | -18.80 | -8.22 | -19.40 | 53 |
| 30 | Copy: Cathie Wood (ARKK) | copy | 71.12 | -28.88 | 3 | 0.0 | -21.83 | -2.39 | -29.13 | 1 |
| 31 | Parabolic SAR · 1h | trend | 70.51 | -29.49 | 284 | 28.9 | -28.49 | -6.02 | -29.37 | 194 |
| 32 | Max aggression: 5-day momentum | meta | 69.16 | -30.84 | 33 | 36.4 | -60.83 | -2.96 | -67.33 | 24 |
| 33 | Keltner breakout · 1h | breakout | 68.23 | -31.77 | 181 | 24.3 | -29.36 | -6.67 | -30.43 | 136 |
| 34 | Ichimoku · 1h | trend | 67.68 | -32.32 | 145 | 14.5 | -27.51 | -6.65 | -27.66 | 99 |
| 35 | Donchian 55/20 · 1h | breakout | 67.24 | -32.76 | 120 | 13.3 | -32.33 | -8.06 | -32.50 | 80 |
| 36 | ADX DI cross · 1h | trend | 67.22 | -32.78 | 339 | 20.6 | -40.14 | -6.68 | -42.20 | 303 |
| 37 | Daily: Momentum burst | daily | 64.21 | -35.79 | 39 | 15.4 | -37.67 | -5.12 | -37.78 | 32 |
| 38 | Supertrend · 1h | trend | 62.80 | -37.20 | 270 | 21.5 | -38.00 | -6.39 | -38.67 | 207 |
| 39 | Max aggression: 1-day momentum | meta | 62.76 | -37.24 | 42 | 26.2 | -60.70 | -3.83 | -61.43 | 35 |
| 40 | Stochastic reversion · 1h | reversion | 61.64 | -38.36 | 532 | 36.7 | -34.87 | -3.45 | -38.50 | 427 |
| 41 | Bollinger breakout · 1h | breakout | 61.43 | -38.57 | 264 | 24.2 | -36.05 | -8.83 | -36.75 | 194 |
| 42 | MACD zero-line · 1h | trend | 60.39 | -39.61 | 246 | 21.5 | -31.35 | -7.02 | -31.57 | 189 |
| 43 | RSI momentum · 1h | momentum | 60.16 | -39.84 | 249 | 16.5 | -38.52 | -7.84 | -38.83 | 177 |
| 44 | Hold BTC | benchmark | 59.90 | -40.10 | 7 | 14.3 | -43.74 | -4.95 | -51.56 | 1 |
| 45 | EMA 20/50 cross · 1h | trend | 59.70 | -40.30 | 171 | 9.4 | -35.26 | -8.81 | -35.71 | 114 |
| 46 | Donchian 20/10 · 1h | breakout | 59.03 | -40.97 | 235 | 19.1 | -37.92 | -7.35 | -38.23 | 179 |
| 47 | Heikin-Ashi · 1h | trend | 58.11 | -41.89 | 713 | 24.8 | -42.58 | -7.14 | -43.63 | 612 |
| 48 | Triple EMA stack · 1h | trend | 55.96 | -44.04 | 225 | 13.8 | -37.12 | -8.45 | -37.24 | 145 |
| 49 | ROC + volume · 1h | momentum | 55.37 | -44.63 | 567 | 26.8 | -39.31 | -6.95 | -39.88 | 309 |
| 50 | OBV trend · 1h | momentum | 55.15 | -44.84 | 430 | 18.8 | -44.80 | -9.96 | -44.97 | 211 |
| 51 | EMA 9/21 cross · 1h | trend | 54.25 | -45.75 | 378 | 13.5 | -40.29 | -8.02 | -40.49 | 286 |
| 52 | MFI reversion · 1h | reversion | 52.66 | -47.34 | 678 | 33.0 | -38.57 | -5.39 | -42.49 | 190 |
| 53 | MACD cross · 1h | trend | 51.89 | -48.11 | 618 | 22.3 | -54.21 | -8.33 | -54.99 | 495 |
| 54 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -59.23 | -9.28 | -60.43 | 667 |
| 55 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -56.93 | -9.06 | -57.99 | 585 |
| 56 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -99.13 | -38.92 | -99.13 | 5420 |
| 57 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -84.19 | -30.04 | -84.20 | 1397 |
| 58 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.30 | -41.02 | -93.30 | 2307 |
| 59 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -90.88 | -26.48 | -90.90 | 1848 |
| 60 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.94 | -30.21 | -89.94 | 2157 |
| 61 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -84.27 | -23.59 | -84.36 | 1731 |
| 62 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.92 | -42.52 | -97.92 | 3319 |
| 63 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -96.05 | -41.96 | -96.05 | 3210 |
| 64 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.19 | -30.98 | -92.26 | 2103 |
| 65 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -79.10 | -29.06 | -79.12 | 1483 |
| 66 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.73 | -51.29 | -99.73 | 6231 |
| 67 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.85 | -31.99 | -92.89 | 2436 |
| 68 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.28 | -32.03 | -93.28 | 2936 |
| 69 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.79 | -56.75 | -99.79 | 5870 |
| 70 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.65 | -36.73 | -92.65 | 2130 |
| 71 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -51.10 | -18.88 | -51.62 | 650 |
| 72 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -82.73 | -23.47 | -82.80 | 1769 |
| 73 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -58.62 | -10.97 | -59.67 | 1152 |
| 74 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.81 | -46.32 | -96.82 | 3031 |
| 75 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -39.92 | -4.05 | -47.35 | 236 |
| 76 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -47.47 | -7.03 | -49.21 | 494 |
| 77 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.17 | -52.46 | -99.17 | 5080 |
| 78 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 79 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -70.70 | -21.55 | -70.73 | 1203 |
| 80 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -94.38 | -37.16 | -94.42 | 2627 |
| 81 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -38.44 | -4.39 | -40.91 | 428 |
| 82 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -38.49 | -4.13 | -44.59 | 256 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.63 | -28.54 | -82.75 | 1549 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.74 | -57.35 | -99.74 | 6377 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.60 | -28.75 | -92.61 | 2516 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -85.56 | -20.77 | -85.58 | 2031 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.83 | -28.77 | -91.85 | 2124 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.32 | -45.74 | -98.32 | 4019 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.65 | -40.68 | -90.66 | 2199 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -66.95 | -27.69 | -66.95 | 766 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -66.69 | -19.42 | -66.69 | 1077 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -85.88 | -16.21 | -86.00 | 1858 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.23 | -43.35 | -98.23 | 4395 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.92 | -83.72 | -99.92 | 7925 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -42.54 | -5.49 | -46.73 | 263 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-14T14:40 | Agent (rotation) | buy | TSLA | 7.57 | — | entry |
| 2026-12-14T14:40 | Agent (rotation) | buy | LABU | 7.57 | — | entry |
| 2026-12-14T14:40 | Day trade: Stocks in Play ORB | buy | TECL | 22.93 | — | entry |
| 2026-12-14T14:40 | Day trade: Stocks in Play ORB | buy | SOXL | 22.93 | — | entry |
| 2026-12-14T14:40 | Day trade: Open breakout · TQQQ/SQQQ | buy | TQQQ | 110.27 | — | entry |
| 2026-12-14T14:40 | Gap and go | buy | TSLA | 25.79 | — | entry signal |
| 2026-12-14T14:40 | Gap and go | buy | LABU | 25.79 | — | entry signal |
| 2026-12-14T14:39 | Agent (rotation) | buy | MELI | 3.78 | — | entry |
| 2026-12-14T14:39 | Agent (rotation) | buy | GLXY | 3.78 | — | entry |
| 2026-12-14T14:39 | Copy: Insider buying | buy | GLXY | 7.52 | — | entry |
| 2026-12-14T14:35 | Max aggression: 5-day momentum | buy | SOXL | 67.94 | — | entry |
| 2026-12-14T14:35 | Max aggression: 5-day momentum | sell | SQQQ | 67.94 | -3.23 | target is flat |
| 2026-12-14T14:35 | Max aggression: 1-day momentum | buy | TSLA | 62.08 | — | entry |
| 2026-12-14T14:35 | Max aggression: 1-day momentum | sell | SQQQ | 62.08 | -2.95 | target is flat |
| 2026-12-14T14:35 | Day trade: ORB 5m · TQQQ/SQQQ | buy | TQQQ | 89.47 | — | entry |
| 2026-12-14T14:35 | Daily: Bullish score | buy | META | 19.87 | — | entry |
| 2026-12-14T14:35 | Daily: Momentum burst | buy | META | 16.12 | — | entry |
| 2026-12-14T14:35 | MFI reversion · 1h | buy | TSLA | 3.36 | — | entry |
| 2026-12-14T14:35 | MFI reversion · 1h | buy | TQQQ | 4.75 | — | entry |
| 2026-12-14T14:35 | MFI reversion · 1h | buy | SPY | 4.75 | — | entry |
| 2026-12-14T14:35 | MFI reversion · 1h | buy | QQQ | 4.75 | — | entry |
| 2026-12-14T14:35 | MFI reversion · 1h | buy | MSFT | 4.75 | — | entry |
| 2026-12-14T14:35 | MFI reversion · 1h | buy | IWM | 4.75 | — | entry |
| 2026-12-14T14:35 | MFI reversion · 1h | buy | GOOGL | 4.75 | — | entry |
| 2026-12-14T14:35 | MFI reversion · 1h | buy | AAPL | 4.75 | — | entry |
| 2026-12-14T14:35 | MFI reversion · 1h | sell | UPRO | 6.53 | 0.05 | target is flat |
| 2026-12-14T14:35 | MFI reversion · 1h | sell | LABU | 5.21 | 0.04 | target is flat |
| 2026-12-14T14:35 | MFI reversion · 1h | sell | ETHU | 4.86 | 0.10 | target is flat |
| 2026-12-14T14:35 | Stochastic reversion · 1h | buy | BTC-USD | 2.78 | — | entry |
| 2026-12-14T14:35 | Stochastic reversion · 1h | sell | AAPL | 2.85 | -0.04 | stop-loss |
| 2026-12-14T14:35 | OBV trend · 1h | buy | SQQQ | 13.84 | — | entry |
| 2026-12-14T14:35 | Heikin-Ashi · 1h | sell | NVDA | 14.54 | 0.08 | target is flat |
| 2026-12-14T14:35 | MACD cross · 1h | buy | TQQQ | 3.66 | — | rebalance up |
| 2026-12-14T14:35 | MACD cross · 1h | buy | SPY | 3.57 | — | rebalance up |
| 2026-12-14T13:00 | EMA 20/50 cross · 1h | sell | ETH-USD | 14.15 | -0.16 | exit signal |
| 2026-12-14T12:00 | Parabolic SAR · 1h | sell | SOL-USD | 17.58 | -0.20 | exit signal |
| 2026-12-14T11:00 | VWAP reversion · 1h | buy | XRP-USD | 18.84 | — | entry signal |
| 2026-12-14T11:00 | VWAP reversion · 1h | buy | BTC-USD | 18.84 | — | entry signal |
| 2026-12-14T11:00 | EMA 20/50 cross · 1h | sell | DOGE-USD | 14.79 | -0.27 | exit signal |
| 2026-12-14T10:00 | Connors RSI(2) · 1h | buy | ETH-USD | 18.23 | — | entry signal |

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-16 14:44:05.000132+00:00 -> 2026-12-14 14:54:05.000132+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
