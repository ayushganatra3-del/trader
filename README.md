# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-09T14:30:05.000137+00:00 · 90299 ticks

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
| Copy: Insider buying | 2026-12-09 | KYMR 12%, LOMA 12%, NTZ 12%, ET 12%, BHVN 12%, HOOD 12%, TEAM 12%, CBIO 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: <urlopen error timed out> |

### Market regime (QQQ, 2026-12-08)

**Correction** since 2026-11-13 · level correction · 5 distribution days in 25 sessions · timing exposure 0% · VXN 30.50 · VIX 21.83 · last follow-through day 2026-11-11

Best bullish scores: PLTR 6.4, META 6.1, SQQQ 5.5, LABU 4.8, AAPL 4.6, AMZN 4.1

### AI bees (Jev: typesafe/jev-1.13)

Today: 11370 decisions in 2274 calls, $0.1587 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-09T14:30 | 0 / 4 / 1 | cash |  |
| Breezy | 2026-12-09T14:30 | 0 / 5 / 0 | cash |  |
| Boozy | 2026-12-09T14:30 | 1 / 4 / 0 | ETH-USD 66% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| Bollinger reversion | SQQQ | 2.54 | +2.90% | 12 |
| Z-score reversion | NVDA | 2.36 | +4.63% | 5 |
| MFI reversion | QQQ | 2.28 | +0.87% | 4 |
| MFI reversion | NVDA | 2.10 | +2.15% | 5 |
| Stochastic reversion | AMZN | 2.10 | +1.05% | 11 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 117.94 | 17.95 | 32 | 59.4 | 19.45 | 2.95 | -8.32 | 26 |
| 2 | Copy: Warren Buffett (BRK-B) | copy | 116.09 | 16.09 | 0 | — | 14.10 | 4.31 | -4.89 | 1 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 107.41 | 7.41 | 45 | 42.2 | 2.05 | 0.52 | -9.11 | 24 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 105.17 | 5.17 | 0 | — | 5.18 | 1.14 | -6.60 | 1 |
| 5 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 6 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 7 | Gap and go | momentum | 99.34 | -0.66 | 261 | 31.8 | 7.82 | 2.57 | -4.07 | 202 |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 96.89 | -3.11 | 0 | — | -2.81 | -0.46 | -12.24 | 1 |
| 9 | Three white soldiers · 1h | momentum | 96.52 | -3.48 | 31 | 25.8 | -1.38 | -0.97 | -5.33 | 22 |
| 10 | Copy: Insider buying | copy | 96.52 | -3.48 | 75 | 49.3 | 4.47 | 0.89 | -13.09 | 69 |
| 11 | Hold SPY | benchmark | 95.55 | -4.45 | 0 | — | -6.72 | -1.59 | -11.46 | 1 |
| 12 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -6.45 | -4.28 | -6.66 | 2 |
| 13 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 94.29 | -5.71 | 51 | 25.5 | -6.76 | -0.72 | -20.53 | 43 |
| 14 | Day trade: Stocks in Play ORB | daytrade | 93.46 | -6.54 | 199 | 32.7 | -4.85 | -5.21 | -5.20 | 43 |
| 15 | Agent (rotation) | meta | 92.15 | -7.85 | 309 | 34.6 | -1.48 | -0.31 | -7.23 | 220 |
| 16 | Copy: Congress Democrats (NANC) | copy | 91.75 | -8.25 | 0 | — | -10.50 | -2.15 | -16.29 | 1 |
| 17 | Opening range 30m | breakout | 88.46 | -11.54 | 562 | 35.9 | -0.72 | 0.10 | -10.11 | 499 |
| 18 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 88.15 | -11.85 | 32 | 15.6 | -11.07 | -7.94 | -11.31 | 20 |
| 19 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -18.41 | -4.28 | -19.05 | 2 |
| 20 | Trend pullback · 1h | trend | 87.27 | -12.73 | 128 | 22.7 | -4.01 | -3.16 | -6.72 | 19 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.09 | -0.99 | -26.65 | 5 |
| 22 | Squeeze breakout · 1h | breakout | 82.04 | -17.96 | 93 | 21.5 | -14.26 | -5.09 | -15.85 | 59 |
| 23 | Daily: Bullish score | daily | 80.20 | -19.80 | 25 | 20.0 | -17.83 | -3.84 | -17.79 | 21 |
| 24 | Agent (aggressive) | meta | 78.65 | -21.35 | 142 | 38.0 | -9.01 | -2.33 | -12.95 | 92 |
| 25 | Opening range 15m | breakout | 78.03 | -21.97 | 739 | 33.4 | -13.76 | -3.39 | -17.29 | 668 |
| 26 | Max aggression: 5-day momentum | meta | 75.90 | -24.10 | 30 | 40.0 | -52.68 | -2.20 | -67.33 | 21 |
| 27 | VWAP reversion · 1h | reversion | 75.35 | -24.65 | 209 | 39.7 | -23.44 | -4.26 | -25.38 | 147 |
| 28 | Agent | meta | 75.10 | -24.90 | 306 | 37.6 | -22.00 | -4.70 | -23.50 | 212 |
| 29 | Volume breakout · 1h | breakout | 74.25 | -25.75 | 229 | 34.5 | -18.23 | -8.02 | -19.74 | 57 |
| 30 | Parabolic SAR · 1h | trend | 73.29 | -26.71 | 264 | 29.5 | -26.15 | -5.35 | -28.39 | 198 |
| 31 | Connors RSI(2) · 1h | reversion | 71.93 | -28.07 | 274 | 39.4 | -17.70 | -7.40 | -17.95 | 71 |
| 32 | Copy: Cathie Wood (ARKK) | copy | 71.87 | -28.13 | 3 | 0.0 | -19.65 | -2.12 | -30.17 | 1 |
| 33 | ADX DI cross · 1h | trend | 71.15 | -28.85 | 312 | 21.8 | -36.61 | -6.24 | -37.74 | 287 |
| 34 | Keltner breakout · 1h | breakout | 70.99 | -29.01 | 170 | 25.3 | -28.35 | -6.42 | -28.55 | 143 |
| 35 | Ichimoku · 1h | trend | 70.73 | -29.27 | 134 | 15.7 | -26.32 | -6.54 | -26.40 | 103 |
| 36 | Donchian 55/20 · 1h | breakout | 70.10 | -29.90 | 112 | 13.4 | -32.28 | -7.83 | -32.80 | 82 |
| 37 | Max aggression: 1-day momentum | meta | 69.78 | -30.22 | 40 | 27.5 | -58.50 | -3.73 | -63.11 | 34 |
| 38 | Daily: Momentum burst | daily | 67.01 | -32.98 | 35 | 17.1 | -34.12 | -4.58 | -34.95 | 29 |
| 39 | Supertrend · 1h | trend | 66.09 | -33.91 | 254 | 21.7 | -36.98 | -6.32 | -37.80 | 211 |
| 40 | Bollinger breakout · 1h | breakout | 65.31 | -34.69 | 246 | 25.6 | -32.49 | -7.99 | -33.58 | 195 |
| 41 | MACD zero-line · 1h | trend | 63.19 | -36.81 | 230 | 22.2 | -31.45 | -7.32 | -33.25 | 191 |
| 42 | RSI momentum · 1h | momentum | 62.81 | -37.19 | 232 | 17.7 | -39.29 | -7.85 | -39.48 | 190 |
| 43 | Hold BTC | benchmark | 62.67 | -37.33 | 6 | 0.0 | -39.13 | -4.50 | -51.56 | 1 |
| 44 | Donchian 20/10 · 1h | breakout | 62.16 | -37.84 | 217 | 19.8 | -36.11 | -7.05 | -37.11 | 186 |
| 45 | EMA 20/50 cross · 1h | trend | 61.40 | -38.60 | 160 | 8.8 | -35.06 | -9.69 | -36.12 | 121 |
| 46 | Heikin-Ashi · 1h | trend | 60.27 | -39.73 | 660 | 24.5 | -43.54 | -7.52 | -45.47 | 608 |
| 47 | OBV trend · 1h | momentum | 60.21 | -39.79 | 396 | 19.4 | -39.65 | -9.17 | -40.46 | 207 |
| 48 | Stochastic reversion · 1h | reversion | 59.95 | -40.05 | 501 | 36.9 | -41.34 | -4.46 | -42.82 | 431 |
| 49 | ROC + volume · 1h | momentum | 59.71 | -40.29 | 530 | 27.7 | -35.90 | -6.37 | -36.52 | 310 |
| 50 | Triple EMA stack · 1h | trend | 59.39 | -40.61 | 207 | 14.5 | -39.37 | -9.30 | -40.01 | 153 |
| 51 | EMA 9/21 cross · 1h | trend | 57.76 | -42.24 | 357 | 14.0 | -39.84 | -7.98 | -41.05 | 295 |
| 52 | MACD cross · 1h | trend | 53.84 | -46.16 | 572 | 22.2 | -52.12 | -8.41 | -56.11 | 500 |
| 53 | MFI reversion · 1h | reversion | 53.16 | -46.84 | 641 | 32.1 | -40.06 | -5.56 | -45.33 | 185 |
| 54 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -58.03 | -9.27 | -58.91 | 694 |
| 55 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -57.80 | -9.47 | -58.89 | 584 |
| 56 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.95 | -36.94 | -98.98 | 5358 |
| 57 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -82.64 | -28.42 | -83.13 | 1375 |
| 58 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.03 | -39.54 | -93.16 | 2329 |
| 59 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -90.51 | -25.73 | -90.86 | 1854 |
| 60 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.20 | -29.37 | -89.49 | 2185 |
| 61 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -86.01 | -24.83 | -86.10 | 1823 |
| 62 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.82 | -42.17 | -97.87 | 3335 |
| 63 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.96 | -41.59 | -96.03 | 3243 |
| 64 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.32 | -32.99 | -92.39 | 2163 |
| 65 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -78.97 | -28.51 | -79.02 | 1500 |
| 66 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.73 | -53.61 | -99.73 | 6208 |
| 67 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.36 | -31.83 | -92.54 | 2446 |
| 68 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.74 | -35.15 | -93.74 | 2992 |
| 69 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.77 | -57.30 | -99.78 | 5896 |
| 70 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.32 | -37.35 | -92.36 | 2147 |
| 71 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -49.87 | -18.37 | -50.25 | 655 |
| 72 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -80.33 | -22.68 | -80.80 | 1730 |
| 73 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -60.06 | -11.60 | -60.66 | 1150 |
| 74 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.72 | -47.20 | -96.75 | 3084 |
| 75 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -29.08 | -3.53 | -36.46 | 195 |
| 76 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -49.77 | -7.74 | -51.60 | 497 |
| 77 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.18 | -52.32 | -99.19 | 5064 |
| 78 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 79 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -69.44 | -21.05 | -69.94 | 1199 |
| 80 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.74 | -37.81 | -93.86 | 2626 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -41.09 | -4.83 | -47.73 | 262 |
| 82 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -43.73 | -5.10 | -44.60 | 444 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.13 | -28.54 | -82.43 | 1592 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.75 | -58.46 | -99.75 | 6391 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.50 | -28.70 | -92.57 | 2472 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -85.60 | -20.55 | -85.70 | 2033 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.66 | -27.87 | -91.74 | 2119 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.32 | -46.67 | -98.32 | 3978 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -89.97 | -40.99 | -90.25 | 2189 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -66.45 | -27.46 | -66.69 | 767 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -67.40 | -18.80 | -67.94 | 1097 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -85.66 | -16.36 | -86.39 | 1807 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.18 | -46.31 | -98.19 | 4365 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.91 | -88.58 | -99.91 | 8031 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -42.50 | -5.62 | -48.15 | 294 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-09T14:00 | OBV trend · 1h | buy | ETH-USD | 1.74 | — | entry signal |
| 2026-12-09T14:00 | OBV trend · 1h | buy | DOGE-USD | 7.54 | — | entry signal |
| 2026-12-09T14:00 | OBV trend · 1h | sell | XRP-USD | 4.52 | 0.01 | rebalance down |
| 2026-12-09T14:00 | OBV trend · 1h | sell | BTC-USD | 4.75 | 0.19 | rebalance down |
| 2026-12-09T14:00 | EMA 20/50 cross · 1h | buy | DOGE-USD | 3.56 | — | entry signal |
| 2026-12-09T14:00 | EMA 20/50 cross · 1h | sell | XRP-USD | 3.56 | 0.08 | rebalance down |
| 2026-12-09T13:00 | MFI reversion · 1h | sell | SOL-USD | 6.07 | 0.13 | exit signal |
| 2026-12-09T13:00 | Stochastic reversion · 1h | sell | DOGE-USD | 3.77 | 0.09 | exit signal |
| 2026-12-09T13:00 | Squeeze breakout · 1h | buy | XRP-USD | 20.57 | — | entry signal |
| 2026-12-09T13:00 | Squeeze breakout · 1h | buy | SOL-USD | 20.57 | — | entry signal |
| 2026-12-09T13:00 | Keltner breakout · 1h | buy | SOL-USD | 6.75 | — | entry signal |
| 2026-12-09T13:00 | Keltner breakout · 1h | buy | ETH-USD | 14.23 | — | entry signal |
| 2026-12-09T13:00 | Keltner breakout · 1h | buy | BTC-USD | 14.23 | — | entry signal |
| 2026-12-09T13:00 | Bollinger breakout · 1h | buy | ETH-USD | 1.33 | — | entry signal |
| 2026-12-09T13:00 | Bollinger breakout · 1h | buy | DOGE-USD | 7.27 | — | entry signal |
| 2026-12-09T13:00 | Bollinger breakout · 1h | sell | BTC-USD | 6.01 | 0.09 | rebalance down |
| 2026-12-09T13:00 | Donchian 55/20 · 1h | buy | BTC-USD | 17.57 | — | entry signal |
| 2026-12-09T13:00 | Donchian 20/10 · 1h | buy | ETH-USD | 1.59 | — | entry signal |
| 2026-12-09T13:00 | Donchian 20/10 · 1h | buy | DOGE-USD | 6.92 | — | entry signal |
| 2026-12-09T13:00 | Donchian 20/10 · 1h | sell | BTC-USD | 5.77 | 0.11 | rebalance down |
| 2026-12-09T13:00 | OBV trend · 1h | buy | SOL-USD | 5.79 | — | entry signal |
| 2026-12-09T13:00 | ROC + volume · 1h | buy | DOGE-USD | 3.21 | — | entry signal |
| 2026-12-09T13:00 | ROC + volume · 1h | buy | BTC-USD | 6.65 | — | entry signal |
| 2026-12-09T13:00 | ROC + volume · 1h | sell | SOL-USD | 3.47 | 0.05 | rebalance down |
| 2026-12-09T13:00 | Ichimoku · 1h | buy | ETH-USD | 5.74 | — | entry signal |
| 2026-12-09T13:00 | Ichimoku · 1h | buy | DOGE-USD | 11.81 | — | entry signal |
| 2026-12-09T13:00 | MACD zero-line · 1h | buy | DOGE-USD | 3.79 | — | entry signal |
| 2026-12-09T13:00 | MACD zero-line · 1h | sell | SOL-USD | 3.79 | 0.05 | rebalance down |
| 2026-12-09T13:00 | Triple EMA stack · 1h | buy | SOL-USD | 3.72 | — | entry signal |
| 2026-12-09T13:00 | Triple EMA stack · 1h | sell | BTC-USD | 3.72 | 0.15 | rebalance down |
| 2026-12-09T13:00 | EMA 20/50 cross · 1h | buy | SOL-USD | 3.68 | — | entry signal |
| 2026-12-09T10:00 | Parabolic SAR · 1h | buy | XRP-USD | 4.92 | — | entry signal |
| 2026-12-09T09:00 | Stochastic reversion · 1h | sell | ETH-USD | 3.49 | 0.06 | exit signal |
| 2026-12-09T09:00 | Bollinger breakout · 1h | buy | BTC-USD | 13.05 | — | entry signal |
| 2026-12-09T09:00 | ROC + volume · 1h | buy | SOL-USD | 9.95 | — | entry signal |
| 2026-12-09T09:00 | MACD zero-line · 1h | buy | XRP-USD | 2.95 | — | entry signal |
| 2026-12-09T09:00 | MACD zero-line · 1h | buy | SOL-USD | 12.62 | — | entry signal |
| 2026-12-09T08:00 | Donchian 20/10 · 1h | buy | BTC-USD | 12.43 | — | entry signal |
| 2026-12-09T08:00 | OBV trend · 1h | buy | XRP-USD | 12.01 | — | entry signal |
| 2026-12-09T08:00 | OBV trend · 1h | sell | BTC-USD | 3.33 | 0.05 | rebalance down |

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-11 14:30:05.000137+00:00 -> 2026-12-09 14:40:05.000137+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
