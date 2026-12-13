# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-13T06:10:05.000140+00:00 · 95468 ticks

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

Today: 5535 decisions in 1107 calls, $0.0770 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-13T06:10 | 2 / 3 / 0 | ETH-USD 15%, DOGE-USD 14% |  |
| Breezy | 2026-12-13T06:10 | 0 / 5 / 0 | cash |  |
| Boozy | 2026-12-13T06:10 | 3 / 2 / 0 | ETH-USD 68% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| Z-score reversion | SOXL | 2.03 | +13.18% | 5 |
| RSI(14) reversion | ETHU | 1.98 | +7.71% | 8 |
| Supertrend | TNA | 1.88 | +2.21% | 4 |
| RSI(14) reversion | SQQQ | 1.82 | +2.37% | 3 |
| MACD zero-line | UPRO | 1.81 | +2.00% | 3 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Copy: Warren Buffett (BRK-B) | copy | 113.97 | 13.97 | 0 | — | 8.45 | 2.75 | -5.83 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 110.97 | 10.97 | 49 | 42.9 | 4.99 | 1.03 | -9.11 | 28 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 110.27 | 10.27 | 34 | 55.9 | 11.72 | 1.83 | -14.37 | 27 |
| 4 | Gap and go | momentum | 103.15 | 3.15 | 269 | 33.1 | 11.66 | 3.62 | -4.07 | 201 |
| 5 | Daily: SMA 20/50 cross · AAPL | daily | 101.60 | 1.60 | 0 | — | -1.01 | -0.08 | -6.60 | 0 |
| 6 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 7 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 8 | Three white soldiers · 1h | momentum | 96.99 | -3.01 | 31 | 25.8 | 0.20 | 0.19 | -4.56 | 22 |
| 9 | Copy: Hedge-fund gurus (GURU) | copy | 96.83 | -3.17 | 0 | — | -3.61 | -0.59 | -12.24 | 1 |
| 10 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -5.53 | -4.27 | -5.73 | 1 |
| 11 | Hold SPY | benchmark | 94.03 | -5.97 | 0 | — | -9.37 | -2.30 | -11.43 | 1 |
| 12 | Copy: Insider buying | copy | 92.31 | -7.69 | 80 | 46.2 | -2.16 | -0.18 | -13.58 | 65 |
| 13 | Day trade: Stocks in Play ORB | daytrade | 91.74 | -8.26 | 213 | 31.9 | -9.11 | -7.78 | -9.51 | 49 |
| 14 | Agent (rotation) | meta | 90.55 | -9.45 | 329 | 32.8 | -1.68 | -0.37 | -9.30 | 236 |
| 15 | Copy: Congress Democrats (NANC) | copy | 89.89 | -10.11 | 0 | — | -13.32 | -2.68 | -16.07 | 1 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 89.47 | -10.53 | 54 | 24.1 | -11.30 | -1.59 | -24.67 | 44 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 88.43 | -11.57 | 33 | 18.2 | -10.39 | -7.37 | -11.58 | 20 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -15.85 | -4.23 | -16.43 | 1 |
| 19 | Opening range 30m | breakout | 86.87 | -13.13 | 595 | 35.1 | -1.81 | -0.20 | -10.11 | 506 |
| 20 | Trend pullback · 1h | trend | 86.10 | -13.90 | 131 | 22.1 | -7.26 | -6.05 | -8.89 | 18 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.09 | -0.99 | -26.65 | 5 |
| 22 | Squeeze breakout · 1h | breakout | 81.07 | -18.93 | 98 | 20.4 | -15.18 | -4.92 | -15.80 | 60 |
| 23 | Agent (aggressive) | meta | 79.71 | -20.29 | 155 | 40.6 | -4.42 | -1.16 | -11.99 | 91 |
| 24 | Daily: Bullish score | daily | 79.47 | -20.53 | 27 | 22.2 | -18.09 | -4.69 | -18.69 | 18 |
| 25 | Opening range 15m | breakout | 77.02 | -22.98 | 774 | 32.9 | -13.46 | -3.39 | -17.13 | 668 |
| 26 | VWAP reversion · 1h | reversion | 75.35 | -24.65 | 225 | 40.4 | -22.29 | -3.88 | -24.36 | 155 |
| 27 | Agent | meta | 74.65 | -25.35 | 336 | 38.4 | -20.97 | -4.46 | -23.45 | 215 |
| 28 | Connors RSI(2) · 1h | reversion | 73.22 | -26.78 | 284 | 40.1 | -16.58 | -6.67 | -17.99 | 76 |
| 29 | Parabolic SAR · 1h | trend | 73.20 | -26.80 | 274 | 29.9 | -25.01 | -5.17 | -27.32 | 189 |
| 30 | Volume breakout · 1h | breakout | 71.81 | -28.19 | 235 | 33.6 | -21.03 | -8.75 | -21.52 | 55 |
| 31 | Copy: Cathie Wood (ARKK) | copy | 70.93 | -29.07 | 3 | 0.0 | -21.83 | -2.41 | -29.13 | 1 |
| 32 | Max aggression: 5-day momentum | meta | 69.31 | -30.69 | 32 | 37.5 | -60.64 | -2.97 | -67.33 | 23 |
| 33 | Ichimoku · 1h | trend | 68.87 | -31.13 | 141 | 14.9 | -27.30 | -6.60 | -27.49 | 94 |
| 34 | Keltner breakout · 1h | breakout | 68.65 | -31.35 | 179 | 24.6 | -28.91 | -6.60 | -30.09 | 135 |
| 35 | Donchian 55/20 · 1h | breakout | 68.60 | -31.40 | 116 | 13.8 | -31.35 | -7.81 | -31.86 | 81 |
| 36 | ADX DI cross · 1h | trend | 67.49 | -32.51 | 338 | 20.7 | -41.27 | -7.04 | -41.69 | 307 |
| 37 | Daily: Momentum burst | daily | 64.80 | -35.20 | 39 | 15.4 | -37.10 | -5.06 | -37.54 | 31 |
| 38 | Supertrend · 1h | trend | 64.18 | -35.82 | 266 | 21.8 | -39.16 | -6.57 | -40.12 | 215 |
| 39 | Max aggression: 1-day momentum | meta | 63.34 | -36.66 | 41 | 26.8 | -63.36 | -4.13 | -64.47 | 36 |
| 40 | Bollinger breakout · 1h | breakout | 61.96 | -38.04 | 260 | 24.6 | -35.91 | -8.84 | -36.29 | 195 |
| 41 | Hold BTC | benchmark | 61.61 | -38.40 | 7 | 14.3 | -42.66 | -4.46 | -51.56 | 1 |
| 42 | RSI momentum · 1h | momentum | 61.55 | -38.45 | 244 | 16.8 | -39.29 | -7.82 | -40.17 | 186 |
| 43 | MACD zero-line · 1h | trend | 60.98 | -39.02 | 243 | 21.8 | -32.07 | -7.40 | -32.22 | 190 |
| 44 | EMA 20/50 cross · 1h | trend | 60.38 | -39.62 | 168 | 9.5 | -36.43 | -8.92 | -37.88 | 119 |
| 45 | Donchian 20/10 · 1h | breakout | 60.22 | -39.78 | 231 | 19.5 | -37.34 | -7.25 | -37.51 | 182 |
| 46 | Stochastic reversion · 1h | reversion | 60.21 | -39.79 | 531 | 36.7 | -36.47 | -3.66 | -40.13 | 446 |
| 47 | Heikin-Ashi · 1h | trend | 57.44 | -42.56 | 708 | 24.7 | -42.79 | -7.26 | -43.62 | 618 |
| 48 | Triple EMA stack · 1h | trend | 57.41 | -42.59 | 217 | 14.3 | -38.40 | -8.61 | -39.29 | 148 |
| 49 | OBV trend · 1h | momentum | 57.33 | -42.67 | 417 | 19.4 | -41.58 | -9.30 | -42.27 | 207 |
| 50 | ROC + volume · 1h | momentum | 56.44 | -43.56 | 561 | 27.1 | -39.70 | -7.03 | -40.11 | 312 |
| 51 | EMA 9/21 cross · 1h | trend | 56.17 | -43.83 | 369 | 13.8 | -38.96 | -7.76 | -39.88 | 289 |
| 52 | MFI reversion · 1h | reversion | 51.77 | -48.23 | 675 | 32.7 | -40.51 | -5.73 | -43.41 | 195 |
| 53 | MACD cross · 1h | trend | 51.74 | -48.26 | 608 | 22.7 | -53.58 | -8.28 | -53.92 | 508 |
| 54 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -61.37 | -9.94 | -61.88 | 686 |
| 55 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -56.41 | -9.01 | -57.18 | 595 |
| 56 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -99.01 | -36.06 | -99.03 | 5391 |
| 57 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -83.47 | -28.18 | -83.79 | 1396 |
| 58 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.06 | -39.39 | -93.13 | 2304 |
| 59 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -90.42 | -25.29 | -90.57 | 1858 |
| 60 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.32 | -28.72 | -89.51 | 2163 |
| 61 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -84.76 | -24.40 | -84.83 | 1751 |
| 62 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.78 | -39.90 | -97.81 | 3342 |
| 63 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.96 | -40.80 | -96.00 | 3219 |
| 64 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.41 | -32.75 | -92.45 | 2162 |
| 65 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -78.71 | -28.68 | -78.82 | 1494 |
| 66 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.74 | -50.22 | -99.74 | 6309 |
| 67 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.60 | -31.06 | -92.69 | 2439 |
| 68 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.35 | -33.36 | -93.35 | 2955 |
| 69 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.79 | -54.67 | -99.79 | 5940 |
| 70 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.41 | -35.81 | -92.41 | 2144 |
| 71 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -50.83 | -18.75 | -51.04 | 648 |
| 72 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -82.30 | -23.18 | -82.48 | 1770 |
| 73 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -58.46 | -11.06 | -59.35 | 1149 |
| 74 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.78 | -46.31 | -96.80 | 3058 |
| 75 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -29.31 | -3.04 | -37.36 | 197 |
| 76 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -49.21 | -7.36 | -50.59 | 508 |
| 77 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.22 | -51.31 | -99.22 | 5143 |
| 78 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 79 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -70.60 | -21.41 | -70.66 | 1209 |
| 80 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -94.29 | -36.72 | -94.31 | 2645 |
| 81 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -40.56 | -4.65 | -42.37 | 430 |
| 82 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -43.22 | -4.86 | -47.16 | 266 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.30 | -28.33 | -82.49 | 1558 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.75 | -56.10 | -99.75 | 6465 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -93.08 | -28.75 | -93.09 | 2556 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.40 | -20.68 | -86.44 | 2063 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.89 | -27.68 | -91.92 | 2153 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.40 | -45.04 | -98.40 | 4071 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.62 | -39.02 | -90.74 | 2229 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -66.81 | -28.04 | -66.82 | 757 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -66.85 | -19.52 | -67.10 | 1081 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -87.11 | -16.37 | -87.25 | 1876 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.28 | -42.99 | -98.29 | 4454 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.92 | -84.10 | -99.92 | 7993 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -41.53 | -5.29 | -45.56 | 290 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-13T06:00 | Keltner breakout · 1h | buy | ETH-USD | 17.17 | — | entry signal |
| 2026-12-13T06:00 | Bollinger breakout · 1h | buy | XRP-USD | 8.98 | — | entry signal |
| 2026-12-13T06:00 | Bollinger breakout · 1h | buy | BTC-USD | 12.40 | — | entry signal |
| 2026-12-13T06:00 | Bollinger breakout · 1h | sell | ETH-USD | 3.13 | 0.01 | rebalance down |
| 2026-12-13T06:00 | Bollinger breakout · 1h | sell | DOGE-USD | 3.14 | 0.01 | rebalance down |
| 2026-12-13T06:00 | Donchian 55/20 · 1h | buy | ETH-USD | 11.25 | — | entry signal |
| 2026-12-13T06:00 | Donchian 55/20 · 1h | buy | DOGE-USD | 11.44 | — | entry signal |
| 2026-12-13T06:00 | Donchian 55/20 · 1h | buy | BTC-USD | 11.44 | — | entry signal |
| 2026-12-13T06:00 | Donchian 20/10 · 1h | buy | ETH-USD | 8.95 | — | entry signal |
| 2026-12-13T06:00 | Donchian 20/10 · 1h | buy | DOGE-USD | 10.04 | — | entry signal |
| 2026-12-13T06:00 | Donchian 20/10 · 1h | buy | BTC-USD | 10.04 | — | entry signal |
| 2026-12-13T06:00 | RSI momentum · 1h | buy | DOGE-USD | 4.21 | — | rebalance up |
| 2026-12-13T06:00 | RSI momentum · 1h | sell | ETH-USD | 4.21 | 0.03 | rebalance down |
| 2026-12-13T06:00 | ROC + volume · 1h | buy | XRP-USD | 8.08 | — | entry signal |
| 2026-12-13T06:00 | ROC + volume · 1h | buy | ETH-USD | 11.30 | — | entry signal |
| 2026-12-13T06:00 | ROC + volume · 1h | buy | DOGE-USD | 11.30 | — | entry signal |
| 2026-12-13T06:00 | ROC + volume · 1h | buy | BTC-USD | 11.30 | — | entry signal |
| 2026-12-13T06:00 | Ichimoku · 1h | buy | BTC-USD | 17.23 | — | entry signal |
| 2026-12-13T06:00 | Supertrend · 1h | buy | ETH-USD | 8.79 | — | entry signal |
| 2026-12-13T06:00 | Supertrend · 1h | sell | DOGE-USD | 3.23 | 0.01 | rebalance down |
| 2026-12-13T06:00 | Supertrend · 1h | sell | BTC-USD | 3.28 | 0.02 | rebalance down |
| 2026-12-13T06:00 | MACD zero-line · 1h | buy | SOL-USD | 15.25 | — | entry signal |
| 2026-12-13T06:00 | MACD cross · 1h | buy | BTC-USD | 1.17 | — | entry signal |
| 2026-12-13T05:00 | Bollinger breakout · 1h | buy | ETH-USD | 15.45 | — | entry signal |
| 2026-12-13T05:00 | Heikin-Ashi · 1h | buy | BTC-USD | 5.81 | — | entry |
| 2026-12-13T05:00 | Heikin-Ashi · 1h | sell | DOGE-USD | 5.81 | -0.02 | rebalance down |
| 2026-12-13T05:00 | MACD cross · 1h | buy | XRP-USD | 3.69 | — | entry signal |
| 2026-12-13T05:00 | MACD cross · 1h | buy | SOL-USD | 3.69 | — | entry signal |
| 2026-12-13T04:05 | Parabolic SAR · 1h | buy | XRP-USD | 3.62 | — | rebalance up |
| 2026-12-13T04:05 | Parabolic SAR · 1h | sell | DOGE-USD | 3.62 | -0.02 | rebalance down |
| 2026-12-13T04:00 | Parabolic SAR · 1h | buy | XRP-USD | 6.57 | — | entry signal |
| 2026-12-13T04:00 | Parabolic SAR · 1h | buy | ETH-USD | 14.53 | — | entry signal |
| 2026-12-13T04:00 | Parabolic SAR · 1h | buy | BTC-USD | 14.53 | — | entry signal |
| 2026-12-13T04:00 | MACD cross · 1h | buy | ETH-USD | 4.30 | — | entry signal |
| 2026-12-13T03:05 | RSI momentum · 1h | buy | DOGE-USD | 3.06 | — | entry |
| 2026-12-13T03:05 | RSI momentum · 1h | sell | BTC-USD | 3.06 | 0.00 | rebalance down |
| 2026-12-13T03:00 | Agent (rotation) | buy | ETH-USD | 7.53 | — | entry |
| 2026-12-13T03:00 | Agent (rotation) | buy | DOGE-USD | 7.53 | — | entry |
| 2026-12-13T03:00 | Three white soldiers · 1h | buy | ETH-USD | 24.13 | — | entry signal |
| 2026-12-13T03:00 | Three white soldiers · 1h | buy | DOGE-USD | 24.13 | — | entry signal |

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-15 06:10:05.000140+00:00 -> 2026-12-13 06:20:05.000140+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
