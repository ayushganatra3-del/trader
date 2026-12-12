# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-12T01:05:05.000165+00:00 · 93733 ticks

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
| Copy: Insider buying | 2026-12-11 | UTI 12%, LOMA 12%, NTZ 12%, BHVN 12%, TEAM 12%, SKYD 12%, CBIO 12%, LRN 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: <urlopen error timed out> |

### Market regime (QQQ, 2026-12-11)

**Correction** since 2026-11-13 · level correction · 6 distribution days in 25 sessions · timing exposure 0% · VXN 31.02 · VIX 23.25 · last follow-through day 2026-11-11

Best bullish scores: META 6.2, SQQQ 5.5, PLTR 4.7, LABU 1.3, QQQ 0.8, SOXL 0.8

### AI bees (Jev: typesafe/jev-1.13)

Today: 975 decisions in 195 calls, $0.0136 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-12T01:05 | 4 / 0 / 1 | SOL-USD 20% |  |
| Breezy | 2026-12-12T01:05 | 0 / 5 / 0 | cash |  |
| Boozy | 2026-12-12T01:05 | 4 / 1 / 0 | SOL-USD 69% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| Z-score reversion | SOXL | 2.20 | +13.94% | 7 |
| MACD zero-line | UPRO | 2.08 | +2.25% | 4 |
| RSI(14) reversion | SQQQ | 1.82 | +2.37% | 3 |
| Candlestick reversal | ETHU | 1.67 | +16.01% | 20 |
| Stochastic reversion | SQQQ | 1.57 | +6.57% | 16 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Copy: Warren Buffett (BRK-B) | copy | 113.97 | 13.97 | 0 | — | 8.46 | 2.80 | -5.83 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 110.97 | 10.97 | 49 | 42.9 | 4.99 | 1.03 | -9.11 | 28 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 110.27 | 10.27 | 34 | 55.9 | 11.72 | 1.83 | -14.37 | 27 |
| 4 | Gap and go | momentum | 103.15 | 3.15 | 269 | 33.1 | 11.67 | 3.62 | -4.07 | 201 |
| 5 | Daily: SMA 20/50 cross · AAPL | daily | 101.60 | 1.60 | 0 | — | -1.01 | -0.13 | -6.60 | 0 |
| 6 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 7 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 96.83 | -3.17 | 0 | — | -3.61 | -0.59 | -12.24 | 1 |
| 9 | Three white soldiers · 1h | momentum | 96.52 | -3.48 | 31 | 25.8 | -0.57 | -0.39 | -4.56 | 21 |
| 10 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -5.53 | -4.43 | -5.73 | 1 |
| 11 | Hold SPY | benchmark | 94.03 | -5.97 | 0 | — | -9.37 | -2.31 | -11.43 | 1 |
| 12 | Copy: Insider buying | copy | 92.31 | -7.69 | 80 | 46.2 | -0.61 | 0.09 | -13.58 | 74 |
| 13 | Day trade: Stocks in Play ORB | daytrade | 91.74 | -8.26 | 213 | 31.9 | -7.26 | -8.28 | -7.67 | 48 |
| 14 | Agent (rotation) | meta | 90.40 | -9.60 | 329 | 32.8 | -1.84 | -0.41 | -9.23 | 234 |
| 15 | Copy: Congress Democrats (NANC) | copy | 89.89 | -10.11 | 0 | — | -13.32 | -2.72 | -16.07 | 1 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 89.47 | -10.53 | 54 | 24.1 | -11.30 | -1.51 | -24.67 | 44 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 88.43 | -11.57 | 33 | 18.2 | -10.39 | -7.37 | -11.58 | 20 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -15.85 | -4.39 | -16.43 | 1 |
| 19 | Opening range 30m | breakout | 86.87 | -13.13 | 595 | 35.1 | -1.98 | -0.47 | -10.11 | 506 |
| 20 | Trend pullback · 1h | trend | 86.10 | -13.90 | 131 | 22.1 | -7.43 | -6.19 | -8.89 | 20 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.09 | -0.99 | -26.65 | 5 |
| 22 | Squeeze breakout · 1h | breakout | 81.18 | -18.82 | 97 | 20.6 | -14.51 | -4.72 | -15.80 | 59 |
| 23 | Agent (aggressive) | meta | 79.71 | -20.29 | 155 | 40.6 | -5.04 | -1.36 | -11.99 | 96 |
| 24 | Daily: Bullish score | daily | 79.47 | -20.53 | 27 | 22.2 | -18.09 | -4.63 | -18.69 | 18 |
| 25 | Opening range 15m | breakout | 77.02 | -22.98 | 774 | 32.9 | -13.45 | -3.54 | -17.13 | 668 |
| 26 | VWAP reversion · 1h | reversion | 75.35 | -24.65 | 225 | 40.4 | -23.98 | -4.20 | -26.00 | 159 |
| 27 | Agent | meta | 74.65 | -25.35 | 336 | 38.4 | -21.31 | -4.54 | -23.45 | 218 |
| 28 | Connors RSI(2) · 1h | reversion | 73.25 | -26.75 | 282 | 40.1 | -16.62 | -6.69 | -18.07 | 75 |
| 29 | Parabolic SAR · 1h | trend | 72.70 | -27.30 | 274 | 29.9 | -26.04 | -5.45 | -27.33 | 187 |
| 30 | Volume breakout · 1h | breakout | 71.81 | -28.19 | 235 | 33.6 | -21.03 | -8.75 | -21.52 | 55 |
| 31 | Copy: Cathie Wood (ARKK) | copy | 70.93 | -29.07 | 3 | 0.0 | -21.83 | -2.49 | -29.13 | 1 |
| 32 | Max aggression: 5-day momentum | meta | 69.31 | -30.69 | 32 | 37.5 | -60.64 | -2.97 | -67.33 | 23 |
| 33 | Ichimoku · 1h | trend | 68.91 | -31.09 | 141 | 14.9 | -27.44 | -6.65 | -27.51 | 94 |
| 34 | Keltner breakout · 1h | breakout | 68.67 | -31.33 | 179 | 24.6 | -30.02 | -6.89 | -30.19 | 138 |
| 35 | Donchian 55/20 · 1h | breakout | 68.64 | -31.36 | 116 | 13.8 | -31.27 | -7.78 | -31.86 | 77 |
| 36 | ADX DI cross · 1h | trend | 67.82 | -32.18 | 333 | 21.0 | -40.76 | -6.93 | -41.49 | 301 |
| 37 | Daily: Momentum burst | daily | 64.80 | -35.20 | 39 | 15.4 | -37.10 | -5.06 | -37.54 | 31 |
| 38 | Supertrend · 1h | trend | 63.92 | -36.09 | 266 | 21.8 | -39.40 | -6.64 | -40.12 | 212 |
| 39 | Max aggression: 1-day momentum | meta | 63.34 | -36.66 | 41 | 26.8 | -63.36 | -4.13 | -64.47 | 36 |
| 40 | Bollinger breakout · 1h | breakout | 61.87 | -38.13 | 259 | 24.7 | -35.99 | -8.88 | -36.27 | 190 |
| 41 | MACD zero-line · 1h | trend | 61.41 | -38.59 | 238 | 21.8 | -32.00 | -7.37 | -32.03 | 186 |
| 42 | RSI momentum · 1h | momentum | 61.26 | -38.74 | 243 | 16.9 | -39.72 | -7.98 | -40.12 | 182 |
| 43 | Donchian 20/10 · 1h | breakout | 60.54 | -39.46 | 227 | 19.4 | -37.74 | -7.34 | -38.42 | 178 |
| 44 | Stochastic reversion · 1h | reversion | 60.21 | -39.79 | 531 | 36.7 | -38.83 | -3.97 | -40.32 | 453 |
| 45 | Hold BTC | benchmark | 60.11 | -39.89 | 7 | 14.3 | -43.19 | -4.93 | -51.56 | 1 |
| 46 | EMA 20/50 cross · 1h | trend | 60.02 | -39.98 | 168 | 9.5 | -37.00 | -9.20 | -37.99 | 116 |
| 47 | Heikin-Ashi · 1h | trend | 57.72 | -42.28 | 703 | 24.6 | -43.57 | -7.27 | -43.67 | 617 |
| 48 | OBV trend · 1h | momentum | 57.36 | -42.64 | 414 | 19.6 | -41.87 | -9.31 | -42.09 | 203 |
| 49 | Triple EMA stack · 1h | trend | 56.93 | -43.07 | 217 | 14.3 | -39.17 | -8.94 | -39.48 | 146 |
| 50 | ROC + volume · 1h | momentum | 56.89 | -43.12 | 559 | 27.2 | -39.67 | -7.03 | -40.16 | 312 |
| 51 | EMA 9/21 cross · 1h | trend | 55.75 | -44.25 | 368 | 13.9 | -39.60 | -7.96 | -40.00 | 284 |
| 52 | MFI reversion · 1h | reversion | 51.73 | -48.27 | 673 | 32.5 | -40.67 | -5.73 | -43.41 | 195 |
| 53 | MACD cross · 1h | trend | 51.66 | -48.34 | 602 | 22.1 | -54.31 | -8.49 | -54.87 | 507 |
| 54 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -61.39 | -9.92 | -61.70 | 687 |
| 55 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -57.68 | -9.38 | -57.98 | 597 |
| 56 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -99.05 | -36.31 | -99.05 | 5421 |
| 57 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -83.84 | -28.99 | -84.11 | 1398 |
| 58 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.14 | -39.43 | -93.20 | 2307 |
| 59 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -90.69 | -25.72 | -90.78 | 1869 |
| 60 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.57 | -28.87 | -89.67 | 2173 |
| 61 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -84.95 | -24.47 | -84.98 | 1746 |
| 62 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.84 | -40.31 | -97.86 | 3352 |
| 63 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.92 | -40.74 | -95.94 | 3213 |
| 64 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.43 | -32.59 | -92.43 | 2157 |
| 65 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -78.49 | -28.79 | -78.62 | 1487 |
| 66 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.75 | -50.97 | -99.75 | 6332 |
| 67 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.67 | -31.05 | -92.71 | 2445 |
| 68 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.38 | -33.20 | -93.38 | 2950 |
| 69 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.78 | -54.69 | -99.78 | 5930 |
| 70 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.50 | -35.52 | -92.51 | 2156 |
| 71 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -50.20 | -18.26 | -50.20 | 648 |
| 72 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -82.06 | -23.06 | -82.30 | 1769 |
| 73 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -58.66 | -11.20 | -59.71 | 1142 |
| 74 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.66 | -45.46 | -96.66 | 3042 |
| 75 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -24.73 | -2.87 | -31.45 | 205 |
| 76 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -50.40 | -7.61 | -51.17 | 512 |
| 77 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.22 | -51.30 | -99.23 | 5150 |
| 78 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 79 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -69.79 | -21.14 | -70.08 | 1201 |
| 80 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -94.14 | -36.37 | -94.16 | 2637 |
| 81 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -41.92 | -4.83 | -43.62 | 441 |
| 82 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -43.25 | -4.87 | -47.16 | 266 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.32 | -28.03 | -82.36 | 1565 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.76 | -55.61 | -99.76 | 6480 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -93.07 | -28.81 | -93.17 | 2554 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.42 | -21.12 | -86.55 | 2064 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -92.12 | -28.33 | -92.17 | 2166 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.43 | -45.36 | -98.43 | 4082 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.87 | -40.66 | -90.92 | 2241 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -65.78 | -26.66 | -65.99 | 750 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -67.85 | -19.66 | -68.22 | 1092 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -87.10 | -16.81 | -87.26 | 1877 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.34 | -43.99 | -98.35 | 4469 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.92 | -78.17 | -99.92 | 7987 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -41.71 | -5.33 | -44.92 | 293 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-12T01:00 | Donchian 20/10 · 1h | buy | BTC-USD | 15.14 | — | entry signal |
| 2026-12-12T01:00 | Heikin-Ashi · 1h | buy | BTC-USD | 4.77 | — | entry signal |
| 2026-12-12T01:00 | Heikin-Ashi · 1h | sell | SOL-USD | 4.77 | -0.01 | rebalance down |
| 2026-12-12T00:00 | Heikin-Ashi · 1h | buy | SOL-USD | 14.39 | — | entry signal |
| 2026-12-11T23:00 | VWAP reversion · 1h | sell | SOL-USD | 19.01 | 0.12 | exit signal |
| 2026-12-11T22:00 | MACD cross · 1h | buy | SOL-USD | 1.99 | — | entry signal |
| 2026-12-11T21:00 | Heikin-Ashi · 1h | sell | DOGE-USD | 14.39 | -0.07 | exit signal |
| 2026-12-11T21:00 | MACD cross · 1h | buy | XRP-USD | 3.68 | — | entry signal |
| 2026-12-11T21:00 | MACD cross · 1h | sell | SOL-USD | 5.66 | -0.09 | exit signal |
| 2026-12-11T20:55 | Day trade: Stocks in Play ORB | sell | UPRO | 22.96 | -0.11 | target is flat |
| 2026-12-11T20:55 | Day trade: Noise-area momentum · TQQQ/SQQQ | sell | TQQQ | 110.97 | 1.41 | target is flat |
| 2026-12-11T20:55 | Opening range 30m | sell | UPRO | 7.19 | -0.03 | end-of-day flatten |
| 2026-12-11T20:55 | Opening range 30m | sell | TQQQ | 7.30 | 0.08 | end-of-day flatten |
| 2026-12-11T20:55 | Opening range 30m | sell | TECL | 7.36 | 0.11 | end-of-day flatten |
| 2026-12-11T20:55 | Opening range 30m | sell | SPY | 7.24 | -0.01 | end-of-day flatten |
| 2026-12-11T20:55 | Opening range 30m | sell | SOXL | 7.49 | 0.24 | end-of-day flatten |
| 2026-12-11T20:55 | Opening range 30m | sell | QQQ | 7.26 | 0.03 | end-of-day flatten |
| 2026-12-11T20:55 | Opening range 30m | sell | PLTR | 3.89 | -0.03 | end-of-day flatten |
| 2026-12-11T20:55 | Opening range 30m | sell | NVDA | 6.65 | -0.05 | end-of-day flatten |
| 2026-12-11T20:55 | Opening range 30m | sell | MSFT | 5.82 | -0.02 | end-of-day flatten |
| 2026-12-11T20:55 | Opening range 30m | sell | META | 7.30 | 0.06 | end-of-day flatten |
| 2026-12-11T20:55 | Opening range 30m | sell | ETHU | 6.66 | -0.06 | end-of-day flatten |
| 2026-12-11T20:55 | Opening range 30m | sell | BITX | 5.41 | -0.08 | end-of-day flatten |
| 2026-12-11T20:55 | Opening range 30m | sell | AMD | 7.31 | 0.06 | end-of-day flatten |
| 2026-12-11T20:55 | Opening range 15m | sell | UPRO | 6.37 | -0.03 | end-of-day flatten |
| 2026-12-11T20:55 | Opening range 15m | sell | TQQQ | 6.46 | 0.07 | end-of-day flatten |
| 2026-12-11T20:55 | Opening range 15m | sell | TECL | 6.52 | 0.10 | end-of-day flatten |
| 2026-12-11T20:55 | Opening range 15m | sell | SPY | 6.41 | -0.01 | end-of-day flatten |
| 2026-12-11T20:55 | Opening range 15m | sell | SOXL | 6.64 | 0.27 | end-of-day flatten |
| 2026-12-11T20:55 | Opening range 15m | sell | QQQ | 6.44 | 0.02 | end-of-day flatten |
| 2026-12-11T20:55 | Opening range 15m | sell | PLTR | 3.46 | -0.02 | end-of-day flatten |
| 2026-12-11T20:55 | Opening range 15m | sell | NVDA | 5.92 | -0.04 | end-of-day flatten |
| 2026-12-11T20:55 | Opening range 15m | sell | MSFT | 5.16 | -0.02 | end-of-day flatten |
| 2026-12-11T20:55 | Opening range 15m | sell | META | 6.47 | 0.05 | end-of-day flatten |
| 2026-12-11T20:55 | Opening range 15m | sell | ETHU | 5.91 | -0.06 | end-of-day flatten |
| 2026-12-11T20:55 | Opening range 15m | sell | BITX | 4.79 | -0.07 | end-of-day flatten |
| 2026-12-11T20:55 | Opening range 15m | sell | AMD | 6.48 | 0.14 | end-of-day flatten |
| 2026-12-11T20:50 | MFI reversion · 1h | buy | UPRO | 3.04 | — | rebalance up |
| 2026-12-11T20:50 | MFI reversion · 1h | sell | TQQQ | 5.73 | -0.02 | target is flat |
| 2026-12-11T20:45 | MFI reversion · 1h | buy | TQQQ | 5.74 | — | entry |

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-14 01:05:05.000165+00:00 -> 2026-12-12 01:15:05.000165+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
