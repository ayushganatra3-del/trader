# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-30T03:30:05.000141+00:00 · 119541 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £75.91 (-24.09%)

Closed trades 386, win rate 40.4%, fees £9.40, max drawdown -26.28%.

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | 2026-12-29 | NNI 12%, KOD 12%, KNOP 12%, UTI 12%, PRLD 12%, TEAM 12%, DMRA 12%, CMCT 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: <urlopen error timed out> |

### Market regime (QQQ, 2026-12-29)

**Correction** since 2026-11-13 · level correction · 2 distribution days in 25 sessions · timing exposure 0% · VXN 21.71 · VIX 15.55 · last follow-through day 2026-11-11

Best bullish scores: META 6.4, PLTR 6.1, AMZN 6.0, TSLA 5.4, SPY 5.3, QQQ 5.1

### AI bees (Jev: typesafe/jev-1.13)

Today: 3150 decisions in 630 calls, $0.0439 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-30T03:30 | 0 / 3 / 2 | cash |  |
| Breezy | 2026-12-30T03:30 | 0 / 5 / 0 | cash |  |
| Boozy | 2026-12-30T03:30 | 1 / 4 / 0 | ETH-USD 52% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| Ichimoku | TSLA | 2.23 | +0.95% | 5 |
| Z-score reversion | TSLA | 2.16 | +1.06% | 5 |
| CCI reversion | AMZN | 2.12 | +0.77% | 9 |
| Connors RSI(2) · 1h | AMD | 1.93 | +1.23% | 4 |
| Bollinger reversion | PLTR | 1.83 | +1.58% | 7 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Copy: Warren Buffett (BRK-B) | copy | 121.85 | 21.85 | 0 | — | 8.38 | 3.00 | -7.50 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 113.47 | 13.47 | 54 | 42.6 | 14.55 | 3.18 | -4.02 | 15 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 104.67 | 4.67 | 41 | 53.7 | -0.13 | 0.18 | -20.87 | 26 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 103.16 | 3.16 | 1 | 100.0 | -2.77 | -0.50 | -10.18 | 0 |
| 5 | Gap and go | momentum | 102.96 | 2.96 | 317 | 36.3 | 11.90 | 3.42 | -3.77 | 195 |
| 6 | Copy: Hedge-fund gurus (GURU) | copy | 101.41 | 1.41 | 0 | — | 1.27 | 0.40 | -11.14 | 1 |
| 7 | Copy: Insider buying | copy | 101.37 | 1.37 | 96 | 45.8 | 16.24 | 2.51 | -12.34 | 74 |
| 8 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 9 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 10 | Three white soldiers · 1h | momentum | 99.90 | -0.10 | 40 | 27.5 | 4.54 | 1.17 | -4.17 | 22 |
| 11 | Hold SPY | benchmark | 99.57 | -0.43 | 0 | — | -4.43 | -0.89 | -10.64 | 1 |
| 12 | Day trade: Stocks in Play ORB | daytrade | 96.67 | -3.33 | 259 | 34.7 | -5.42 | -5.07 | -6.43 | 36 |
| 13 | Agent (rotation) | meta | 95.46 | -4.54 | 412 | 36.4 | 6.27 | 1.74 | -7.47 | 205 |
| 14 | Copy: Congress Democrats (NANC) | copy | 95.24 | -4.76 | 0 | — | -6.50 | -1.20 | -13.48 | 1 |
| 15 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -2.40 | -2.59 | -3.80 | 1 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 91.68 | -8.32 | 65 | 26.2 | -11.10 | -1.11 | -27.00 | 42 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 87.43 | -12.57 | 36 | 16.7 | -4.91 | -5.02 | -5.30 | 12 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -7.09 | -2.55 | -11.12 | 1 |
| 19 | Squeeze breakout · 1h | breakout | 84.31 | -15.69 | 119 | 26.1 | -7.11 | -1.87 | -12.57 | 65 |
| 20 | Opening range 30m | breakout | 83.40 | -16.60 | 717 | 36.0 | -9.54 | -2.16 | -11.06 | 479 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -13.21 | -0.88 | -26.65 | 3 |
| 22 | Agent (aggressive) | meta | 80.72 | -19.28 | 183 | 42.6 | -2.21 | -0.63 | -7.24 | 87 |
| 23 | Daily: Bullish score | daily | 80.17 | -19.83 | 28 | 21.4 | -11.37 | -3.14 | -14.82 | 16 |
| 24 | Trend pullback · 1h | trend | 79.22 | -20.78 | 162 | 21.6 | -12.71 | -4.43 | -13.39 | 57 |
| 25 | Copy: Cathie Wood (ARKK) | copy | 78.45 | -21.55 | 3 | 0.0 | -12.45 | -1.21 | -27.46 | 1 |
| 26 | Agent | meta | 75.91 | -24.09 | 386 | 40.4 | -16.33 | -3.40 | -19.41 | 194 |
| 27 | Parabolic SAR · 1h | trend | 74.28 | -25.72 | 339 | 29.8 | -20.13 | -3.33 | -26.56 | 196 |
| 28 | VWAP reversion · 1h | reversion | 72.85 | -27.15 | 256 | 40.6 | -20.11 | -3.47 | -21.71 | 130 |
| 29 | Opening range 15m | breakout | 71.96 | -28.04 | 922 | 33.9 | -17.67 | -4.44 | -18.96 | 619 |
| 30 | Keltner breakout · 1h | breakout | 69.81 | -30.18 | 233 | 29.2 | -24.32 | -5.29 | -27.55 | 152 |
| 31 | ADX DI cross · 1h | trend | 69.44 | -30.56 | 384 | 22.9 | -27.13 | -4.36 | -32.25 | 289 |
| 32 | Volume breakout · 1h | breakout | 68.89 | -31.11 | 290 | 33.8 | -19.94 | -6.80 | -21.22 | 62 |
| 33 | Ichimoku · 1h | trend | 68.30 | -31.70 | 167 | 17.4 | -15.49 | -3.85 | -19.26 | 91 |
| 34 | Daily: Momentum burst | daily | 67.52 | -32.48 | 52 | 30.8 | -32.23 | -4.12 | -37.17 | 31 |
| 35 | Bollinger breakout · 1h | breakout | 67.36 | -32.64 | 326 | 28.5 | -23.67 | -4.48 | -29.52 | 201 |
| 36 | Donchian 55/20 · 1h | breakout | 66.49 | -33.51 | 147 | 12.9 | -24.45 | -5.82 | -25.67 | 94 |
| 37 | Supertrend · 1h | trend | 65.12 | -34.88 | 316 | 25.6 | -23.58 | -4.13 | -27.32 | 184 |
| 38 | RSI momentum · 1h | momentum | 64.69 | -35.31 | 284 | 20.8 | -25.77 | -4.74 | -30.33 | 169 |
| 39 | Connors RSI(2) · 1h | reversion | 64.66 | -35.34 | 373 | 38.6 | -16.84 | -9.32 | -17.12 | 124 |
| 40 | MACD zero-line · 1h | trend | 63.19 | -36.81 | 284 | 26.4 | -21.11 | -4.57 | -23.88 | 159 |
| 41 | Donchian 20/10 · 1h | breakout | 62.92 | -37.08 | 287 | 23.7 | -24.96 | -4.60 | -28.84 | 182 |
| 42 | Hold BTC | benchmark | 62.18 | -37.82 | 7 | 14.3 | -39.84 | -3.77 | -49.74 | 1 |
| 43 | Stochastic reversion · 1h | reversion | 61.20 | -38.80 | 653 | 39.7 | -31.80 | -2.90 | -38.43 | 433 |
| 44 | EMA 20/50 cross · 1h | trend | 60.88 | -39.12 | 190 | 11.1 | -22.75 | -5.01 | -24.82 | 110 |
| 45 | Max aggression: 1-day momentum | meta | 60.75 | -39.25 | 51 | 29.4 | -31.31 | -1.01 | -55.29 | 35 |
| 46 | ROC + volume · 1h | momentum | 59.25 | -40.75 | 695 | 29.6 | -29.01 | -4.46 | -34.93 | 307 |
| 47 | Heikin-Ashi · 1h | trend | 58.96 | -41.04 | 833 | 26.5 | -36.46 | -5.45 | -37.36 | 609 |
| 48 | Max aggression: 5-day momentum | meta | 57.63 | -42.37 | 40 | 35.0 | -45.33 | -1.51 | -60.88 | 23 |
| 49 | Triple EMA stack · 1h | trend | 57.43 | -42.57 | 270 | 17.0 | -24.84 | -5.11 | -28.14 | 152 |
| 50 | EMA 9/21 cross · 1h | trend | 56.41 | -43.59 | 426 | 16.7 | -24.84 | -3.89 | -30.31 | 253 |
| 51 | OBV trend · 1h | momentum | 54.68 | -45.32 | 531 | 21.5 | -33.78 | -7.49 | -35.00 | 227 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -56.32 | -7.97 | -58.12 | 605 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -55.29 | -8.21 | -56.13 | 597 |
| 54 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.65 | -31.64 | -98.65 | 5295 |
| 55 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -83.38 | -25.52 | -83.60 | 1336 |
| 56 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.31 | -37.83 | -92.32 | 2217 |
| 57 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -88.37 | -22.80 | -88.52 | 1755 |
| 58 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -88.18 | -26.19 | -88.20 | 2117 |
| 59 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -81.16 | -21.72 | -81.19 | 1734 |
| 60 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.27 | -36.56 | -97.27 | 3184 |
| 61 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.37 | -36.53 | -95.38 | 3183 |
| 62 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -91.21 | -30.96 | -91.21 | 2244 |
| 63 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -79.03 | -27.78 | -79.13 | 1469 |
| 64 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.65 | -44.08 | -99.65 | 6018 |
| 65 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -37.84 | -5.00 | -45.68 | 462 |
| 66 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -90.22 | -25.97 | -90.23 | 2330 |
| 67 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -92.85 | -33.67 | -92.86 | 2931 |
| 68 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.69 | -49.18 | -99.69 | 5657 |
| 69 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -91.33 | -32.39 | -91.36 | 2071 |
| 70 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -53.60 | -23.01 | -53.67 | 640 |
| 71 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -83.72 | -23.61 | -83.72 | 1885 |
| 72 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -54.97 | -9.25 | -55.38 | 1127 |
| 73 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -95.63 | -42.28 | -95.63 | 2991 |
| 74 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -27.96 | -3.11 | -32.43 | 194 |
| 75 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -42.00 | -5.49 | -47.86 | 470 |
| 76 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.03 | -45.35 | -99.03 | 4842 |
| 77 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 78 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -67.25 | -18.36 | -67.25 | 1211 |
| 79 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -92.81 | -33.01 | -92.81 | 2582 |
| 80 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -34.52 | -3.68 | -39.68 | 391 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -43.17 | -5.09 | -47.81 | 230 |
| 82 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -80.48 | -25.75 | -80.48 | 1532 |
| 83 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.64 | -45.64 | -99.64 | 6064 |
| 84 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.66 | -27.65 | -92.66 | 2408 |
| 85 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.88 | -22.73 | -86.94 | 1907 |
| 86 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.61 | -27.40 | -91.61 | 2068 |
| 87 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.11 | -40.07 | -98.11 | 3868 |
| 88 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.30 | -37.39 | -90.30 | 2209 |
| 89 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -62.93 | -21.31 | -62.93 | 796 |
| 90 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -60.61 | -15.07 | -61.01 | 1061 |
| 91 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -85.82 | -15.72 | -85.89 | 1777 |
| 92 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.02 | -40.56 | -98.02 | 4195 |
| 93 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.89 | -89.40 | -99.89 | 7708 |
| 94 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 95 | MFI reversion · 1h ⛔ | reversion | 49.66 | -50.34 | 717 | 32.2 | -36.59 | -4.92 | -42.91 | 189 |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -31.86 | -3.79 | -39.31 | 232 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-30T03:00 | Heikin-Ashi · 1h | sell | SOL-USD | 14.72 | -0.06 | exit signal |
| 2026-12-30T02:00 | Heikin-Ashi · 1h | sell | DOGE-USD | 14.66 | -0.13 | exit signal |
| 2026-12-30T01:00 | VWAP reversion · 1h | sell | XRP-USD | 12.13 | -0.08 | exit signal |
| 2026-12-30T01:00 | VWAP reversion · 1h | sell | ETH-USD | 12.14 | -0.01 | exit signal |
| 2026-12-30T00:00 | Heikin-Ashi · 1h | buy | XRP-USD | 14.78 | — | entry signal |
| 2026-12-30T00:00 | Heikin-Ashi · 1h | buy | SOL-USD | 14.78 | — | entry signal |
| 2026-12-29T23:00 | Heikin-Ashi · 1h | buy | DOGE-USD | 14.79 | — | entry signal |
| 2026-12-29T20:55 | Opening range 30m | sell | SQQQ | 20.99 | 0.17 | end-of-day flatten |
| 2026-12-29T20:55 | Opening range 15m | sell | SQQQ | 18.11 | 0.15 | end-of-day flatten |
| 2026-12-29T20:35 | Agent | sell | PLTR | 15.20 | 0.04 | selected signal exited |
| 2026-12-29T20:30 | Stochastic reversion · 1h | buy | BITX | 4.08 | — | entry signal |
| 2026-12-29T20:30 | Stochastic reversion · 1h | sell | TSLA | 4.60 | 0.02 | rebalance down |
| 2026-12-29T20:30 | VWAP reversion · 1h | buy | TSLA | 12.08 | — | entry signal |
| 2026-12-29T20:30 | VWAP reversion · 1h | buy | SOXL | 12.12 | — | entry signal |
| 2026-12-29T20:30 | VWAP reversion · 1h | buy | NVDA | 12.12 | — | entry signal |
| 2026-12-29T20:30 | VWAP reversion · 1h | buy | MSTR | 12.12 | — | entry signal |
| 2026-12-29T20:30 | VWAP reversion · 1h | sell | XRP-USD | 5.91 | -0.07 | rebalance down |
| 2026-12-29T20:30 | VWAP reversion · 1h | sell | ETH-USD | 6.00 | -0.04 | rebalance down |
| 2026-12-29T20:30 | Connors RSI(2) · 1h | buy | TSLA | 12.94 | — | entry |
| 2026-12-29T20:30 | Connors RSI(2) · 1h | buy | AMD | 12.94 | — | entry |
| 2026-12-29T20:30 | Connors RSI(2) · 1h | sell | UPRO | 10.82 | 0.01 | exit signal |
| 2026-12-29T20:30 | Connors RSI(2) · 1h | sell | SPY | 10.81 | 0.02 | exit signal |
| 2026-12-29T20:30 | Connors RSI(2) · 1h | sell | GOOGL | 10.77 | -0.04 | exit signal |
| 2026-12-29T20:30 | OBV trend · 1h | buy | PLTR | 13.62 | — | entry signal |
| 2026-12-29T20:30 | Trend pullback · 1h | buy | SPY | 2.43 | — | entry signal |
| 2026-12-29T20:30 | ADX DI cross · 1h | buy | IWM | 2.87 | — | entry signal |
| 2026-12-29T20:30 | Triple EMA stack · 1h | buy | UPRO | 4.65 | — | rebalance up |
| 2026-12-29T20:30 | Triple EMA stack · 1h | buy | SPY | 3.88 | — | rebalance up |
| 2026-12-29T20:30 | Triple EMA stack · 1h | buy | QQQ | 3.21 | — | rebalance up |
| 2026-12-29T20:30 | Triple EMA stack · 1h | buy | PLTR | 2.94 | — | rebalance up |
| 2026-12-29T20:30 | Triple EMA stack · 1h | buy | NVDA | 4.34 | — | rebalance up |
| 2026-12-29T20:30 | Triple EMA stack · 1h | buy | ETHU | 3.26 | — | rebalance up |
| 2026-12-29T20:30 | Triple EMA stack · 1h | buy | AMZN | 4.60 | — | rebalance up |
| 2026-12-29T20:30 | Triple EMA stack · 1h | sell | TQQQ | 6.35 | 0.14 | exit signal |
| 2026-12-29T20:30 | Triple EMA stack · 1h | sell | TECL | 3.88 | 0.07 | exit signal |
| 2026-12-29T20:30 | EMA 9/21 cross · 1h | sell | TQQQ | 3.06 | 0.13 | exit signal |
| 2026-12-29T20:20 | Agent | sell | PLTR | 15.20 | 0.01 | rebalance down |
| 2026-12-29T19:45 | Agent | buy | PLTR | 15.17 | — | rebalance up |
| 2026-12-29T19:40 | Agent | buy | PLTR | 15.17 | — | following CCI reversion, Stochastic reversion, Williams %R |
| 2026-12-29T19:40 | Stochastic reversion · 1h | buy | MSFT | 3.23 | — | rebalance up |

## Data problems on the last tick

- LBTY: yfinance: $LBTY: possibly delisted; no timezone found; yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
