# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-01T18:47:05.000104+00:00 · 80633 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £75.95 (-24.05%)

Closed trades 266, win rate 35.7%, fees £7.18, max drawdown -26.28%.

| Holding | Value £ | P/L £ |
|---|---:|---:|
| IWM | 15.22 | -0.00 |
| LABU | 15.20 | +0.27 |
| TNA | 15.21 | +0.03 |

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | 2026-12-01 | SHMD 12%, KYMR 12%, PLTR 12%, COHR 12%, BORR 12%, ET 12%, BH 12%, HOOD 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: The read operation timed out |

### Market regime (QQQ, 2026-11-30)

**Correction** since 2026-11-13 · level correction · 5 distribution days in 25 sessions · timing exposure 0% · VXN 30.46 · VIX 21.96 · last follow-through day 2026-11-11

Best bullish scores: TSLA 6.6, AAPL 6.1, LABU 5.3, SQQQ 4.3, META 3.8, AMZN 3.2

### AI bees (Jev: typesafe/jev-1.13)

Today: 29460 decisions in 2838 calls, $0.3690 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-01T18:47 | 7 / 19 / 4 | AMD 15% |  |
| Breezy | 2026-12-01T18:47 | 0 / 28 / 2 | cash |  |
| Boozy | 2026-12-01T18:47 | 8 / 20 / 2 | BITX 75% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| Williams %R | TNA | 2.63 | +3.19% | 11 |
| Stochastic reversion | LABU | 2.55 | +9.20% | 5 |
| CCI reversion | IWM | 2.53 | +1.22% | 8 |
| Triple EMA stack | LABU | 2.36 | +9.31% | 6 |
| VWAP momentum | LABU | 2.36 | +14.45% | 13 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 119.91 | 19.91 | 29 | 62.1 | 22.44 | 3.35 | -6.78 | 27 |
| 2 | Copy: Warren Buffett (BRK-B) | copy | 116.26 | 16.26 | 0 | — | 15.48 | 5.24 | -4.89 | 1 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 107.13 | 7.13 | 43 | 41.9 | 1.70 | 0.46 | -9.11 | 31 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 104.40 | 4.40 | 0 | — | 4.03 | 1.46 | -6.60 | 0 |
| 5 | Copy: Insider buying | copy | 102.21 | 2.21 | 70 | 45.7 | 9.42 | 1.50 | -16.77 | 63 |
| 6 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 7 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 98.95 | -1.05 | 0 | — | -0.69 | -0.01 | -12.24 | 1 |
| 9 | Gap and go | momentum | 98.91 | -1.09 | 245 | 31.0 | 1.01 | 0.40 | -7.10 | 231 |
| 10 | Hold SPY | benchmark | 97.72 | -2.28 | 0 | — | -3.52 | -0.71 | -11.71 | 1 |
| 11 | Agent (rotation) | meta | 97.69 | -2.31 | 250 | 30.8 | 4.33 | 1.45 | -4.98 | 182 |
| 12 | Three white soldiers · 1h | momentum | 97.08 | -2.92 | 26 | 19.2 | -1.83 | -1.27 | -6.39 | 25 |
| 13 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 95.77 | -4.23 | 46 | 26.1 | -7.10 | -0.88 | -19.30 | 43 |
| 14 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -4.98 | -2.90 | -7.38 | 1 |
| 15 | Day trade: Stocks in Play ORB | daytrade | 94.67 | -5.33 | 180 | 32.8 | -2.14 | -2.27 | -4.38 | 49 |
| 16 | Copy: Congress Democrats (NANC) | copy | 93.03 | -6.97 | 0 | — | -8.74 | -1.79 | -17.03 | 1 |
| 17 | Trend pullback · 1h | trend | 90.97 | -9.03 | 120 | 24.2 | -3.10 | -2.58 | -6.01 | 20 |
| 18 | Max aggression: 5-day momentum | meta | 90.22 | -9.78 | 28 | 39.3 | -44.14 | -1.79 | -67.33 | 22 |
| 19 | Opening range 30m | breakout | 90.20 | -9.80 | 515 | 35.1 | -2.64 | -0.70 | -12.40 | 545 |
| 20 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 89.28 | -10.72 | 29 | 17.2 | -10.40 | -7.42 | -11.13 | 21 |
| 21 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -14.77 | -2.97 | -20.94 | 1 |
| 22 | Daily: Bullish score | daily | 83.55 | -16.45 | 21 | 19.0 | -15.46 | -3.34 | -19.62 | 15 |
| 23 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -13.46 | -0.72 | -26.65 | 5 |
| 24 | VWAP reversion · 1h | reversion | 82.46 | -17.54 | 194 | 40.7 | -14.39 | -2.74 | -20.49 | 150 |
| 25 | Opening range 15m | breakout | 81.49 | -18.51 | 652 | 32.7 | -13.40 | -3.57 | -21.36 | 680 |
| 26 | Squeeze breakout · 1h | breakout | 81.20 | -18.80 | 89 | 19.1 | -16.20 | -6.11 | -17.03 | 65 |
| 27 | Volume breakout · 1h | breakout | 78.97 | -21.03 | 197 | 33.5 | -18.02 | -7.65 | -20.24 | 68 |
| 28 | Parabolic SAR · 1h | trend | 78.90 | -21.10 | 230 | 28.7 | -24.89 | -5.81 | -28.39 | 179 |
| 29 | Agent (aggressive) | meta | 77.83 | -22.17 | 122 | 34.4 | -10.83 | -2.84 | -13.76 | 86 |
| 30 | Agent | meta | 75.95 | -24.05 | 266 | 35.7 | -24.92 | -5.49 | -26.51 | 195 |
| 31 | Max aggression: 1-day momentum | meta | 75.88 | -24.12 | 36 | 30.6 | -50.32 | -2.90 | -63.62 | 36 |
| 32 | Keltner breakout · 1h | breakout | 75.69 | -24.30 | 148 | 23.6 | -23.04 | -5.72 | -26.09 | 152 |
| 33 | Copy: Cathie Wood (ARKK) | copy | 75.45 | -24.55 | 3 | 0.0 | -17.11 | -1.76 | -33.66 | 1 |
| 34 | Connors RSI(2) · 1h | reversion | 75.41 | -24.59 | 256 | 39.5 | -15.30 | -6.91 | -15.63 | 63 |
| 35 | Donchian 55/20 · 1h | breakout | 74.85 | -25.15 | 98 | 12.2 | -26.24 | -6.76 | -28.12 | 78 |
| 36 | ADX DI cross · 1h | trend | 74.78 | -25.22 | 277 | 19.9 | -34.69 | -6.14 | -40.21 | 287 |
| 37 | Ichimoku · 1h | trend | 74.39 | -25.61 | 121 | 14.9 | -24.97 | -6.04 | -27.08 | 98 |
| 38 | Daily: Momentum burst | daily | 73.15 | -26.85 | 31 | 16.1 | -30.32 | -4.07 | -35.32 | 26 |
| 39 | Supertrend · 1h | trend | 71.00 | -29.00 | 225 | 18.7 | -36.48 | -6.56 | -42.51 | 222 |
| 40 | Hold BTC | benchmark | 70.75 | -29.25 | 3 | 0.0 | -27.61 | -4.71 | -36.10 | 1 |
| 41 | Bollinger breakout · 1h | breakout | 69.28 | -30.72 | 225 | 23.1 | -30.61 | -8.06 | -33.10 | 207 |
| 42 | MACD zero-line · 1h | trend | 67.53 | -32.47 | 206 | 16.5 | -29.44 | -7.35 | -33.29 | 192 |
| 43 | Stochastic reversion · 1h | reversion | 67.08 | -32.92 | 436 | 40.4 | -33.11 | -3.46 | -42.35 | 415 |
| 44 | OBV trend · 1h | momentum | 66.99 | -33.01 | 344 | 19.2 | -35.03 | -8.60 | -37.17 | 205 |
| 45 | RSI momentum · 1h | momentum | 66.08 | -33.92 | 209 | 15.3 | -35.98 | -7.36 | -38.94 | 191 |
| 46 | Donchian 20/10 · 1h | breakout | 65.22 | -34.78 | 190 | 16.8 | -34.76 | -7.25 | -40.09 | 202 |
| 47 | EMA 20/50 cross · 1h | trend | 64.77 | -35.23 | 138 | 9.4 | -33.16 | -9.12 | -35.26 | 117 |
| 48 | Triple EMA stack · 1h | trend | 64.70 | -35.30 | 182 | 14.8 | -36.38 | -8.85 | -38.40 | 154 |
| 49 | ROC + volume · 1h | momentum | 64.15 | -35.85 | 483 | 26.5 | -35.20 | -6.53 | -38.69 | 335 |
| 50 | MFI reversion · 1h | reversion | 63.52 | -36.48 | 574 | 32.6 | -33.50 | -4.70 | -39.13 | 189 |
| 51 | Heikin-Ashi · 1h | trend | 63.47 | -36.53 | 595 | 23.5 | -40.71 | -7.43 | -45.50 | 617 |
| 52 | EMA 9/21 cross · 1h | trend | 61.53 | -38.47 | 323 | 12.7 | -40.41 | -8.41 | -46.11 | 302 |
| 53 | MACD cross · 1h | trend | 60.89 | -39.11 | 513 | 21.1 | -49.04 | -8.72 | -54.28 | 494 |
| 54 | Agent (ML meta-label) | meta | 56.10 | -43.90 | 2104 | 25.9 | -29.67 | -4.09 | -33.72 | 307 |
| 55 | CCI reversion · 1h | reversion | 55.45 | -44.55 | 492 | 39.8 | -45.93 | -7.06 | -52.53 | 490 |
| 56 | VWAP momentum · 1h | momentum | 53.46 | -46.54 | 1169 | 22.8 | -55.21 | -11.00 | -57.27 | 1167 |
| 57 | Bollinger reversion · 1h | reversion | 52.91 | -47.09 | 422 | 36.7 | -39.09 | -4.69 | -45.15 | 429 |
| 58 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -54.26 | -9.13 | -56.53 | 696 |
| 59 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -53.52 | -8.53 | -58.69 | 574 |
| 60 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.89 | -39.87 | -98.89 | 5272 |
| 61 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -81.51 | -29.36 | -82.06 | 1365 |
| 62 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.10 | -40.32 | -93.14 | 2346 |
| 63 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -89.04 | -28.36 | -89.13 | 1836 |
| 64 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -88.97 | -30.24 | -89.35 | 2178 |
| 65 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -87.06 | -25.10 | -87.35 | 1891 |
| 66 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.93 | -44.73 | -97.93 | 3310 |
| 67 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -96.15 | -43.50 | -96.20 | 3289 |
| 68 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.83 | -33.89 | -92.83 | 2122 |
| 69 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -79.71 | -29.72 | -80.52 | 1529 |
| 70 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.67 | -57.08 | -99.67 | 6118 |
| 71 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -91.81 | -32.56 | -91.90 | 2430 |
| 72 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -94.04 | -35.53 | -94.07 | 3104 |
| 73 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.79 | -63.62 | -99.79 | 5951 |
| 74 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.48 | -40.11 | -92.53 | 2169 |
| 75 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -48.31 | -17.97 | -49.43 | 648 |
| 76 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -76.30 | -21.79 | -76.57 | 1593 |
| 77 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -97.11 | -48.13 | -97.12 | 3195 |
| 78 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.03 | -59.35 | -99.04 | 5000 |
| 79 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 80 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -67.32 | -21.39 | -68.04 | 1195 |
| 81 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.82 | -39.65 | -93.84 | 2614 |
| 82 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -42.11 | -5.36 | -51.47 | 278 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.24 | -28.83 | -82.42 | 1638 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.71 | -68.43 | -99.71 | 6332 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -91.45 | -31.39 | -91.47 | 2432 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -83.78 | -20.86 | -83.80 | 1968 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.58 | -33.46 | -91.60 | 2115 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.04 | -47.35 | -98.07 | 3947 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -89.26 | -43.20 | -89.27 | 2147 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -66.80 | -27.76 | -66.81 | 772 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -69.31 | -22.89 | -69.87 | 1153 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -84.12 | -19.07 | -84.34 | 1796 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -97.91 | -49.83 | -97.92 | 4291 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.93 | -100.56 | -99.93 | 8138 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -43.17 | -5.89 | -52.79 | 305 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-01T18:30 | Agent | sell | LABU | 15.12 | 0.22 | rebalance down |
| 2026-12-01T18:30 | Bollinger reversion · 1h | buy | MSFT | 13.23 | — | entry signal |
| 2026-12-01T18:30 | VWAP momentum · 1h | buy | UPRO | 3.56 | — | entry |
| 2026-12-01T18:30 | VWAP momentum · 1h | sell | MSTR | 2.14 | 0.00 | exit signal |
| 2026-12-01T18:30 | VWAP momentum · 1h | sell | COIN | 3.14 | -0.00 | exit signal |
| 2026-12-01T18:30 | Heikin-Ashi · 1h | buy | IWM | 3.20 | — | entry signal |
| 2026-12-01T18:30 | Heikin-Ashi · 1h | sell | TQQQ | 3.20 | 0.26 | rebalance down |
| 2026-12-01T18:20 | Volume breakout · 1h | buy | TQQQ | 3.29 | — | entry |
| 2026-12-01T18:20 | Volume breakout · 1h | buy | NVDA | 8.77 | — | entry |
| 2026-12-01T18:20 | Volume breakout · 1h | buy | AMD | 8.77 | — | entry |
| 2026-12-01T18:20 | Volume breakout · 1h | sell | IWM | 4.38 | -0.01 | rebalance down |
| 2026-12-01T18:10 | Agent | buy | IWM | 15.22 | — | following CCI reversion |
| 2026-12-01T18:08 | Agent (rotation) | sell | TEAM | 4.03 | 0.00 | selected signal exited |
| 2026-12-01T18:08 | Agent (rotation) | sell | PAM | 4.06 | 0.03 | selected signal exited |
| 2026-12-01T18:08 | Agent (rotation) | sell | KNOP | 4.32 | 0.39 | selected signal exited |
| 2026-12-01T18:08 | Copy: Insider buying | buy | KYMR | 11.02 | — | entry |
| 2026-12-01T18:08 | Copy: Insider buying | buy | HOOD | 12.78 | — | entry |
| 2026-12-01T18:08 | Copy: Insider buying | buy | ET | 12.78 | — | entry |
| 2026-12-01T18:08 | Copy: Insider buying | sell | TEAM | 12.25 | 0.01 | target is flat |
| 2026-12-01T18:08 | Copy: Insider buying | sell | PAM | 12.34 | 0.09 | target is flat |
| 2026-12-01T18:08 | Copy: Insider buying | sell | KNOP | 12.01 | 0.85 | target is flat |
| 2026-12-01T18:05 | Agent (aggressive) | buy | TNA | 38.88 | — | following Williams %R |
| 2026-12-01T18:05 | Agent | buy | TNA | 15.19 | — | following Williams %R |
| 2026-12-01T18:00 | Squeeze breakout · 1h | sell | SOL-USD | 20.38 | 0.07 | exit signal |
| 2026-12-01T18:00 | Bollinger breakout · 1h | sell | SOL-USD | 3.53 | -0.01 | exit signal |
| 2026-12-01T18:00 | Donchian 20/10 · 1h | buy | COIN | 3.25 | — | entry |
| 2026-12-01T18:00 | Donchian 20/10 · 1h | sell | ETH-USD | 3.50 | -0.05 | exit signal |
| 2026-12-01T18:00 | OBV trend · 1h | buy | TQQQ | 5.14 | — | entry |
| 2026-12-01T18:00 | OBV trend · 1h | buy | TNA | 5.14 | — | entry |
| 2026-12-01T18:00 | OBV trend · 1h | sell | ETH-USD | 5.44 | -0.08 | exit signal |
| 2026-12-01T18:00 | OBV trend · 1h | sell | BTC-USD | 5.48 | -0.04 | exit signal |
| 2026-12-01T18:00 | VWAP momentum · 1h | buy | MSTR | 2.13 | — | entry |
| 2026-12-01T18:00 | VWAP momentum · 1h | buy | COIN | 3.14 | — | entry |
| 2026-12-01T18:00 | VWAP momentum · 1h | sell | BTC-USD | 5.27 | -0.04 | exit signal |
| 2026-12-01T18:00 | ADX DI cross · 1h | buy | COIN | 1.38 | — | entry |
| 2026-12-01T18:00 | ADX DI cross · 1h | buy | BITX | 5.33 | — | entry |
| 2026-12-01T18:00 | ADX DI cross · 1h | sell | BTC-USD | 6.58 | 0.07 | exit signal |
| 2026-12-01T18:00 | MACD cross · 1h | buy | PLTR | 3.06 | — | entry |
| 2026-12-01T18:00 | MACD cross · 1h | sell | BTC-USD | 3.06 | -0.03 | exit signal |
| 2026-12-01T18:00 | Opening range 15m | buy | LABU | 1.52 | — | entry |

## Data problems on the last tick

- AXIA: yfinance: $AXIA: possibly delisted; no price data found  (5m 2026-10-03 18:47:05.000104+00:00 -> 2026-12-01 18:57:05.000104+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
