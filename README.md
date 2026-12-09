# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-09T20:30:05.000205+00:00 · 90620 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £74.71 (-25.29%)

Closed trades 315, win rate 37.5%, fees £8.07, max drawdown -26.28%.

| Holding | Value £ | P/L £ |
|---|---:|---:|
| AMZN | 14.96 | -0.06 |
| LABU | 14.81 | -0.18 |

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | 2026-12-09 | KYMR 12%, LOMA 12%, NTZ 12%, ET 12%, BHVN 12%, HOOD 12%, TEAM 12%, CBIO 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: <urlopen error timed out> |

### Market regime (QQQ, 2026-12-08)

**Correction** since 2026-11-13 · level correction · 5 distribution days in 25 sessions · timing exposure 0% · VXN 30.50 · VIX 21.83 · last follow-through day 2026-11-11

Best bullish scores: PLTR 6.4, META 6.1, SQQQ 5.5, LABU 4.8, AAPL 4.6, AMZN 4.1

### AI bees (Jev: typesafe/jev-1.13)

Today: 40215 decisions in 3236 calls, $0.4956 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-09T20:30 | 4 / 12 / 13 | cash |  |
| Breezy | 2026-12-09T20:30 | 0 / 25 / 4 | cash |  |
| Boozy | 2026-12-09T20:30 | 5 / 22 / 2 | COIN 63% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| Bollinger reversion | SQQQ | 2.54 | +2.90% | 12 |
| Z-score reversion | NVDA | 2.36 | +4.63% | 5 |
| Stochastic reversion | AMZN | 2.10 | +1.05% | 11 |
| Connors RSI(2) | LABU | 2.07 | +6.95% | 15 |
| Stochastic reversion | LABU | 2.04 | +10.53% | 12 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 114.94 | 14.94 | 33 | 57.6 | 16.29 | 2.50 | -10.74 | 27 |
| 2 | Copy: Warren Buffett (BRK-B) | copy | 114.67 | 14.66 | 0 | — | 10.65 | 3.54 | -4.89 | 1 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 106.78 | 6.78 | 46 | 41.3 | 1.40 | 0.41 | -9.11 | 25 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 103.60 | 3.60 | 0 | — | 4.83 | 1.35 | -6.60 | 0 |
| 5 | Gap and go | momentum | 100.31 | 0.31 | 266 | 32.3 | 8.57 | 2.78 | -4.07 | 200 |
| 6 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 7 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 98.00 | -2.00 | 0 | — | -1.54 | -0.18 | -12.24 | 1 |
| 9 | Three white soldiers · 1h | momentum | 96.52 | -3.48 | 31 | 25.8 | -0.57 | -0.39 | -4.56 | 21 |
| 10 | Copy: Insider buying | copy | 95.78 | -4.22 | 77 | 48.1 | 3.47 | 0.73 | -13.09 | 71 |
| 11 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -6.10 | -4.82 | -6.05 | 1 |
| 12 | Hold SPY | benchmark | 94.52 | -5.48 | 0 | — | -7.79 | -1.96 | -11.46 | 1 |
| 13 | Day trade: Stocks in Play ORB | daytrade | 92.93 | -7.07 | 205 | 32.7 | -6.14 | -7.30 | -6.54 | 41 |
| 14 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 92.41 | -7.59 | 52 | 25.0 | -8.10 | -1.02 | -22.19 | 43 |
| 15 | Copy: Congress Democrats (NANC) | copy | 90.99 | -9.01 | 0 | — | -11.42 | -2.36 | -16.29 | 1 |
| 16 | Agent (rotation) | meta | 90.89 | -9.11 | 325 | 32.9 | -2.63 | -0.63 | -8.52 | 233 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 88.15 | -11.85 | 32 | 15.6 | -11.07 | -7.94 | -11.31 | 20 |
| 18 | Trend pullback · 1h | trend | 87.46 | -12.54 | 129 | 22.5 | -4.35 | -3.44 | -6.78 | 22 |
| 19 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -17.35 | -4.77 | -17.31 | 1 |
| 20 | Opening range 30m | breakout | 85.57 | -14.43 | 577 | 35.0 | -3.51 | -0.91 | -10.11 | 501 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.09 | -0.99 | -26.65 | 5 |
| 22 | Squeeze breakout · 1h | breakout | 81.18 | -18.82 | 97 | 20.6 | -15.64 | -5.26 | -16.25 | 62 |
| 23 | Daily: Bullish score | daily | 79.89 | -20.11 | 25 | 20.0 | -17.53 | -4.48 | -18.05 | 19 |
| 24 | Agent (aggressive) | meta | 79.10 | -20.90 | 145 | 38.6 | -5.74 | -1.57 | -11.99 | 94 |
| 25 | VWAP reversion · 1h | reversion | 76.43 | -23.57 | 210 | 40.0 | -22.23 | -3.96 | -25.26 | 149 |
| 26 | Opening range 15m | breakout | 75.70 | -24.30 | 753 | 32.8 | -15.83 | -4.09 | -17.40 | 666 |
| 27 | Agent | meta | 74.71 | -25.29 | 315 | 37.5 | -21.29 | -4.55 | -23.45 | 216 |
| 28 | Max aggression: 5-day momentum | meta | 74.55 | -25.45 | 31 | 38.7 | -53.54 | -2.28 | -67.33 | 22 |
| 29 | Parabolic SAR · 1h | trend | 73.00 | -27.00 | 271 | 30.3 | -28.24 | -6.02 | -29.88 | 196 |
| 30 | Connors RSI(2) · 1h | reversion | 72.41 | -27.59 | 276 | 39.5 | -17.24 | -7.13 | -18.01 | 72 |
| 31 | Copy: Cathie Wood (ARKK) | copy | 72.30 | -27.70 | 3 | 0.0 | -20.60 | -2.37 | -30.16 | 1 |
| 32 | Volume breakout · 1h | breakout | 71.76 | -28.24 | 233 | 33.9 | -20.66 | -8.38 | -21.28 | 58 |
| 33 | ADX DI cross · 1h | trend | 70.22 | -29.78 | 323 | 21.4 | -38.53 | -6.72 | -38.75 | 308 |
| 34 | Ichimoku · 1h | trend | 69.88 | -30.12 | 138 | 15.2 | -27.76 | -6.79 | -27.91 | 98 |
| 35 | Max aggression: 1-day momentum | meta | 69.34 | -30.66 | 40 | 27.5 | -57.14 | -3.55 | -63.11 | 35 |
| 36 | Keltner breakout · 1h | breakout | 69.24 | -30.76 | 177 | 24.9 | -29.31 | -6.60 | -29.40 | 143 |
| 37 | Donchian 55/20 · 1h | breakout | 69.09 | -30.91 | 114 | 13.2 | -33.32 | -8.22 | -33.48 | 82 |
| 38 | Daily: Momentum burst | daily | 68.25 | -31.75 | 36 | 16.7 | -33.42 | -4.42 | -34.95 | 28 |
| 39 | Supertrend · 1h | trend | 65.99 | -34.01 | 255 | 21.6 | -37.32 | -6.40 | -37.77 | 214 |
| 40 | Bollinger breakout · 1h | breakout | 63.83 | -36.17 | 255 | 25.1 | -33.59 | -8.30 | -34.19 | 196 |
| 41 | Hold BTC | benchmark | 62.88 | -37.12 | 6 | 0.0 | -39.28 | -4.46 | -51.56 | 1 |
| 42 | RSI momentum · 1h | momentum | 61.78 | -38.22 | 237 | 17.3 | -40.16 | -8.11 | -40.36 | 193 |
| 43 | MACD zero-line · 1h | trend | 61.68 | -38.32 | 234 | 21.8 | -32.40 | -7.52 | -32.79 | 191 |
| 44 | Donchian 20/10 · 1h | breakout | 61.09 | -38.91 | 221 | 19.5 | -35.90 | -6.98 | -36.36 | 183 |
| 45 | EMA 20/50 cross · 1h | trend | 60.70 | -39.30 | 162 | 8.6 | -35.60 | -8.96 | -35.87 | 118 |
| 46 | Stochastic reversion · 1h | reversion | 60.68 | -39.32 | 508 | 37.6 | -38.57 | -4.04 | -41.10 | 430 |
| 47 | Heikin-Ashi · 1h | trend | 59.68 | -40.32 | 685 | 25.3 | -43.15 | -7.43 | -44.94 | 606 |
| 48 | OBV trend · 1h | momentum | 59.63 | -40.37 | 400 | 19.2 | -40.08 | -9.56 | -40.27 | 207 |
| 49 | Triple EMA stack · 1h | trend | 58.58 | -41.42 | 210 | 14.3 | -39.29 | -9.81 | -39.36 | 152 |
| 50 | ROC + volume · 1h | momentum | 58.07 | -41.94 | 546 | 27.7 | -36.31 | -6.46 | -36.39 | 315 |
| 51 | EMA 9/21 cross · 1h | trend | 56.96 | -43.04 | 359 | 13.9 | -39.62 | -8.04 | -40.29 | 292 |
| 52 | MFI reversion · 1h | reversion | 54.45 | -45.55 | 652 | 32.7 | -40.71 | -5.76 | -45.16 | 185 |
| 53 | MACD cross · 1h | trend | 54.41 | -45.59 | 578 | 22.1 | -51.51 | -8.32 | -55.55 | 498 |
| 54 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -56.40 | -8.95 | -57.78 | 674 |
| 55 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -57.28 | -9.22 | -58.69 | 585 |
| 56 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -99.02 | -37.64 | -99.02 | 5371 |
| 57 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -83.21 | -29.68 | -83.39 | 1376 |
| 58 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.23 | -41.07 | -93.23 | 2337 |
| 59 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -90.80 | -26.52 | -90.90 | 1851 |
| 60 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.72 | -30.00 | -89.77 | 2183 |
| 61 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -86.08 | -25.14 | -86.10 | 1814 |
| 62 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.89 | -42.73 | -97.89 | 3343 |
| 63 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -96.06 | -42.51 | -96.06 | 3219 |
| 64 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.46 | -33.05 | -92.47 | 2158 |
| 65 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -79.27 | -28.76 | -79.28 | 1506 |
| 66 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.73 | -55.33 | -99.73 | 6231 |
| 67 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.73 | -32.35 | -92.76 | 2454 |
| 68 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.70 | -34.33 | -93.71 | 3017 |
| 69 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.78 | -58.64 | -99.78 | 5904 |
| 70 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.44 | -37.41 | -92.44 | 2136 |
| 71 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -50.33 | -18.66 | -50.33 | 657 |
| 72 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -81.24 | -22.60 | -81.25 | 1724 |
| 73 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -59.81 | -11.55 | -60.21 | 1147 |
| 74 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.79 | -48.13 | -96.79 | 3072 |
| 75 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -31.53 | -3.43 | -40.97 | 207 |
| 76 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -46.96 | -7.35 | -49.86 | 489 |
| 77 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.20 | -54.68 | -99.20 | 5089 |
| 78 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 79 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -70.08 | -21.42 | -70.08 | 1204 |
| 80 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.97 | -38.35 | -93.97 | 2633 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -39.49 | -4.51 | -47.98 | 260 |
| 82 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -40.33 | -4.62 | -42.83 | 439 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.83 | -29.00 | -82.84 | 1579 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.75 | -60.76 | -99.75 | 6392 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.72 | -29.13 | -92.72 | 2496 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -85.60 | -21.09 | -85.61 | 2026 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.79 | -29.16 | -91.79 | 2107 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.32 | -47.63 | -98.32 | 4000 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.49 | -42.43 | -90.49 | 2200 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -66.70 | -27.38 | -66.71 | 766 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -67.87 | -19.58 | -68.10 | 1099 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -85.78 | -16.38 | -86.30 | 1793 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.22 | -47.84 | -98.22 | 4375 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.91 | -92.06 | -99.91 | 7998 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -42.17 | -5.52 | -48.47 | 287 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-09T20:30 | VWAP reversion · 1h | buy | MSFT | 19.11 | — | entry signal |
| 2026-12-09T20:30 | VWAP reversion · 1h | buy | META | 19.11 | — | entry signal |
| 2026-12-09T20:30 | VWAP reversion · 1h | buy | AAPL | 19.11 | — | entry signal |
| 2026-12-09T20:30 | OBV trend · 1h | buy | SQQQ | 7.07 | — | entry signal |
| 2026-12-09T20:30 | OBV trend · 1h | buy | COIN | 8.52 | — | entry signal |
| 2026-12-09T20:30 | OBV trend · 1h | sell | XRP-USD | 3.44 | -0.02 | rebalance down |
| 2026-12-09T20:30 | OBV trend · 1h | sell | PLTR | 3.34 | -0.01 | rebalance down |
| 2026-12-09T20:30 | OBV trend · 1h | sell | ETH-USD | 3.41 | -0.03 | rebalance down |
| 2026-12-09T20:30 | OBV trend · 1h | sell | BTC-USD | 3.43 | 0.08 | rebalance down |
| 2026-12-09T20:30 | ROC + volume · 1h | buy | SQQQ | 5.28 | — | entry signal |
| 2026-12-09T20:30 | ROC + volume · 1h | sell | TQQQ | 3.14 | -0.13 | exit signal |
| 2026-12-09T20:30 | ROC + volume · 1h | sell | TECL | 3.18 | -0.15 | exit signal |
| 2026-12-09T20:30 | ROC + volume · 1h | sell | QQQ | 3.26 | -0.06 | exit signal |
| 2026-12-09T20:30 | Heikin-Ashi · 1h | sell | PLTR | 14.83 | -0.02 | exit signal |
| 2026-12-09T20:30 | Parabolic SAR · 1h | sell | AMZN | 18.07 | -0.26 | exit signal |
| 2026-12-09T20:30 | Triple EMA stack · 1h | buy | XRP-USD | 4.22 | — | rebalance up |
| 2026-12-09T20:30 | Triple EMA stack · 1h | buy | PLTR | 3.11 | — | rebalance up |
| 2026-12-09T20:30 | Triple EMA stack · 1h | buy | ETH-USD | 3.21 | — | rebalance up |
| 2026-12-09T20:30 | Triple EMA stack · 1h | buy | DOGE-USD | 3.38 | — | rebalance up |
| 2026-12-09T20:30 | Triple EMA stack · 1h | sell | META | 6.44 | -0.09 | exit signal |
| 2026-12-09T20:30 | EMA 20/50 cross · 1h | buy | COIN | 7.59 | — | entry signal |
| 2026-12-09T20:30 | EMA 9/21 cross · 1h | sell | AMZN | 5.11 | -0.11 | exit signal |
| 2026-12-09T20:25 | RSI momentum · 1h | buy | PLTR | 2.89 | — | rebalance up |
| 2026-12-09T20:20 | Agent (aggressive) | sell | NVDA | 39.33 | -0.44 | selected signal exited |
| 2026-12-09T20:20 | Agent | buy | LABU | 14.99 | — | following Connors RSI(2), Stochastic reversion |
| 2026-12-09T20:20 | Agent | sell | NVDA | 14.86 | -0.17 | selected signal exited |
| 2026-12-09T20:00 | Volume breakout · 1h | sell | BTC-USD | 14.56 | -0.26 | exit signal |
| 2026-12-09T20:00 | OBV trend · 1h | buy | XRP-USD | 4.51 | — | rebalance up |
| 2026-12-09T20:00 | OBV trend · 1h | buy | PLTR | 4.30 | — | rebalance up |
| 2026-12-09T20:00 | OBV trend · 1h | buy | ETH-USD | 4.47 | — | rebalance up |
| 2026-12-09T20:00 | OBV trend · 1h | buy | BTC-USD | 4.45 | — | rebalance up |
| 2026-12-09T20:00 | OBV trend · 1h | sell | DOGE-USD | 7.41 | -0.12 | exit signal |
| 2026-12-09T20:00 | ROC + volume · 1h | buy | XRP-USD | 4.52 | — | entry signal |
| 2026-12-09T20:00 | ROC + volume · 1h | buy | SOL-USD | 4.52 | — | entry signal |
| 2026-12-09T20:00 | ROC + volume · 1h | buy | ETH-USD | 4.52 | — | entry signal |
| 2026-12-09T20:00 | Heikin-Ashi · 1h | sell | BTC-USD | 14.99 | 0.01 | exit signal |
| 2026-12-09T20:00 | Ichimoku · 1h | sell | XRP-USD | 17.47 | -0.21 | exit signal |
| 2026-12-09T20:00 | Parabolic SAR · 1h | buy | SQQQ | 8.35 | — | rebalance up |
| 2026-12-09T20:00 | Parabolic SAR · 1h | buy | PLTR | 7.51 | — | rebalance up |
| 2026-12-09T20:00 | Parabolic SAR · 1h | buy | AMZN | 7.91 | — | rebalance up |

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-11 20:30:05.000205+00:00 -> 2026-12-09 20:40:05.000205+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
