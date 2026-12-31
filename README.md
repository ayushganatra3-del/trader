# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-31T01:30:05.000142+00:00 · 120848 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £75.87 (-24.13%)

Closed trades 393, win rate 40.5%, fees £9.51, max drawdown -26.28%.

| Holding | Value £ | P/L £ |
|---|---:|---:|
| AMD | 15.21 | +0.06 |

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | 2026-12-30 | NNI 12%, KOD 12%, KNOP 12%, UTI 12%, BORR 12%, KYMR 12%, PRLD 12%, TEAM 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: <urlopen error timed out> |

### Market regime (QQQ, 2026-12-30)

**Correction** since 2026-11-13 · level correction · 3 distribution days in 25 sessions · timing exposure 0% · VXN 23.05 · VIX 16.82 · last follow-through day 2026-11-11

Best bullish scores: META 6.4, AMZN 6.0, TSLA 5.5, PLTR 5.2, QQQ 5.0, SPY 3.8

### AI bees (Jev: typesafe/jev-1.13)

Today: 1365 decisions in 273 calls, $0.0191 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-31T01:30 | 2 / 3 / 0 | cash |  |
| Breezy | 2026-12-31T01:30 | 0 / 5 / 0 | cash |  |
| Boozy | 2026-12-31T01:30 | 4 / 1 / 0 | ETH-USD 75% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| Ichimoku | TSLA | 2.23 | +0.95% | 5 |
| Z-score reversion | TSLA | 2.16 | +1.06% | 5 |
| Stochastic reversion · 1h | MSFT | 2.08 | +2.67% | 3 |
| Bollinger reversion | ETHU | 1.98 | +2.81% | 10 |
| RSI(14) reversion | ETHU | 1.94 | +3.33% | 3 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Copy: Warren Buffett (BRK-B) | copy | 122.17 | 22.18 | 0 | — | 8.50 | 2.81 | -7.50 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 113.47 | 13.47 | 54 | 42.6 | 14.55 | 3.16 | -4.02 | 15 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 105.24 | 5.24 | 42 | 54.8 | 1.94 | 0.47 | -20.87 | 26 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 103.16 | 3.16 | 1 | 100.0 | -1.64 | -0.28 | -10.18 | 0 |
| 5 | Gap and go | momentum | 102.64 | 2.64 | 318 | 36.2 | 11.86 | 3.38 | -3.77 | 195 |
| 6 | Copy: Hedge-fund gurus (GURU) | copy | 100.37 | 0.37 | 0 | — | -0.06 | 0.14 | -11.14 | 1 |
| 7 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 8 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 9 | Three white soldiers · 1h | momentum | 99.90 | -0.10 | 40 | 27.5 | 4.73 | 1.21 | -4.17 | 21 |
| 10 | Hold SPY | benchmark | 98.92 | -1.08 | 0 | — | -3.98 | -0.81 | -10.45 | 1 |
| 11 | Copy: Insider buying | copy | 98.87 | -1.13 | 97 | 45.4 | 14.10 | 2.19 | -12.34 | 75 |
| 12 | Day trade: Stocks in Play ORB | daytrade | 96.39 | -3.61 | 261 | 34.5 | -5.81 | -5.36 | -6.43 | 39 |
| 13 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -2.40 | -2.57 | -3.80 | 1 |
| 14 | Copy: Congress Democrats (NANC) | copy | 95.01 | -4.99 | 0 | — | -4.89 | -0.86 | -12.89 | 1 |
| 15 | Agent (rotation) | meta | 94.78 | -5.22 | 419 | 35.8 | 5.40 | 1.50 | -7.47 | 213 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 90.83 | -9.17 | 66 | 25.8 | -9.96 | -1.22 | -27.00 | 42 |
| 17 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -7.09 | -2.53 | -11.12 | 1 |
| 18 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 86.67 | -13.33 | 37 | 16.2 | -5.73 | -5.56 | -6.06 | 13 |
| 19 | Opening range 30m | breakout | 83.46 | -16.54 | 720 | 36.0 | -7.10 | -2.01 | -11.06 | 466 |
| 20 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -13.21 | -0.88 | -26.65 | 3 |
| 21 | Squeeze breakout · 1h | breakout | 82.66 | -17.34 | 125 | 24.8 | -10.98 | -2.81 | -14.41 | 74 |
| 22 | Agent (aggressive) | meta | 80.72 | -19.28 | 183 | 42.6 | -3.19 | -0.93 | -7.31 | 89 |
| 23 | Daily: Bullish score | daily | 80.29 | -19.71 | 28 | 21.4 | -9.80 | -2.51 | -13.60 | 16 |
| 24 | Trend pullback · 1h | trend | 79.46 | -20.54 | 169 | 21.3 | -12.42 | -4.49 | -14.06 | 59 |
| 25 | Copy: Cathie Wood (ARKK) | copy | 77.73 | -22.27 | 3 | 0.0 | -8.29 | -0.77 | -23.39 | 1 |
| 26 | Agent | meta | 75.87 | -24.13 | 393 | 40.5 | -16.02 | -3.31 | -19.17 | 200 |
| 27 | Parabolic SAR · 1h | trend | 74.49 | -25.51 | 343 | 29.4 | -18.00 | -2.90 | -26.56 | 198 |
| 28 | VWAP reversion · 1h | reversion | 72.56 | -27.44 | 262 | 40.5 | -21.82 | -3.90 | -22.60 | 133 |
| 29 | Opening range 15m | breakout | 71.30 | -28.70 | 930 | 33.8 | -16.76 | -4.57 | -17.47 | 611 |
| 30 | ADX DI cross · 1h | trend | 69.82 | -30.18 | 392 | 23.0 | -23.37 | -3.82 | -29.37 | 280 |
| 31 | Volume breakout · 1h | breakout | 69.27 | -30.73 | 291 | 33.7 | -19.67 | -6.51 | -21.82 | 65 |
| 32 | Keltner breakout · 1h | breakout | 68.89 | -31.11 | 236 | 28.8 | -24.95 | -5.32 | -27.20 | 161 |
| 33 | Daily: Momentum burst | daily | 68.20 | -31.80 | 53 | 32.1 | -23.79 | -3.55 | -30.20 | 31 |
| 34 | Bollinger breakout · 1h | breakout | 67.37 | -32.63 | 332 | 28.0 | -23.66 | -4.39 | -29.39 | 213 |
| 35 | Ichimoku · 1h | trend | 66.98 | -33.02 | 172 | 17.4 | -13.99 | -3.47 | -20.03 | 89 |
| 36 | Hold BTC | benchmark | 66.49 | -33.51 | 7 | 14.3 | -33.42 | -3.05 | -49.18 | 1 |
| 37 | Donchian 55/20 · 1h | breakout | 66.49 | -33.51 | 154 | 16.2 | -24.61 | -5.76 | -26.71 | 98 |
| 38 | Supertrend · 1h | trend | 66.15 | -33.85 | 324 | 26.5 | -21.30 | -3.50 | -26.67 | 184 |
| 39 | RSI momentum · 1h | momentum | 65.18 | -34.82 | 293 | 22.2 | -25.47 | -4.62 | -30.20 | 176 |
| 40 | Connors RSI(2) · 1h | reversion | 64.43 | -35.57 | 383 | 38.4 | -17.04 | -9.11 | -17.68 | 134 |
| 41 | Donchian 20/10 · 1h | breakout | 63.09 | -36.91 | 292 | 23.6 | -25.23 | -4.57 | -29.11 | 192 |
| 42 | MACD zero-line · 1h | trend | 62.02 | -37.98 | 288 | 26.0 | -21.82 | -4.63 | -23.97 | 159 |
| 43 | Stochastic reversion · 1h | reversion | 60.44 | -39.56 | 664 | 39.6 | -31.53 | -3.19 | -36.36 | 435 |
| 44 | EMA 20/50 cross · 1h | trend | 60.41 | -39.59 | 194 | 11.3 | -26.18 | -6.00 | -27.12 | 112 |
| 45 | Heikin-Ashi · 1h | trend | 59.27 | -40.73 | 842 | 26.4 | -34.83 | -4.99 | -38.35 | 603 |
| 46 | Max aggression: 5-day momentum | meta | 59.16 | -40.84 | 40 | 35.0 | -42.37 | -1.28 | -60.88 | 23 |
| 47 | Max aggression: 1-day momentum | meta | 59.08 | -40.92 | 52 | 28.8 | -33.10 | -1.12 | -55.29 | 35 |
| 48 | ROC + volume · 1h | momentum | 58.75 | -41.25 | 706 | 29.2 | -29.93 | -4.53 | -35.25 | 319 |
| 49 | Triple EMA stack · 1h | trend | 57.35 | -42.65 | 278 | 17.3 | -28.80 | -5.96 | -29.90 | 165 |
| 50 | EMA 9/21 cross · 1h | trend | 56.93 | -43.07 | 438 | 17.6 | -24.69 | -4.16 | -30.20 | 255 |
| 51 | OBV trend · 1h | momentum | 54.72 | -45.27 | 545 | 21.5 | -36.50 | -7.88 | -38.07 | 252 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -57.01 | -8.20 | -57.66 | 603 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -52.84 | -7.87 | -54.23 | 595 |
| 54 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.54 | -30.53 | -98.61 | 5251 |
| 55 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -83.01 | -24.03 | -83.70 | 1346 |
| 56 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.33 | -34.28 | -92.68 | 2243 |
| 57 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -88.08 | -21.69 | -88.70 | 1770 |
| 58 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -88.18 | -25.07 | -88.75 | 2142 |
| 59 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -82.85 | -22.09 | -82.85 | 1786 |
| 60 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.19 | -34.12 | -97.32 | 3191 |
| 61 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.44 | -34.45 | -95.63 | 3209 |
| 62 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -90.96 | -28.32 | -91.16 | 2234 |
| 63 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -79.10 | -26.78 | -79.58 | 1481 |
| 64 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.64 | -44.16 | -99.64 | 5962 |
| 65 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -37.42 | -4.99 | -44.46 | 475 |
| 66 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -89.83 | -24.65 | -90.44 | 2331 |
| 67 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.21 | -33.37 | -93.21 | 2966 |
| 68 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.68 | -46.51 | -99.69 | 5675 |
| 69 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -91.50 | -32.23 | -91.57 | 2077 |
| 70 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -53.82 | -22.56 | -54.47 | 648 |
| 71 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -83.32 | -22.74 | -83.86 | 1903 |
| 72 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -53.47 | -8.70 | -54.81 | 1124 |
| 73 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -95.47 | -38.27 | -95.62 | 2994 |
| 74 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -37.63 | -4.29 | -40.42 | 243 |
| 75 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -39.43 | -5.04 | -45.54 | 460 |
| 76 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.00 | -44.97 | -99.01 | 4847 |
| 77 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 78 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -67.56 | -18.39 | -68.15 | 1214 |
| 79 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -92.68 | -31.36 | -93.04 | 2592 |
| 80 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -33.91 | -3.63 | -39.68 | 398 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -41.35 | -4.82 | -46.36 | 231 |
| 82 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -79.88 | -24.31 | -80.99 | 1546 |
| 83 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.63 | -45.36 | -99.63 | 6064 |
| 84 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.46 | -27.38 | -92.49 | 2396 |
| 85 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.12 | -22.25 | -86.16 | 1907 |
| 86 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.42 | -27.47 | -91.49 | 2076 |
| 87 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.01 | -39.80 | -98.02 | 3851 |
| 88 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -89.67 | -34.03 | -90.05 | 2204 |
| 89 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -62.97 | -20.63 | -63.49 | 809 |
| 90 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -60.40 | -14.22 | -61.70 | 1075 |
| 91 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -85.82 | -15.83 | -86.14 | 1835 |
| 92 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -97.98 | -40.81 | -97.99 | 4206 |
| 93 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.88 | -78.75 | -99.88 | 7698 |
| 94 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 95 | MFI reversion · 1h ⛔ | reversion | 49.66 | -50.34 | 717 | 32.2 | -38.05 | -5.19 | -42.78 | 191 |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -32.42 | -4.20 | -38.11 | 225 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-31T01:00 | Volume breakout · 1h | buy | XRP-USD | 17.24 | — | entry signal |
| 2026-12-31T01:00 | Keltner breakout · 1h | buy | SOL-USD | 5.45 | — | entry signal |
| 2026-12-31T01:00 | Keltner breakout · 1h | buy | ETH-USD | 9.82 | — | entry signal |
| 2026-12-31T01:00 | Keltner breakout · 1h | buy | DOGE-USD | 9.82 | — | entry signal |
| 2026-12-31T01:00 | Keltner breakout · 1h | sell | BTC-USD | 7.66 | 0.16 | rebalance down |
| 2026-12-31T01:00 | Bollinger breakout · 1h | buy | XRP-USD | 5.78 | — | entry signal |
| 2026-12-31T01:00 | Bollinger breakout · 1h | buy | SOL-USD | 11.18 | — | entry signal |
| 2026-12-31T01:00 | Bollinger breakout · 1h | buy | DOGE-USD | 11.18 | — | entry signal |
| 2026-12-31T01:00 | Bollinger breakout · 1h | sell | ETH-USD | 5.76 | 0.11 | rebalance down |
| 2026-12-31T01:00 | Bollinger breakout · 1h | sell | BTC-USD | 5.79 | 0.12 | rebalance down |
| 2026-12-31T01:00 | Donchian 55/20 · 1h | buy | SOL-USD | 16.26 | — | entry signal |
| 2026-12-31T01:00 | Donchian 55/20 · 1h | buy | ETH-USD | 16.55 | — | entry signal |
| 2026-12-31T01:00 | Donchian 20/10 · 1h | buy | SOL-USD | 4.54 | — | entry signal |
| 2026-12-31T01:00 | Donchian 20/10 · 1h | buy | ETH-USD | 8.99 | — | entry signal |
| 2026-12-31T01:00 | Donchian 20/10 · 1h | buy | DOGE-USD | 8.99 | — | entry signal |
| 2026-12-31T01:00 | Donchian 20/10 · 1h | sell | BTC-USD | 7.01 | 0.15 | rebalance down |
| 2026-12-31T01:00 | RSI momentum · 1h | buy | BTC-USD | 4.72 | — | rebalance up |
| 2026-12-31T01:00 | RSI momentum · 1h | sell | ETH-USD | 5.22 | 0.20 | rebalance down |
| 2026-12-31T01:00 | ROC + volume · 1h | buy | SOL-USD | 14.39 | — | entry signal |
| 2026-12-31T01:00 | MACD zero-line · 1h | buy | SOL-USD | 15.48 | — | entry signal |
| 2026-12-31T01:00 | MACD zero-line · 1h | buy | DOGE-USD | 15.48 | — | entry signal |
| 2026-12-31T01:00 | Triple EMA stack · 1h | buy | SOL-USD | 14.14 | — | entry signal |
| 2026-12-31T01:00 | EMA 20/50 cross · 1h | buy | SOL-USD | 5.03 | — | entry signal |
| 2026-12-31T01:00 | EMA 9/21 cross · 1h | buy | SOL-USD | 5.23 | — | entry signal |
| 2026-12-31T01:00 | EMA 9/21 cross · 1h | buy | DOGE-USD | 6.31 | — | entry signal |
| 2026-12-31T01:00 | EMA 9/21 cross · 1h | sell | ETH-USD | 3.46 | 0.14 | rebalance down |
| 2026-12-31T01:00 | EMA 9/21 cross · 1h | sell | BTC-USD | 3.40 | 0.12 | rebalance down |
| 2026-12-31T00:55 | Trend pullback · 1h | sell | ETH-USD | 20.36 | 0.66 | take-profit |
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

## Data problems on the last tick

- LBTY: yfinance: $LBTY: possibly delisted; no timezone found; yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
