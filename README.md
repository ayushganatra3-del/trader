# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-28T17:15:05.000115+00:00 · 117510 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £76.23 (-23.77%)

Closed trades 377, win rate 40.6%, fees £9.23, max drawdown -26.28%.

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | 2026-12-23 | NNI 12%, KOD 12%, KNOP 12%, PRLD 12%, DMRA 12%, CMCT 12%, TEAM 12%, CRH 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: <urlopen error timed out> |

### Market regime (QQQ, 2026-12-24)

**Correction** since 2026-11-13 · level correction · 1 distribution days in 25 sessions · timing exposure 0% · VXN 20.14 · VIX 14.82 · last follow-through day 2026-11-11

Best bullish scores: AMZN 6.5, TSLA 6.3, PLTR 6.0, SPY 5.8, QQQ 5.6, META 5.4

### AI bees (Jev: typesafe/jev-1.13)

Today: 26442 decisions in 3087 calls, $0.3388 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-28T17:15 | 3 / 18 / 8 | MSTR 14% |  |
| Breezy | 2026-12-28T17:15 | 0 / 27 / 2 | cash |  |
| Boozy | 2026-12-28T17:15 | 4 / 24 / 1 | MSTR 76% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| Williams %R | MSTR | 2.36 | +2.43% | 9 |
| CCI reversion | AMZN | 2.30 | +0.60% | 5 |
| Ichimoku | TSLA | 2.23 | +0.95% | 5 |
| OBV trend | MSTR | 2.23 | +5.17% | 8 |
| MFI reversion | TECL | 2.05 | +4.14% | 4 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Copy: Warren Buffett (BRK-B) | copy | 121.27 | 21.27 | 0 | — | 8.18 | 2.68 | -7.50 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 113.47 | 13.47 | 54 | 42.6 | 11.05 | 2.37 | -4.61 | 20 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 104.67 | 4.67 | 41 | 53.7 | -1.84 | -0.06 | -20.87 | 27 |
| 4 | Copy: Insider buying | copy | 104.08 | 4.08 | 91 | 45.1 | 19.16 | 2.83 | -12.34 | 72 |
| 5 | Daily: SMA 20/50 cross · AAPL | daily | 103.16 | 3.16 | 1 | 100.0 | -1.54 | -0.24 | -10.18 | 0 |
| 6 | Gap and go | momentum | 102.96 | 2.96 | 317 | 36.3 | 10.99 | 3.10 | -3.77 | 198 |
| 7 | Copy: Hedge-fund gurus (GURU) | copy | 101.76 | 1.76 | 0 | — | 2.52 | 0.63 | -11.14 | 1 |
| 8 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 9 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 10 | Three white soldiers · 1h | momentum | 99.90 | -0.10 | 40 | 27.5 | 4.14 | 1.07 | -4.17 | 23 |
| 11 | Hold SPY | benchmark | 99.37 | -0.63 | 0 | — | -4.22 | -0.85 | -10.89 | 1 |
| 12 | Day trade: Stocks in Play ORB | daytrade | 96.17 | -3.83 | 255 | 34.9 | -6.38 | -6.10 | -6.81 | 37 |
| 13 | Agent (rotation) | meta | 95.79 | -4.21 | 410 | 36.6 | 1.40 | 0.48 | -8.90 | 232 |
| 14 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -2.40 | -2.55 | -3.80 | 1 |
| 15 | Copy: Congress Democrats (NANC) | copy | 95.08 | -4.92 | 0 | — | -6.80 | -1.21 | -14.03 | 1 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 92.41 | -7.59 | 64 | 26.6 | -10.44 | -1.28 | -27.00 | 42 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 87.43 | -12.57 | 36 | 16.7 | -6.85 | -6.24 | -6.94 | 15 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -7.09 | -2.51 | -11.12 | 1 |
| 19 | Squeeze breakout · 1h | breakout | 85.17 | -14.83 | 117 | 26.5 | -5.12 | -1.30 | -11.85 | 60 |
| 20 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -13.21 | -0.87 | -26.65 | 3 |
| 21 | Opening range 30m | breakout | 82.93 | -17.07 | 702 | 35.5 | -9.67 | -2.71 | -11.06 | 483 |
| 22 | Agent (aggressive) | meta | 80.67 | -19.33 | 179 | 42.5 | -2.55 | -0.72 | -7.24 | 91 |
| 23 | Daily: Bullish score | daily | 79.77 | -20.23 | 28 | 21.4 | -12.62 | -3.22 | -15.12 | 16 |
| 24 | Trend pullback · 1h | trend | 79.63 | -20.37 | 160 | 21.9 | -13.81 | -4.73 | -14.63 | 54 |
| 25 | Copy: Cathie Wood (ARKK) | copy | 78.20 | -21.80 | 3 | 0.0 | -10.73 | -1.01 | -27.46 | 1 |
| 26 | Agent | meta | 76.23 | -23.77 | 377 | 40.6 | -17.62 | -3.66 | -20.45 | 205 |
| 27 | Parabolic SAR · 1h | trend | 74.75 | -25.25 | 332 | 29.2 | -19.26 | -3.11 | -26.62 | 195 |
| 28 | VWAP reversion · 1h | reversion | 72.63 | -27.37 | 252 | 40.9 | -22.19 | -3.87 | -22.82 | 128 |
| 29 | Opening range 15m | breakout | 71.56 | -28.44 | 907 | 33.4 | -19.26 | -5.11 | -19.78 | 635 |
| 30 | Keltner breakout · 1h | breakout | 70.06 | -29.94 | 230 | 28.3 | -25.91 | -5.59 | -28.16 | 163 |
| 31 | ADX DI cross · 1h | trend | 69.94 | -30.06 | 377 | 22.3 | -27.62 | -4.23 | -33.28 | 286 |
| 32 | Volume breakout · 1h | breakout | 68.89 | -31.11 | 290 | 33.8 | -19.92 | -6.53 | -21.20 | 65 |
| 33 | Ichimoku · 1h | trend | 68.58 | -31.43 | 163 | 16.6 | -15.32 | -3.73 | -19.26 | 91 |
| 34 | Bollinger breakout · 1h | breakout | 68.26 | -31.74 | 319 | 28.5 | -22.23 | -4.17 | -29.44 | 198 |
| 35 | Daily: Momentum burst | daily | 68.03 | -31.97 | 52 | 30.8 | -31.14 | -3.79 | -37.58 | 34 |
| 36 | Donchian 55/20 · 1h | breakout | 66.67 | -33.33 | 141 | 12.8 | -24.48 | -5.73 | -25.69 | 95 |
| 37 | Supertrend · 1h | trend | 65.48 | -34.52 | 310 | 24.8 | -30.47 | -4.75 | -34.27 | 205 |
| 38 | RSI momentum · 1h | momentum | 65.20 | -34.80 | 275 | 19.6 | -24.90 | -4.47 | -30.29 | 166 |
| 39 | Connors RSI(2) · 1h | reversion | 64.72 | -35.28 | 359 | 38.2 | -18.06 | -7.98 | -18.42 | 124 |
| 40 | MACD zero-line · 1h | trend | 64.04 | -35.96 | 281 | 26.7 | -24.48 | -4.80 | -27.47 | 172 |
| 41 | Max aggression: 1-day momentum | meta | 63.83 | -36.17 | 50 | 30.0 | -28.57 | -0.83 | -55.29 | 35 |
| 42 | Donchian 20/10 · 1h | breakout | 63.74 | -36.26 | 274 | 23.0 | -24.61 | -4.50 | -29.52 | 181 |
| 43 | Hold BTC | benchmark | 62.43 | -37.57 | 7 | 14.3 | -39.86 | -3.92 | -49.74 | 1 |
| 44 | Max aggression: 5-day momentum | meta | 61.25 | -38.74 | 38 | 34.2 | -40.50 | -1.16 | -60.88 | 22 |
| 45 | Stochastic reversion · 1h | reversion | 61.13 | -38.87 | 647 | 39.4 | -34.71 | -3.21 | -40.46 | 441 |
| 46 | EMA 20/50 cross · 1h | trend | 60.88 | -39.12 | 189 | 11.1 | -22.81 | -4.92 | -25.08 | 109 |
| 47 | Heikin-Ashi · 1h | trend | 59.86 | -40.14 | 821 | 26.8 | -37.38 | -5.56 | -39.29 | 606 |
| 48 | ROC + volume · 1h | momentum | 59.77 | -40.23 | 675 | 29.6 | -31.86 | -4.84 | -38.58 | 326 |
| 49 | Triple EMA stack · 1h | trend | 57.54 | -42.46 | 263 | 15.6 | -26.29 | -5.37 | -29.00 | 156 |
| 50 | EMA 9/21 cross · 1h | trend | 56.75 | -43.25 | 417 | 15.8 | -26.25 | -4.28 | -31.93 | 262 |
| 51 | OBV trend · 1h | momentum | 55.07 | -44.93 | 505 | 21.2 | -34.23 | -7.54 | -35.30 | 220 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -56.89 | -8.08 | -59.26 | 626 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -53.49 | -7.84 | -55.83 | 587 |
| 54 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.65 | -30.84 | -98.65 | 5355 |
| 55 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -83.83 | -25.13 | -83.83 | 1337 |
| 56 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.34 | -35.75 | -92.34 | 2233 |
| 57 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -88.15 | -22.08 | -88.20 | 1751 |
| 58 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -87.97 | -25.60 | -87.97 | 2118 |
| 59 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -81.17 | -21.20 | -81.19 | 1712 |
| 60 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.20 | -34.76 | -97.21 | 3195 |
| 61 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.35 | -35.16 | -95.35 | 3193 |
| 62 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -91.16 | -29.54 | -91.16 | 2236 |
| 63 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -78.47 | -26.57 | -78.48 | 1463 |
| 64 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.65 | -41.99 | -99.66 | 5991 |
| 65 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -41.77 | -5.51 | -48.38 | 468 |
| 66 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -90.10 | -25.63 | -90.10 | 2340 |
| 67 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.05 | -32.27 | -93.08 | 2904 |
| 68 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.68 | -46.00 | -99.68 | 5656 |
| 69 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -91.13 | -30.77 | -91.13 | 2063 |
| 70 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -54.30 | -23.02 | -54.32 | 652 |
| 71 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -84.07 | -23.58 | -84.08 | 1901 |
| 72 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -56.05 | -9.29 | -57.00 | 1114 |
| 73 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -95.51 | -39.07 | -95.51 | 2998 |
| 74 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -36.06 | -3.84 | -39.81 | 187 |
| 75 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -42.52 | -5.46 | -48.37 | 475 |
| 76 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.00 | -42.42 | -99.01 | 4816 |
| 77 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 78 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -67.21 | -18.30 | -67.21 | 1225 |
| 79 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -92.79 | -32.30 | -92.80 | 2610 |
| 80 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -35.15 | -3.58 | -41.82 | 247 |
| 81 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -36.96 | -3.88 | -41.02 | 414 |
| 82 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -80.79 | -25.69 | -80.84 | 1559 |
| 83 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.64 | -43.09 | -99.64 | 6054 |
| 84 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.34 | -26.64 | -92.38 | 2365 |
| 85 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.75 | -22.48 | -86.86 | 1923 |
| 86 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.64 | -26.99 | -91.69 | 2069 |
| 87 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.10 | -38.28 | -98.11 | 3848 |
| 88 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.21 | -36.78 | -90.21 | 2205 |
| 89 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -64.20 | -21.52 | -64.20 | 826 |
| 90 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -61.19 | -15.02 | -61.19 | 1061 |
| 91 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -85.63 | -15.58 | -85.69 | 1745 |
| 92 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.09 | -38.80 | -98.10 | 4189 |
| 93 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.89 | -73.66 | -99.89 | 7692 |
| 94 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 95 | MFI reversion · 1h ⛔ | reversion | 49.66 | -50.34 | 717 | 32.2 | -33.80 | -4.46 | -41.91 | 182 |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -38.92 | -4.74 | -44.93 | 264 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-28T17:15 | Agent (aggressive) | sell | MSTR | 40.45 | 0.24 | selected signal exited |
| 2026-12-28T17:15 | Agent | sell | MSTR | 15.32 | 0.09 | selected signal exited |
| 2026-12-28T17:00 | VWAP reversion · 1h | sell | ETH-USD | 18.22 | 0.03 | exit signal |
| 2026-12-28T17:00 | ADX DI cross · 1h | sell | BTC-USD | 6.77 | -0.03 | exit signal |
| 2026-12-28T17:00 | Opening range 30m | buy | UPRO | 7.54 | — | entry signal |
| 2026-12-28T17:00 | Opening range 30m | buy | TQQQ | 7.56 | — | entry signal |
| 2026-12-28T17:00 | Opening range 30m | buy | SPY | 7.56 | — | entry signal |
| 2026-12-28T17:00 | Opening range 30m | buy | QQQ | 7.56 | — | entry signal |
| 2026-12-28T17:00 | Opening range 30m | buy | BITX | 7.56 | — | entry signal |
| 2026-12-28T17:00 | Opening range 30m | sell | TECL | 6.29 | 0.01 | rebalance down |
| 2026-12-28T17:00 | Opening range 30m | sell | SOXL | 6.32 | 0.07 | rebalance down |
| 2026-12-28T17:00 | Opening range 30m | sell | PLTR | 6.29 | -0.00 | rebalance down |
| 2026-12-28T17:00 | Opening range 30m | sell | NVDA | 6.25 | 0.03 | rebalance down |
| 2026-12-28T17:00 | Opening range 30m | sell | ETHU | 6.34 | 0.03 | rebalance down |
| 2026-12-28T17:00 | Opening range 30m | sell | AMZN | 6.27 | -0.00 | rebalance down |
| 2026-12-28T17:00 | Opening range 15m | buy | UPRO | 6.50 | — | entry signal |
| 2026-12-28T17:00 | Opening range 15m | buy | TQQQ | 6.52 | — | entry signal |
| 2026-12-28T17:00 | Opening range 15m | buy | SPY | 6.52 | — | entry signal |
| 2026-12-28T17:00 | Opening range 15m | buy | QQQ | 6.52 | — | entry signal |
| 2026-12-28T17:00 | Opening range 15m | buy | BITX | 6.52 | — | entry signal |
| 2026-12-28T17:00 | Opening range 15m | sell | TECL | 5.43 | 0.01 | rebalance down |
| 2026-12-28T17:00 | Opening range 15m | sell | SOXL | 5.45 | 0.08 | rebalance down |
| 2026-12-28T17:00 | Opening range 15m | sell | PLTR | 5.43 | 0.00 | rebalance down |
| 2026-12-28T17:00 | Opening range 15m | sell | NVDA | 5.39 | 0.03 | rebalance down |
| 2026-12-28T17:00 | Opening range 15m | sell | ETHU | 5.47 | 0.02 | rebalance down |
| 2026-12-28T17:00 | Opening range 15m | sell | AMZN | 5.41 | -0.00 | rebalance down |
| 2026-12-28T16:50 | OBV trend · 1h | buy | MSTR | 3.10 | — | rebalance up |
| 2026-12-28T16:50 | OBV trend · 1h | buy | ETHU | 3.05 | — | rebalance up |
| 2026-12-28T16:50 | OBV trend · 1h | sell | GOOGL | 4.66 | -0.12 | target is flat |
| 2026-12-28T16:50 | Opening range 30m | buy | TECL | 13.81 | — | entry signal |
| 2026-12-28T16:50 | Opening range 30m | buy | ETHU | 13.82 | — | entry signal |
| 2026-12-28T16:50 | Opening range 30m | sell | SOXL | 7.08 | 0.05 | rebalance down |
| 2026-12-28T16:50 | Opening range 30m | sell | PLTR | 6.80 | -0.02 | rebalance down |
| 2026-12-28T16:50 | Opening range 30m | sell | NVDA | 6.94 | 0.04 | rebalance down |
| 2026-12-28T16:50 | Opening range 30m | sell | AMZN | 6.81 | -0.00 | rebalance down |
| 2026-12-28T16:50 | Opening range 15m | buy | TECL | 11.92 | — | entry signal |
| 2026-12-28T16:50 | Opening range 15m | buy | ETHU | 11.93 | — | entry signal |
| 2026-12-28T16:50 | Opening range 15m | sell | SOXL | 6.11 | 0.07 | rebalance down |
| 2026-12-28T16:50 | Opening range 15m | sell | PLTR | 5.87 | -0.01 | rebalance down |
| 2026-12-28T16:50 | Opening range 15m | sell | NVDA | 5.99 | 0.04 | rebalance down |

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
