# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-31T00:00:05.000122+00:00 · 120758 ticks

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

Today: 15 decisions in 3 calls, $0.0002 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-31T00:00 | 2 / 3 / 0 | ETH-USD 16% |  |
| Breezy | 2026-12-31T00:00 | 0 / 5 / 0 | cash |  |
| Boozy | 2026-12-31T00:00 | 3 / 2 / 0 | ETH-USD 78% |  |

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
| 1 | Copy: Warren Buffett (BRK-B) | copy | 122.12 | 22.12 | 0 | — | 8.50 | 2.83 | -7.50 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 113.47 | 13.47 | 54 | 42.6 | 14.55 | 3.18 | -4.02 | 15 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 105.24 | 5.24 | 42 | 54.8 | 1.92 | 0.47 | -20.87 | 26 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 103.16 | 3.16 | 1 | 100.0 | -1.64 | -0.28 | -10.18 | 0 |
| 5 | Gap and go | momentum | 102.64 | 2.64 | 318 | 36.2 | 11.86 | 3.41 | -3.77 | 195 |
| 6 | Copy: Hedge-fund gurus (GURU) | copy | 100.33 | 0.33 | 0 | — | -0.06 | 0.14 | -11.14 | 1 |
| 7 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 8 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 9 | Three white soldiers · 1h | momentum | 99.90 | -0.10 | 40 | 27.5 | 4.73 | 1.22 | -4.17 | 21 |
| 10 | Hold SPY | benchmark | 98.88 | -1.12 | 0 | — | -3.97 | -0.82 | -10.45 | 1 |
| 11 | Copy: Insider buying | copy | 98.84 | -1.16 | 97 | 45.4 | 14.10 | 2.20 | -12.34 | 75 |
| 12 | Day trade: Stocks in Play ORB | daytrade | 96.39 | -3.61 | 261 | 34.5 | -5.71 | -5.33 | -6.43 | 38 |
| 13 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -2.40 | -2.59 | -3.80 | 1 |
| 14 | Copy: Congress Democrats (NANC) | copy | 94.97 | -5.03 | 0 | — | -4.89 | -0.86 | -12.89 | 1 |
| 15 | Agent (rotation) | meta | 94.78 | -5.22 | 419 | 35.8 | 5.41 | 1.51 | -7.47 | 212 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 90.83 | -9.17 | 66 | 25.8 | -9.96 | -1.23 | -27.00 | 42 |
| 17 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -7.09 | -2.55 | -11.12 | 1 |
| 18 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 86.67 | -13.33 | 37 | 16.2 | -5.76 | -5.62 | -6.08 | 13 |
| 19 | Opening range 30m | breakout | 83.46 | -16.54 | 720 | 36.0 | -7.10 | -2.03 | -11.06 | 466 |
| 20 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -13.21 | -0.88 | -26.65 | 3 |
| 21 | Squeeze breakout · 1h | breakout | 82.66 | -17.34 | 125 | 24.8 | -10.98 | -2.83 | -14.41 | 74 |
| 22 | Agent (aggressive) | meta | 80.72 | -19.28 | 183 | 42.6 | -3.19 | -0.94 | -7.31 | 89 |
| 23 | Daily: Bullish score | daily | 80.26 | -19.74 | 28 | 21.4 | -9.80 | -2.53 | -13.60 | 16 |
| 24 | Trend pullback · 1h | trend | 79.06 | -20.94 | 168 | 20.8 | -13.05 | -4.79 | -14.28 | 60 |
| 25 | Copy: Cathie Wood (ARKK) | copy | 77.70 | -22.30 | 3 | 0.0 | -8.29 | -0.78 | -23.39 | 1 |
| 26 | Agent | meta | 75.88 | -24.12 | 393 | 40.5 | -15.99 | -3.33 | -19.17 | 199 |
| 27 | Parabolic SAR · 1h | trend | 73.88 | -26.12 | 343 | 29.4 | -19.42 | -3.22 | -26.56 | 199 |
| 28 | VWAP reversion · 1h | reversion | 72.53 | -27.47 | 262 | 40.5 | -20.54 | -3.67 | -21.71 | 132 |
| 29 | Opening range 15m | breakout | 71.30 | -28.70 | 930 | 33.8 | -16.76 | -4.61 | -17.47 | 611 |
| 30 | ADX DI cross · 1h | trend | 69.30 | -30.70 | 392 | 23.0 | -23.96 | -3.99 | -29.37 | 278 |
| 31 | Volume breakout · 1h | breakout | 68.61 | -31.39 | 291 | 33.7 | -20.42 | -6.94 | -21.82 | 64 |
| 32 | Keltner breakout · 1h | breakout | 68.34 | -31.66 | 236 | 28.8 | -25.80 | -5.62 | -27.20 | 158 |
| 33 | Daily: Momentum burst | daily | 68.20 | -31.80 | 53 | 32.1 | -23.79 | -3.58 | -30.20 | 31 |
| 34 | Ichimoku · 1h | trend | 66.98 | -33.02 | 172 | 17.4 | -13.99 | -3.49 | -20.03 | 89 |
| 35 | Bollinger breakout · 1h | breakout | 66.30 | -33.70 | 332 | 28.0 | -24.95 | -4.77 | -29.44 | 210 |
| 36 | Donchian 55/20 · 1h | breakout | 65.84 | -34.16 | 154 | 16.2 | -25.32 | -6.06 | -26.71 | 96 |
| 37 | Supertrend · 1h | trend | 65.20 | -34.80 | 324 | 26.5 | -22.30 | -3.75 | -26.67 | 183 |
| 38 | RSI momentum · 1h | momentum | 64.63 | -35.37 | 293 | 22.2 | -26.18 | -4.85 | -29.97 | 172 |
| 39 | Hold BTC | benchmark | 64.58 | -35.42 | 7 | 14.3 | -35.22 | -3.33 | -49.18 | 1 |
| 40 | Connors RSI(2) · 1h | reversion | 64.41 | -35.59 | 383 | 38.4 | -17.03 | -9.19 | -17.68 | 134 |
| 41 | Donchian 20/10 · 1h | breakout | 62.58 | -37.42 | 292 | 23.6 | -25.90 | -4.78 | -29.11 | 188 |
| 42 | MACD zero-line · 1h | trend | 61.92 | -38.08 | 288 | 26.0 | -22.73 | -4.90 | -23.97 | 161 |
| 43 | Stochastic reversion · 1h | reversion | 60.42 | -39.58 | 664 | 39.6 | -31.52 | -3.21 | -36.36 | 435 |
| 44 | EMA 20/50 cross · 1h | trend | 60.22 | -39.78 | 194 | 11.3 | -27.34 | -6.22 | -28.31 | 114 |
| 45 | Max aggression: 5-day momentum | meta | 59.14 | -40.86 | 40 | 35.0 | -42.37 | -1.29 | -60.88 | 23 |
| 46 | Max aggression: 1-day momentum | meta | 59.06 | -40.94 | 52 | 28.8 | -33.10 | -1.13 | -55.29 | 35 |
| 47 | Heikin-Ashi · 1h | trend | 58.00 | -42.00 | 842 | 26.4 | -36.59 | -5.45 | -38.32 | 603 |
| 48 | ROC + volume · 1h | momentum | 57.76 | -42.24 | 706 | 29.2 | -31.28 | -4.87 | -35.30 | 317 |
| 49 | Triple EMA stack · 1h | trend | 56.89 | -43.11 | 278 | 17.3 | -29.07 | -6.09 | -29.77 | 163 |
| 50 | EMA 9/21 cross · 1h | trend | 56.34 | -43.66 | 438 | 17.6 | -26.20 | -4.52 | -30.69 | 256 |
| 51 | OBV trend · 1h | momentum | 54.23 | -45.77 | 545 | 21.5 | -37.59 | -8.38 | -38.12 | 246 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -57.73 | -8.45 | -58.21 | 614 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -53.06 | -7.99 | -54.23 | 595 |
| 54 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.54 | -31.76 | -98.58 | 5237 |
| 55 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -83.49 | -26.10 | -83.71 | 1346 |
| 56 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.53 | -37.94 | -92.68 | 2243 |
| 57 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -88.40 | -23.01 | -88.70 | 1770 |
| 58 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -88.43 | -26.81 | -88.69 | 2141 |
| 59 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -82.85 | -22.71 | -82.85 | 1786 |
| 60 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.24 | -36.65 | -97.35 | 3196 |
| 61 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.52 | -37.69 | -95.63 | 3209 |
| 62 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -91.64 | -31.27 | -91.64 | 2264 |
| 63 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -79.38 | -28.37 | -79.58 | 1481 |
| 64 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.64 | -46.62 | -99.64 | 5973 |
| 65 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -38.78 | -5.31 | -44.46 | 475 |
| 66 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -90.05 | -26.21 | -90.44 | 2331 |
| 67 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.23 | -34.66 | -93.23 | 2968 |
| 68 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.69 | -50.91 | -99.69 | 5671 |
| 69 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -91.43 | -33.14 | -91.59 | 2080 |
| 70 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -53.92 | -23.48 | -54.49 | 649 |
| 71 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -83.62 | -24.04 | -83.80 | 1898 |
| 72 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -54.45 | -9.14 | -54.82 | 1124 |
| 73 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -95.61 | -42.74 | -95.65 | 2999 |
| 74 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -36.95 | -4.38 | -37.42 | 245 |
| 75 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -39.81 | -5.16 | -45.54 | 460 |
| 76 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.00 | -47.53 | -99.01 | 4850 |
| 77 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 78 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -67.69 | -18.87 | -68.37 | 1217 |
| 79 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -92.80 | -33.90 | -93.04 | 2592 |
| 80 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -33.91 | -3.66 | -39.68 | 398 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -41.35 | -4.86 | -46.36 | 231 |
| 82 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -80.46 | -26.62 | -80.99 | 1546 |
| 83 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.63 | -48.00 | -99.63 | 6068 |
| 84 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.46 | -28.07 | -92.49 | 2396 |
| 85 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.17 | -22.79 | -86.22 | 1912 |
| 86 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.34 | -28.15 | -91.45 | 2077 |
| 87 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.01 | -41.64 | -98.02 | 3853 |
| 88 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -89.81 | -36.67 | -90.11 | 2211 |
| 89 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -63.41 | -21.70 | -63.41 | 806 |
| 90 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -61.50 | -15.34 | -61.89 | 1076 |
| 91 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -85.83 | -16.06 | -86.15 | 1832 |
| 92 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -97.98 | -42.76 | -97.99 | 4207 |
| 93 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.89 | -100.70 | -99.89 | 7701 |
| 94 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 95 | MFI reversion · 1h ⛔ | reversion | 49.66 | -50.34 | 717 | 32.2 | -38.59 | -5.36 | -42.78 | 190 |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -32.36 | -4.23 | -38.11 | 230 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-31T00:00 | Bollinger breakout · 1h | buy | ETH-USD | 16.59 | — | entry signal |
| 2026-12-31T00:00 | ROC + volume · 1h | buy | ETH-USD | 14.45 | — | entry signal |
| 2026-12-31T00:00 | Heikin-Ashi · 1h | buy | SOL-USD | 8.53 | — | entry signal |
| 2026-12-31T00:00 | Heikin-Ashi · 1h | buy | ETH-USD | 11.63 | — | entry signal |
| 2026-12-31T00:00 | Heikin-Ashi · 1h | buy | DOGE-USD | 11.63 | — | entry signal |
| 2026-12-31T00:00 | Heikin-Ashi · 1h | buy | BTC-USD | 11.63 | — | entry signal |
| 2026-12-31T00:00 | Supertrend · 1h | buy | SOL-USD | 7.25 | — | entry signal |
| 2026-12-31T00:00 | Supertrend · 1h | buy | DOGE-USD | 7.25 | — | entry signal |
| 2026-12-30T23:05 | OBV trend · 1h | buy | BTC-USD | 2.71 | — | entry |
| 2026-12-30T23:05 | OBV trend · 1h | sell | ETH-USD | 2.71 | 0.01 | rebalance down |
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

## Data problems on the last tick

- LBTY: yfinance: $LBTY: possibly delisted; no timezone found; yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
