# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-02T18:09:05.000122+00:00 · 81865 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £75.84 (-24.16%)

Closed trades 271, win rate 36.5%, fees £7.27, max drawdown -26.28%.

| Holding | Value £ | P/L £ |
|---|---:|---:|
| QQQ | 15.16 | -0.00 |

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | 2026-12-02 | SHMD 12%, KYMR 12%, PLTR 12%, COHR 12%, BORR 12%, ET 12%, BH 12%, HOOD 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: The read operation timed out |

### Market regime (QQQ, 2026-12-01)

**Correction** since 2026-11-13 · level correction · 4 distribution days in 25 sessions · timing exposure 0% · VXN 27.26 · VIX 19.26 · last follow-through day 2026-11-11

Best bullish scores: TSLA 7.0, LABU 5.2, AAPL 3.9, META 3.9, SQQQ 3.8, PLTR 3.8

### AI bees (Jev: typesafe/jev-1.13)

Today: 27393 decisions in 2826 calls, $0.3461 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-02T18:09 | 4 / 14 / 12 | cash |  |
| Breezy | 2026-12-02T18:09 | 0 / 26 / 4 | cash |  |
| Boozy | 2026-12-02T18:09 | 5 / 22 / 3 | COIN 53% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| CCI reversion | IWM | 3.07 | +1.46% | 10 |
| Stochastic reversion | LABU | 2.98 | +12.75% | 7 |
| CCI reversion | TNA | 2.86 | +6.36% | 10 |
| OBV trend | QQQ | 2.81 | +1.95% | 8 |
| Triple EMA stack | LABU | 2.79 | +10.65% | 8 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 119.91 | 19.91 | 29 | 62.1 | 23.33 | 3.48 | -6.78 | 27 |
| 2 | Copy: Warren Buffett (BRK-B) | copy | 115.81 | 15.81 | 0 | — | 14.99 | 4.88 | -4.89 | 1 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 107.13 | 7.13 | 43 | 41.9 | 2.53 | 0.60 | -9.11 | 29 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 104.78 | 4.78 | 0 | — | 6.75 | 1.75 | -6.60 | 0 |
| 5 | Copy: Insider buying | copy | 104.04 | 4.04 | 70 | 45.7 | 11.27 | 1.74 | -16.77 | 63 |
| 6 | Copy: Hedge-fund gurus (GURU) | copy | 100.14 | 0.14 | 0 | — | 1.63 | 0.48 | -12.24 | 1 |
| 7 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 8 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 9 | Gap and go | momentum | 99.04 | -0.96 | 253 | 32.0 | 2.62 | 0.92 | -5.59 | 226 |
| 10 | Agent (rotation) | meta | 98.56 | -1.44 | 266 | 33.8 | 6.15 | 2.02 | -4.98 | 186 |
| 11 | Hold SPY | benchmark | 98.07 | -1.93 | 0 | — | -3.17 | -0.69 | -11.71 | 1 |
| 12 | Three white soldiers · 1h | momentum | 97.46 | -2.54 | 26 | 19.2 | -1.41 | -0.96 | -6.59 | 26 |
| 13 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -4.79 | -3.12 | -7.38 | 1 |
| 14 | Day trade: Stocks in Play ORB | daytrade | 94.97 | -5.03 | 184 | 33.2 | -1.61 | -1.71 | -4.17 | 50 |
| 15 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 94.85 | -5.15 | 47 | 25.5 | -7.02 | -0.87 | -20.08 | 43 |
| 16 | Copy: Congress Democrats (NANC) | copy | 93.29 | -6.71 | 0 | — | -9.53 | -1.97 | -17.03 | 1 |
| 17 | Opening range 30m | breakout | 90.25 | -9.75 | 526 | 36.3 | -3.03 | -0.82 | -11.85 | 539 |
| 18 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 89.24 | -10.76 | 30 | 16.7 | -10.44 | -7.46 | -11.18 | 22 |
| 19 | Trend pullback · 1h | trend | 89.12 | -10.88 | 125 | 23.2 | -3.99 | -3.28 | -5.44 | 19 |
| 20 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -14.24 | -3.18 | -20.94 | 1 |
| 21 | Max aggression: 5-day momentum ⏸ | meta | 85.58 | -14.42 | 29 | 41.4 | -42.01 | -1.61 | -67.33 | 21 |
| 22 | Daily: Bullish score | daily | 83.71 | -16.29 | 22 | 18.2 | -16.17 | -3.72 | -19.62 | 15 |
| 23 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -13.08 | -0.82 | -26.65 | 5 |
| 24 | VWAP reversion · 1h | reversion | 82.33 | -17.67 | 195 | 40.5 | -16.05 | -3.14 | -20.11 | 147 |
| 25 | Squeeze breakout · 1h | breakout | 81.20 | -18.80 | 89 | 19.1 | -15.62 | -5.90 | -16.71 | 60 |
| 26 | Opening range 15m | breakout | 80.38 | -19.62 | 683 | 32.7 | -15.03 | -3.98 | -21.32 | 700 |
| 27 | Parabolic SAR · 1h | trend | 78.90 | -21.10 | 234 | 29.1 | -25.16 | -5.88 | -28.41 | 183 |
| 28 | Volume breakout · 1h | breakout | 78.24 | -21.76 | 208 | 33.7 | -19.01 | -8.54 | -20.40 | 59 |
| 29 | Agent (aggressive) | meta | 77.85 | -22.15 | 125 | 35.2 | -10.80 | -2.84 | -13.76 | 88 |
| 30 | Copy: Cathie Wood (ARKK) | copy | 75.87 | -24.13 | 3 | 0.0 | -16.37 | -1.66 | -33.66 | 1 |
| 31 | Agent | meta | 75.84 | -24.16 | 271 | 36.5 | -24.72 | -5.43 | -26.47 | 203 |
| 32 | Keltner breakout · 1h | breakout | 75.79 | -24.21 | 152 | 23.0 | -22.32 | -5.57 | -24.72 | 145 |
| 33 | Max aggression: 1-day momentum | meta | 75.15 | -24.85 | 37 | 29.7 | -49.85 | -2.86 | -63.62 | 36 |
| 34 | Donchian 55/20 · 1h | breakout | 75.03 | -24.97 | 100 | 12.0 | -25.13 | -6.41 | -27.06 | 75 |
| 35 | Connors RSI(2) · 1h | reversion | 74.62 | -25.38 | 263 | 39.2 | -15.69 | -7.07 | -16.05 | 65 |
| 36 | ADX DI cross · 1h | trend | 74.47 | -25.53 | 280 | 20.0 | -34.15 | -6.03 | -38.43 | 289 |
| 37 | Ichimoku · 1h | trend | 73.52 | -26.48 | 127 | 15.0 | -25.55 | -6.27 | -27.28 | 97 |
| 38 | Daily: Momentum burst | daily | 73.13 | -26.87 | 32 | 18.8 | -30.39 | -4.08 | -35.32 | 27 |
| 39 | Supertrend · 1h | trend | 70.90 | -29.11 | 228 | 18.4 | -33.33 | -6.05 | -38.96 | 217 |
| 40 | Hold BTC | benchmark | 69.31 | -30.69 | 3 | 0.0 | -30.15 | -5.40 | -36.10 | 1 |
| 41 | Bollinger breakout · 1h | breakout | 68.89 | -31.11 | 227 | 23.3 | -30.14 | -7.89 | -31.86 | 194 |
| 42 | MACD zero-line · 1h | trend | 67.19 | -32.81 | 212 | 18.9 | -29.71 | -7.38 | -33.39 | 192 |
| 43 | OBV trend · 1h | momentum | 66.84 | -33.16 | 352 | 19.0 | -36.65 | -9.15 | -38.29 | 213 |
| 44 | Stochastic reversion · 1h | reversion | 66.51 | -33.49 | 437 | 40.3 | -34.25 | -3.60 | -42.51 | 418 |
| 45 | RSI momentum · 1h | momentum | 66.46 | -33.54 | 212 | 15.6 | -37.10 | -7.70 | -39.64 | 190 |
| 46 | Donchian 20/10 · 1h | breakout | 64.97 | -35.02 | 195 | 16.4 | -34.17 | -7.13 | -39.38 | 187 |
| 47 | Triple EMA stack · 1h | trend | 64.38 | -35.62 | 187 | 14.4 | -36.99 | -9.10 | -38.69 | 154 |
| 48 | EMA 20/50 cross · 1h | trend | 64.35 | -35.65 | 143 | 9.1 | -35.02 | -9.60 | -36.51 | 119 |
| 49 | ROC + volume · 1h | momentum | 63.65 | -36.35 | 495 | 26.9 | -32.78 | -5.95 | -36.53 | 311 |
| 50 | Heikin-Ashi · 1h | trend | 61.97 | -38.03 | 613 | 24.0 | -43.04 | -7.98 | -45.44 | 610 |
| 51 | MFI reversion · 1h | reversion | 61.64 | -38.36 | 576 | 32.6 | -35.35 | -5.11 | -39.13 | 190 |
| 52 | EMA 9/21 cross · 1h | trend | 61.57 | -38.43 | 327 | 12.5 | -39.82 | -8.25 | -44.94 | 297 |
| 53 | MACD cross · 1h | trend | 60.12 | -39.88 | 524 | 21.8 | -49.04 | -8.81 | -53.32 | 491 |
| 54 | Agent (ML meta-label) | meta | 56.04 | -43.96 | 2109 | 25.8 | -27.49 | -3.89 | -30.57 | 283 |
| 55 | CCI reversion · 1h | reversion | 55.17 | -44.83 | 494 | 39.9 | -46.67 | -7.25 | -52.53 | 493 |
| 56 | VWAP momentum · 1h | momentum | 52.74 | -47.27 | 1192 | 22.7 | -56.11 | -11.25 | -56.99 | 1154 |
| 57 | Bollinger reversion · 1h | reversion | 52.50 | -47.50 | 423 | 36.9 | -38.57 | -4.62 | -44.12 | 433 |
| 58 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -56.29 | -9.41 | -58.17 | 694 |
| 59 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -54.52 | -8.97 | -58.15 | 574 |
| 60 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.90 | -40.10 | -98.91 | 5310 |
| 61 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -81.61 | -29.77 | -82.08 | 1359 |
| 62 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.22 | -41.05 | -93.36 | 2343 |
| 63 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -89.45 | -28.91 | -89.64 | 1844 |
| 64 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.10 | -30.71 | -89.23 | 2181 |
| 65 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -86.58 | -24.49 | -86.69 | 1860 |
| 66 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.91 | -45.21 | -97.92 | 3320 |
| 67 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -96.07 | -43.08 | -96.14 | 3282 |
| 68 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.63 | -33.41 | -92.65 | 2129 |
| 69 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -79.55 | -30.01 | -79.80 | 1519 |
| 70 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.68 | -58.37 | -99.69 | 6139 |
| 71 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.05 | -33.04 | -92.18 | 2440 |
| 72 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.68 | -34.16 | -93.73 | 3081 |
| 73 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.78 | -62.34 | -99.78 | 5937 |
| 74 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.55 | -41.14 | -92.57 | 2163 |
| 75 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -48.65 | -18.25 | -48.65 | 654 |
| 76 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -76.69 | -21.67 | -76.80 | 1590 |
| 77 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -97.03 | -47.59 | -97.04 | 3180 |
| 78 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.07 | -59.39 | -99.07 | 5024 |
| 79 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 80 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -67.99 | -22.00 | -68.09 | 1195 |
| 81 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.99 | -40.41 | -94.02 | 2623 |
| 82 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -42.06 | -5.34 | -51.25 | 275 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -81.84 | -28.46 | -81.86 | 1611 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.72 | -69.89 | -99.72 | 6337 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -91.51 | -31.47 | -91.62 | 2455 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -83.26 | -20.33 | -83.55 | 1957 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.57 | -33.19 | -91.68 | 2128 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.08 | -48.70 | -98.10 | 3959 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -89.41 | -43.11 | -89.44 | 2152 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -66.14 | -27.36 | -66.15 | 771 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -69.45 | -22.72 | -70.02 | 1135 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -84.61 | -19.64 | -84.69 | 1790 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.02 | -51.20 | -98.03 | 4322 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.92 | -95.04 | -99.92 | 8138 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -45.34 | -6.31 | -53.55 | 299 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-02T18:00 | VWAP momentum · 1h | buy | UPRO | 6.96 | — | entry |
| 2026-12-02T18:00 | VWAP momentum · 1h | sell | SOL-USD | 6.02 | -0.06 | exit signal |
| 2026-12-02T18:00 | MACD cross · 1h | sell | ETH-USD | 1.54 | -0.02 | exit signal |
| 2026-12-02T17:50 | Agent | buy | QQQ | 15.17 | — | following OBV trend |
| 2026-12-02T17:40 | MFI reversion · 1h | sell | MSFT | 3.98 | -0.00 | target is flat |
| 2026-12-02T17:40 | Opening range 30m | buy | PLTR | 22.55 | — | entry signal |
| 2026-12-02T17:40 | Opening range 15m | buy | TQQQ | 3.91 | — | entry |
| 2026-12-02T17:40 | Opening range 15m | buy | QQQ | 6.70 | — | entry |
| 2026-12-02T17:40 | Opening range 15m | buy | PLTR | 6.70 | — | entry signal |
| 2026-12-02T17:40 | Opening range 15m | buy | AMD | 6.70 | — | entry signal |
| 2026-12-02T17:40 | Opening range 15m | sell | UPRO | 4.82 | 0.03 | rebalance down |
| 2026-12-02T17:40 | Opening range 15m | sell | TSLA | 4.76 | 0.00 | rebalance down |
| 2026-12-02T17:40 | Opening range 15m | sell | TNA | 4.86 | 0.07 | rebalance down |
| 2026-12-02T17:40 | Opening range 15m | sell | IWM | 4.79 | 0.02 | rebalance down |
| 2026-12-02T17:40 | Opening range 15m | sell | COIN | 4.77 | 0.01 | rebalance down |
| 2026-12-02T17:31 | MFI reversion · 1h | buy | MSFT | 3.98 | — | entry signal |
| 2026-12-02T17:31 | MFI reversion · 1h | sell | ETH-USD | 3.98 | -0.04 | rebalance down |
| 2026-12-02T17:31 | CCI reversion · 1h | buy | MSFT | 5.46 | — | entry signal |
| 2026-12-02T17:31 | Connors RSI(2) · 1h | sell | META | 18.80 | 0.20 | exit signal |
| 2026-12-02T17:31 | Bollinger breakout · 1h | buy | LABU | 6.67 | — | entry signal |
| 2026-12-02T17:31 | VWAP momentum · 1h | buy | SPY | 6.59 | — | entry signal |
| 2026-12-02T17:31 | VWAP momentum · 1h | buy | PLTR | 6.59 | — | entry signal |
| 2026-12-02T17:31 | VWAP momentum · 1h | sell | TSLA | 5.42 | -0.01 | exit signal |
| 2026-12-02T17:31 | VWAP momentum · 1h | sell | SQQQ | 8.70 | -0.16 | exit signal |
| 2026-12-02T17:31 | Heikin-Ashi · 1h | buy | LABU | 15.49 | — | entry signal |
| 2026-12-02T17:31 | Heikin-Ashi · 1h | sell | AMZN | 15.47 | -0.03 | exit signal |
| 2026-12-02T17:31 | MACD zero-line · 1h | buy | TQQQ | 3.68 | — | rebalance up |
| 2026-12-02T17:31 | MACD zero-line · 1h | buy | TECL | 4.37 | — | rebalance up |
| 2026-12-02T17:31 | MACD zero-line · 1h | buy | AMD | 3.75 | — | rebalance up |
| 2026-12-02T17:31 | MACD zero-line · 1h | sell | SPY | 6.02 | 0.14 | exit signal |
| 2026-12-02T17:31 | MACD zero-line · 1h | sell | QQQ | 6.04 | 0.11 | exit signal |
| 2026-12-02T17:31 | MACD cross · 1h | buy | LABU | 4.29 | — | entry signal |
| 2026-12-02T17:31 | MACD cross · 1h | sell | SPY | 3.10 | 0.10 | exit signal |
| 2026-12-02T17:31 | MACD cross · 1h | sell | QQQ | 2.90 | 0.14 | exit signal |
| 2026-12-02T17:31 | Opening range 15m | buy | TECL | 4.72 | — | entry signal |
| 2026-12-02T17:25 | Agent (ML meta-label) | sell | AMZN | 14.00 | -0.01 | selected signal exited |
| 2026-12-02T17:20 | Agent (ML meta-label) | buy | AMZN | 14.01 | — | entry |
| 2026-12-02T17:20 | Agent (ML meta-label) | sell | SQQQ | 14.02 | -0.00 | selected signal exited |
| 2026-12-02T17:16 | Agent (ML meta-label) | sell | TSLA | 13.99 | -0.03 | selected signal exited |
| 2026-12-02T17:16 | Opening range 15m | buy | UPRO | 5.88 | — | rebalance up |

## Data problems on the last tick

- AXIA: yfinance: $AXIA: possibly delisted; no price data found  (5m 2026-10-04 18:09:05.000122+00:00 -> 2026-12-02 18:19:05.000122+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
