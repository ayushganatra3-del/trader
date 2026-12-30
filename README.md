# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-30T23:00:05.000145+00:00 · 120699 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £75.88 (-24.12%)

Closed trades 393, win rate 40.5%, fees £9.51, max drawdown -26.28%.

| Holding | Value £ | P/L £ |
|---|---:|---:|
| AMD | 15.21 | +0.07 |

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | 2026-12-30 | NNI 12%, KOD 12%, KNOP 12%, UTI 12%, BORR 12%, PRLD 12%, TEAM 12%, DMRA 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: <urlopen error timed out> |

### Market regime (QQQ, 2026-12-30)

**Correction** since 2026-11-13 · level correction · 3 distribution days in 25 sessions · timing exposure 0% · VXN 22.90 · VIX 16.85 · last follow-through day 2026-11-11

Best bullish scores: META 6.4, AMZN 6.0, TSLA 5.5, PLTR 5.2, QQQ 5.0, SPY 3.8

### AI bees (Jev: typesafe/jev-1.13)

Today: 49602 decisions in 4104 calls, $0.6132 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-30T23:00 | 1 / 2 / 2 | cash |  |
| Breezy | 2026-12-30T23:00 | 0 / 5 / 0 | cash |  |
| Boozy | 2026-12-30T23:00 | 2 / 3 / 0 | BTC-USD 57% |  |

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
| 1 | Copy: Warren Buffett (BRK-B) | copy | 122.16 | 22.16 | 0 | — | 8.50 | 2.83 | -7.50 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 113.47 | 13.47 | 54 | 42.6 | 14.55 | 3.18 | -4.02 | 15 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 105.24 | 5.24 | 42 | 54.8 | 1.92 | 0.47 | -20.87 | 26 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 103.16 | 3.16 | 1 | 100.0 | -1.64 | -0.28 | -10.18 | 0 |
| 5 | Gap and go | momentum | 102.64 | 2.64 | 318 | 36.2 | 11.86 | 3.41 | -3.77 | 195 |
| 6 | Copy: Hedge-fund gurus (GURU) | copy | 100.37 | 0.36 | 0 | — | -0.06 | 0.14 | -11.14 | 1 |
| 7 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 8 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 9 | Three white soldiers · 1h | momentum | 99.90 | -0.10 | 40 | 27.5 | 4.73 | 1.22 | -4.17 | 21 |
| 10 | Hold SPY | benchmark | 98.92 | -1.08 | 0 | — | -3.97 | -0.82 | -10.45 | 1 |
| 11 | Copy: Insider buying | copy | 98.87 | -1.13 | 97 | 45.4 | 14.10 | 2.20 | -12.34 | 75 |
| 12 | Day trade: Stocks in Play ORB | daytrade | 96.39 | -3.61 | 261 | 34.5 | -5.71 | -5.33 | -6.43 | 38 |
| 13 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -2.40 | -2.59 | -3.80 | 1 |
| 14 | Copy: Congress Democrats (NANC) | copy | 95.00 | -5.00 | 0 | — | -4.89 | -0.86 | -12.89 | 1 |
| 15 | Agent (rotation) | meta | 94.78 | -5.22 | 419 | 35.8 | 5.41 | 1.51 | -7.47 | 212 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 90.83 | -9.17 | 66 | 25.8 | -9.96 | -1.23 | -27.00 | 42 |
| 17 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -7.09 | -2.55 | -11.12 | 1 |
| 18 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 86.67 | -13.33 | 37 | 16.2 | -5.76 | -5.62 | -6.08 | 13 |
| 19 | Opening range 30m | breakout | 83.46 | -16.54 | 720 | 36.0 | -7.10 | -2.03 | -11.06 | 466 |
| 20 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -13.21 | -0.88 | -26.65 | 3 |
| 21 | Squeeze breakout · 1h | breakout | 82.66 | -17.34 | 125 | 24.8 | -10.98 | -2.83 | -14.41 | 74 |
| 22 | Agent (aggressive) | meta | 80.72 | -19.28 | 183 | 42.6 | -3.19 | -0.94 | -7.31 | 89 |
| 23 | Daily: Bullish score | daily | 80.28 | -19.71 | 28 | 21.4 | -9.80 | -2.53 | -13.60 | 16 |
| 24 | Trend pullback · 1h | trend | 78.88 | -21.12 | 168 | 20.8 | -13.27 | -4.86 | -14.28 | 60 |
| 25 | Copy: Cathie Wood (ARKK) | copy | 77.73 | -22.27 | 3 | 0.0 | -8.29 | -0.78 | -23.39 | 1 |
| 26 | Agent | meta | 75.88 | -24.12 | 393 | 40.5 | -15.99 | -3.33 | -19.17 | 199 |
| 27 | Parabolic SAR · 1h | trend | 73.76 | -26.24 | 343 | 29.4 | -19.77 | -3.29 | -26.56 | 199 |
| 28 | VWAP reversion · 1h | reversion | 72.56 | -27.44 | 262 | 40.5 | -22.12 | -3.99 | -23.04 | 140 |
| 29 | Opening range 15m | breakout | 71.30 | -28.70 | 930 | 33.8 | -16.76 | -4.61 | -17.47 | 611 |
| 30 | ADX DI cross · 1h | trend | 69.19 | -30.81 | 392 | 23.0 | -24.44 | -4.09 | -29.37 | 279 |
| 31 | Volume breakout · 1h | breakout | 68.49 | -31.51 | 291 | 33.7 | -20.56 | -6.99 | -21.82 | 64 |
| 32 | Keltner breakout · 1h | breakout | 68.23 | -31.77 | 236 | 28.8 | -25.93 | -5.65 | -27.20 | 158 |
| 33 | Daily: Momentum burst | daily | 68.20 | -31.80 | 53 | 32.1 | -23.79 | -3.58 | -30.20 | 31 |
| 34 | Ichimoku · 1h | trend | 66.98 | -33.02 | 172 | 17.4 | -13.99 | -3.49 | -20.03 | 89 |
| 35 | Bollinger breakout · 1h | breakout | 66.24 | -33.76 | 332 | 28.0 | -25.03 | -4.78 | -29.44 | 209 |
| 36 | Donchian 55/20 · 1h | breakout | 65.74 | -34.26 | 154 | 16.2 | -25.46 | -6.09 | -26.71 | 96 |
| 37 | Supertrend · 1h | trend | 65.10 | -34.90 | 324 | 26.5 | -22.71 | -3.83 | -26.67 | 182 |
| 38 | RSI momentum · 1h | momentum | 64.50 | -35.50 | 293 | 22.2 | -26.37 | -4.89 | -29.91 | 172 |
| 39 | Connors RSI(2) · 1h | reversion | 64.43 | -35.57 | 383 | 38.4 | -17.03 | -9.19 | -17.68 | 134 |
| 40 | Hold BTC | benchmark | 64.14 | -35.86 | 7 | 14.3 | -36.45 | -3.51 | -49.18 | 1 |
| 41 | Donchian 20/10 · 1h | breakout | 62.49 | -37.52 | 292 | 23.6 | -26.04 | -4.80 | -29.11 | 188 |
| 42 | MACD zero-line · 1h | trend | 61.93 | -38.07 | 288 | 26.0 | -22.39 | -4.82 | -23.97 | 160 |
| 43 | Stochastic reversion · 1h | reversion | 60.44 | -39.56 | 664 | 39.6 | -31.56 | -3.22 | -36.36 | 435 |
| 44 | EMA 20/50 cross · 1h | trend | 60.20 | -39.80 | 194 | 11.3 | -27.81 | -6.36 | -28.41 | 116 |
| 45 | Max aggression: 5-day momentum | meta | 59.16 | -40.84 | 40 | 35.0 | -42.37 | -1.29 | -60.88 | 23 |
| 46 | Max aggression: 1-day momentum | meta | 59.08 | -40.92 | 52 | 28.8 | -33.10 | -1.13 | -55.29 | 35 |
| 47 | Heikin-Ashi · 1h | trend | 58.14 | -41.86 | 842 | 26.4 | -36.40 | -5.42 | -38.32 | 598 |
| 48 | ROC + volume · 1h | momentum | 57.71 | -42.28 | 706 | 29.2 | -31.01 | -4.83 | -35.30 | 315 |
| 49 | Triple EMA stack · 1h | trend | 56.81 | -43.19 | 278 | 17.3 | -28.81 | -6.03 | -29.77 | 162 |
| 50 | EMA 9/21 cross · 1h | trend | 56.19 | -43.81 | 438 | 17.6 | -26.48 | -4.57 | -30.81 | 256 |
| 51 | OBV trend · 1h | momentum | 54.14 | -45.86 | 545 | 21.5 | -37.16 | -8.29 | -37.58 | 245 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -57.73 | -8.45 | -58.21 | 614 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -53.12 | -8.00 | -54.23 | 595 |
| 54 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.56 | -31.87 | -98.57 | 5231 |
| 55 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -83.69 | -26.27 | -83.96 | 1351 |
| 56 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.55 | -37.64 | -92.68 | 2243 |
| 57 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -88.45 | -23.03 | -88.86 | 1775 |
| 58 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -88.39 | -26.53 | -88.70 | 2142 |
| 59 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -82.69 | -22.65 | -82.69 | 1781 |
| 60 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.27 | -36.72 | -97.35 | 3196 |
| 61 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.56 | -37.58 | -95.64 | 3204 |
| 62 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -91.64 | -31.20 | -91.64 | 2261 |
| 63 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -79.44 | -28.37 | -79.58 | 1481 |
| 64 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.65 | -46.57 | -99.65 | 5976 |
| 65 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -38.44 | -5.25 | -44.46 | 470 |
| 66 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -90.13 | -26.24 | -90.44 | 2331 |
| 67 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.24 | -34.72 | -93.24 | 2969 |
| 68 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.68 | -50.79 | -99.69 | 5670 |
| 69 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -91.41 | -33.08 | -91.60 | 2082 |
| 70 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -53.98 | -23.48 | -54.47 | 648 |
| 71 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -83.48 | -23.93 | -83.70 | 1893 |
| 72 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -54.65 | -9.19 | -54.97 | 1124 |
| 73 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -95.62 | -42.75 | -95.65 | 2995 |
| 74 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -35.51 | -4.25 | -37.48 | 236 |
| 75 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -39.81 | -5.15 | -45.54 | 459 |
| 76 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.01 | -47.56 | -99.01 | 4853 |
| 77 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 78 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -67.79 | -18.92 | -68.34 | 1216 |
| 79 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -92.85 | -33.87 | -93.04 | 2591 |
| 80 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -33.91 | -3.66 | -39.68 | 398 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -41.35 | -4.86 | -46.36 | 231 |
| 82 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -80.59 | -26.64 | -80.99 | 1545 |
| 83 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.64 | -47.99 | -99.64 | 6073 |
| 84 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.46 | -28.07 | -92.49 | 2396 |
| 85 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.14 | -22.73 | -86.18 | 1913 |
| 86 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.36 | -28.09 | -91.41 | 2069 |
| 87 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.01 | -41.67 | -98.02 | 3854 |
| 88 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -89.92 | -37.40 | -90.12 | 2213 |
| 89 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -63.40 | -21.69 | -63.40 | 806 |
| 90 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -61.66 | -15.26 | -61.89 | 1076 |
| 91 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -85.83 | -16.06 | -86.15 | 1833 |
| 92 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -97.99 | -42.81 | -98.01 | 4209 |
| 93 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.89 | -101.07 | -99.89 | 7700 |
| 94 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 95 | MFI reversion · 1h ⛔ | reversion | 49.66 | -50.34 | 717 | 32.2 | -38.61 | -5.37 | -42.78 | 192 |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -32.58 | -4.27 | -38.11 | 230 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-30T23:00 | Volume breakout · 1h | buy | BTC-USD | 17.14 | — | entry signal |
| 2026-12-30T23:00 | Keltner breakout · 1h | buy | BTC-USD | 17.07 | — | entry signal |
| 2026-12-30T23:00 | Bollinger breakout · 1h | buy | BTC-USD | 16.57 | — | entry signal |
| 2026-12-30T23:00 | Donchian 55/20 · 1h | buy | BTC-USD | 16.45 | — | entry signal |
| 2026-12-30T23:00 | Donchian 20/10 · 1h | buy | BTC-USD | 15.63 | — | entry signal |
| 2026-12-30T23:00 | RSI momentum · 1h | buy | BTC-USD | 3.33 | — | entry signal |
| 2026-12-30T23:00 | RSI momentum · 1h | sell | ETH-USD | 3.33 | 0.01 | rebalance down |
| 2026-12-30T23:00 | ROC + volume · 1h | buy | BTC-USD | 14.44 | — | entry signal |
| 2026-12-30T23:00 | Parabolic SAR · 1h | buy | ETH-USD | 5.97 | — | entry signal |
| 2026-12-30T23:00 | Parabolic SAR · 1h | buy | BTC-USD | 12.30 | — | entry signal |
| 2026-12-30T23:00 | Triple EMA stack · 1h | buy | BTC-USD | 14.21 | — | entry signal |
| 2026-12-30T23:00 | EMA 20/50 cross · 1h | buy | BTC-USD | 5.47 | — | entry signal |
| 2026-12-30T22:00 | Connors RSI(2) · 1h | sell | ETH-USD | 9.89 | 0.03 | exit signal |
| 2026-12-30T22:00 | OBV trend · 1h | buy | ETH-USD | 13.46 | — | entry signal |
| 2026-12-30T22:00 | Trend pullback · 1h | buy | ETH-USD | 19.70 | — | entry signal |
| 2026-12-30T22:00 | ADX DI cross · 1h | buy | SOL-USD | 3.52 | — | entry signal |
| 2026-12-30T22:00 | ADX DI cross · 1h | sell | BTC-USD | 3.52 | -0.01 | rebalance down |
| 2026-12-30T22:00 | EMA 9/21 cross · 1h | buy | BTC-USD | 9.34 | — | entry signal |
| 2026-12-30T21:00 | Connors RSI(2) · 1h | buy | ETH-USD | 1.82 | — | rebalance up |
| 2026-12-30T21:00 | EMA 9/21 cross · 1h | sell | BTC-USD | 6.96 | -0.07 | exit signal |
| 2026-12-30T20:55 | Day trade: Open breakout · TQQQ/SQQQ | sell | SQQQ | 105.24 | 0.57 | target is flat |
| 2026-12-30T20:55 | Day trade: Last half hour · TQQQ/SQQQ | sell | SQQQ | 86.67 | -0.76 | target is flat |
| 2026-12-30T20:55 | Opening range 30m | sell | SQQQ | 21.12 | 0.31 | end-of-day flatten |
| 2026-12-30T20:55 | Opening range 15m | sell | SQQQ | 18.11 | 0.26 | end-of-day flatten |
| 2026-12-30T20:30 | Day trade: Last half hour · TQQQ/SQQQ | buy | SQQQ | 87.43 | — | entry |
| 2026-12-30T20:30 | VWAP reversion · 1h | buy | SOXL | 10.35 | — | entry signal |
| 2026-12-30T20:30 | VWAP reversion · 1h | buy | META | 10.36 | — | entry signal |
| 2026-12-30T20:30 | VWAP reversion · 1h | buy | IWM | 10.36 | — | entry signal |
| 2026-12-30T20:30 | VWAP reversion · 1h | buy | COIN | 10.36 | — | entry signal |
| 2026-12-30T20:30 | VWAP reversion · 1h | sell | TSLA | 7.82 | 0.06 | rebalance down |
| 2026-12-30T20:30 | VWAP reversion · 1h | sell | MSTR | 7.66 | -0.06 | rebalance down |
| 2026-12-30T20:30 | VWAP reversion · 1h | sell | ETHU | 7.78 | 0.02 | rebalance down |
| 2026-12-30T20:30 | Connors RSI(2) · 1h | buy | UPRO | 6.25 | — | rebalance up |
| 2026-12-30T20:30 | Connors RSI(2) · 1h | sell | GOOGL | 8.07 | -0.03 | exit signal |
| 2026-12-30T20:30 | OBV trend · 1h | buy | BITX | 2.70 | — | rebalance up |
| 2026-12-30T20:30 | Trend pullback · 1h | buy | TSLA | 19.66 | — | entry signal |
| 2026-12-30T20:30 | EMA 20/50 cross · 1h | sell | GOOGL | 4.49 | 0.02 | exit signal |
| 2026-12-30T20:25 | Agent | sell | AMZN | 15.19 | 0.03 | selected signal exited |
| 2026-12-30T20:22 | Copy: Insider buying | buy | BORR | 10.99 | — | entry |
| 2026-12-30T20:22 | Copy: Insider buying | sell | CMCT | 10.48 | -2.36 | target is flat |

## Data problems on the last tick

- LBTY: yfinance: $LBTY: possibly delisted; no timezone found; yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
