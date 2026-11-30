# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-11-30T15:20:05.000134+00:00 · 79240 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £74.78 (-25.22%)

Closed trades 254, win rate 35.4%, fees £6.95, max drawdown -25.70%.

| Holding | Value £ | P/L £ |
|---|---:|---:|
| LABU | 14.63 | -0.43 |
| UPRO | 15.00 | -0.06 |

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | 2026-11-27 | SHMD 12%, PLTR 12%, COHR 12%, KNOP 12%, BORR 12%, BH 12%, PAM 12%, TEAM 12% | Refresh failed: OpenInsider unreachable: GET https://openinsider.com/screener: <urlopen error [Errno 111] Connection refused> | GET http://openinsider.com/screener: <urlopen error timed out> |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: The read operation timed out |

### Market regime (QQQ, 2026-11-27)

**Correction** since 2026-11-13 · level correction · 5 distribution days in 25 sessions · timing exposure 0% · VXN 33.34 · VIX 23.81 · last follow-through day 2026-11-11

Best bullish scores: AAPL 6.6, TSLA 6.2, SQQQ 6.0, LABU 3.9, META 3.7, PLTR 2.9

### AI bees (Jev: typesafe/jev-1.13)

Today: 14070 decisions in 2367 calls, $0.1901 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-11-30T15:20 | 3 / 19 / 8 | cash |  |
| Breezy | 2026-11-30T15:20 | 0 / 30 / 0 | cash |  |
| Boozy | 2026-11-30T15:20 | 4 / 26 / 0 | MSTR 58% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| Bollinger reversion | MSFT | 2.00 | +0.70% | 5 |
| Triple EMA stack | TNA | 1.94 | +3.37% | 4 |
| Parabolic SAR | MSFT | 1.93 | +0.89% | 3 |
| Triple EMA stack | LABU | 1.93 | +7.62% | 4 |
| ROC + volume | UPRO | 1.87 | +9.02% | 5 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 123.12 | 23.12 | 28 | 64.3 | 24.21 | 3.59 | -5.42 | 27 |
| 2 | Copy: Warren Buffett (BRK-B) | copy | 116.75 | 16.75 | 0 | — | 15.68 | 5.25 | -4.89 | 1 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 109.27 | 9.27 | 42 | 42.9 | 1.31 | 0.39 | -9.32 | 32 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 105.83 | 5.83 | 0 | — | 7.20 | 1.97 | -6.60 | 0 |
| 5 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 6 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 7 | Gap and go | momentum | 99.43 | -0.57 | 229 | 32.3 | 1.96 | 0.70 | -7.46 | 212 |
| 8 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 97.75 | -2.25 | 45 | 26.7 | -5.67 | -0.66 | -17.64 | 43 |
| 9 | Copy: Hedge-fund gurus (GURU) | copy | 97.00 | -3.00 | 0 | — | -2.49 | -0.40 | -12.24 | 1 |
| 10 | Copy: Insider buying | copy | 96.94 | -3.06 | 67 | 43.3 | 4.44 | 0.98 | -14.79 | 64 |
| 11 | Hold SPY | benchmark | 96.55 | -3.45 | 0 | — | -4.25 | -1.01 | -11.71 | 1 |
| 12 | Agent (rotation) | meta | 96.17 | -3.83 | 241 | 29.9 | 3.46 | 1.16 | -4.98 | 162 |
| 13 | Three white soldiers · 1h | momentum | 96.16 | -3.85 | 25 | 16.0 | -2.70 | -2.02 | -6.33 | 25 |
| 14 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -4.22 | -2.65 | -7.38 | 1 |
| 15 | Day trade: Stocks in Play ORB | daytrade | 95.05 | -4.95 | 177 | 32.8 | -2.51 | -2.72 | -3.52 | 51 |
| 16 | Copy: Congress Democrats (NANC) | copy | 91.64 | -8.36 | 0 | — | -9.80 | -2.04 | -17.03 | 1 |
| 17 | Trend pullback · 1h | trend | 90.45 | -9.55 | 118 | 23.7 | -4.42 | -3.66 | -6.75 | 16 |
| 18 | Opening range 30m | breakout | 89.31 | -10.69 | 503 | 35.2 | -4.90 | -1.39 | -12.94 | 532 |
| 19 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 89.28 | -10.72 | 29 | 17.2 | -10.47 | -7.41 | -11.13 | 22 |
| 20 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -12.73 | -2.73 | -20.94 | 1 |
| 21 | Daily: Bullish score | daily | 83.48 | -16.52 | 20 | 20.0 | -15.03 | -3.34 | -19.56 | 16 |
| 22 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -14.04 | -0.87 | -26.65 | 6 |
| 23 | VWAP reversion · 1h | reversion | 82.23 | -17.77 | 193 | 40.4 | -14.42 | -2.71 | -20.49 | 151 |
| 24 | Squeeze breakout · 1h | breakout | 81.26 | -18.74 | 87 | 18.4 | -18.96 | -6.86 | -18.96 | 70 |
| 25 | Opening range 15m | breakout | 80.95 | -19.05 | 631 | 33.0 | -14.32 | -3.84 | -22.04 | 655 |
| 26 | Max aggression: 5-day momentum | meta | 78.42 | -21.58 | 28 | 39.3 | -50.08 | -2.38 | -67.33 | 22 |
| 27 | Parabolic SAR · 1h | trend | 77.08 | -22.92 | 221 | 27.1 | -29.65 | -7.32 | -31.24 | 184 |
| 28 | Volume breakout · 1h | breakout | 76.61 | -23.39 | 183 | 30.1 | -21.35 | -8.84 | -21.69 | 70 |
| 29 | Agent (aggressive) | meta | 75.66 | -24.34 | 116 | 32.8 | -13.16 | -3.69 | -15.42 | 84 |
| 30 | Connors RSI(2) · 1h | reversion | 75.58 | -24.42 | 253 | 39.1 | -15.07 | -6.74 | -15.22 | 59 |
| 31 | Agent | meta | 74.78 | -25.22 | 254 | 35.4 | -26.15 | -5.84 | -26.99 | 189 |
| 32 | Keltner breakout · 1h | breakout | 73.57 | -26.43 | 147 | 23.8 | -27.15 | -6.78 | -28.14 | 161 |
| 33 | Donchian 55/20 · 1h | breakout | 73.42 | -26.58 | 93 | 12.9 | -28.72 | -7.57 | -29.18 | 78 |
| 34 | Ichimoku · 1h | trend | 72.37 | -27.63 | 121 | 14.9 | -27.46 | -6.90 | -28.53 | 95 |
| 35 | Daily: Momentum burst | daily | 71.92 | -28.08 | 31 | 16.1 | -31.38 | -4.23 | -35.32 | 25 |
| 36 | ADX DI cross · 1h | trend | 71.56 | -28.44 | 274 | 19.7 | -36.11 | -6.65 | -38.38 | 280 |
| 37 | Copy: Cathie Wood (ARKK) | copy | 71.21 | -28.79 | 3 | 0.0 | -21.30 | -2.48 | -33.66 | 1 |
| 38 | Max aggression: 1-day momentum | meta | 70.82 | -29.18 | 35 | 28.6 | -52.17 | -3.11 | -63.62 | 36 |
| 39 | Supertrend · 1h | trend | 68.64 | -31.36 | 225 | 18.7 | -34.20 | -6.37 | -38.44 | 218 |
| 40 | Hold BTC | benchmark | 68.53 | -31.47 | 3 | 0.0 | -29.36 | -5.16 | -36.10 | 1 |
| 41 | Stochastic reversion · 1h | reversion | 68.19 | -31.81 | 428 | 40.2 | -31.91 | -3.27 | -42.95 | 416 |
| 42 | Bollinger breakout · 1h | breakout | 67.79 | -32.21 | 220 | 23.2 | -32.88 | -8.85 | -33.38 | 213 |
| 43 | OBV trend · 1h | momentum | 65.51 | -34.49 | 341 | 19.1 | -36.77 | -9.13 | -37.79 | 206 |
| 44 | MACD zero-line · 1h | trend | 65.15 | -34.85 | 206 | 16.5 | -31.55 | -8.18 | -33.87 | 182 |
| 45 | RSI momentum · 1h | momentum | 64.08 | -35.92 | 208 | 15.4 | -39.63 | -8.50 | -41.18 | 187 |
| 46 | EMA 20/50 cross · 1h | trend | 63.59 | -36.41 | 137 | 8.8 | -35.57 | -10.01 | -36.27 | 114 |
| 47 | Donchian 20/10 · 1h | breakout | 63.44 | -36.56 | 188 | 17.0 | -38.00 | -8.29 | -40.96 | 202 |
| 48 | Triple EMA stack · 1h | trend | 63.34 | -36.66 | 181 | 14.9 | -37.86 | -9.30 | -39.28 | 145 |
| 49 | MFI reversion · 1h | reversion | 62.83 | -37.16 | 535 | 34.2 | -36.88 | -5.70 | -39.13 | 187 |
| 50 | ROC + volume · 1h | momentum | 62.22 | -37.78 | 477 | 26.8 | -38.13 | -7.18 | -40.12 | 341 |
| 51 | Heikin-Ashi · 1h | trend | 62.08 | -37.92 | 581 | 22.0 | -43.84 | -8.19 | -47.23 | 621 |
| 52 | EMA 9/21 cross · 1h | trend | 59.46 | -40.54 | 322 | 12.7 | -42.10 | -9.23 | -44.90 | 296 |
| 53 | MACD cross · 1h | trend | 59.04 | -40.96 | 502 | 20.9 | -49.14 | -9.11 | -52.43 | 500 |
| 54 | Agent (ML meta-label) | meta | 55.07 | -44.93 | 2077 | 25.4 | -26.06 | -3.38 | -30.22 | 328 |
| 55 | CCI reversion · 1h | reversion | 54.31 | -45.69 | 479 | 38.6 | -50.46 | -7.92 | -55.27 | 489 |
| 56 | VWAP momentum · 1h | momentum | 52.76 | -47.23 | 1129 | 21.3 | -56.19 | -11.22 | -58.11 | 1161 |
| 57 | Bollinger reversion · 1h | reversion | 51.76 | -48.24 | 418 | 36.4 | -40.46 | -4.90 | -45.29 | 428 |
| 58 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -55.62 | -9.14 | -57.73 | 683 |
| 59 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -54.45 | -8.72 | -59.23 | 585 |
| 60 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.92 | -39.50 | -98.92 | 5295 |
| 61 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -82.86 | -30.92 | -82.86 | 1374 |
| 62 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.53 | -41.55 | -93.56 | 2342 |
| 63 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -89.41 | -28.49 | -89.44 | 1837 |
| 64 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.79 | -32.17 | -89.99 | 2173 |
| 65 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -87.30 | -24.22 | -87.38 | 1882 |
| 66 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -98.00 | -45.12 | -98.01 | 3328 |
| 67 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -96.46 | -45.12 | -96.48 | 3321 |
| 68 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.87 | -32.42 | -92.92 | 2074 |
| 69 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -80.99 | -32.56 | -81.38 | 1525 |
| 70 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.67 | -54.54 | -99.67 | 6162 |
| 71 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -91.96 | -33.00 | -92.09 | 2435 |
| 72 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -94.22 | -34.46 | -94.23 | 3088 |
| 73 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.79 | -60.34 | -99.79 | 5967 |
| 74 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.85 | -41.22 | -92.86 | 2202 |
| 75 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -48.84 | -18.29 | -49.84 | 645 |
| 76 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -76.97 | -21.92 | -77.41 | 1602 |
| 77 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -97.21 | -47.50 | -97.23 | 3161 |
| 78 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.03 | -55.64 | -99.03 | 5007 |
| 79 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 80 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -68.77 | -22.53 | -69.10 | 1202 |
| 81 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -94.03 | -40.42 | -94.13 | 2618 |
| 82 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -42.79 | -5.49 | -50.84 | 285 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.53 | -29.44 | -82.93 | 1621 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.71 | -64.68 | -99.71 | 6360 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -91.53 | -30.76 | -91.53 | 2443 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -83.41 | -20.17 | -83.48 | 1970 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.68 | -33.10 | -91.69 | 2119 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.09 | -46.64 | -98.09 | 3963 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -89.29 | -42.53 | -89.34 | 2160 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -66.49 | -26.84 | -67.04 | 772 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -70.12 | -23.71 | -70.76 | 1143 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -84.31 | -19.03 | -84.38 | 1807 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -97.88 | -46.93 | -97.88 | 4289 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.93 | -96.58 | -99.93 | 8130 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -43.14 | -5.89 | -51.95 | 292 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-11-30T15:15 | Day trade: Stocks in Play ORB | sell | MSTR | 23.42 | -0.51 | target is flat |
| 2026-11-30T15:15 | Day trade: ORB 5m · TQQQ/SQQQ | sell | TQQQ | 97.75 | -1.17 | target is flat |
| 2026-11-30T15:15 | Opening range 30m | buy | SQQQ | 22.33 | — | entry signal |
| 2026-11-30T15:15 | Opening range 30m | buy | GOOGL | 22.33 | — | entry signal |
| 2026-11-30T15:15 | Opening range 15m | buy | SQQQ | 20.24 | — | entry signal |
| 2026-11-30T15:15 | Opening range 15m | buy | GOOGL | 20.24 | — | entry signal |
| 2026-11-30T15:10 | Agent | sell | MSFT | 15.19 | -0.09 | selected signal exited |
| 2026-11-30T15:00 | Agent (rotation) | sell | WWB | 3.90 | -0.03 | selected signal exited |
| 2026-11-30T15:00 | Agent (rotation) | sell | PEPG | 4.15 | 0.20 | selected signal exited |
| 2026-11-30T15:00 | Agent (rotation) | sell | ANAB | 3.98 | 0.04 | selected signal exited |
| 2026-11-30T15:00 | Copy: Insider buying | buy | TEAM | 12.24 | — | entry |
| 2026-11-30T15:00 | Copy: Insider buying | buy | PAM | 12.24 | — | entry |
| 2026-11-30T15:00 | Copy: Insider buying | buy | BH | 12.24 | — | entry |
| 2026-11-30T15:00 | Copy: Insider buying | sell | WWB | 11.37 | -0.23 | target is flat |
| 2026-11-30T15:00 | Copy: Insider buying | sell | PEPG | 13.17 | 1.80 | target is flat |
| 2026-11-30T15:00 | Copy: Insider buying | sell | ANAB | 12.19 | 0.90 | target is flat |
| 2026-11-30T15:00 | Gap and go | sell | TECL | 24.60 | -0.25 | exit signal |
| 2026-11-30T14:55 | Gap and go | buy | TECL | 24.85 | — | entry signal |
| 2026-11-30T14:50 | Day trade: Stocks in Play ORB | sell | COIN | 23.80 | -0.13 | target is flat |
| 2026-11-30T14:50 | Opening range 30m | sell | META | 22.28 | -0.03 | exit signal |
| 2026-11-30T14:50 | Opening range 15m | sell | META | 20.20 | -0.03 | exit signal |
| 2026-11-30T14:45 | Agent (rotation) | buy | TEAM | 4.02 | — | entry |
| 2026-11-30T14:45 | Agent (rotation) | buy | PAM | 4.02 | — | entry |
| 2026-11-30T14:45 | Agent (rotation) | buy | BH | 4.02 | — | entry |
| 2026-11-30T14:45 | Day trade: Stocks in Play ORB | buy | MSTR | 23.93 | — | entry |
| 2026-11-30T14:45 | Day trade: Stocks in Play ORB | buy | COIN | 23.93 | — | entry |
| 2026-11-30T14:45 | Day trade: Stocks in Play ORB | sell | QQQ | 23.92 | -0.01 | target is flat |
| 2026-11-30T14:45 | Opening range 30m | sell | SOXL | 22.25 | 0.76 | exit signal |
| 2026-11-30T14:45 | Opening range 15m | sell | SOXL | 20.17 | 0.69 | exit signal |
| 2026-11-30T14:45 | Gap and go | buy | GOOGL | 24.86 | — | entry signal |
| 2026-11-30T14:40 | Day trade: Stocks in Play ORB | buy | QQQ | 23.93 | — | entry |
| 2026-11-30T14:40 | Opening range 30m | buy | SOXL | 13.53 | — | rebalance up |
| 2026-11-30T14:40 | Opening range 30m | buy | META | 9.56 | — | rebalance up |
| 2026-11-30T14:40 | Opening range 30m | sell | TQQQ | 12.83 | 0.36 | exit signal |
| 2026-11-30T14:40 | Opening range 30m | sell | TECL | 12.78 | -0.10 | exit signal |
| 2026-11-30T14:40 | Opening range 30m | sell | QQQ | 12.85 | 0.14 | exit signal |
| 2026-11-30T14:40 | Opening range 30m | sell | PLTR | 12.74 | 0.01 | exit signal |
| 2026-11-30T14:40 | Opening range 30m | sell | AMD | 12.79 | -0.08 | exit signal |
| 2026-11-30T14:40 | Opening range 15m | buy | SOXL | 12.27 | — | rebalance up |
| 2026-11-30T14:40 | Opening range 15m | buy | META | 8.67 | — | rebalance up |

## Data problems on the last tick

- AXIA: yfinance: $AXIA: possibly delisted; no price data found  (5m 2026-10-02 15:20:05.000134+00:00 -> 2026-11-30 15:30:05.000134+00:00); yahoo: cooling down after a rate limit
- PORT-: yfinance: $PORT-: possibly delisted; no timezone found; yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
