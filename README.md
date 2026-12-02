# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-02T19:35:05.000149+00:00 · 81938 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £76.06 (-23.94%)

Closed trades 273, win rate 36.3%, fees £7.33, max drawdown -26.28%.

| Holding | Value £ | P/L £ |
|---|---:|---:|
| LABU | 15.38 | +0.22 |
| TNA | 15.19 | +0.03 |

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

Today: 33939 decisions in 3045 calls, $0.4225 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-02T19:35 | 7 / 11 / 12 | cash |  |
| Breezy | 2026-12-02T19:35 | 0 / 30 / 0 | cash |  |
| Boozy | 2026-12-02T19:35 | 5 / 22 / 3 | BITX 70% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| CCI reversion | IWM | 3.07 | +1.46% | 10 |
| Stochastic reversion | LABU | 2.98 | +12.75% | 7 |
| CCI reversion | TNA | 2.86 | +6.36% | 10 |
| Triple EMA stack | LABU | 2.79 | +10.65% | 8 |
| Stochastic reversion | TNA | 2.74 | +9.57% | 9 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 119.91 | 19.91 | 29 | 62.1 | 23.33 | 3.48 | -6.78 | 27 |
| 2 | Copy: Warren Buffett (BRK-B) | copy | 116.17 | 16.17 | 0 | — | 14.68 | 4.94 | -4.89 | 1 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 107.13 | 7.13 | 43 | 41.9 | 3.79 | 0.82 | -9.11 | 28 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 104.94 | 4.94 | 0 | — | 6.98 | 1.80 | -6.60 | 0 |
| 5 | Copy: Insider buying | copy | 103.51 | 3.51 | 70 | 45.7 | 10.82 | 1.69 | -16.77 | 63 |
| 6 | Copy: Hedge-fund gurus (GURU) | copy | 100.10 | 0.10 | 0 | — | 1.63 | 0.48 | -12.24 | 1 |
| 7 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 8 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 9 | Gap and go | momentum | 99.04 | -0.96 | 253 | 32.0 | 3.51 | 1.21 | -4.95 | 210 |
| 10 | Agent (rotation) | meta | 98.34 | -1.66 | 266 | 33.8 | 6.96 | 2.28 | -4.98 | 185 |
| 11 | Hold SPY | benchmark | 97.94 | -2.06 | 0 | — | -4.08 | -0.97 | -11.71 | 1 |
| 12 | Three white soldiers · 1h | momentum | 97.35 | -2.65 | 26 | 19.2 | -1.28 | -0.88 | -6.05 | 24 |
| 13 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -4.92 | -3.12 | -7.38 | 1 |
| 14 | Day trade: Stocks in Play ORB | daytrade | 95.09 | -4.91 | 184 | 33.2 | -1.48 | -1.56 | -4.17 | 50 |
| 15 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 94.85 | -5.15 | 47 | 25.5 | -7.02 | -0.87 | -20.08 | 43 |
| 16 | Copy: Congress Democrats (NANC) | copy | 93.56 | -6.44 | 0 | — | -8.61 | -1.76 | -17.03 | 1 |
| 17 | Opening range 30m | breakout | 90.16 | -9.84 | 527 | 36.2 | -3.19 | -0.86 | -11.98 | 537 |
| 18 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 89.24 | -10.76 | 30 | 16.7 | -10.44 | -7.46 | -11.18 | 22 |
| 19 | Trend pullback · 1h | trend | 89.12 | -10.88 | 125 | 23.2 | -3.99 | -3.28 | -5.44 | 19 |
| 20 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -14.57 | -3.18 | -20.94 | 1 |
| 21 | Max aggression: 5-day momentum ⏸ | meta | 85.58 | -14.42 | 29 | 41.4 | -42.38 | -1.64 | -67.33 | 21 |
| 22 | Daily: Bullish score | daily | 83.74 | -16.26 | 22 | 18.2 | -16.39 | -3.71 | -19.62 | 15 |
| 23 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -13.53 | -0.82 | -26.65 | 5 |
| 24 | VWAP reversion · 1h | reversion | 82.33 | -17.67 | 195 | 40.5 | -16.05 | -3.14 | -20.11 | 147 |
| 25 | Squeeze breakout · 1h | breakout | 81.20 | -18.80 | 89 | 19.1 | -15.58 | -5.84 | -16.50 | 62 |
| 26 | Opening range 15m | breakout | 80.28 | -19.72 | 685 | 32.6 | -15.65 | -4.09 | -21.40 | 698 |
| 27 | Parabolic SAR · 1h | trend | 78.77 | -21.23 | 235 | 29.4 | -25.15 | -5.87 | -28.41 | 182 |
| 28 | Volume breakout · 1h | breakout | 78.34 | -21.66 | 208 | 33.7 | -18.92 | -8.48 | -20.42 | 59 |
| 29 | Agent (aggressive) | meta | 78.22 | -21.78 | 126 | 35.7 | -10.43 | -2.72 | -13.76 | 89 |
| 30 | Agent | meta | 76.06 | -23.94 | 273 | 36.3 | -24.43 | -5.35 | -26.43 | 203 |
| 31 | Copy: Cathie Wood (ARKK) | copy | 75.99 | -24.01 | 3 | 0.0 | -17.66 | -1.92 | -33.66 | 1 |
| 32 | Keltner breakout · 1h | breakout | 75.58 | -24.41 | 154 | 22.7 | -22.51 | -5.60 | -24.73 | 144 |
| 33 | Max aggression: 1-day momentum | meta | 75.37 | -24.63 | 37 | 29.7 | -49.68 | -2.84 | -63.62 | 36 |
| 34 | Donchian 55/20 · 1h | breakout | 74.90 | -25.10 | 100 | 12.0 | -25.24 | -6.45 | -27.06 | 75 |
| 35 | Connors RSI(2) · 1h | reversion | 74.62 | -25.38 | 263 | 39.2 | -15.07 | -6.73 | -15.43 | 65 |
| 36 | ADX DI cross · 1h | trend | 74.26 | -25.74 | 281 | 19.9 | -34.03 | -5.98 | -38.14 | 283 |
| 37 | Ichimoku · 1h | trend | 73.55 | -26.45 | 127 | 15.0 | -25.51 | -6.25 | -27.28 | 97 |
| 38 | Daily: Momentum burst | daily | 73.13 | -26.87 | 32 | 18.8 | -30.37 | -4.08 | -35.32 | 27 |
| 39 | Supertrend · 1h | trend | 70.84 | -29.16 | 229 | 18.3 | -34.92 | -6.28 | -40.41 | 216 |
| 40 | Hold BTC | benchmark | 69.58 | -30.42 | 3 | 0.0 | -29.68 | -5.33 | -36.10 | 1 |
| 41 | Bollinger breakout · 1h | breakout | 68.78 | -31.22 | 228 | 23.2 | -30.21 | -7.92 | -31.87 | 194 |
| 42 | MACD zero-line · 1h | trend | 67.37 | -32.63 | 218 | 20.6 | -29.63 | -7.36 | -33.44 | 192 |
| 43 | Stochastic reversion · 1h | reversion | 66.77 | -33.23 | 437 | 40.3 | -33.93 | -3.56 | -42.44 | 418 |
| 44 | OBV trend · 1h | momentum | 66.65 | -33.35 | 352 | 19.0 | -38.31 | -9.86 | -39.77 | 209 |
| 45 | RSI momentum · 1h | momentum | 66.38 | -33.62 | 212 | 15.6 | -38.21 | -8.00 | -40.64 | 194 |
| 46 | Donchian 20/10 · 1h | breakout | 64.91 | -35.09 | 195 | 16.4 | -34.26 | -7.15 | -39.41 | 187 |
| 47 | EMA 20/50 cross · 1h | trend | 64.27 | -35.73 | 143 | 9.1 | -35.09 | -9.62 | -36.50 | 120 |
| 48 | Triple EMA stack · 1h | trend | 64.20 | -35.80 | 187 | 14.4 | -37.03 | -9.12 | -38.58 | 155 |
| 49 | ROC + volume · 1h | momentum | 63.58 | -36.42 | 496 | 26.8 | -32.81 | -5.95 | -36.54 | 312 |
| 50 | MFI reversion · 1h | reversion | 62.09 | -37.91 | 576 | 32.6 | -34.78 | -5.03 | -39.07 | 190 |
| 51 | Heikin-Ashi · 1h | trend | 61.89 | -38.11 | 614 | 24.1 | -42.96 | -7.96 | -45.29 | 612 |
| 52 | EMA 9/21 cross · 1h | trend | 61.47 | -38.53 | 328 | 12.5 | -40.41 | -8.34 | -45.43 | 299 |
| 53 | MACD cross · 1h | trend | 60.38 | -39.62 | 530 | 22.6 | -49.34 | -8.96 | -53.58 | 489 |
| 54 | Agent (ML meta-label) | meta | 56.04 | -43.96 | 2109 | 25.8 | -27.23 | -3.83 | -30.38 | 261 |
| 55 | CCI reversion · 1h | reversion | 55.39 | -44.61 | 494 | 39.9 | -46.47 | -7.20 | -52.55 | 493 |
| 56 | Bollinger reversion · 1h | reversion | 52.73 | -47.27 | 423 | 36.9 | -38.09 | -4.54 | -43.95 | 432 |
| 57 | VWAP momentum · 1h | momentum | 52.64 | -47.36 | 1193 | 22.7 | -56.93 | -11.46 | -57.75 | 1159 |
| 58 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -53.67 | -9.05 | -55.85 | 677 |
| 59 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -54.65 | -8.98 | -58.46 | 573 |
| 60 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.88 | -40.20 | -98.89 | 5293 |
| 61 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -81.70 | -30.15 | -82.03 | 1365 |
| 62 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.19 | -40.97 | -93.31 | 2346 |
| 63 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -89.49 | -28.91 | -89.71 | 1854 |
| 64 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.10 | -30.69 | -89.24 | 2190 |
| 65 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -86.46 | -24.46 | -86.53 | 1858 |
| 66 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.89 | -45.24 | -97.92 | 3330 |
| 67 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -96.08 | -43.15 | -96.13 | 3284 |
| 68 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.65 | -33.19 | -92.68 | 2133 |
| 69 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -79.55 | -30.07 | -79.72 | 1521 |
| 70 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.69 | -58.50 | -99.69 | 6155 |
| 71 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.07 | -33.01 | -92.21 | 2439 |
| 72 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.66 | -34.13 | -93.68 | 3063 |
| 73 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.78 | -62.61 | -99.78 | 5948 |
| 74 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.60 | -41.19 | -92.61 | 2172 |
| 75 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -48.75 | -18.23 | -48.81 | 657 |
| 76 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -76.74 | -21.66 | -76.79 | 1573 |
| 77 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -97.01 | -47.55 | -97.03 | 3180 |
| 78 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.07 | -59.70 | -99.08 | 5033 |
| 79 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 80 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -68.08 | -22.01 | -68.11 | 1191 |
| 81 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -94.00 | -40.44 | -94.01 | 2630 |
| 82 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -41.42 | -5.21 | -50.74 | 274 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -81.65 | -28.80 | -81.65 | 1610 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.72 | -70.11 | -99.72 | 6353 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -91.47 | -31.29 | -91.62 | 2456 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -83.22 | -20.26 | -83.49 | 1962 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.56 | -33.20 | -91.64 | 2126 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.09 | -48.81 | -98.10 | 3968 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -89.43 | -43.17 | -89.47 | 2155 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -65.99 | -27.24 | -65.99 | 768 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -69.50 | -22.78 | -70.02 | 1139 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -84.53 | -19.53 | -84.66 | 1790 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.01 | -51.33 | -98.01 | 4328 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.92 | -95.46 | -99.92 | 8139 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -41.86 | -5.59 | -50.64 | 271 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-02T19:31 | VWAP momentum · 1h | buy | TSLA | 2.91 | — | entry signal |
| 2026-12-02T19:31 | VWAP momentum · 1h | buy | TQQQ | 2.93 | — | entry signal |
| 2026-12-02T19:31 | VWAP momentum · 1h | buy | TECL | 2.93 | — | entry signal |
| 2026-12-02T19:31 | VWAP momentum · 1h | buy | SOXL | 2.93 | — | entry signal |
| 2026-12-02T19:31 | VWAP momentum · 1h | buy | QQQ | 2.93 | — | entry signal |
| 2026-12-02T19:31 | VWAP momentum · 1h | buy | NVDA | 2.93 | — | entry signal |
| 2026-12-02T19:31 | VWAP momentum · 1h | buy | MSTR | 2.93 | — | entry signal |
| 2026-12-02T19:31 | VWAP momentum · 1h | buy | MSFT | 2.93 | — | entry signal |
| 2026-12-02T19:31 | VWAP momentum · 1h | buy | ETHU | 2.93 | — | entry signal |
| 2026-12-02T19:31 | VWAP momentum · 1h | buy | BITX | 2.93 | — | entry signal |
| 2026-12-02T19:31 | VWAP momentum · 1h | buy | AAPL | 2.93 | — | entry |
| 2026-12-02T19:31 | VWAP momentum · 1h | sell | UPRO | 4.01 | -0.02 | rebalance down |
| 2026-12-02T19:31 | VWAP momentum · 1h | sell | TNA | 5.73 | 0.03 | rebalance down |
| 2026-12-02T19:31 | VWAP momentum · 1h | sell | SPY | 3.66 | -0.00 | rebalance down |
| 2026-12-02T19:31 | VWAP momentum · 1h | sell | PLTR | 3.62 | -0.02 | rebalance down |
| 2026-12-02T19:31 | VWAP momentum · 1h | sell | LABU | 4.68 | 0.13 | rebalance down |
| 2026-12-02T19:31 | VWAP momentum · 1h | sell | IWM | 5.87 | 0.01 | rebalance down |
| 2026-12-02T19:31 | VWAP momentum · 1h | sell | AMD | 4.60 | 0.01 | rebalance down |
| 2026-12-02T19:31 | Heikin-Ashi · 1h | buy | TQQQ | 8.84 | — | entry signal |
| 2026-12-02T19:31 | Heikin-Ashi · 1h | buy | TECL | 8.85 | — | entry signal |
| 2026-12-02T19:31 | Heikin-Ashi · 1h | buy | QQQ | 8.85 | — | entry signal |
| 2026-12-02T19:31 | Heikin-Ashi · 1h | buy | AMD | 8.85 | — | entry signal |
| 2026-12-02T19:31 | Heikin-Ashi · 1h | sell | TNA | 6.60 | -0.00 | rebalance down |
| 2026-12-02T19:31 | Heikin-Ashi · 1h | sell | PLTR | 15.48 | 0.01 | exit signal |
| 2026-12-02T19:31 | Heikin-Ashi · 1h | sell | LABU | 6.72 | 0.03 | rebalance down |
| 2026-12-02T19:31 | Heikin-Ashi · 1h | sell | IWM | 6.59 | -0.00 | rebalance down |
| 2026-12-02T19:31 | Parabolic SAR · 1h | sell | AMZN | 6.60 | 0.14 | exit signal |
| 2026-12-02T19:31 | MACD zero-line · 1h | sell | UPRO | 6.73 | 0.01 | exit signal |
| 2026-12-02T19:31 | MACD cross · 1h | sell | PLTR | 7.49 | 0.05 | exit signal |
| 2026-12-02T19:20 | Agent | sell | TNA | 15.20 | 0.04 | rebalance down |
| 2026-12-02T19:16 | Agent (aggressive) | sell | LABU | 39.29 | 0.37 | selected signal exited |
| 2026-12-02T19:10 | ROC + volume · 1h | buy | TECL | 3.74 | — | entry |
| 2026-12-02T19:05 | Agent | buy | TNA | 30.32 | — | following CCI reversion, Stochastic reversion |
| 2026-12-02T19:00 | Agent (aggressive) | buy | LABU | 38.93 | — | following Stochastic reversion, Triple EMA stack |
| 2026-12-02T19:00 | Agent | buy | LABU | 15.15 | — | following Stochastic reversion, Triple EMA stack |
| 2026-12-02T19:00 | Supertrend · 1h | buy | TECL | 3.19 | — | entry |
| 2026-12-02T19:00 | Supertrend · 1h | sell | SOL-USD | 3.19 | -0.04 | exit signal |
| 2026-12-02T18:50 | MACD zero-line · 1h | buy | UPRO | 6.72 | — | entry |
| 2026-12-02T18:50 | MACD zero-line · 1h | sell | MSTR | 3.37 | -0.00 | rebalance down |
| 2026-12-02T18:50 | MACD zero-line · 1h | sell | BITX | 3.35 | -0.01 | rebalance down |

## Data problems on the last tick

- AXIA: yfinance: $AXIA: possibly delisted; no price data found  (5m 2026-10-04 19:35:05.000149+00:00 -> 2026-12-02 19:45:05.000149+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
