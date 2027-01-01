# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2027-01-01T12:13:05.000171+00:00 · 122905 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £75.37 (-24.63%)

Closed trades 398, win rate 40.2%, fees £9.59, max drawdown -26.28%.

| Holding | Value £ | P/L £ |
|---|---:|---:|
| MSFT | 15.16 | +0.10 |

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | 2026-12-31 | KOD 12%, UTI 12%, KYMR 12%, BORR 12%, PRLD 12%, TEAM 12%, NESR 12%, DMRA 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: <urlopen error timed out> |

### Market regime (QQQ, 2026-12-31)

**Correction** since 2026-11-13 · level correction · 4 distribution days in 25 sessions · timing exposure 0% · VXN 23.60 · VIX 17.69 · last follow-through day 2026-11-11

Best bullish scores: PLTR 7.0, TSLA 6.0, AMZN 5.9, META 5.3, SPY 3.2, QQQ 3.0

### AI bees (Jev: typesafe/jev-1.13)

Today: 10854 decisions in 2172 calls, $0.1513 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2027-01-01T12:13 | 2 / 2 / 1 | SOL-USD 14% |  |
| Breezy | 2027-01-01T12:13 | 0 / 5 / 0 | cash |  |
| Boozy | 2027-01-01T12:13 | 2 / 2 / 1 | ETH-USD 62% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| Supertrend | UPRO | 2.20 | +2.75% | 6 |
| Z-score reversion | TSLA | 2.16 | +1.06% | 5 |
| Donchian 20/10 | SQQQ | 2.12 | +7.34% | 6 |
| EMA 9/21 cross | SQQQ | 2.00 | +6.37% | 7 |
| MACD zero-line | SQQQ | 1.93 | +5.90% | 4 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Copy: Warren Buffett (BRK-B) | copy | 121.66 | 21.66 | 0 | — | 6.54 | 2.31 | -7.50 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 114.53 | 14.53 | 55 | 43.6 | 14.22 | 3.12 | -4.02 | 15 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 105.24 | 5.24 | 43 | 55.8 | -0.16 | 0.18 | -20.87 | 26 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 103.16 | 3.16 | 1 | 100.0 | -0.84 | -0.08 | -10.18 | 0 |
| 5 | Gap and go | momentum | 102.28 | 2.28 | 319 | 36.1 | 12.86 | 3.72 | -3.64 | 184 |
| 6 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 7 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 8 | Three white soldiers · 1h | momentum | 99.90 | -0.10 | 40 | 27.5 | 5.17 | 1.32 | -4.17 | 20 |
| 9 | Copy: Hedge-fund gurus (GURU) | copy | 99.40 | -0.60 | 0 | — | 2.15 | 0.59 | -11.14 | 1 |
| 10 | Copy: Insider buying | copy | 98.88 | -1.12 | 98 | 44.9 | 8.90 | 1.52 | -12.34 | 73 |
| 11 | Hold SPY | benchmark | 98.30 | -1.70 | 0 | — | -5.23 | -1.11 | -10.45 | 1 |
| 12 | Day trade: Stocks in Play ORB | daytrade | 95.98 | -4.02 | 263 | 34.2 | -6.09 | -5.67 | -6.43 | 40 |
| 13 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -2.40 | -2.59 | -3.80 | 1 |
| 14 | Agent (rotation) | meta | 94.97 | -5.04 | 421 | 35.9 | 1.36 | 0.50 | -7.58 | 214 |
| 15 | Copy: Congress Democrats (NANC) | copy | 94.32 | -5.68 | 0 | — | -5.97 | -1.09 | -12.89 | 1 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 92.67 | -7.33 | 67 | 26.9 | -7.01 | -0.79 | -27.00 | 42 |
| 17 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -7.09 | -2.55 | -11.12 | 1 |
| 18 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 86.92 | -13.08 | 38 | 18.4 | -5.24 | -5.05 | -5.81 | 13 |
| 19 | Opening range 30m | breakout | 83.61 | -16.39 | 721 | 36.1 | -5.95 | -1.68 | -11.06 | 450 |
| 20 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -13.21 | -0.88 | -26.65 | 3 |
| 21 | Squeeze breakout · 1h | breakout | 82.66 | -17.34 | 125 | 24.8 | -7.79 | -2.03 | -11.85 | 67 |
| 22 | Agent (aggressive) | meta | 80.61 | -19.39 | 185 | 42.7 | -3.62 | -1.13 | -7.24 | 88 |
| 23 | Daily: Bullish score | daily | 80.17 | -19.83 | 28 | 21.4 | -11.22 | -2.96 | -13.60 | 16 |
| 24 | Trend pullback · 1h | trend | 79.17 | -20.83 | 171 | 21.1 | -11.64 | -4.15 | -12.87 | 61 |
| 25 | Copy: Cathie Wood (ARKK) | copy | 77.38 | -22.62 | 3 | 0.0 | -9.40 | -0.91 | -23.26 | 1 |
| 26 | Agent | meta | 75.37 | -24.63 | 398 | 40.2 | -15.52 | -3.24 | -18.07 | 203 |
| 27 | Parabolic SAR · 1h | trend | 73.79 | -26.21 | 348 | 29.9 | -19.70 | -3.27 | -26.56 | 199 |
| 28 | VWAP reversion · 1h | reversion | 72.45 | -27.55 | 273 | 40.3 | -21.92 | -3.94 | -22.92 | 137 |
| 29 | Opening range 15m | breakout | 71.43 | -28.57 | 931 | 33.8 | -15.15 | -4.15 | -16.40 | 593 |
| 30 | Daily: Momentum burst | daily | 69.41 | -30.59 | 54 | 33.3 | -20.23 | -2.89 | -27.14 | 31 |
| 31 | ADX DI cross · 1h | trend | 68.82 | -31.18 | 397 | 23.2 | -23.35 | -3.81 | -28.98 | 286 |
| 32 | Volume breakout · 1h | breakout | 68.02 | -31.98 | 294 | 33.7 | -18.37 | -6.46 | -19.72 | 62 |
| 33 | Keltner breakout · 1h | breakout | 67.77 | -32.23 | 244 | 28.7 | -25.36 | -5.55 | -26.54 | 156 |
| 34 | RSI momentum · 1h | momentum | 65.83 | -34.17 | 299 | 22.1 | -26.09 | -4.86 | -30.19 | 170 |
| 35 | Supertrend · 1h | trend | 65.13 | -34.87 | 329 | 27.1 | -22.98 | -3.89 | -26.67 | 186 |
| 36 | Hold BTC | benchmark | 64.12 | -35.88 | 7 | 14.3 | -36.25 | -3.46 | -49.18 | 1 |
| 37 | Bollinger breakout · 1h | breakout | 63.76 | -36.24 | 341 | 27.9 | -25.18 | -4.78 | -26.45 | 206 |
| 38 | Ichimoku · 1h | trend | 63.67 | -36.33 | 177 | 16.9 | -17.78 | -4.12 | -24.01 | 91 |
| 39 | Donchian 55/20 · 1h | breakout | 63.33 | -36.67 | 159 | 15.7 | -27.45 | -6.53 | -29.48 | 98 |
| 40 | Connors RSI(2) · 1h | reversion | 63.20 | -36.80 | 397 | 38.0 | -18.97 | -10.39 | -19.39 | 139 |
| 41 | Max aggression: 1-day momentum | meta | 61.47 | -38.53 | 53 | 30.2 | -30.34 | -0.96 | -55.29 | 35 |
| 42 | MACD zero-line · 1h | trend | 61.39 | -38.61 | 291 | 25.8 | -22.81 | -4.88 | -24.58 | 164 |
| 43 | Donchian 20/10 · 1h | breakout | 60.71 | -39.29 | 299 | 23.4 | -26.26 | -4.91 | -26.58 | 185 |
| 44 | Stochastic reversion · 1h | reversion | 60.24 | -39.76 | 676 | 39.3 | -32.80 | -3.39 | -36.50 | 451 |
| 45 | EMA 20/50 cross · 1h | trend | 59.44 | -40.56 | 204 | 12.3 | -28.75 | -6.54 | -30.17 | 114 |
| 46 | Heikin-Ashi · 1h | trend | 58.38 | -41.62 | 851 | 26.7 | -38.88 | -6.06 | -39.26 | 598 |
| 47 | EMA 9/21 cross · 1h | trend | 56.79 | -43.21 | 443 | 17.8 | -23.76 | -4.18 | -28.19 | 248 |
| 48 | Triple EMA stack · 1h | trend | 56.53 | -43.47 | 282 | 17.0 | -29.52 | -6.35 | -31.47 | 161 |
| 49 | ROC + volume · 1h | momentum | 56.43 | -43.56 | 715 | 29.2 | -30.06 | -4.70 | -33.93 | 309 |
| 50 | Max aggression: 5-day momentum | meta | 55.47 | -44.53 | 42 | 35.7 | -37.10 | -1.07 | -54.73 | 23 |
| 51 | OBV trend · 1h | momentum | 55.05 | -44.95 | 556 | 21.6 | -37.96 | -8.32 | -39.31 | 246 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -55.97 | -7.90 | -56.48 | 634 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -51.93 | -8.05 | -52.30 | 601 |
| 54 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.59 | -31.38 | -98.61 | 5246 |
| 55 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -82.92 | -25.28 | -83.05 | 1341 |
| 56 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.31 | -36.62 | -92.34 | 2229 |
| 57 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -88.27 | -22.47 | -88.33 | 1773 |
| 58 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -87.97 | -25.95 | -87.99 | 2146 |
| 59 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -82.24 | -22.55 | -82.24 | 1749 |
| 60 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.29 | -36.17 | -97.30 | 3208 |
| 61 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.47 | -37.10 | -95.48 | 3194 |
| 62 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -91.71 | -30.65 | -91.71 | 2267 |
| 63 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -78.90 | -27.53 | -78.90 | 1477 |
| 64 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.63 | -44.77 | -99.63 | 5969 |
| 65 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -44.68 | -6.68 | -48.50 | 465 |
| 66 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -89.87 | -25.77 | -89.87 | 2328 |
| 67 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.38 | -34.83 | -93.38 | 2950 |
| 68 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.67 | -50.09 | -99.67 | 5668 |
| 69 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -91.47 | -32.82 | -91.47 | 2100 |
| 70 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -53.37 | -22.79 | -53.38 | 639 |
| 71 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -83.61 | -24.21 | -83.61 | 1899 |
| 72 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -53.87 | -9.03 | -53.97 | 1121 |
| 73 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -95.26 | -41.06 | -95.26 | 2961 |
| 74 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -29.73 | -3.63 | -33.36 | 188 |
| 75 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -42.48 | -5.62 | -45.63 | 477 |
| 76 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -98.98 | -46.23 | -98.98 | 4839 |
| 77 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 78 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -68.42 | -19.36 | -68.42 | 1226 |
| 79 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -92.66 | -33.17 | -92.66 | 2602 |
| 80 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -32.85 | -3.57 | -39.68 | 412 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -39.48 | -4.64 | -44.17 | 239 |
| 82 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -79.82 | -25.39 | -79.93 | 1555 |
| 83 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.62 | -46.53 | -99.62 | 6053 |
| 84 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.47 | -27.82 | -92.48 | 2392 |
| 85 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.50 | -22.88 | -86.55 | 1944 |
| 86 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.25 | -27.85 | -91.27 | 2071 |
| 87 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -97.94 | -40.16 | -97.94 | 3837 |
| 88 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -89.80 | -35.71 | -89.80 | 2206 |
| 89 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -63.25 | -21.33 | -63.25 | 808 |
| 90 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -59.66 | -14.44 | -59.71 | 1065 |
| 91 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -85.89 | -16.03 | -85.97 | 1859 |
| 92 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -97.94 | -41.46 | -97.94 | 4214 |
| 93 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.89 | -97.27 | -99.89 | 7692 |
| 94 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 95 | MFI reversion · 1h ⛔ | reversion | 49.66 | -50.34 | 717 | 32.2 | -37.01 | -5.62 | -39.50 | 192 |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -36.69 | -4.75 | -40.92 | 247 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2027-01-01T12:00 | Heikin-Ashi · 1h | buy | DOGE-USD | 8.81 | — | entry signal |
| 2027-01-01T12:00 | Heikin-Ashi · 1h | sell | XRP-USD | 2.92 | 0.01 | rebalance down |
| 2027-01-01T12:00 | Heikin-Ashi · 1h | sell | SOL-USD | 2.91 | 0.00 | rebalance down |
| 2027-01-01T12:00 | Heikin-Ashi · 1h | sell | ETH-USD | 2.95 | 0.01 | rebalance down |
| 2027-01-01T11:00 | Bollinger breakout · 1h | buy | XRP-USD | 2.60 | — | entry signal |
| 2027-01-01T11:00 | Bollinger breakout · 1h | buy | SOL-USD | 10.66 | — | entry signal |
| 2027-01-01T11:00 | Bollinger breakout · 1h | buy | ETH-USD | 10.66 | — | entry signal |
| 2027-01-01T11:00 | Bollinger breakout · 1h | buy | DOGE-USD | 10.66 | — | entry signal |
| 2027-01-01T11:00 | MACD zero-line · 1h | buy | SOL-USD | 14.97 | — | entry signal |
| 2027-01-01T11:00 | MACD zero-line · 1h | buy | ETH-USD | 15.39 | — | entry signal |
| 2027-01-01T11:00 | Triple EMA stack · 1h | buy | ETH-USD | 3.03 | — | entry signal |
| 2027-01-01T11:00 | Triple EMA stack · 1h | sell | SOL-USD | 2.84 | -0.00 | rebalance down |
| 2027-01-01T10:00 | Stochastic reversion · 1h | sell | ETH-USD | 2.18 | 0.03 | exit signal |
| 2027-01-01T10:00 | OBV trend · 1h | buy | SOL-USD | 5.41 | — | entry signal |
| 2027-01-01T10:00 | ADX DI cross · 1h | buy | XRP-USD | 16.90 | — | entry signal |
| 2027-01-01T10:00 | Triple EMA stack · 1h | buy | SOL-USD | 14.14 | — | entry signal |
| 2027-01-01T10:00 | EMA 20/50 cross · 1h | buy | SOL-USD | 14.86 | — | entry signal |
| 2027-01-01T09:00 | Stochastic reversion · 1h | sell | SOL-USD | 2.43 | -0.01 | exit signal |
| 2027-01-01T09:00 | Heikin-Ashi · 1h | buy | XRP-USD | 14.54 | — | entry signal |
| 2027-01-01T09:00 | Heikin-Ashi · 1h | buy | SOL-USD | 14.54 | — | entry signal |
| 2027-01-01T09:00 | Heikin-Ashi · 1h | buy | BTC-USD | 14.54 | — | entry signal |
| 2027-01-01T08:00 | Heikin-Ashi · 1h | buy | ETH-USD | 14.55 | — | entry signal |
| 2027-01-01T08:00 | EMA 20/50 cross · 1h | sell | BTC-USD | 14.82 | -0.04 | exit signal |
| 2027-01-01T07:00 | Stochastic reversion · 1h | buy | SOL-USD | 2.44 | — | entry |
| 2027-01-01T07:00 | Stochastic reversion · 1h | sell | DOGE-USD | 2.39 | 0.01 | exit signal |
| 2027-01-01T07:00 | Trend pullback · 1h | buy | ETH-USD | 19.77 | — | entry signal |
| 2027-01-01T07:00 | Parabolic SAR · 1h | buy | ETH-USD | 3.33 | — | entry signal |
| 2027-01-01T03:00 | VWAP reversion · 1h | sell | XRP-USD | 14.47 | -0.01 | exit signal |
| 2027-01-01T02:15 | VWAP reversion · 1h | sell | XRP-USD | 3.62 | -0.01 | rebalance down |
| 2027-01-01T01:00 | VWAP reversion · 1h | buy | XRP-USD | 4.00 | — | rebalance up |
| 2027-01-01T01:00 | VWAP reversion · 1h | sell | SOL-USD | 12.12 | 0.05 | exit signal |
| 2027-01-01T01:00 | Heikin-Ashi · 1h | sell | SOL-USD | 14.44 | -0.15 | exit signal |
| 2027-01-01T00:00 | ADX DI cross · 1h | sell | SOL-USD | 16.90 | -0.21 | exit signal |
| 2026-12-31T23:10 | VWAP reversion · 1h | buy | XRP-USD | 3.81 | — | rebalance up |
| 2026-12-31T23:00 | Heikin-Ashi · 1h | buy | SOL-USD | 14.58 | — | entry signal |
| 2026-12-31T23:00 | ADX DI cross · 1h | buy | SOL-USD | 17.11 | — | entry signal |
| 2026-12-31T22:00 | ADX DI cross · 1h | buy | ETH-USD | 17.22 | — | entry signal |
| 2026-12-31T20:55 | Agent (rotation) | sell | SQQQ | 31.85 | 0.30 | selected signal exited |
| 2026-12-31T20:55 | Day trade: Noise-area momentum · TQQQ/SQQQ | sell | SQQQ | 114.53 | 1.06 | target is flat |
| 2026-12-31T20:55 | Day trade: Open breakout · TQQQ/SQQQ | sell | SQQQ | 105.24 | 0.00 | target is flat |

## Data problems on the last tick

- LBTY: yfinance: $LBTY: possibly delisted; no timezone found; yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
