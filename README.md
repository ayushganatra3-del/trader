# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-09T00:00:05.000140+00:00 · 89542 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £75.10 (-24.90%)

Closed trades 306, win rate 37.6%, fees £7.92, max drawdown -26.28%.

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | 2026-12-08 | KYMR 12%, LOMA 12%, NTZ 12%, ET 12%, HOOD 12%, TEAM 12%, LRN 12%, JBS 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: <urlopen error timed out> |

### Market regime (QQQ, 2026-12-08)

**Correction** since 2026-11-13 · level correction · 5 distribution days in 25 sessions · timing exposure 0% · VXN 32.44 · VIX 21.59 · last follow-through day 2026-11-11

Best bullish scores: PLTR 6.4, META 6.1, SQQQ 5.5, LABU 4.8, AAPL 4.6, AMZN 4.1

### AI bees (Jev: typesafe/jev-1.13)

Today: 15 decisions in 3 calls, $0.0002 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-09T00:00 | 1 / 2 / 2 | cash |  |
| Breezy | 2026-12-09T00:00 | 0 / 5 / 0 | cash |  |
| Boozy | 2026-12-09T00:00 | 0 / 5 / 0 | cash |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| Bollinger reversion | SQQQ | 2.37 | +1.83% | 10 |
| Z-score reversion | NVDA | 2.36 | +4.63% | 5 |
| Z-score reversion | TSLA | 2.32 | +2.38% | 6 |
| Bollinger reversion | TSLA | 2.22 | +2.46% | 9 |
| Connors RSI(2) | LABU | 2.07 | +6.95% | 15 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 117.94 | 17.95 | 32 | 59.4 | 19.45 | 2.95 | -8.32 | 26 |
| 2 | Copy: Warren Buffett (BRK-B) | copy | 116.46 | 16.46 | 0 | — | 14.10 | 4.63 | -4.89 | 1 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 107.41 | 7.41 | 45 | 42.2 | 2.05 | 0.52 | -9.11 | 24 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 105.51 | 5.51 | 0 | — | 5.18 | 1.45 | -6.60 | 0 |
| 5 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 6 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 7 | Gap and go | momentum | 99.34 | -0.66 | 261 | 31.8 | 7.63 | 2.51 | -4.07 | 202 |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 97.20 | -2.80 | 0 | — | -2.81 | -0.46 | -12.24 | 1 |
| 9 | Copy: Insider buying | copy | 96.80 | -3.20 | 75 | 49.3 | 4.47 | 0.89 | -13.09 | 69 |
| 10 | Three white soldiers · 1h | momentum | 96.52 | -3.48 | 31 | 25.8 | -1.60 | -1.13 | -5.48 | 23 |
| 11 | Hold SPY | benchmark | 95.85 | -4.15 | 0 | — | -6.72 | -1.67 | -11.46 | 1 |
| 12 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -6.45 | -4.84 | -6.66 | 1 |
| 13 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 94.29 | -5.71 | 51 | 25.5 | -6.76 | -0.82 | -20.53 | 43 |
| 14 | Day trade: Stocks in Play ORB | daytrade | 93.46 | -6.54 | 199 | 32.7 | -4.78 | -5.15 | -5.28 | 44 |
| 15 | Agent (rotation) | meta | 92.24 | -7.76 | 309 | 34.6 | -1.62 | -0.35 | -7.23 | 222 |
| 16 | Copy: Congress Democrats (NANC) | copy | 92.04 | -7.96 | 0 | — | -10.50 | -2.15 | -16.29 | 1 |
| 17 | Opening range 30m | breakout | 88.46 | -11.54 | 562 | 35.9 | -0.72 | -0.13 | -10.11 | 499 |
| 18 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 88.15 | -11.85 | 32 | 15.6 | -11.07 | -7.94 | -11.31 | 20 |
| 19 | Trend pullback · 1h | trend | 87.34 | -12.66 | 128 | 22.7 | -4.01 | -3.16 | -6.72 | 19 |
| 20 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -18.41 | -4.84 | -19.05 | 1 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.09 | -0.99 | -26.65 | 5 |
| 22 | Squeeze breakout · 1h | breakout | 82.33 | -17.67 | 93 | 21.5 | -14.09 | -5.02 | -15.85 | 57 |
| 23 | Daily: Bullish score | daily | 80.20 | -19.80 | 25 | 20.0 | -17.83 | -4.34 | -17.79 | 17 |
| 24 | Agent (aggressive) | meta | 78.65 | -21.35 | 142 | 38.0 | -9.01 | -2.33 | -12.95 | 92 |
| 25 | Opening range 15m | breakout | 78.03 | -21.97 | 739 | 33.4 | -13.54 | -3.57 | -17.29 | 667 |
| 26 | Max aggression: 5-day momentum | meta | 76.14 | -23.86 | 30 | 40.0 | -52.25 | -2.15 | -67.33 | 21 |
| 27 | VWAP reversion · 1h | reversion | 75.41 | -24.59 | 209 | 39.7 | -23.43 | -4.26 | -25.44 | 149 |
| 28 | Agent | meta | 75.10 | -24.90 | 306 | 37.6 | -22.03 | -4.70 | -23.50 | 213 |
| 29 | Volume breakout · 1h | breakout | 74.31 | -25.69 | 229 | 34.5 | -18.23 | -8.02 | -19.74 | 57 |
| 30 | Parabolic SAR · 1h | trend | 72.82 | -27.18 | 261 | 29.9 | -26.88 | -5.56 | -27.75 | 194 |
| 31 | Copy: Cathie Wood (ARKK) | copy | 72.09 | -27.91 | 3 | 0.0 | -19.65 | -2.22 | -30.17 | 1 |
| 32 | Connors RSI(2) · 1h | reversion | 72.05 | -27.95 | 274 | 39.4 | -17.70 | -7.40 | -17.95 | 71 |
| 33 | ADX DI cross · 1h | trend | 71.38 | -28.62 | 312 | 21.8 | -37.13 | -6.36 | -38.33 | 291 |
| 34 | Ichimoku · 1h | trend | 71.27 | -28.73 | 133 | 15.8 | -26.33 | -6.52 | -26.54 | 102 |
| 35 | Keltner breakout · 1h | breakout | 71.23 | -28.77 | 170 | 25.3 | -28.26 | -6.40 | -28.56 | 140 |
| 36 | Donchian 55/20 · 1h | breakout | 69.88 | -30.12 | 112 | 13.4 | -32.62 | -7.96 | -32.80 | 81 |
| 37 | Max aggression: 1-day momentum | meta | 69.78 | -30.22 | 40 | 27.5 | -55.93 | -3.36 | -63.62 | 35 |
| 38 | Daily: Momentum burst | daily | 67.12 | -32.88 | 35 | 17.1 | -34.14 | -4.57 | -34.95 | 28 |
| 39 | Supertrend · 1h | trend | 65.91 | -34.09 | 254 | 21.7 | -37.68 | -6.46 | -38.81 | 212 |
| 40 | Bollinger breakout · 1h | breakout | 65.31 | -34.69 | 246 | 25.6 | -32.61 | -8.03 | -33.58 | 190 |
| 41 | MACD zero-line · 1h | trend | 63.15 | -36.85 | 230 | 22.2 | -32.56 | -7.68 | -33.78 | 190 |
| 42 | RSI momentum · 1h | momentum | 63.01 | -36.99 | 232 | 17.7 | -39.58 | -7.94 | -39.66 | 187 |
| 43 | Donchian 20/10 · 1h | breakout | 62.32 | -37.68 | 216 | 19.9 | -36.13 | -7.05 | -37.12 | 181 |
| 44 | EMA 20/50 cross · 1h | trend | 60.96 | -39.04 | 160 | 8.8 | -36.76 | -10.38 | -36.81 | 123 |
| 45 | Heikin-Ashi · 1h | trend | 60.37 | -39.62 | 660 | 24.5 | -43.45 | -7.51 | -45.40 | 607 |
| 46 | OBV trend · 1h | momentum | 60.03 | -39.97 | 394 | 19.5 | -40.46 | -9.34 | -40.46 | 202 |
| 47 | Stochastic reversion · 1h | reversion | 60.03 | -39.97 | 499 | 36.7 | -39.70 | -4.18 | -42.98 | 436 |
| 48 | Hold BTC | benchmark | 60.00 | -40.00 | 6 | 0.0 | -43.47 | -5.32 | -51.56 | 1 |
| 49 | ROC + volume · 1h | momentum | 59.75 | -40.25 | 530 | 27.7 | -35.99 | -6.39 | -36.52 | 305 |
| 50 | Triple EMA stack · 1h | trend | 59.04 | -40.96 | 207 | 14.5 | -39.64 | -9.44 | -39.81 | 146 |
| 51 | EMA 9/21 cross · 1h | trend | 57.68 | -42.32 | 357 | 14.0 | -40.54 | -8.23 | -41.07 | 292 |
| 52 | MACD cross · 1h | trend | 53.91 | -46.09 | 569 | 22.3 | -51.82 | -8.33 | -55.90 | 496 |
| 53 | MFI reversion · 1h | reversion | 53.12 | -46.88 | 640 | 32.0 | -40.35 | -5.62 | -45.33 | 191 |
| 54 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -57.91 | -9.24 | -58.71 | 685 |
| 55 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -58.26 | -9.60 | -59.16 | 592 |
| 56 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.96 | -37.24 | -98.96 | 5328 |
| 57 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -82.89 | -29.08 | -82.89 | 1370 |
| 58 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.12 | -40.58 | -93.12 | 2320 |
| 59 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -90.99 | -26.93 | -90.99 | 1856 |
| 60 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.27 | -29.25 | -89.27 | 2175 |
| 61 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -85.82 | -24.86 | -85.84 | 1805 |
| 62 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.83 | -42.34 | -97.83 | 3323 |
| 63 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.82 | -41.26 | -95.82 | 3216 |
| 64 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.79 | -34.24 | -92.79 | 2187 |
| 65 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -79.02 | -28.69 | -79.05 | 1494 |
| 66 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.74 | -56.31 | -99.74 | 6238 |
| 67 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.32 | -31.46 | -92.32 | 2436 |
| 68 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.64 | -33.90 | -93.64 | 2981 |
| 69 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.78 | -58.62 | -99.78 | 5901 |
| 70 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.27 | -37.23 | -92.27 | 2144 |
| 71 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -49.69 | -18.29 | -50.41 | 654 |
| 72 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -80.19 | -21.62 | -80.52 | 1721 |
| 73 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -59.98 | -11.59 | -60.76 | 1144 |
| 74 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.69 | -47.54 | -96.69 | 3073 |
| 75 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -32.56 | -3.69 | -41.22 | 222 |
| 76 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -49.76 | -7.74 | -51.60 | 499 |
| 77 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.22 | -55.59 | -99.22 | 5075 |
| 78 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 79 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -69.67 | -20.98 | -69.67 | 1197 |
| 80 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.74 | -37.66 | -93.74 | 2618 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -41.17 | -4.84 | -47.73 | 262 |
| 82 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -43.73 | -5.10 | -44.60 | 444 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -81.68 | -27.26 | -81.98 | 1577 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.76 | -62.17 | -99.76 | 6403 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.83 | -29.20 | -92.96 | 2480 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.17 | -21.01 | -86.34 | 2047 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -92.19 | -28.52 | -92.22 | 2142 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.39 | -48.76 | -98.39 | 4001 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.23 | -41.64 | -90.23 | 2195 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -65.82 | -26.85 | -65.99 | 755 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -67.73 | -19.44 | -67.86 | 1090 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.09 | -17.03 | -86.87 | 1827 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.26 | -48.32 | -98.26 | 4386 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.91 | -93.46 | -99.91 | 8026 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -42.47 | -5.62 | -48.32 | 295 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-09T00:00 | Squeeze breakout · 1h | sell | SOL-USD | 20.21 | -0.46 | exit signal |
| 2026-12-09T00:00 | Bollinger breakout · 1h | sell | SOL-USD | 15.65 | -0.36 | exit signal |
| 2026-12-09T00:00 | OBV trend · 1h | buy | DOGE-USD | 3.10 | — | rebalance up |
| 2026-12-09T00:00 | OBV trend · 1h | sell | BTC-USD | 11.96 | -0.16 | exit signal |
| 2026-12-09T00:00 | Triple EMA stack · 1h | buy | BTC-USD | 11.71 | — | entry |
| 2026-12-09T00:00 | Triple EMA stack · 1h | sell | XRP-USD | 11.71 | -0.16 | exit signal |
| 2026-12-09T00:00 | EMA 20/50 cross · 1h | sell | DOGE-USD | 3.68 | -0.06 | exit signal |
| 2026-12-09T00:00 | EMA 9/21 cross · 1h | buy | BTC-USD | 5.35 | — | entry |
| 2026-12-09T00:00 | EMA 9/21 cross · 1h | sell | XRP-USD | 5.35 | -0.07 | exit signal |
| 2026-12-08T23:00 | Heikin-Ashi · 1h | sell | BTC-USD | 2.29 | -0.03 | exit signal |
| 2026-12-08T21:20 | OBV trend · 1h | sell | BTC-USD | 3.01 | -0.03 | rebalance down |
| 2026-12-08T21:00 | OBV trend · 1h | buy | DOGE-USD | 12.07 | — | entry signal |
| 2026-12-08T21:00 | OBV trend · 1h | sell | XRP-USD | 15.03 | -0.20 | exit signal |
| 2026-12-08T21:00 | ROC + volume · 1h | sell | SOL-USD | 7.85 | -0.15 | exit signal |
| 2026-12-08T21:00 | EMA 20/50 cross · 1h | buy | DOGE-USD | 3.73 | — | entry signal |
| 2026-12-08T21:00 | EMA 20/50 cross · 1h | sell | BTC-USD | 3.73 | 0.06 | rebalance down |
| 2026-12-08T20:55 | OBV trend · 1h | buy | META | 6.08 | — | entry |
| 2026-12-08T20:55 | OBV trend · 1h | sell | PLTR | 3.03 | -0.00 | rebalance down |
| 2026-12-08T20:55 | OBV trend · 1h | sell | AMZN | 3.05 | -0.01 | rebalance down |
| 2026-12-08T20:55 | Opening range 30m | sell | COIN | 22.06 | -0.08 | end-of-day flatten |
| 2026-12-08T20:55 | Opening range 15m | sell | MSFT | 19.59 | 0.09 | end-of-day flatten |
| 2026-12-08T20:55 | Opening range 15m | sell | COIN | 19.50 | -0.07 | end-of-day flatten |
| 2026-12-08T20:50 | MFI reversion · 1h | buy | TNA | 5.90 | — | entry |
| 2026-12-08T20:50 | MFI reversion · 1h | buy | QQQ | 5.92 | — | entry |
| 2026-12-08T20:50 | MFI reversion · 1h | buy | IWM | 5.92 | — | entry |
| 2026-12-08T20:50 | MFI reversion · 1h | sell | TSLA | 2.94 | 0.01 | rebalance down |
| 2026-12-08T20:50 | MFI reversion · 1h | sell | TQQQ | 2.99 | 0.05 | rebalance down |
| 2026-12-08T20:50 | MFI reversion · 1h | sell | SOL-USD | 2.90 | -0.02 | rebalance down |
| 2026-12-08T20:50 | MFI reversion · 1h | sell | MSTR | 2.94 | -0.03 | rebalance down |
| 2026-12-08T20:50 | MFI reversion · 1h | sell | BITX | 2.97 | 0.12 | rebalance down |
| 2026-12-08T20:50 | MFI reversion · 1h | sell | AMD | 2.97 | 0.00 | rebalance down |
| 2026-12-08T20:50 | VWAP reversion · 1h | buy | LABU | 18.87 | — | entry |
| 2026-12-08T20:35 | MFI reversion · 1h | buy | AMD | 8.88 | — | entry |
| 2026-12-08T20:35 | MFI reversion · 1h | sell | LABU | 8.90 | 0.06 | target is flat |
| 2026-12-08T20:30 | OBV trend · 1h | buy | XRP-USD | 5.13 | — | rebalance up |
| 2026-12-08T20:30 | OBV trend · 1h | buy | PLTR | 4.95 | — | rebalance up |
| 2026-12-08T20:30 | OBV trend · 1h | buy | BTC-USD | 5.04 | — | rebalance up |
| 2026-12-08T20:30 | OBV trend · 1h | buy | AMZN | 5.02 | — | rebalance up |
| 2026-12-08T20:30 | OBV trend · 1h | sell | SQQQ | 10.04 | -0.30 | exit signal |
| 2026-12-08T20:30 | ROC + volume · 1h | sell | SQQQ | 8.50 | -0.23 | exit signal |

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-11 00:00:05.000140+00:00 -> 2026-12-09 00:10:05.000140+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
