# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-30T01:32:05.000131+00:00 · 119424 ticks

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

Today: 1395 decisions in 279 calls, $0.0195 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-30T01:32 | 0 / 5 / 0 | cash |  |
| Breezy | 2026-12-30T01:32 | 0 / 5 / 0 | cash |  |
| Boozy | 2026-12-30T01:32 | 3 / 2 / 0 | ETH-USD 72% |  |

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
| 1 | Copy: Warren Buffett (BRK-B) | copy | 121.82 | 21.82 | 0 | — | 8.38 | 2.76 | -7.50 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 113.47 | 13.47 | 54 | 42.6 | 14.55 | 3.16 | -4.02 | 15 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 104.67 | 4.67 | 41 | 53.7 | -0.13 | 0.18 | -20.87 | 26 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 103.16 | 3.16 | 1 | 100.0 | -2.77 | -0.56 | -10.18 | 0 |
| 5 | Gap and go | momentum | 102.96 | 2.96 | 317 | 36.3 | 11.90 | 3.39 | -3.77 | 195 |
| 6 | Copy: Hedge-fund gurus (GURU) | copy | 101.39 | 1.39 | 0 | — | 1.27 | 0.39 | -11.14 | 1 |
| 7 | Copy: Insider buying | copy | 101.35 | 1.35 | 96 | 45.8 | 16.24 | 2.49 | -12.34 | 74 |
| 8 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 9 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 10 | Three white soldiers · 1h | momentum | 99.90 | -0.10 | 40 | 27.5 | 4.54 | 1.16 | -4.17 | 22 |
| 11 | Hold SPY | benchmark | 99.55 | -0.45 | 0 | — | -4.43 | -0.91 | -10.64 | 1 |
| 12 | Day trade: Stocks in Play ORB | daytrade | 96.67 | -3.33 | 259 | 34.7 | -5.42 | -5.03 | -6.43 | 36 |
| 13 | Agent (rotation) | meta | 95.46 | -4.54 | 412 | 36.4 | 6.58 | 1.80 | -7.47 | 207 |
| 14 | Copy: Congress Democrats (NANC) | copy | 95.22 | -4.78 | 0 | — | -6.50 | -1.16 | -13.48 | 1 |
| 15 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -2.40 | -2.57 | -3.80 | 1 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 91.68 | -8.32 | 65 | 26.2 | -11.10 | -1.39 | -27.00 | 42 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 87.43 | -12.57 | 36 | 16.7 | -4.91 | -4.98 | -5.30 | 12 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -7.09 | -2.53 | -11.12 | 1 |
| 19 | Squeeze breakout · 1h | breakout | 84.31 | -15.69 | 119 | 26.1 | -7.11 | -1.85 | -12.57 | 65 |
| 20 | Opening range 30m | breakout | 83.40 | -16.60 | 717 | 36.0 | -9.55 | -2.68 | -11.06 | 479 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -13.21 | -0.88 | -26.65 | 3 |
| 22 | Agent (aggressive) | meta | 80.72 | -19.28 | 183 | 42.6 | -2.21 | -0.62 | -7.24 | 87 |
| 23 | Daily: Bullish score | daily | 80.15 | -19.85 | 28 | 21.4 | -11.37 | -2.89 | -14.82 | 16 |
| 24 | Trend pullback · 1h | trend | 79.21 | -20.79 | 162 | 21.6 | -12.71 | -4.39 | -13.39 | 57 |
| 25 | Copy: Cathie Wood (ARKK) | copy | 78.44 | -21.56 | 3 | 0.0 | -12.45 | -1.25 | -27.46 | 1 |
| 26 | Agent | meta | 75.91 | -24.09 | 386 | 40.4 | -16.33 | -3.38 | -19.41 | 194 |
| 27 | Parabolic SAR · 1h | trend | 74.28 | -25.72 | 339 | 29.8 | -19.95 | -3.27 | -26.56 | 196 |
| 28 | VWAP reversion · 1h | reversion | 72.84 | -27.16 | 256 | 40.6 | -20.20 | -3.53 | -21.71 | 132 |
| 29 | Opening range 15m | breakout | 71.96 | -28.04 | 922 | 33.9 | -17.67 | -4.78 | -18.96 | 619 |
| 30 | Keltner breakout · 1h | breakout | 69.81 | -30.18 | 233 | 29.2 | -24.32 | -5.24 | -27.55 | 152 |
| 31 | ADX DI cross · 1h | trend | 69.43 | -30.57 | 384 | 22.9 | -26.99 | -4.29 | -32.25 | 288 |
| 32 | Volume breakout · 1h | breakout | 68.89 | -31.11 | 290 | 33.8 | -19.94 | -6.74 | -21.22 | 62 |
| 33 | Ichimoku · 1h | trend | 68.30 | -31.70 | 167 | 17.4 | -15.49 | -3.82 | -19.26 | 91 |
| 34 | Daily: Momentum burst | daily | 67.51 | -32.49 | 52 | 30.8 | -32.23 | -4.08 | -37.17 | 31 |
| 35 | Bollinger breakout · 1h | breakout | 67.36 | -32.64 | 326 | 28.5 | -23.67 | -4.45 | -29.52 | 201 |
| 36 | Donchian 55/20 · 1h | breakout | 66.48 | -33.52 | 147 | 12.9 | -24.45 | -5.77 | -25.67 | 94 |
| 37 | Supertrend · 1h | trend | 65.13 | -34.87 | 316 | 25.6 | -23.55 | -4.09 | -27.32 | 184 |
| 38 | RSI momentum · 1h | momentum | 64.68 | -35.32 | 284 | 20.8 | -25.75 | -4.69 | -30.30 | 169 |
| 39 | Connors RSI(2) · 1h | reversion | 64.65 | -35.35 | 373 | 38.6 | -16.84 | -9.23 | -17.12 | 124 |
| 40 | MACD zero-line · 1h | trend | 63.19 | -36.81 | 284 | 26.4 | -21.14 | -4.53 | -23.88 | 159 |
| 41 | Donchian 20/10 · 1h | breakout | 62.92 | -37.08 | 287 | 23.7 | -24.96 | -4.56 | -28.84 | 182 |
| 42 | Hold BTC | benchmark | 62.14 | -37.86 | 7 | 14.3 | -39.78 | -3.97 | -49.74 | 1 |
| 43 | Stochastic reversion · 1h | reversion | 61.24 | -38.76 | 653 | 39.7 | -31.77 | -2.98 | -38.43 | 432 |
| 44 | EMA 20/50 cross · 1h | trend | 60.87 | -39.13 | 190 | 11.1 | -22.97 | -5.04 | -24.77 | 111 |
| 45 | Max aggression: 1-day momentum | meta | 60.74 | -39.26 | 51 | 29.4 | -31.31 | -1.00 | -55.29 | 35 |
| 46 | ROC + volume · 1h | momentum | 59.25 | -40.75 | 695 | 29.6 | -29.01 | -4.42 | -34.93 | 307 |
| 47 | Heikin-Ashi · 1h | trend | 59.17 | -40.83 | 831 | 26.6 | -36.83 | -5.50 | -37.86 | 611 |
| 48 | Max aggression: 5-day momentum | meta | 57.63 | -42.37 | 40 | 35.0 | -45.33 | -1.50 | -60.88 | 23 |
| 49 | Triple EMA stack · 1h | trend | 57.42 | -42.58 | 270 | 17.0 | -24.91 | -5.08 | -28.14 | 152 |
| 50 | EMA 9/21 cross · 1h | trend | 56.40 | -43.60 | 426 | 16.7 | -24.87 | -3.86 | -30.31 | 253 |
| 51 | OBV trend · 1h | momentum | 54.67 | -45.33 | 531 | 21.5 | -33.76 | -7.42 | -35.13 | 228 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -56.80 | -8.02 | -58.12 | 610 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -55.75 | -8.44 | -56.61 | 597 |
| 54 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.61 | -31.58 | -98.61 | 5290 |
| 55 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -83.40 | -25.25 | -83.66 | 1338 |
| 56 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.24 | -37.12 | -92.24 | 2214 |
| 57 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -88.27 | -22.43 | -88.40 | 1753 |
| 58 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -88.17 | -26.08 | -88.17 | 2116 |
| 59 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -81.16 | -21.33 | -81.19 | 1733 |
| 60 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.24 | -35.92 | -97.25 | 3184 |
| 61 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.40 | -36.46 | -95.40 | 3185 |
| 62 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -91.23 | -30.02 | -91.23 | 2245 |
| 63 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -78.87 | -27.23 | -78.97 | 1465 |
| 64 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.66 | -44.29 | -99.66 | 6020 |
| 65 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -37.48 | -4.89 | -45.68 | 459 |
| 66 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -90.11 | -25.91 | -90.14 | 2327 |
| 67 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -92.90 | -32.93 | -92.92 | 2935 |
| 68 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.69 | -48.74 | -99.69 | 5650 |
| 69 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -91.34 | -31.87 | -91.35 | 2075 |
| 70 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -53.61 | -22.82 | -53.62 | 640 |
| 71 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -83.66 | -23.60 | -83.68 | 1884 |
| 72 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -55.05 | -9.19 | -55.38 | 1129 |
| 73 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -95.54 | -41.01 | -95.54 | 2983 |
| 74 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -30.67 | -3.87 | -35.00 | 202 |
| 75 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -42.10 | -5.46 | -47.86 | 470 |
| 76 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.03 | -45.52 | -99.03 | 4840 |
| 77 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 78 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -67.17 | -18.39 | -67.25 | 1212 |
| 79 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -92.77 | -32.93 | -92.79 | 2583 |
| 80 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -36.73 | -3.97 | -40.05 | 395 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -43.17 | -5.04 | -47.81 | 230 |
| 82 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -80.37 | -25.80 | -80.37 | 1532 |
| 83 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.64 | -45.80 | -99.64 | 6063 |
| 84 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.63 | -27.81 | -92.63 | 2404 |
| 85 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.93 | -23.02 | -86.94 | 1913 |
| 86 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.66 | -27.67 | -91.68 | 2081 |
| 87 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.11 | -40.42 | -98.11 | 3868 |
| 88 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.31 | -37.65 | -90.36 | 2211 |
| 89 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -62.97 | -21.45 | -62.98 | 797 |
| 90 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -60.39 | -14.94 | -60.79 | 1059 |
| 91 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -85.75 | -15.80 | -85.80 | 1778 |
| 92 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.02 | -40.84 | -98.03 | 4194 |
| 93 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.89 | -85.57 | -99.89 | 7706 |
| 94 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 95 | MFI reversion · 1h ⛔ | reversion | 49.66 | -50.34 | 717 | 32.2 | -36.55 | -4.87 | -42.91 | 190 |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -34.70 | -4.20 | -39.31 | 240 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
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
| 2026-12-29T19:40 | Stochastic reversion · 1h | buy | GOOGL | 3.48 | — | rebalance up |
| 2026-12-29T19:40 | Stochastic reversion · 1h | sell | ETH-USD | 6.71 | -0.12 | stop-loss |

## Data problems on the last tick

- LBTY: yfinance: $LBTY: possibly delisted; no timezone found; yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
