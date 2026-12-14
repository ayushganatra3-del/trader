# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-14T15:14:05.000138+00:00 · 97439 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £74.51 (-25.49%)

Closed trades 336, win rate 38.4%, fees £8.46, max drawdown -26.28%.

| Holding | Value £ | P/L £ |
|---|---:|---:|
| SQQQ | 29.72 | -0.14 |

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

Today: 15705 decisions in 2721 calls, $0.2134 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-14T15:14 | 3 / 10 / 17 | cash |  |
| Breezy | 2026-12-14T15:14 | 0 / 28 / 2 | cash |  |
| Boozy | 2026-12-14T15:14 | 5 / 21 / 4 | MSTR 62% |  |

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
| 1 | Copy: Warren Buffett (BRK-B) | copy | 114.84 | 14.84 | 0 | — | 8.01 | 2.65 | -5.83 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 111.31 | 11.31 | 49 | 42.9 | 7.86 | 1.50 | -9.11 | 26 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 109.84 | 9.84 | 34 | 55.9 | 6.76 | 1.15 | -15.01 | 27 |
| 4 | Gap and go | momentum | 102.43 | 2.43 | 273 | 33.0 | 12.40 | 3.75 | -4.07 | 203 |
| 5 | Daily: SMA 20/50 cross · AAPL | daily | 101.94 | 1.94 | 0 | — | -2.12 | -0.41 | -6.60 | 0 |
| 6 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 7 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 97.09 | -2.91 | 0 | — | -4.19 | -0.70 | -12.28 | 1 |
| 9 | Three white soldiers · 1h | momentum | 96.32 | -3.68 | 33 | 24.2 | -0.92 | -0.63 | -4.59 | 21 |
| 10 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -4.72 | -3.74 | -4.88 | 1 |
| 11 | Copy: Insider buying | copy | 95.18 | -4.82 | 80 | 46.2 | 0.89 | 0.32 | -13.58 | 65 |
| 12 | Hold SPY | benchmark | 94.89 | -5.11 | 0 | — | -8.67 | -2.09 | -11.39 | 1 |
| 13 | Day trade: Stocks in Play ORB | daytrade | 92.08 | -7.92 | 214 | 32.2 | -8.27 | -7.39 | -9.03 | 47 |
| 14 | Agent (rotation) | meta | 91.20 | -8.80 | 335 | 32.5 | -4.90 | -1.31 | -8.94 | 259 |
| 15 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 90.48 | -9.52 | 54 | 24.1 | -11.80 | -1.58 | -24.71 | 43 |
| 16 | Copy: Congress Democrats (NANC) | copy | 90.17 | -9.83 | 0 | — | -12.79 | -2.58 | -15.59 | 1 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 88.43 | -11.57 | 33 | 18.2 | -10.17 | -7.13 | -11.21 | 19 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -13.62 | -3.68 | -14.15 | 1 |
| 19 | Opening range 30m | breakout | 86.65 | -13.35 | 595 | 35.1 | -0.67 | -0.09 | -10.11 | 491 |
| 20 | Trend pullback · 1h | trend | 85.40 | -14.60 | 131 | 22.1 | -8.05 | -6.49 | -9.39 | 18 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.09 | -0.99 | -26.65 | 5 |
| 22 | Squeeze breakout · 1h | breakout | 80.15 | -19.85 | 101 | 19.8 | -14.75 | -5.23 | -14.75 | 60 |
| 23 | Agent (aggressive) | meta | 79.53 | -20.47 | 155 | 40.6 | -5.17 | -1.36 | -11.99 | 92 |
| 24 | Daily: Bullish score | daily | 79.47 | -20.53 | 27 | 22.2 | -18.08 | -4.60 | -18.30 | 18 |
| 25 | Opening range 15m | breakout | 76.37 | -23.63 | 776 | 32.9 | -12.91 | -3.36 | -17.13 | 651 |
| 26 | VWAP reversion · 1h | reversion | 75.27 | -24.73 | 225 | 40.4 | -21.57 | -3.74 | -23.97 | 143 |
| 27 | Agent | meta | 74.51 | -25.49 | 336 | 38.4 | -20.79 | -4.37 | -23.45 | 213 |
| 28 | Connors RSI(2) · 1h | reversion | 72.73 | -27.27 | 292 | 39.4 | -16.53 | -6.70 | -17.37 | 78 |
| 29 | Copy: Cathie Wood (ARKK) | copy | 72.53 | -27.47 | 3 | 0.0 | -19.07 | -2.07 | -28.18 | 1 |
| 30 | Volume breakout · 1h | breakout | 71.83 | -28.17 | 235 | 33.6 | -18.83 | -8.23 | -19.40 | 53 |
| 31 | Parabolic SAR · 1h | trend | 70.48 | -29.52 | 284 | 28.9 | -28.52 | -6.02 | -29.44 | 194 |
| 32 | Max aggression: 5-day momentum | meta | 69.53 | -30.47 | 33 | 36.4 | -60.61 | -2.94 | -67.33 | 24 |
| 33 | Keltner breakout · 1h | breakout | 68.21 | -31.79 | 181 | 24.3 | -28.74 | -6.47 | -29.86 | 137 |
| 34 | Ichimoku · 1h | trend | 67.68 | -32.32 | 145 | 14.5 | -27.53 | -6.66 | -27.68 | 99 |
| 35 | Donchian 55/20 · 1h | breakout | 67.27 | -32.73 | 120 | 13.3 | -32.29 | -8.05 | -32.57 | 80 |
| 36 | ADX DI cross · 1h | trend | 67.19 | -32.81 | 339 | 20.6 | -40.15 | -6.67 | -42.42 | 303 |
| 37 | Daily: Momentum burst | daily | 64.25 | -35.75 | 39 | 15.4 | -37.63 | -5.11 | -37.84 | 32 |
| 38 | Supertrend · 1h | trend | 62.87 | -37.13 | 270 | 21.5 | -38.15 | -6.43 | -38.73 | 207 |
| 39 | Max aggression: 1-day momentum | meta | 61.98 | -38.02 | 42 | 26.2 | -61.19 | -3.89 | -61.61 | 35 |
| 40 | Bollinger breakout · 1h | breakout | 61.41 | -38.59 | 264 | 24.2 | -36.07 | -8.84 | -36.80 | 194 |
| 41 | Stochastic reversion · 1h | reversion | 61.36 | -38.64 | 532 | 36.7 | -34.98 | -3.47 | -38.41 | 427 |
| 42 | MACD zero-line · 1h | trend | 60.39 | -39.61 | 246 | 21.5 | -31.35 | -7.02 | -31.57 | 189 |
| 43 | RSI momentum · 1h | momentum | 60.19 | -39.81 | 249 | 16.5 | -38.90 | -7.94 | -39.32 | 178 |
| 44 | Hold BTC | benchmark | 59.71 | -40.29 | 7 | 14.3 | -43.99 | -4.99 | -51.56 | 1 |
| 45 | EMA 20/50 cross · 1h | trend | 59.50 | -40.50 | 171 | 9.4 | -35.44 | -8.87 | -35.75 | 114 |
| 46 | Donchian 20/10 · 1h | breakout | 59.06 | -40.94 | 235 | 19.1 | -37.83 | -7.33 | -38.23 | 179 |
| 47 | Heikin-Ashi · 1h | trend | 57.90 | -42.10 | 713 | 24.8 | -42.50 | -7.16 | -43.35 | 612 |
| 48 | Triple EMA stack · 1h | trend | 55.94 | -44.06 | 225 | 13.8 | -37.14 | -8.45 | -37.30 | 145 |
| 49 | ROC + volume · 1h | momentum | 55.35 | -44.66 | 567 | 26.8 | -39.67 | -7.01 | -40.27 | 310 |
| 50 | OBV trend · 1h | momentum | 55.18 | -44.82 | 430 | 18.8 | -44.50 | -9.90 | -44.75 | 210 |
| 51 | EMA 9/21 cross · 1h | trend | 54.27 | -45.73 | 378 | 13.5 | -39.91 | -7.92 | -40.46 | 285 |
| 52 | MFI reversion · 1h | reversion | 52.54 | -47.46 | 678 | 33.0 | -38.19 | -5.35 | -41.99 | 189 |
| 53 | MACD cross · 1h | trend | 51.88 | -48.12 | 618 | 22.3 | -53.83 | -8.25 | -54.64 | 494 |
| 54 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -58.66 | -9.17 | -59.72 | 664 |
| 55 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -58.35 | -9.58 | -59.34 | 588 |
| 56 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -99.15 | -39.41 | -99.15 | 5419 |
| 57 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -84.06 | -29.70 | -84.09 | 1398 |
| 58 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.32 | -41.16 | -93.33 | 2300 |
| 59 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -90.87 | -26.46 | -90.89 | 1850 |
| 60 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.91 | -30.24 | -89.93 | 2157 |
| 61 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -84.32 | -23.65 | -84.39 | 1731 |
| 62 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.92 | -42.40 | -97.92 | 3312 |
| 63 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -96.05 | -41.77 | -96.06 | 3211 |
| 64 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.33 | -31.35 | -92.40 | 2112 |
| 65 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -79.20 | -29.09 | -79.22 | 1489 |
| 66 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.73 | -51.39 | -99.73 | 6229 |
| 67 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.91 | -32.17 | -92.92 | 2435 |
| 68 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.29 | -32.02 | -93.29 | 2934 |
| 69 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.79 | -57.35 | -99.79 | 5870 |
| 70 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.69 | -36.85 | -92.71 | 2137 |
| 71 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -51.38 | -19.17 | -51.40 | 647 |
| 72 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -82.72 | -23.46 | -82.74 | 1770 |
| 73 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -58.70 | -11.05 | -59.57 | 1153 |
| 74 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.80 | -46.17 | -96.82 | 3036 |
| 75 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -40.60 | -4.35 | -47.90 | 226 |
| 76 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -47.68 | -7.07 | -49.33 | 494 |
| 77 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.17 | -52.44 | -99.17 | 5084 |
| 78 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 79 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -71.05 | -21.62 | -71.05 | 1203 |
| 80 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -94.43 | -37.30 | -94.43 | 2625 |
| 81 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -37.95 | -4.33 | -40.23 | 426 |
| 82 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -38.60 | -4.15 | -44.59 | 256 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.73 | -28.59 | -82.74 | 1552 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.74 | -57.56 | -99.74 | 6368 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.64 | -28.85 | -92.64 | 2518 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -85.59 | -20.80 | -85.61 | 2024 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.85 | -28.84 | -91.86 | 2121 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.32 | -45.86 | -98.32 | 4020 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.61 | -40.47 | -90.63 | 2187 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -67.05 | -27.84 | -67.05 | 768 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -66.81 | -19.50 | -66.86 | 1080 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -85.93 | -16.25 | -86.00 | 1857 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.23 | -43.20 | -98.23 | 4395 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.92 | -85.87 | -99.92 | 7920 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -41.47 | -5.33 | -45.35 | 259 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-14T15:10 | Agent (rotation) | sell | TSLA | 7.58 | -0.03 | selected signal exited |
| 2026-12-14T15:10 | Agent (rotation) | sell | LABU | 7.60 | 0.03 | selected signal exited |
| 2026-12-14T15:10 | Gap and go | sell | TSLA | 25.60 | -0.09 | exit signal |
| 2026-12-14T15:10 | Gap and go | sell | LABU | 25.89 | 0.10 | stop-loss |
| 2026-12-14T15:05 | Agent (rotation) | buy | TSLA | 7.61 | — | entry |
| 2026-12-14T15:05 | Agent (rotation) | buy | ETHU | 7.61 | — | entry |
| 2026-12-14T15:05 | Day trade: Stocks in Play ORB | buy | TECL | 23.07 | — | entry |
| 2026-12-14T15:05 | Opening range 30m | buy | ETHU | 21.72 | — | entry signal |
| 2026-12-14T15:05 | Opening range 30m | buy | AMD | 21.72 | — | entry signal |
| 2026-12-14T15:05 | Opening range 15m | buy | ETHU | 8.18 | — | entry signal |
| 2026-12-14T15:05 | Gap and go | buy | TSLA | 25.69 | — | entry signal |
| 2026-12-14T15:05 | Gap and go | buy | ETHU | 25.69 | — | entry signal |
| 2026-12-14T15:00 | Agent (rotation) | sell | TNA | 7.49 | -0.08 | selected signal exited |
| 2026-12-14T15:00 | Day trade: Noise-area momentum · TQQQ/SQQQ | buy | TQQQ | 110.97 | — | entry |
| 2026-12-14T15:00 | Agent (aggressive) | buy | SQQQ | 39.86 | — | following Z-score reversion, CCI reversion, RSI(14) reversion |
| 2026-12-14T15:00 | Agent | buy | SQQQ | 29.86 | — | following Z-score reversion, CCI reversion, RSI(14) reversion |
| 2026-12-14T15:00 | Connors RSI(2) · 1h | sell | ETH-USD | 18.03 | -0.20 | exit signal |
| 2026-12-14T15:00 | Opening range 15m | buy | LABU | 10.91 | — | entry |
| 2026-12-14T15:00 | Opening range 15m | sell | TNA | 9.51 | -0.12 | exit signal |
| 2026-12-14T15:00 | Opening range 15m | sell | IWM | 9.58 | -0.05 | exit signal |
| 2026-12-14T15:00 | Gap and go | sell | TNA | 25.59 | -0.28 | exit signal |
| 2026-12-14T14:55 | Agent (rotation) | sell | TSLA | 7.46 | -0.11 | selected signal exited |
| 2026-12-14T14:55 | Gap and go | sell | TSLA | 25.42 | -0.37 | stop-loss |
| 2026-12-14T14:50 | Day trade: Stocks in Play ORB | sell | TECL | 23.02 | 0.09 | target is flat |
| 2026-12-14T14:50 | Opening range 15m | buy | UPRO | 9.63 | — | entry signal |
| 2026-12-14T14:50 | Opening range 15m | buy | TNA | 9.63 | — | entry signal |
| 2026-12-14T14:50 | Opening range 15m | buy | TECL | 9.63 | — | entry signal |
| 2026-12-14T14:50 | Opening range 15m | buy | SPY | 9.63 | — | entry signal |
| 2026-12-14T14:50 | Opening range 15m | buy | SOXL | 9.63 | — | entry signal |
| 2026-12-14T14:50 | Opening range 15m | buy | IWM | 9.63 | — | entry signal |
| 2026-12-14T14:50 | Opening range 15m | buy | AMZN | 9.63 | — | entry signal |
| 2026-12-14T14:50 | Opening range 15m | buy | AMD | 9.63 | — | entry signal |
| 2026-12-14T14:45 | Agent (rotation) | buy | TNA | 7.58 | — | entry |
| 2026-12-14T14:45 | Day trade: Stocks in Play ORB | buy | ETHU | 22.91 | — | entry |
| 2026-12-14T14:45 | Day trade: Stocks in Play ORB | buy | BITX | 22.91 | — | entry |
| 2026-12-14T14:45 | Gap and go | buy | TNA | 25.87 | — | entry signal |
| 2026-12-14T14:40 | Agent (rotation) | buy | TSLA | 7.57 | — | entry |
| 2026-12-14T14:40 | Agent (rotation) | buy | LABU | 7.57 | — | entry |
| 2026-12-14T14:40 | Day trade: Stocks in Play ORB | buy | TECL | 22.93 | — | entry |
| 2026-12-14T14:40 | Day trade: Stocks in Play ORB | buy | SOXL | 22.93 | — | entry |

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-16 15:14:05.000138+00:00 -> 2026-12-14 15:24:05.000138+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
