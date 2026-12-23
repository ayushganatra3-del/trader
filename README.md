# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-23T14:53:05.000115+00:00 · 110239 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £76.69 (-23.31%)

Closed trades 368, win rate 40.2%, fees £9.10, max drawdown -26.28%.

| Holding | Value £ | P/L £ |
|---|---:|---:|
| SOXL | 15.43 | +0.11 |

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | 2026-12-23 | NNI 12%, KOD 12%, KNOP 12%, FLG 12%, RBCAA 12%, PROK 12%, HOOD 12%, TEAM 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: <urlopen error timed out> |

### Market regime (QQQ, 2026-12-21)

**Correction** since 2026-11-13 · level correction · 3 distribution days in 25 sessions · timing exposure 0% · VXN 22.70 · VIX 17.00 · last follow-through day 2026-11-11

Best bullish scores: PLTR 6.6, AMZN 6.3, META 5.9, QQQ 5.5, AMD 5.0, TSLA 4.9

### AI bees (Jev: typesafe/jev-1.13)

Today: 14907 decisions in 2664 calls, $0.2042 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-23T14:53 | 2 / 19 / 10 | cash |  |
| Breezy | 2026-12-23T14:53 | 0 / 27 / 4 | cash |  |
| Boozy | 2026-12-23T14:53 | 4 / 26 / 1 | COIN 69% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| CCI reversion | SOXL | 3.16 | +16.17% | 12 |
| Z-score reversion | ETHU | 2.43 | +5.82% | 6 |
| CCI reversion | AMZN | 2.38 | +1.99% | 9 |
| RSI(14) reversion | BITX | 2.25 | +7.92% | 4 |
| RSI(14) reversion | ETHU | 2.25 | +6.09% | 4 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Copy: Warren Buffett (BRK-B) | copy | 121.04 | 21.04 | 0 | — | 7.17 | 2.41 | -7.50 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 113.47 | 13.47 | 54 | 42.6 | 8.58 | 1.88 | -9.11 | 23 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 104.86 | 4.86 | 39 | 53.8 | -0.56 | 0.12 | -20.87 | 28 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 103.16 | 3.16 | 1 | 100.0 | -1.00 | -0.44 | -10.18 | 0 |
| 5 | Copy: Insider buying | copy | 102.99 | 3.00 | 90 | 45.6 | 16.84 | 2.30 | -13.58 | 69 |
| 6 | Gap and go | momentum | 102.99 | 2.99 | 312 | 35.9 | 12.16 | 3.48 | -4.07 | 219 |
| 7 | Copy: Hedge-fund gurus (GURU) | copy | 100.91 | 0.91 | 0 | — | 0.77 | 0.30 | -11.91 | 1 |
| 8 | Three white soldiers · 1h | momentum | 100.54 | 0.54 | 39 | 28.2 | 4.86 | 1.25 | -3.51 | 22 |
| 9 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 10 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 11 | Hold SPY | benchmark | 98.78 | -1.22 | 0 | — | -4.37 | -0.89 | -10.89 | 1 |
| 12 | Day trade: Stocks in Play ORB | daytrade | 97.39 | -2.61 | 238 | 35.3 | -5.11 | -4.31 | -7.14 | 35 |
| 13 | Agent (rotation) | meta | 95.86 | -4.14 | 398 | 35.9 | -1.93 | -0.40 | -9.40 | 249 |
| 14 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -2.40 | -2.59 | -3.80 | 1 |
| 15 | Copy: Congress Democrats (NANC) | copy | 94.52 | -5.48 | 0 | — | -6.04 | -1.08 | -14.03 | 1 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 93.49 | -6.51 | 61 | 26.2 | -10.52 | -1.33 | -27.00 | 43 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 87.43 | -12.57 | 36 | 16.7 | -9.10 | -7.38 | -9.16 | 17 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -7.09 | -2.55 | -11.12 | 1 |
| 19 | Squeeze breakout · 1h | breakout | 85.55 | -14.45 | 110 | 24.5 | -5.89 | -1.60 | -12.81 | 58 |
| 20 | Opening range 30m | breakout | 83.75 | -16.25 | 669 | 36.0 | -8.48 | -2.43 | -10.11 | 494 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -13.21 | -0.88 | -26.65 | 3 |
| 22 | Agent (aggressive) | meta | 81.61 | -18.39 | 172 | 41.9 | 0.30 | 0.19 | -7.24 | 82 |
| 23 | Daily: Bullish score | daily | 80.53 | -19.47 | 28 | 21.4 | -12.28 | -2.81 | -15.17 | 18 |
| 24 | Trend pullback · 1h | trend | 79.27 | -20.73 | 152 | 20.4 | -15.14 | -5.74 | -15.69 | 39 |
| 25 | Copy: Cathie Wood (ARKK) | copy | 78.48 | -21.52 | 3 | 0.0 | -8.61 | -0.63 | -27.46 | 1 |
| 26 | Agent | meta | 76.69 | -23.31 | 368 | 40.2 | -16.65 | -3.50 | -21.03 | 193 |
| 27 | Opening range 15m | breakout | 74.12 | -25.88 | 863 | 34.1 | -15.84 | -4.23 | -17.52 | 643 |
| 28 | Parabolic SAR · 1h | trend | 73.66 | -26.34 | 303 | 29.0 | -29.79 | -5.17 | -34.15 | 188 |
| 29 | VWAP reversion · 1h | reversion | 72.53 | -27.47 | 244 | 39.8 | -22.31 | -3.97 | -22.82 | 123 |
| 30 | Volume breakout · 1h | breakout | 71.68 | -28.32 | 278 | 35.3 | -16.41 | -6.45 | -16.60 | 60 |
| 31 | Keltner breakout · 1h | breakout | 71.13 | -28.87 | 212 | 28.8 | -23.10 | -4.72 | -29.89 | 154 |
| 32 | ADX DI cross · 1h | trend | 69.87 | -30.13 | 371 | 21.6 | -32.94 | -5.09 | -37.42 | 292 |
| 33 | Connors RSI(2) · 1h | reversion | 69.23 | -30.77 | 327 | 40.1 | -14.95 | -7.21 | -15.61 | 96 |
| 34 | Ichimoku · 1h | trend | 67.92 | -32.08 | 150 | 16.0 | -22.97 | -5.54 | -23.47 | 96 |
| 35 | Bollinger breakout · 1h | breakout | 67.76 | -32.24 | 295 | 28.8 | -25.07 | -4.76 | -32.90 | 200 |
| 36 | Donchian 55/20 · 1h | breakout | 67.33 | -32.67 | 133 | 13.5 | -27.80 | -6.78 | -28.55 | 91 |
| 37 | Daily: Momentum burst | daily | 66.74 | -33.26 | 41 | 14.6 | -33.60 | -4.26 | -37.58 | 34 |
| 38 | Supertrend · 1h | trend | 65.71 | -34.29 | 294 | 24.8 | -31.93 | -4.90 | -35.70 | 202 |
| 39 | MACD zero-line · 1h | trend | 65.23 | -34.77 | 276 | 27.2 | -26.03 | -5.12 | -30.31 | 176 |
| 40 | RSI momentum · 1h | momentum | 64.40 | -35.60 | 269 | 19.0 | -30.34 | -5.65 | -35.15 | 182 |
| 41 | Donchian 20/10 · 1h | breakout | 64.18 | -35.82 | 258 | 23.3 | -30.21 | -5.24 | -35.55 | 184 |
| 42 | Stochastic reversion · 1h | reversion | 62.05 | -37.95 | 618 | 38.5 | -36.13 | -3.55 | -41.56 | 434 |
| 43 | Max aggression: 1-day momentum | meta | 61.61 | -38.39 | 48 | 29.2 | -25.34 | -0.61 | -55.29 | 34 |
| 44 | EMA 20/50 cross · 1h | trend | 61.07 | -38.93 | 185 | 10.8 | -26.82 | -5.76 | -29.56 | 114 |
| 45 | Hold BTC | benchmark | 60.11 | -39.90 | 7 | 14.3 | -43.00 | -4.49 | -49.83 | 1 |
| 46 | Heikin-Ashi · 1h | trend | 59.51 | -40.49 | 786 | 26.1 | -35.90 | -5.23 | -39.22 | 600 |
| 47 | ROC + volume · 1h | momentum | 57.72 | -42.28 | 638 | 29.3 | -34.52 | -5.37 | -40.08 | 321 |
| 48 | Triple EMA stack · 1h | trend | 57.26 | -42.74 | 248 | 15.3 | -29.53 | -5.92 | -32.15 | 153 |
| 49 | Max aggression: 5-day momentum | meta | 56.68 | -43.32 | 38 | 34.2 | -59.06 | -2.34 | -67.77 | 24 |
| 50 | EMA 9/21 cross · 1h | trend | 56.17 | -43.83 | 404 | 14.9 | -32.25 | -5.30 | -36.97 | 275 |
| 51 | OBV trend · 1h | momentum | 55.17 | -44.83 | 475 | 20.0 | -40.70 | -8.68 | -41.68 | 214 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -57.43 | -8.29 | -60.33 | 638 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -56.88 | -8.88 | -58.23 | 592 |
| 54 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.96 | -34.46 | -98.97 | 5453 |
| 55 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -83.62 | -26.07 | -83.67 | 1361 |
| 56 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.17 | -36.54 | -92.29 | 2254 |
| 57 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -89.18 | -24.09 | -89.38 | 1814 |
| 58 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -88.57 | -27.41 | -88.72 | 2145 |
| 59 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -82.83 | -22.68 | -82.88 | 1759 |
| 60 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.40 | -37.70 | -97.40 | 3273 |
| 61 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.55 | -38.52 | -95.59 | 3221 |
| 62 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -91.69 | -30.59 | -91.74 | 2182 |
| 63 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -76.95 | -26.26 | -77.32 | 1478 |
| 64 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.71 | -51.25 | -99.71 | 6083 |
| 65 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -47.59 | -6.50 | -52.82 | 486 |
| 66 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -90.70 | -26.79 | -90.89 | 2371 |
| 67 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.37 | -33.52 | -93.39 | 2969 |
| 68 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.74 | -52.45 | -99.74 | 5757 |
| 69 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -91.80 | -32.78 | -92.12 | 2113 |
| 70 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -53.61 | -22.97 | -53.61 | 666 |
| 71 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -83.88 | -23.94 | -84.66 | 1886 |
| 72 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -56.79 | -9.48 | -59.17 | 1142 |
| 73 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.08 | -42.73 | -96.10 | 3058 |
| 74 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -33.53 | -3.87 | -35.78 | 217 |
| 75 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -43.30 | -5.68 | -49.27 | 482 |
| 76 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.17 | -51.54 | -99.18 | 4960 |
| 77 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 78 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -67.96 | -18.81 | -68.49 | 1215 |
| 79 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.34 | -33.75 | -93.54 | 2615 |
| 80 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -38.66 | -3.89 | -45.08 | 261 |
| 81 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -39.10 | -4.31 | -42.47 | 422 |
| 82 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -81.56 | -26.14 | -82.65 | 1567 |
| 83 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.73 | -56.11 | -99.73 | 6214 |
| 84 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.32 | -27.84 | -92.33 | 2431 |
| 85 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.39 | -22.40 | -86.41 | 1919 |
| 86 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.75 | -28.55 | -91.77 | 2082 |
| 87 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.36 | -45.89 | -98.37 | 3947 |
| 88 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.43 | -40.39 | -90.63 | 2222 |
| 89 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -64.61 | -22.97 | -66.16 | 812 |
| 90 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -64.05 | -16.04 | -65.28 | 1086 |
| 91 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.61 | -16.61 | -86.64 | 1811 |
| 92 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.24 | -44.90 | -98.26 | 4276 |
| 93 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.90 | -95.59 | -99.90 | 7807 |
| 94 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 95 | MFI reversion · 1h ⛔ | reversion | 49.66 | -50.34 | 717 | 32.2 | -33.64 | -4.45 | -42.06 | 183 |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -38.70 | -4.80 | -44.18 | 260 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-23T14:50 | Day trade: Stocks in Play ORB | sell | TQQQ | 24.57 | 0.40 | target is flat |
| 2026-12-23T14:50 | Opening range 15m | buy | TNA | 18.54 | — | entry signal |
| 2026-12-23T14:50 | Opening range 15m | buy | TECL | 18.54 | — | entry signal |
| 2026-12-23T14:50 | Opening range 15m | buy | SOXL | 18.54 | — | entry signal |
| 2026-12-23T14:50 | Opening range 15m | buy | IWM | 18.54 | — | entry signal |
| 2026-12-23T14:45 | Day trade: Open breakout · TQQQ/SQQQ | buy | TQQQ | 104.85 | — | entry |
| 2026-12-23T14:45 | Agent (aggressive) | buy | SOXL | 40.66 | — | following CCI reversion |
| 2026-12-23T14:45 | Agent | buy | SOXL | 15.32 | — | following CCI reversion |
| 2026-12-23T14:40 | Day trade: Stocks in Play ORB | buy | TQQQ | 24.18 | — | entry |
| 2026-12-23T14:40 | Day trade: Stocks in Play ORB | buy | TNA | 24.18 | — | entry |
| 2026-12-23T14:40 | Day trade: Stocks in Play ORB | buy | QQQ | 24.18 | — | entry |
| 2026-12-23T14:40 | Day trade: Stocks in Play ORB | buy | IWM | 24.18 | — | entry |
| 2026-12-23T14:36 | Copy: Insider buying | buy | KOD | 7.18 | — | entry |
| 2026-12-23T14:35 | Max aggression: 5-day momentum | buy | BITX | 55.95 | — | entry |
| 2026-12-23T14:35 | Max aggression: 1-day momentum | buy | BITX | 60.82 | — | entry |
| 2026-12-23T14:35 | Max aggression: 1-day momentum | sell | SQQQ | 60.82 | -0.82 | target is flat |
| 2026-12-23T14:35 | Day trade: ORB 5m · TQQQ/SQQQ | buy | TQQQ | 91.67 | — | entry |
| 2026-12-23T14:35 | Volume breakout · 1h | buy | META | 17.92 | — | entry |
| 2026-12-23T14:35 | Volume breakout · 1h | sell | AMZN | 18.24 | 0.18 | target is flat |
| 2026-12-23T14:35 | Bollinger breakout · 1h | buy | META | 3.39 | — | rebalance up |
| 2026-12-23T14:35 | Bollinger breakout · 1h | buy | BITX | 10.08 | — | rebalance up |
| 2026-12-23T14:35 | Donchian 20/10 · 1h | buy | BITX | 2.75 | — | entry |
| 2026-12-23T14:35 | OBV trend · 1h | buy | QQQ | 1.00 | — | entry |
| 2026-12-23T14:35 | OBV trend · 1h | buy | IWM | 5.00 | — | entry |
| 2026-12-23T14:35 | OBV trend · 1h | sell | ETHU | 6.00 | -0.12 | target is flat |
| 2026-12-23T14:35 | ROC + volume · 1h | sell | ETHU | 14.19 | -0.29 | target is flat |
| 2026-12-23T14:25 | OBV trend · 1h | buy | SOL-USD | 2.83 | — | entry |
| 2026-12-23T14:25 | OBV trend · 1h | sell | ETH-USD | 2.83 | -0.03 | stop-loss |
| 2026-12-23T14:25 | Triple EMA stack · 1h | sell | ETH-USD | 3.30 | -0.06 | stop-loss |
| 2026-12-23T14:25 | EMA 20/50 cross · 1h | sell | ETH-USD | 1.70 | -0.05 | stop-loss |
| 2026-12-23T14:00 | Connors RSI(2) · 1h | buy | DOGE-USD | 17.37 | — | entry signal |
| 2026-12-23T14:00 | Connors RSI(2) · 1h | buy | BTC-USD | 17.37 | — | entry signal |
| 2026-12-23T14:00 | Donchian 20/10 · 1h | sell | DOGE-USD | 2.75 | 0.03 | exit signal |
| 2026-12-23T14:00 | Trend pullback · 1h | sell | SOL-USD | 19.61 | -0.33 | exit signal |
| 2026-12-23T13:45 | RSI momentum · 1h | sell | DOGE-USD | 3.30 | -0.10 | stop-loss |
| 2026-12-23T13:00 | Stochastic reversion · 1h | buy | DOGE-USD | 5.62 | — | entry signal |
| 2026-12-23T12:00 | Stochastic reversion · 1h | buy | SOL-USD | 6.18 | — | entry signal |
| 2026-12-23T10:00 | Parabolic SAR · 1h | sell | BTC-USD | 5.05 | -0.01 | exit signal |
| 2026-12-23T09:00 | MACD zero-line · 1h | sell | BTC-USD | 13.29 | 0.01 | exit signal |
| 2026-12-23T08:00 | Connors RSI(2) · 1h | sell | SOL-USD | 17.48 | 0.15 | exit signal |

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
