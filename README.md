# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-29T19:05:05.000128+00:00 · 119044 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £75.97 (-24.03%)

Closed trades 384, win rate 40.4%, fees £9.35, max drawdown -26.28%.

| Holding | Value £ | P/L £ |
|---|---:|---:|
| PLTR | 30.35 | -0.06 |

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | 2026-12-29 | NNI 12%, KOD 12%, KNOP 12%, UTI 12%, PRLD 12%, DMRA 12%, TEAM 12%, CMCT 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: <urlopen error timed out> |

### Market regime (QQQ, 2026-12-28)

**Correction** since 2026-11-13 · level correction · 2 distribution days in 25 sessions · timing exposure 0% · VXN 21.02 · VIX 15.43 · last follow-through day 2026-11-11

Best bullish scores: META 6.6, AMZN 6.1, PLTR 6.0, SPY 5.8, TSLA 5.4, QQQ 5.1

### AI bees (Jev: typesafe/jev-1.13)

Today: 37404 decisions in 3405 calls, $0.4671 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-29T19:05 | 4 / 15 / 11 | AMZN 19% |  |
| Breezy | 2026-12-29T19:05 | 0 / 26 / 4 | cash |  |
| Boozy | 2026-12-29T19:05 | 4 / 22 / 4 | COIN 65% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| CCI reversion | AMZN | 2.46 | +0.84% | 6 |
| Ichimoku | TSLA | 2.23 | +0.95% | 5 |
| CCI reversion | PLTR | 2.03 | +0.68% | 7 |
| Stochastic reversion | PLTR | 2.00 | +1.46% | 7 |
| Williams %R | PLTR | 1.97 | +0.77% | 10 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Copy: Warren Buffett (BRK-B) | copy | 121.42 | 21.42 | 0 | — | 7.51 | 2.49 | -7.50 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 113.47 | 13.47 | 54 | 42.6 | 14.27 | 3.13 | -4.02 | 16 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 104.67 | 4.67 | 41 | 53.7 | -0.13 | 0.18 | -20.87 | 26 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 103.16 | 3.16 | 1 | 100.0 | -1.36 | -0.13 | -10.18 | 0 |
| 5 | Gap and go | momentum | 102.96 | 2.96 | 317 | 36.3 | 12.21 | 3.50 | -3.77 | 197 |
| 6 | Copy: Hedge-fund gurus (GURU) | copy | 101.42 | 1.42 | 0 | — | 1.29 | 0.40 | -11.14 | 1 |
| 7 | Copy: Insider buying | copy | 100.33 | 0.33 | 96 | 45.8 | 15.05 | 2.33 | -12.34 | 74 |
| 8 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 9 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 10 | Three white soldiers · 1h | momentum | 99.90 | -0.10 | 40 | 27.5 | 4.11 | 1.08 | -4.17 | 23 |
| 11 | Hold SPY | benchmark | 99.48 | -0.52 | 0 | — | -4.23 | -0.87 | -10.64 | 1 |
| 12 | Day trade: Stocks in Play ORB | daytrade | 96.67 | -3.33 | 259 | 34.7 | -5.48 | -5.11 | -6.43 | 36 |
| 13 | Agent (rotation) | meta | 95.46 | -4.54 | 412 | 36.4 | 6.57 | 1.81 | -7.47 | 207 |
| 14 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -2.40 | -2.59 | -3.80 | 1 |
| 15 | Copy: Congress Democrats (NANC) | copy | 95.09 | -4.91 | 0 | — | -6.92 | -1.25 | -13.58 | 1 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 91.68 | -8.32 | 65 | 26.2 | -11.10 | -1.40 | -27.00 | 42 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 87.43 | -12.57 | 36 | 16.7 | -4.91 | -5.02 | -5.30 | 12 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -7.09 | -2.55 | -11.12 | 1 |
| 19 | Squeeze breakout · 1h | breakout | 84.31 | -15.69 | 119 | 26.1 | -6.04 | -1.58 | -11.85 | 62 |
| 20 | Opening range 30m | breakout | 83.33 | -16.67 | 716 | 35.9 | -8.94 | -2.55 | -11.06 | 483 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -13.21 | -0.88 | -26.65 | 3 |
| 22 | Agent (aggressive) | meta | 80.72 | -19.28 | 183 | 42.6 | -2.21 | -0.63 | -7.24 | 87 |
| 23 | Daily: Bullish score | daily | 80.06 | -19.94 | 28 | 21.4 | -11.64 | -3.09 | -14.82 | 16 |
| 24 | Trend pullback · 1h | trend | 79.15 | -20.85 | 161 | 21.7 | -13.70 | -4.78 | -14.21 | 57 |
| 25 | Copy: Cathie Wood (ARKK) | copy | 78.62 | -21.39 | 3 | 0.0 | -12.24 | -1.23 | -27.46 | 1 |
| 26 | Agent | meta | 75.97 | -24.03 | 384 | 40.4 | -16.12 | -3.36 | -19.41 | 191 |
| 27 | Parabolic SAR · 1h | trend | 74.21 | -25.79 | 339 | 29.8 | -20.09 | -3.32 | -26.62 | 196 |
| 28 | VWAP reversion · 1h | reversion | 72.65 | -27.36 | 254 | 40.9 | -22.26 | -3.95 | -22.82 | 130 |
| 29 | Opening range 15m | breakout | 71.90 | -28.10 | 921 | 33.9 | -18.02 | -4.90 | -18.81 | 629 |
| 30 | Keltner breakout · 1h | breakout | 69.81 | -30.18 | 233 | 29.2 | -24.09 | -5.25 | -26.66 | 155 |
| 31 | ADX DI cross · 1h | trend | 69.45 | -30.55 | 381 | 22.6 | -26.48 | -4.15 | -32.76 | 284 |
| 32 | Volume breakout · 1h | breakout | 68.89 | -31.11 | 290 | 33.8 | -19.89 | -6.79 | -21.16 | 62 |
| 33 | Ichimoku · 1h | trend | 68.20 | -31.80 | 167 | 17.4 | -15.92 | -3.96 | -19.26 | 92 |
| 34 | Bollinger breakout · 1h | breakout | 67.42 | -32.58 | 325 | 28.6 | -23.57 | -4.50 | -29.34 | 202 |
| 35 | Daily: Momentum burst | daily | 67.32 | -32.68 | 52 | 30.8 | -33.55 | -4.40 | -37.58 | 31 |
| 36 | Donchian 55/20 · 1h | breakout | 66.39 | -33.61 | 146 | 12.3 | -25.11 | -6.02 | -26.18 | 95 |
| 37 | Supertrend · 1h | trend | 65.08 | -34.92 | 312 | 25.0 | -24.70 | -4.25 | -28.25 | 186 |
| 38 | RSI momentum · 1h | momentum | 64.65 | -35.35 | 282 | 20.2 | -25.78 | -4.73 | -30.25 | 169 |
| 39 | Connors RSI(2) · 1h | reversion | 64.64 | -35.37 | 370 | 38.6 | -16.85 | -9.32 | -17.09 | 122 |
| 40 | MACD zero-line · 1h | trend | 63.19 | -36.81 | 284 | 26.4 | -24.63 | -5.11 | -26.76 | 162 |
| 41 | Donchian 20/10 · 1h | breakout | 62.88 | -37.12 | 285 | 23.5 | -25.55 | -4.77 | -28.75 | 183 |
| 42 | Hold BTC | benchmark | 61.79 | -38.21 | 7 | 14.3 | -41.34 | -4.16 | -49.74 | 1 |
| 43 | Stochastic reversion · 1h | reversion | 61.03 | -38.97 | 651 | 39.6 | -31.84 | -3.02 | -38.32 | 426 |
| 44 | EMA 20/50 cross · 1h | trend | 60.83 | -39.17 | 190 | 11.1 | -23.19 | -5.18 | -25.12 | 107 |
| 45 | Max aggression: 1-day momentum | meta | 60.72 | -39.28 | 51 | 29.4 | -31.32 | -1.01 | -55.29 | 35 |
| 46 | Heikin-Ashi · 1h | trend | 59.27 | -40.73 | 831 | 26.6 | -36.85 | -5.57 | -38.16 | 609 |
| 47 | ROC + volume · 1h | momentum | 59.25 | -40.75 | 695 | 29.6 | -31.35 | -4.87 | -36.84 | 309 |
| 48 | Max aggression: 5-day momentum | meta | 58.17 | -41.83 | 39 | 35.9 | -45.90 | -1.54 | -60.88 | 23 |
| 49 | Triple EMA stack · 1h | trend | 57.36 | -42.64 | 268 | 16.4 | -29.10 | -6.70 | -31.23 | 151 |
| 50 | EMA 9/21 cross · 1h | trend | 56.32 | -43.68 | 425 | 16.5 | -25.53 | -4.26 | -30.35 | 258 |
| 51 | OBV trend · 1h | momentum | 54.58 | -45.42 | 528 | 21.4 | -34.46 | -7.69 | -35.77 | 220 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -57.94 | -8.49 | -59.26 | 611 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -54.86 | -8.35 | -56.08 | 592 |
| 54 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.61 | -31.91 | -98.61 | 5271 |
| 55 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -83.52 | -25.89 | -83.71 | 1332 |
| 56 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.14 | -37.56 | -92.15 | 2200 |
| 57 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -88.46 | -23.13 | -88.50 | 1752 |
| 58 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -88.00 | -26.47 | -88.03 | 2102 |
| 59 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -81.43 | -22.01 | -81.46 | 1742 |
| 60 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.27 | -36.81 | -97.27 | 3184 |
| 61 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.40 | -37.51 | -95.40 | 3170 |
| 62 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -91.26 | -30.92 | -91.27 | 2247 |
| 63 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -78.57 | -27.51 | -78.66 | 1458 |
| 64 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.67 | -46.57 | -99.67 | 6049 |
| 65 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -39.59 | -5.34 | -45.71 | 461 |
| 66 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -89.96 | -26.31 | -90.00 | 2313 |
| 67 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.08 | -34.80 | -93.10 | 2953 |
| 68 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.69 | -50.80 | -99.69 | 5653 |
| 69 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -91.33 | -32.82 | -91.33 | 2064 |
| 70 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -53.57 | -23.20 | -53.57 | 640 |
| 71 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -83.61 | -24.08 | -83.64 | 1880 |
| 72 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -55.24 | -9.36 | -56.28 | 1127 |
| 73 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -95.46 | -42.09 | -95.46 | 2970 |
| 74 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -28.61 | -3.21 | -33.05 | 206 |
| 75 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -42.21 | -5.52 | -47.86 | 463 |
| 76 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.05 | -47.59 | -99.05 | 4833 |
| 77 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 78 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -66.76 | -18.57 | -66.82 | 1206 |
| 79 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -92.62 | -33.59 | -92.65 | 2571 |
| 80 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -37.75 | -4.15 | -40.63 | 396 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -43.17 | -5.09 | -47.81 | 230 |
| 82 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -80.15 | -26.36 | -80.19 | 1530 |
| 83 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.65 | -47.79 | -99.66 | 6078 |
| 84 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.64 | -28.49 | -92.65 | 2402 |
| 85 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -87.09 | -23.49 | -87.13 | 1928 |
| 86 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.56 | -28.13 | -91.57 | 2067 |
| 87 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.15 | -41.96 | -98.16 | 3870 |
| 88 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.47 | -39.41 | -90.47 | 2212 |
| 89 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -63.05 | -21.92 | -63.07 | 811 |
| 90 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -60.01 | -14.96 | -60.51 | 1055 |
| 91 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.03 | -16.15 | -86.05 | 1784 |
| 92 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.12 | -42.27 | -98.13 | 4214 |
| 93 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.89 | -100.01 | -99.89 | 7691 |
| 94 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 95 | MFI reversion · 1h ⛔ | reversion | 49.66 | -50.34 | 717 | 32.2 | -34.66 | -4.68 | -41.91 | 184 |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -37.80 | -4.82 | -42.32 | 239 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-29T19:05 | Agent (aggressive) | sell | AMZN | 40.38 | 0.04 | selected signal exited |
| 2026-12-29T19:05 | Agent | sell | AMZN | 15.22 | 0.01 | selected signal exited |
| 2026-12-29T19:00 | VWAP reversion · 1h | buy | ETH-USD | 18.18 | — | entry signal |
| 2026-12-29T18:55 | Agent (aggressive) | buy | AMZN | 40.34 | — | following CCI reversion |
| 2026-12-29T18:55 | Agent | buy | AMZN | 15.21 | — | following CCI reversion |
| 2026-12-29T18:40 | OBV trend · 1h | buy | AAPL | 13.63 | — | entry |
| 2026-12-29T18:40 | OBV trend · 1h | sell | BITX | 13.65 | -0.07 | target is flat |
| 2026-12-29T18:30 | Keltner breakout · 1h | sell | AMZN | 17.52 | 0.10 | exit signal |
| 2026-12-29T18:30 | Donchian 20/10 · 1h | buy | SPY | 5.18 | — | rebalance up |
| 2026-12-29T18:30 | Donchian 20/10 · 1h | buy | PLTR | 5.18 | — | rebalance up |
| 2026-12-29T18:30 | Donchian 20/10 · 1h | buy | META | 5.20 | — | rebalance up |
| 2026-12-29T18:30 | Donchian 20/10 · 1h | buy | AMZN | 5.19 | — | rebalance up |
| 2026-12-29T18:30 | Donchian 20/10 · 1h | sell | BITX | 12.50 | 0.23 | exit signal |
| 2026-12-29T18:30 | OBV trend · 1h | buy | PLTR | 5.81 | — | rebalance up |
| 2026-12-29T18:30 | OBV trend · 1h | buy | NVDA | 4.56 | — | rebalance up |
| 2026-12-29T18:30 | OBV trend · 1h | buy | BITX | 4.60 | — | rebalance up |
| 2026-12-29T18:30 | OBV trend · 1h | sell | SPY | 7.83 | 0.05 | exit signal |
| 2026-12-29T18:30 | OBV trend · 1h | sell | ETHU | 7.70 | -0.13 | exit signal |
| 2026-12-29T18:30 | OBV trend · 1h | sell | AMZN | 7.83 | 0.21 | exit signal |
| 2026-12-29T18:30 | RSI momentum · 1h | sell | TNA | 3.60 | 0.06 | exit signal |
| 2026-12-29T18:30 | RSI momentum · 1h | sell | META | 3.30 | 0.10 | exit signal |
| 2026-12-29T18:30 | RSI momentum · 1h | sell | COIN | 3.49 | -0.10 | exit signal |
| 2026-12-29T18:30 | Ichimoku · 1h | sell | ETHU | 16.87 | 0.02 | exit signal |
| 2026-12-29T18:30 | Ichimoku · 1h | sell | AMZN | 17.19 | 0.24 | exit signal |
| 2026-12-29T18:30 | ADX DI cross · 1h | buy | UPRO | 4.26 | — | rebalance up |
| 2026-12-29T18:30 | ADX DI cross · 1h | buy | AAPL | 4.23 | — | rebalance up |
| 2026-12-29T18:30 | ADX DI cross · 1h | sell | BITX | 7.49 | 0.04 | exit signal |
| 2026-12-29T18:30 | Triple EMA stack · 1h | buy | TQQQ | 2.89 | — | rebalance up |
| 2026-12-29T18:30 | Triple EMA stack · 1h | sell | IWM | 4.42 | 0.00 | exit signal |
| 2026-12-29T18:30 | EMA 9/21 cross · 1h | buy | TECL | 2.86 | — | rebalance up |
| 2026-12-29T18:30 | EMA 9/21 cross · 1h | sell | IWM | 2.47 | 0.02 | exit signal |
| 2026-12-29T18:10 | Agent (aggressive) | sell | AMZN | 40.40 | 0.11 | selected signal exited |
| 2026-12-29T18:10 | Agent | sell | AMZN | 15.26 | 0.04 | selected signal exited |
| 2026-12-29T18:10 | OBV trend · 1h | buy | BITX | 9.13 | — | entry |
| 2026-12-29T18:10 | OBV trend · 1h | sell | AAPL | 9.16 | 0.02 | target is flat |
| 2026-12-29T18:00 | Donchian 20/10 · 1h | buy | BITX | 3.58 | — | rebalance up |
| 2026-12-29T18:00 | Donchian 20/10 · 1h | sell | SOL-USD | 8.92 | -0.14 | exit signal |
| 2026-12-29T18:00 | RSI momentum · 1h | sell | SOL-USD | 3.56 | -0.08 | exit signal |
| 2026-12-29T18:00 | EMA 9/21 cross · 1h | sell | SOL-USD | 3.10 | -0.07 | exit signal |
| 2026-12-29T17:40 | Agent | buy | PLTR | 15.20 | — | rebalance up |

## Data problems on the last tick

- LBTY: yfinance: $LBTY: possibly delisted; no timezone found; yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
